### Running on Linux
- Install `dotnet-runtime-10.0`
- Run with `./VRCVideoCacher`
- By default VRCVideoCacher will try to download and run its own binaries, but if you'd like to use your system packages instead, set `YtdlpGlobalPath` to `true` in `Config.json`, you'll need to install `deno`, `ffmpeg` and yt-dlp using `pip install "yt-dlp[default,curl-cffi]"` the pip version is required due to package manager versions not including browser impersonation, make sure to always keep yt-dlp updated otherwise you will run into issues. If yt-dlp or Deno is missing from PATH VRCVideoCacher _will_ **crash**.
