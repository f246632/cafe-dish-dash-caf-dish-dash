# Café Dish Dash - Image Assets

## Directory Structure

```
images/
├── source/       # Original high-resolution images from Google
├── optimized/    # Web-optimized images (placeholder for future optimization)
└── thumbnails/   # Thumbnail versions (placeholder for future optimization)
```

## Source Images

All images downloaded at 1920x1080 resolution (high-res) from Google Photos.

### Downloaded Images

1. **hero-1.jpg** (223KB, 1080x1080)
   - Primary hero image for homepage
   - Source: Google Photos
   - Format: JPEG, baseline, 8-bit precision

2. **interior-1.jpg** (223KB, 1080x1080)
   - Interior café view
   - Source: Google Photos
   - Format: JPEG, baseline, 8-bit precision

3. **gallery-1.jpg** (160KB, 1100x1080)
   - Gallery/ambiance image
   - Source: Google Photos
   - Format: JPEG, baseline, 8-bit precision

## Image Optimization (To-Do)

The following optimizations are recommended for web performance:

### Optimized Folder
- Resize to appropriate web dimensions (e.g., 1200px max width)
- Compress using tools like ImageOptim, TinyPNG, or sharp
- Target: 80-85% quality, <100KB per image
- Format: Keep as JPEG or convert to WebP for better compression

### Thumbnails Folder
- Create small preview versions (300x300 or similar)
- Target: <20KB per thumbnail
- Use for gallery previews, cards, or lazy loading placeholders

## Usage in Website

```html
<!-- Hero Image -->
<img src="images/source/hero-1.jpg" alt="Café Dish Dash - Welcome" />

<!-- Interior View -->
<img src="images/source/interior-1.jpg" alt="Café Dish Dash Interior" />

<!-- Gallery -->
<img src="images/source/gallery-1.jpg" alt="Café Dish Dash Ambiance" />
```

## Optimization Commands (Placeholder)

```bash
# Using ImageMagick (install via: brew install imagemagick)
# Optimize for web
convert source/hero-1.jpg -resize 1200x -quality 85 optimized/hero-1.jpg

# Create thumbnails
convert source/hero-1.jpg -resize 300x300^ -gravity center -extent 300x300 -quality 80 thumbnails/hero-1.jpg

# Using sharp (Node.js - recommended)
# See optimization script for automated batch processing
```

## Notes

- All images processed through Picasa (noted in EXIF data)
- Original URLs from Google Photos maintained in CSV
- Images are cafe/restaurant themed, suitable for food service website
