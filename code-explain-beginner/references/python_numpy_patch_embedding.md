# Python/Numpy Patch Embedding Example

Use this reference when explaining code shaped like:

```python
import sys
import numpy as np

def solve():
    img_size, patch_size, channels, embedding_dim = map(int, sys.stdin.read().strip().split())
    n = img_size // patch_size
    num_patches = n * n
    patch_dim = patch_size * patch_size * channels
    patch_embeddings = np.zeros((num_patches, embedding_dim), dtype=np.float32)
    cls_token = np.zeros((1, embedding_dim), dtype=np.float32)
    final_embedding = np.concatenate([cls_token, patch_embeddings], axis=0)
    print(final_embedding.shape[0], final_embedding.shape[1])

if __name__ == "__main__":
    solve()
```

## Teaching Spine

Explain the code as a shape-calculation simulation for image patches:

- The input gives four integers: image side length, patch side length, image channel count, and target embedding dimension.
- The image is assumed square: `img_size x img_size`.
- Each patch is also square: `patch_size x patch_size`.
- `n = img_size // patch_size` means how many patches fit along one side.
- Total patches are `n * n`.
- Each patch would originally contain `patch_size * patch_size * channels` numbers.
- After a linear mapping, every patch is represented as a vector of length `embedding_dim`.
- `patch_embeddings` is a matrix of zeros with shape `(num_patches, embedding_dim)`.
- `cls_token` is one extra row with shape `(1, embedding_dim)`.
- Concatenating along `axis=0` stacks rows, so the final shape is `(num_patches + 1, embedding_dim)`.

## Example Walkthrough

If the input is:

```text
224 16 3 768
```

Then:

| Expression | Meaning | Result |
|---|---:|---:|
| `n = 224 // 16` | patches per side | `14` |
| `num_patches = 14 * 14` | total patches | `196` |
| `patch_dim = 16 * 16 * 3` | original numbers per patch | `768` |
| `patch_embeddings.shape` | one row per patch | `(196, 768)` |
| `cls_token.shape` | one extra special token | `(1, 768)` |
| `final_embedding.shape` | stack rows together | `(197, 768)` |

The printed output would be:

```text
197 768
```

## Beginner Notes

- `import sys`: use Python's system module, here only for fast input.
- `import numpy as np`: load NumPy and call it `np` for short.
- `def solve():`: put the answer logic into a function.
- `sys.stdin.read()`: read all input text at once.
- `.strip()`: remove whitespace at the beginning and end.
- `.split()`: split text by spaces/newlines into pieces.
- `map(int, ...)`: convert each piece from text to integer.
- `a, b, c, d = ...`: unpack four values into four variable names.
- `//`: integer division. It keeps the whole-number quotient.
- `np.zeros((rows, cols), dtype=np.float32)`: create a matrix filled with `0.0`.
- `.shape[0]`: number of rows.
- `.shape[1]`: number of columns.
- `if __name__ == "__main__":`: run `solve()` only when this file is executed directly.

## From-Scratch Build Order

Teach the user to write it in this order:

1. Decide the output: final embedding has rows and columns.
2. Columns are easy: each token has `embedding_dim` numbers.
3. Rows are patch count plus one `cls_token`.
4. Compute patches per side: `n = img_size // patch_size`.
5. Compute total patches: `num_patches = n * n`.
6. Create the patch matrix: `np.zeros((num_patches, embedding_dim))`.
7. Create the class token row: `np.zeros((1, embedding_dim))`.
8. Stack them by rows: `np.concatenate(..., axis=0)`.
9. Print the final shape.
10. Add input parsing and the `solve()` wrapper.
