# Jellyfin Streaming and Transcoding Pipeline

## Table of Contents
- [Overview](#overview)
- [Streaming Architecture](#streaming-architecture)
- [Stream Decision Logic](#stream-decision-logic)
- [Direct Play](#direct-play)
- [Direct Stream](#direct-stream)
- [Transcoding](#transcoding)
- [HLS Streaming](#hls-streaming)
- [FFmpeg Integration](#ffmpeg-integration)
- [Device Profiles](#device-profiles)
- [Subtitle Handling](#subtitle-handling)

## Overview

Jellyfin's streaming pipeline intelligently delivers media to clients using the most efficient method based on device capabilities, network conditions, and media format compatibility.

### Streaming Methods

1. **Direct Play** - Stream original file with no processing
2. **Direct Stream** - Remux container without re-encoding
3. **Transcoding** - Full re-encode of audio/video streams

### Key Components
- **Entry Point:** `MediaInfoController` - Playback info endpoint
- **Decision Engine:** `StreamBuilder` - Determines streaming method
- **HLS Controller:** `DynamicHlsController` (2,106 lines) - Adaptive streaming
- **Segment Delivery:** `HlsSegmentController` - HLS segment serving
- **Transcode Manager:** `TranscodeManager` - Process lifecycle management
- **FFmpeg Wrapper:** `MediaEncoder` - FFmpeg execution

## Streaming Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Streaming Pipeline                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Playback Info Request                                   │
│     Client → POST /Items/{id}/PlaybackInfo                  │
│              (with DeviceProfile)                            │
│        ↓                                                     │
│  2. MediaInfoController                                     │
│        ├─ Load media item from library                      │
│        ├─ Get media sources (files)                         │
│        └─ Forward to MediaInfoHelper                        │
│        ↓                                                     │
│  3. StreamBuilder (Decision Logic)                          │
│        ├─ Parse device profile                              │
│        ├─ Analyze codec compatibility                       │
│        ├─ Check container support                           │
│        ├─ Evaluate bitrate requirements                     │
│        └─ DECIDE: Direct Play | Direct Stream | Transcode   │
│        ↓                                                     │
│  4. Return PlaybackInfo                                     │
│     {                                                        │
│       "MediaSources": [...],                                │
│       "PlaySessionId": "guid",                              │
│       "TranscodingUrl": "/Videos/{id}/stream.m3u8" (if HLS) │
│     }                                                        │
│        ↓                                                     │
│  5. Client Initiates Streaming                              │
│     ┌──────────────┬──────────────┬──────────────┐         │
│     │ Direct Play  │Direct Stream │  Transcode   │         │
│     │      ↓       │      ↓       │      ↓       │         │
│     │  Static File │  Remux API   │   HLS API    │         │
│     │   Delivery   │  Endpoint    │  (Dynamic)   │         │
│     └──────────────┴──────────────┴──────────────┘         │
│                                          ↓                   │
│  6. HLS Transcoding (if needed)                             │
│     Client → GET /Videos/{id}/master.m3u8                   │
│        ↓                                                     │
│     DynamicHlsController                                    │
│        ├─ Generate master playlist                          │
│        ├─ Create variant playlists                          │
│        └─ Start FFmpeg transcode process                    │
│        ↓                                                     │
│     TranscodeManager                                        │
│        ├─ Launch FFmpeg with arguments                      │
│        ├─ Track process (PID, kill timer)                   │
│        └─ Monitor progress                                  │
│        ↓                                                     │
│     FFmpeg Process                                          │
│        └─ Generates HLS segments (.ts files)                │
│        ↓                                                     │
│  7. Segment Delivery                                        │
│     Client → GET /Videos/{id}/hls/{playlist}/{segment}.ts   │
│        ↓                                                     │
│     HlsSegmentController                                    │
│        ├─ Locate segment file                               │
│        ├─ Wait for segment if still transcoding             │
│        └─ Return segment bytes                              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Stream Decision Logic

### StreamBuilder

**Location:** `/MediaBrowser.MediaEncoding/Transcoding/StreamBuilder.cs`

**Purpose:** Determines the optimal streaming method based on device capabilities and media properties.

### Decision Flow

```
StreamBuilder.BuildVideoStream(item, deviceProfile, request)
    ↓
1. Get Media Streams (video, audio, subtitles)
    ↓
2. Evaluate Device Profile
    ├─ DirectPlayProfiles - Supported containers/codecs for direct play
    ├─ TranscodingProfiles - Preferred transcoding formats
    ├─ CodecProfiles - Codec-specific constraints
    └─ ContainerProfiles - Container-specific constraints
    ↓
3. Test Direct Play
    ├─ Container compatible? (e.g., MP4, MKV)
    ├─ Video codec compatible? (e.g., H264, HEVC)
    ├─ Audio codec compatible? (e.g., AAC, MP3)
    ├─ Bitrate within limits?
    ├─ Resolution supported?
    └─ All conditions met → DIRECT PLAY
    ↓
4. Test Direct Stream (if Direct Play failed)
    ├─ Codecs compatible?
    ├─ Only container incompatible?
    └─ Can remux → DIRECT STREAM
    ↓
5. Fall Back to Transcoding
    ├─ Select transcoding profile from device
    ├─ Determine video codec (H264, HEVC, VP9)
    ├─ Determine audio codec (AAC, MP3, Opus)
    ├─ Calculate bitrate
    ├─ Set resolution/framerate
    └─ Build FFmpeg command → TRANSCODE
```

### StreamInfo Result

```csharp
public class StreamInfo
{
    // Streaming method
    public PlayMethod PlayMethod { get; set; }  // DirectPlay, DirectStream, Transcode

    // Media source
    public MediaSourceInfo MediaSource { get; set; }
    public string Container { get; set; }

    // Stream selections
    public int? VideoStreamIndex { get; set; }
    public int? AudioStreamIndex { get; set; }
    public int? SubtitleStreamIndex { get; set; }

    // Transcoding parameters
    public string VideoCodec { get; set; }
    public string AudioCodec { get; set; }
    public int? VideoBitrate { get; set; }
    public int? AudioBitrate { get; set; }
    public int? MaxWidth { get; set; }
    public int? MaxHeight { get; set; }
    public float? Framerate { get; set; }

    // URL
    public string ToUrl(string baseUrl, string accessToken);
}
```

## Direct Play

### What is Direct Play?

Direct play streams the original media file to the client with **no server-side processing**:
- No transcoding
- No remuxing
- No subtitle burning
- Minimal CPU usage
- Best quality (original file)

### Requirements

All of the following must be true:
1. **Container supported** by client (e.g., MP4, MKV, WebM)
2. **Video codec supported** (e.g., H264, HEVC, VP9, AV1)
3. **Audio codec supported** (e.g., AAC, MP3, FLAC, Opus)
4. **Resolution** within client limits
5. **Bitrate** acceptable for network
6. **Subtitle format** compatible (if subtitles needed)

### Direct Play Flow

```
1. Client requests: GET /Items/{id}/stream?MediaSourceId=...&Static=true

2. StaticFileController or VideosController
   ↓
3. Locate media file on disk
   ↓
4. Set response headers:
   Content-Type: video/mp4
   Content-Length: [file size]
   Accept-Ranges: bytes
   ↓
5. Stream file bytes directly to client
   - Support HTTP range requests (seeking)
   - No processing overhead
```

**Advantages:**
- Zero CPU overhead
- Perfect quality
- Fast startup
- Low server load

**Limitations:**
- Client must support all codecs
- No subtitle burning
- No audio track switching on incompatible formats

## Direct Stream

### What is Direct Stream?

Direct stream **remuxes** (rewraps) the media into a different container without re-encoding:
- Video stream copied (not re-encoded)
- Audio stream copied (not re-encoded)
- Container changed (e.g., MKV → MP4)
- Subtitles may be remuxed or burned in
- Low CPU usage (~5-15%)

### Requirements

1. **Video codec compatible** with client
2. **Audio codec compatible** with client
3. **Container incompatible** with client (otherwise Direct Play)

**Example Scenarios:**
- MKV container with H264/AAC → remux to MP4
- MKV with PGS subtitles → remux to MP4 with burned subtitles
- Transport Stream (.ts) → MP4

### Direct Stream Flow

```
1. Client requests: GET /Videos/{id}/stream.mp4?MediaSourceId=...

2. DynamicHlsController or VideosController
   ↓
3. Build FFmpeg command for remuxing:
   ffmpeg -i input.mkv -c copy -f mp4 pipe:1
   ↓
4. Start FFmpeg process
   ↓
5. Stream FFmpeg stdout to HTTP response
   - Minimal processing
   - Fast startup
```

**Advantages:**
- Much faster than full transcode
- Near-perfect quality
- Low CPU usage
- Can burn subtitles if needed

**Limitations:**
- Slightly higher latency than Direct Play
- Some CPU usage for remuxing
- Limited subtitle format support

## Transcoding

### What is Transcoding?

Transcoding fully **re-encodes** video and/or audio streams:
- Video decoded and re-encoded to compatible codec
- Audio decoded and re-encoded to compatible codec
- Resolution may be reduced
- Bitrate adjusted for network
- Subtitles burned into video (if needed)
- High CPU/GPU usage

### When Transcoding Occurs

**Video transcoding needed when:**
- Codec incompatible (e.g., HEVC → H264)
- Resolution too high for client
- Bitrate too high for network
- HDR → SDR tone mapping required
- Client lacks hardware decoder

**Audio transcoding needed when:**
- Codec incompatible (e.g., DTS → AAC)
- Too many channels for client (e.g., 5.1 → stereo)
- Bitrate too high

### Transcoding Parameters

```csharp
public class TranscodingJobDto
{
    // Video parameters
    public string VideoCodec { get; set; }        // h264, hevc, vp9, av1
    public int? VideoBitrate { get; set; }        // Kbps
    public int? Width { get; set; }               // Pixels
    public int? Height { get; set; }              // Pixels
    public float? Framerate { get; set; }         // FPS
    public string Profile { get; set; }           // high, main, baseline
    public string Level { get; set; }             // 4.0, 4.1, 5.0

    // Audio parameters
    public string AudioCodec { get; set; }        // aac, mp3, opus
    public int? AudioBitrate { get; set; }        // Kbps
    public int? AudioChannels { get; set; }       // 2, 6, 8
    public int? AudioSampleRate { get; set; }     // 44100, 48000

    // Hardware acceleration
    public string HardwareAcceleration { get; set; }  // vaapi, nvenc, qsv, videotoolbox

    // Subtitle burning
    public int? SubtitleStreamIndex { get; set; }
    public SubtitleDeliveryMethod SubtitleMethod { get; set; }
}
```

### Hardware Acceleration

**Supported Methods:**
- **NVENC** - NVIDIA GPU encoding (H264, HEVC)
- **QSV** - Intel Quick Sync Video (H264, HEVC, VP9, AV1)
- **VA-API** - Linux video acceleration (AMD, Intel)
- **VideoToolbox** - macOS hardware encoding
- **AMF** - AMD GPU encoding

**Configuration:** `/config/encoding.xml`

```xml
<EncodingOptions>
    <HardwareAccelerationType>nvenc</HardwareAccelerationType>
    <EnableHardwareEncoding>true</EnableHardwareEncoding>
    <EnableTonemapping>true</EnableTonemapping>
</EncodingOptions>
```

## HLS Streaming

### HLS (HTTP Live Streaming)

**Protocol:** Adaptive bitrate streaming over HTTP
**Format:** Segmented transport streams (.ts) or fragmented MP4 (.mp4)
**Playlists:** M3U8 manifests (master and variant)

### HLS Architecture

```
Master Playlist (master.m3u8)
    ├─ Variant 1: 1080p @ 8 Mbps → variant-1.m3u8
    ├─ Variant 2: 720p @ 4 Mbps → variant-2.m3u8
    └─ Variant 3: 480p @ 2 Mbps → variant-3.m3u8

Variant Playlist (variant-1.m3u8)
    ├─ Segment 0: segment-0.ts (10 seconds)
    ├─ Segment 1: segment-1.ts (10 seconds)
    ├─ Segment 2: segment-2.ts (10 seconds)
    └─ ...
```

### DynamicHlsController

**Location:** `/MediaBrowser.MediaEncoding.Hls/Controllers/DynamicHlsController.cs`
**Size:** 2,106 lines (largest controller)

**Responsibilities:**
- Generate master playlists
- Generate variant playlists
- Start FFmpeg transcoding processes
- Manage transcode sessions
- Handle audio-only HLS streams
- Support live TV HLS

**Key Endpoints:**

```csharp
// Master playlist
[HttpGet("Videos/{itemId}/master.m3u8")]
public async Task<ActionResult> GetMasterHlsPlaylist(Guid itemId, ...)

// Variant playlist
[HttpGet("Videos/{itemId}/hls/{playlistId}/{segmentId}.m3u8")]
public async Task<ActionResult> GetVariantHlsPlaylist(...)

// Audio HLS
[HttpGet("Audio/{itemId}/master.m3u8")]
public async Task<ActionResult> GetMasterHlsAudioPlaylist(...)
```

### Master Playlist Generation

**Example Master Playlist:**

```m3u8
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-STREAM-INF:BANDWIDTH=8000000,RESOLUTION=1920x1080,CODECS="avc1.640028,mp4a.40.2"
/Videos/abc-123/hls/main/stream-1080p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=4000000,RESOLUTION=1280x720,CODECS="avc1.64001f,mp4a.40.2"
/Videos/abc-123/hls/main/stream-720p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2000000,RESOLUTION=854x480,CODECS="avc1.64001e,mp4a.40.2"
/Videos/abc-123/hls/main/stream-480p.m3u8
```

### Variant Playlist Generation

**Example Variant Playlist:**

```m3u8
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:10
#EXT-X-MEDIA-SEQUENCE:0
#EXT-X-PLAYLIST-TYPE:VOD
#EXTINF:10.0,
/Videos/abc-123/hls/main/0.ts
#EXTINF:10.0,
/Videos/abc-123/hls/main/1.ts
#EXTINF:10.0,
/Videos/abc-123/hls/main/2.ts
#EXTINF:8.5,
/Videos/abc-123/hls/main/3.ts
#EXT-X-ENDLIST
```

### HLS Segment Delivery

**HlsSegmentController** (`/MediaBrowser.MediaEncoding.Hls/Controllers/HlsSegmentController.cs`)

**Flow:**
```
1. Client requests segment: GET /Videos/{id}/hls/{playlist}/{segment}.ts

2. HlsSegmentController.GetHlsVideoSegment()
   ↓
3. Locate transcode session
   ↓
4. Determine segment file path
   ↓
5. Wait for segment to be generated (if still transcoding)
   - Poll for file existence
   - Timeout after reasonable period
   ↓
6. Read segment file
   ↓
7. Return segment bytes
   Content-Type: video/mp2t
   Content-Length: [segment size]
```

### Segment Storage

**Location:** `/data/transcodes/`

**Directory Structure:**
```
transcodes/
  └─ {playSessionId}/
      ├─ master.m3u8
      ├─ variant-1080p.m3u8
      ├─ 0.ts
      ├─ 1.ts
      ├─ 2.ts
      └─ ...
```

**Cleanup:**
- Segments deleted when playback stops
- Automatic cleanup after session timeout
- `TranscodeManager` handles cleanup

## FFmpeg Integration

### MediaEncoder

**Interface:** `IMediaEncoder` (`/MediaBrowser.Controller/MediaEncoding/IMediaEncoder.cs`)
**Implementation:** `MediaEncoder` (`/MediaBrowser.MediaEncoding/Encoder/MediaEncoder.cs`)

**Responsibilities:**
- Locate FFmpeg executable
- Validate FFmpeg version
- Probe media files (codec, resolution, duration)
- Extract thumbnails
- Build encoding arguments
- Launch FFmpeg processes

### FFmpeg Detection

```csharp
public async Task Init()
{
    // Search paths
    var paths = new[]
    {
        "/usr/bin/ffmpeg",
        "/usr/local/bin/ffmpeg",
        "C:\\ProgramData\\Jellyfin\\Server\\ffmpeg\\ffmpeg.exe",
        // ... more paths
    };

    // Find FFmpeg
    FFmpegPath = paths.FirstOrDefault(File.Exists);

    // Validate version
    var version = await GetFFmpegVersion();
    if (version < MinimumVersion)
    {
        throw new Exception("FFmpeg version too old");
    }
}
```

**Minimum Version:** FFmpeg 4.4 or higher recommended

### Media Probing

**FFprobe Integration:**

```csharp
public async Task<MediaInfo> GetMediaInfo(string path)
{
    // Execute: ffprobe -v quiet -print_format json -show_format -show_streams input.mkv
    var process = new Process
    {
        StartInfo = new ProcessStartInfo
        {
            FileName = FFprobePath,
            Arguments = $"-v quiet -print_format json -show_format -show_streams \"{path}\"",
            RedirectStandardOutput = true
        }
    };

    process.Start();
    var output = await process.StandardOutput.ReadToEndAsync();
    return JsonSerializer.Deserialize<MediaInfo>(output);
}
```

**Extracted Information:**
- Codec names (H264, HEVC, AAC, etc.)
- Resolution (width, height)
- Bitrate
- Duration
- Frame rate
- Audio channels
- Subtitle tracks
- Metadata (title, artist, album, etc.)

### EncodingHelper

**Location:** `/MediaBrowser.MediaEncoding/Encoder/EncodingHelper.cs`
**Size:** ~3,000 lines

**Purpose:** Build FFmpeg command-line arguments for all encoding scenarios.

**Example Methods:**
```csharp
// Get video encoder arguments
public string GetVideoEncoder(EncodingJobInfo state, EncodingOptions options)

// Get audio encoder arguments
public string GetAudioEncoder(EncodingJobInfo state)

// Get input arguments
public string GetInputArgument(EncodingJobInfo state, EncodingOptions options)

// Get output arguments
public string GetOutputArgument(EncodingJobInfo state, EncodingOptions options)
```

### FFmpeg Command Example

**HLS Transcoding:**

```bash
ffmpeg \
  -hwaccel nvdec \
  -i "/media/Movies/Example.mkv" \
  -map 0:0 -map 0:1 \
  -codec:v:0 h264_nvenc \
  -preset p4 \
  -b:v 4000000 \
  -maxrate 4000000 \
  -bufsize 8000000 \
  -vf "scale=1920:1080" \
  -codec:a:0 aac \
  -b:a 192000 \
  -ac 2 \
  -f hls \
  -hls_time 6 \
  -hls_segment_type mpegts \
  -start_number 0 \
  -hls_segment_filename "/data/transcodes/session-id/%d.ts" \
  -hls_playlist_type vod \
  "/data/transcodes/session-id/playlist.m3u8"
```

**Argument Breakdown:**
- `-hwaccel nvdec` - Hardware acceleration for decoding
- `-i` - Input file
- `-map 0:0 -map 0:1` - Select video and audio streams
- `-codec:v:0 h264_nvenc` - NVIDIA hardware encoder
- `-preset p4` - Encoding preset (speed/quality)
- `-b:v 4000000` - Video bitrate (4 Mbps)
- `-vf "scale=1920:1080"` - Scale video
- `-codec:a:0 aac` - AAC audio codec
- `-b:a 192000` - Audio bitrate (192 Kbps)
- `-ac 2` - Stereo audio
- `-f hls` - HLS output format
- `-hls_time 6` - 6-second segments

## Device Profiles

### DeviceProfile

**Class:** `DeviceProfile` (`/MediaBrowser.Model/Dlna/DeviceProfile.cs`)

**Purpose:** Describes client device capabilities for stream selection.

**Components:**

```csharp
public class DeviceProfile
{
    // Identification
    public string Name { get; set; }
    public string FriendlyName { get; set; }
    public string Manufacturer { get; set; }

    // Direct Play support
    public DirectPlayProfile[] DirectPlayProfiles { get; set; }

    // Transcoding preferences
    public TranscodingProfile[] TranscodingProfiles { get; set; }

    // Codec-specific rules
    public CodecProfile[] CodecProfiles { get; set; }

    // Container-specific rules
    public ContainerProfile[] ContainerProfiles { get; set; }

    // Subtitle support
    public SubtitleProfile[] SubtitleProfiles { get; set; }

    // Max streaming bitrate
    public int? MaxStreamingBitrate { get; set; }
    public int? MaxStaticBitrate { get; set; }
}
```

### DirectPlayProfile

```csharp
public class DirectPlayProfile
{
    // Media type: Video, Audio, Photo
    public DlnaProfileType Type { get; set; }

    // Supported containers
    public string Container { get; set; }  // "mp4,mkv,webm"

    // Supported video codecs
    public string VideoCodec { get; set; }  // "h264,hevc,vp9"

    // Supported audio codecs
    public string AudioCodec { get; set; }  // "aac,mp3,opus"
}
```

**Example:**
```json
{
  "Type": "Video",
  "Container": "mp4,mov,m4v",
  "VideoCodec": "h264,hevc",
  "AudioCodec": "aac,mp3"
}
```

### TranscodingProfile

```csharp
public class TranscodingProfile
{
    // Media type
    public DlnaProfileType Type { get; set; }

    // Output container
    public string Container { get; set; }  // "ts" for HLS

    // Output video codec
    public string VideoCodec { get; set; }  // "h264"

    // Output audio codec
    public string AudioCodec { get; set; }  // "aac"

    // Protocol
    public string Protocol { get; set; }  // "hls"

    // Settings
    public bool EstimateContentLength { get; set; }
    public TranscodeSeekInfo TranscodeSeekInfo { get; set; }
}
```

### Built-in Profiles

**Location:** `/Emby.Server.Implementations/Dlna/Profiles/`

**Examples:**
- `DefaultProfile.cs` - Generic client
- `AndroidProfile.cs` - Android devices
- `AppleProfile.cs` - iOS devices
- `ChromecastProfile.cs` - Chromecast
- `FireTvProfile.cs` - Amazon Fire TV
- `XboxOneProfile.cs` - Xbox consoles

## Subtitle Handling

### Subtitle Delivery Methods

**SubtitleDeliveryMethod Enum:**
- `External` - Separate subtitle file (WebVTT)
- `Embed` - Embedded in container
- `Encode` - Burned into video (transcoding required)
- `Hls` - Included in HLS playlist

### Subtitle Formats

**Supported Input Formats:**
- SRT (SubRip)
- ASS/SSA (Advanced SubStation Alpha)
- VTT (WebVTT)
- SUB/IDX (DVD subtitles)
- PGS (Blu-ray subtitles)

**Output Formats:**
- WebVTT (external delivery)
- Burned-in (transcoding)

### Subtitle Extraction

**SubtitleController** (`/Jellyfin.Api/Controllers/SubtitleController.cs`)

**Endpoints:**
```csharp
// Get subtitle file
[HttpGet("Videos/{itemId}/{mediaSourceId}/Subtitles/{index}/Stream.{format}")]
public async Task<ActionResult> GetSubtitle(Guid itemId, int index, string format)

// Search for subtitles
[HttpGet("Items/{itemId}/RemoteSearch/Subtitles/{language}")]
public async Task<ActionResult> SearchRemoteSubtitles(Guid itemId, string language)
```

**Extraction Flow:**
```
1. Client requests subtitle: GET /Videos/{id}/{source}/Subtitles/2/Stream.vtt

2. SubtitleController.GetSubtitle()
   ↓
3. Determine subtitle stream (index 2)
   ↓
4. Check if subtitle embedded in media file
   ↓
5. Extract with FFmpeg:
   ffmpeg -i input.mkv -map 0:s:2 -f webvtt pipe:1
   ↓
6. Convert to WebVTT (if needed)
   ↓
7. Return WebVTT content
   Content-Type: text/vtt
```

## Summary

Jellyfin's streaming and transcoding pipeline provides:

- **Intelligent Stream Selection:** Automatic decision between Direct Play, Direct Stream, and Transcoding
- **Adaptive Streaming:** HLS support for bandwidth adaptation
- **Hardware Acceleration:** NVENC, QSV, VA-API, VideoToolbox support
- **Device Compatibility:** Extensive device profile system
- **Efficient Processing:** FFmpeg integration with optimized arguments
- **Flexible Subtitle Support:** External, embedded, and burned-in subtitles
- **Scalable Architecture:** Transcode session management and cleanup

The pipeline efficiently balances quality, compatibility, and server resources to deliver media to any client device.
