TBD

取り急ぎ

## main flow

Source -> (parse) -> token -> (extract metadata and doc text) -> structures ->(generate with template) -> vim help

## Concept
  - Generate struct to use intermediate products.
  - Each data type is compatible with or convert to types from other plugins.
  - Can call public functions of this from vim as denops plugin.

## impl reference and expired from ...

  - deno doc
  - deno lsp
  - rust-analyzer
  - docvim