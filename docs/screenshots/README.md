# Screenshots

Screenshot guides live here:

- [Storefront screenshots](./storefront.md)
- [Seller screenshots](./seller.md)

## Update rule when replacing a screenshot

Image paths include the first 12 hex characters of the file's SHA-256 hash in
the filename instead of using `?v=` query strings. This busts GitHub's image
cache while keeping image links valid in local Markdown Preview. Use this
content-hashed path for primary screenshots in the root `README.md` as well as
images in screenshot guides.

When replacing a screenshot:

1. Put the updated image under its new filename with the new hash suffix.
2. Update every Markdown reference to the new filename, including primary
   screenshots in the root `README.md`.
3. Commit the removed and added image files together with the Markdown changes.

```bash
hash="$(sha256sum path/to/image.png | cut -c1-12)"
git mv path/to/image.png "path/to/image-${hash}.png"
```
