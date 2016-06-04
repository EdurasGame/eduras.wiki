## Storage location
Images are stored in the `eduras-res`-repository in subfolders in  `data/images` folder.

## Multiple image sizes

Eduras uses different graphic sets for different resolutions to ensure best quality on high resolutions. The graphics loader decides which set fits most and may scale down if the user has a resolution that is not prepared.

Ressource sets are separated by filename suffixes `.png.low` for low res, `.png.medium` for medium resolution (targeting laptops), and `.png` for high resolution.

## Image size guidelines

As every image has to be provided in three different resolutions, this section describes which resolutions you have to create. In general, we recommend to use an SVG-format and export to target resolutions.

For any graphic types not specified below, the general scale-ratio for each, width and height, is 1:1,27:1,8. This means, an image that is 30x30px in windowed mode, would be 38x38 in medium and 54x54 in high.

### Recommended dimensions

|                        | Low                | Medium                | High           |
|------------------------|--------------------|-----------------------|----------------|
| *Filename*             | `filename.png.low` | `filename.png.medium` | `filename.png` |
| *Action buttons*       | 36x36              | 46x46                 | 65x65          |
| *Buff icons*           | 20x20              | 25x25                 | 36x36          |
| *Resource icons*       | 28x28              | 36x36                 | 50x50          |
| *Small resource icons* | 13x13              | 17x17                 | 23x23          |
