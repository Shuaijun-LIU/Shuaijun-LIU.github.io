---
title: "SemanticTree: Grammar-Aware Tree Allocation for Speculative Decoding"
date: 2026-10-06 12:00:40 +0800
selected: false
cover: /assets/images/publications/semantictree-allocation.webp
cover_width: 1200
cover_height: 820
pub: "International Conference on Learning Representations"
pub_last: ' <span class="badge badge-pill badge-publication badge-primary"><i>ICLR</i> 2027</span>'
abstract: >-
  SemanticTree checks grammar constraints as it builds the draft tree, freeing slots for valid continuations without increasing the token budget. It caches grammar masks by parser state and reuses them during verification. Across 35 settings at batch size one, decoding throughput rises by 19.5–40.3% with EAGLE3 and 15.5–25.6% with DDTree.
authors:
- Xuhao Liu
- Shuaijun Liu
- Ningxin Su
---
