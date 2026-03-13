# egui Images

Episode 17 of **Learn egui in Neovim** — Display, scale & click images in your app.

## What You'll Learn

- `egui_extras::install_image_loaders` for PNG support
- `egui::include_image!` to embed images at compile time
- `Image::new()` with `max_width`, `corner_radius`, `sense(Sense::click())`
- `fit_to_exact_size` for zoom control
- `pub(crate)` to share struct fields across modules

## Run

```bash
cargo run
```

Place PNG images in the `assets/` directory before running.

## Project Structure

- `src/main.rs` — Window setup and image loader installation
- `src/app.rs` — App state, data arrays, module delegation
- `src/sidebar.rs` — Thumbnail panel with clickable images
- `src/preview.rs` — Zoom slider and scaled image preview
