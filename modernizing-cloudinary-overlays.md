# Modernizing Cloudinary Image Overlays

CloudyCam's captured photos are good candidates for a watermark or caption
overlay before they're shown back to the user — a small Cloudinary logo in
the corner, say, or a timestamp caption. This section adds that, and in the
process shows the difference between building a transformation string by
hand and building it with Cloudinary's current JS layers API.

## The old way: hand-built transformation strings

A transformation string like this is still valid Cloudinary syntax, and
you'll see it throughout older tutorials (including earlier revisions of
this one):

```text
    const overlayUrl =
      `https://res.cloudinary.com/${cloudName}/image/upload/` +
      `l_${logoPublicId},g_south,y_20,fl_layer_apply/${publicId}`
```

It works, but it has no type checking: `l_`, `g_`, `y_`, and
`fl_layer_apply` are all just string literals you have to get right, in the
right order, with no autocomplete and no compiler error if a parameter name
is misspelled or `fl_layer_apply` is left off (which silently changes the
overlay from "applied to the base image" to "modifying the next
transformation in the chain" instead).

## The current way: `@cloudinary/url-gen`

`@cloudinary/url-gen` was already installed in
[Creating and Testing a React App](getting-started.md). It replaces the
comma-joined string with a fluent, typed builder. Add
`src/lib/cloudinaryOverlay.ts`:

```text
    // src/lib/cloudinaryOverlay.ts
    import { Cloudinary } from '@cloudinary/url-gen'
    import { source } from '@cloudinary/url-gen/actions/overlay'
    import { compass } from '@cloudinary/url-gen/qualifiers/gravity'
    import { Position } from '@cloudinary/url-gen/qualifiers/position'
    import { image, text } from '@cloudinary/url-gen/qualifiers/source'
    import { TextStyle } from '@cloudinary/url-gen/qualifiers/textStyle'

    const cloudName = import.meta.env.VITE_CLOUDINARY_CLOUD_NAME as string | undefined

    const cld = new Cloudinary({
      cloud: { cloudName: cloudName ?? 'demo' },
      url: { secure: true },
    })

    export function buildLogoOverlayUrl(publicId: string, logoPublicId: string, offsetY = 20): string {
      return cld
        .image(publicId)
        .overlay(source(image(logoPublicId)).position(new Position().gravity(compass('south')).offsetY(offsetY)))
        .toURL()
    }

    export function buildTextOverlayUrl(
      publicId: string,
      caption: string,
      options: { font?: string; size?: number; color?: string; offsetY?: number } = {},
    ): string {
      const { font = 'Arial', size = 30, color = 'white', offsetY = 20 } = options
      return cld
        .image(publicId)
        .overlay(
          source(text(caption, new TextStyle(font, size)).textColor(color)).position(
            new Position().gravity(compass('south')).offsetY(offsetY),
          ),
        )
        .toURL()
    }
```

`buildLogoOverlayUrl('sample', 'cloudinary_icon')` produces:

```text
    https://res.cloudinary.com/<cloud_name>/image/upload/l_cloudinary_icon/fl_layer_apply,g_south,y_20/sample
```

— the same transformation as the hand-built string above, but generated
from typed calls (`image()`/`text()`, `Position`, `compass()`) instead of
string concatenation. `fl_layer_apply` is emitted automatically by
`.overlay()`, so it's not something you can forget.

## Using it after upload

Cloudinary's upload response (from `uploadImage()` in
[Creating and Styling a ClCamera Component](creating-a-clcamera-component.md))
includes the `public_id` of the uploaded photo. Pass that into
`buildLogoOverlayUrl` to get a watermarked version without a second upload
or any server-side image processing — the overlay is applied on delivery,
by Cloudinary, from the transformation URL alone:

```text
    const result = await uploadImage(capturedBlob)
    const watermarked = buildLogoOverlayUrl(result.public_id, 'cloudinary_icon')
    // <img src={watermarked} />
```
