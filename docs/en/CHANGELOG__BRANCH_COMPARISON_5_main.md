# Breaking changes: 5 -> main

Compared: `5` (3167909) -> `main` (6e9b3c5), generated 2026-12-07.

## Summary

The module now requires Silverstripe framework ^6.3.10 (dropping 4 and 5 support), and the controller's `index()` signature is stricter.

## Breaking changes

### PHP

- `Sunnysideup\Typography\TypographyTestPageController::index($request)` is now `index(HTTPRequest $request)`. Subclasses overriding `index()` without the `HTTPRequest` type must add it, or PHP raises a signature-compatibility fatal error.
- `TypographyTestPageController::RandomLinkExternal()`, `RandomLinkInternal()` and the random image size now use `random_int()` instead of `rand()`. This is the same behaviour for callers (unconfirmed: `random_int()` throws if min > max, so a misconfigured `image_max_width_height` or a request with a minimum above the maximum can now throw).
- `TypographyTestForm` now uses `SilverStripe\Forms\Validation\RequiredFieldsValidator` instead of `RequiredFields`. This only works on framework 6. The form's validator class changes, so code that checks for `RequiredFields` will see a different class.

### Templates

- `templates/TypographySample.ss` was rewritten:
  - It now outputs `$Form` at the end.
  - It uses `$ImageWidth` for both image width and height. `$ImageHeight` is no longer used and the `imageheight` query parameter is no longer documented. The images are now square.
  - Remote placeholder images are replaced by inline SVG data URIs.
  - Many new sections were added, and some anchors and headings changed.
  - Themes that override this template, or CSS that targets the old markup, may look different.

### Composer

- `silverstripe/framework` changed from `^4.0 || ^5.0` to `^6.3.10`. Sites on Silverstripe 4 or 5 cannot install this branch. Upgrade to Silverstripe 6 first, and make sure PHP meets the framework 6 minimum.
