# Image Optimization - Next Steps

## Quick Optimization Options

### Option 1: Online Tools (Easiest)
1. Visit [TinyPNG](https://tinypng.com/) or [Squoosh](https://squoosh.app/)
2. Upload images from `source/` folder
3. Download optimized versions to `optimized/` folder
4. Create thumbnails manually or use online resizer

### Option 2: Command Line (ImageMagick)

```bash
# Install ImageMagick
brew install imagemagick

# Optimize all images
cd images/source
for img in *.jpg; do
  convert "$img" -resize 1200x -quality 85 ../optimized/"$img"
  convert "$img" -resize 300x300^ -gravity center -extent 300x300 -quality 80 ../thumbnails/"$img"
done
```

### Option 3: Node.js Script (Recommended for automation)

Create a file: `scripts/optimize-images.js`

```javascript
const sharp = require('sharp');
const fs = require('fs');
const path = require('path');

const sourceDir = './images/source';
const optimizedDir = './images/optimized';
const thumbnailDir = './images/thumbnails';

fs.readdirSync(sourceDir).forEach(file => {
  if (file.endsWith('.jpg')) {
    const sourcePath = path.join(sourceDir, file);

    // Optimized version
    sharp(sourcePath)
      .resize(1200, null, { withoutEnlargement: true })
      .jpeg({ quality: 85, progressive: true })
      .toFile(path.join(optimizedDir, file));

    // Thumbnail version
    sharp(sourcePath)
      .resize(300, 300, { fit: 'cover' })
      .jpeg({ quality: 80 })
      .toFile(path.join(thumbnailDir, file));
  }
});
```

Run with:
```bash
npm install sharp
node scripts/optimize-images.js
```

## Target Metrics

- **Optimized images**: <100KB, 1200px max width
- **Thumbnails**: <20KB, 300x300px
- **Format**: JPEG (85% quality) or WebP for modern browsers
- **Total page weight**: Aim for <500KB for all images combined

## Modern Web Formats

Consider converting to WebP for better compression:

```bash
# Using cwebp
brew install webp
cwebp -q 85 source/hero-1.jpg -o optimized/hero-1.webp
```

## Responsive Images

Use `<picture>` element for serving different sizes:

```html
<picture>
  <source srcset="images/optimized/hero-1.webp" type="image/webp">
  <source srcset="images/optimized/hero-1.jpg" type="image/jpeg">
  <img src="images/source/hero-1.jpg" alt="Café Dish Dash" loading="lazy">
</picture>
```
