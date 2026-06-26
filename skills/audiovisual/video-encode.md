# Video Encoding Skill

## FFmpeg Presets

### Web (MP4)
```bash
ffmpeg -i input.mp4 -c:v libx264 -crf 23 -preset medium -c:a aac -b:a 128k output.mp4
```

### Social Media (Vertical)
```bash
ffmpeg -i input.mp4 -vf "scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2" -c:v libx264 -crf 23 output.mp4
```

### Transparent Overlay (WebM)
```bash
ffmpeg -i input.mov -c:v libvpx-vp9 -pix_fmt yuva420p output.webm
```

### ProRes (Post-production)
```bash
ffmpeg -i input.mp4 -c:v prores_ks -profile:v 3 -c:a pcm_s16le output.mov
```

## Quality Presets
- **Draft**: CRF 28, 720p
- **Standard**: CRF 23, 1080p
- **Production**: CRF 18, 4K
