Welcome to the malloclab-jungle wiki!

## 4 Methods for Keeping Track of Free Blocks
1. [Method 1]() : Implicit list using length-links all blocks
2. [Method 2]() : Explicit list among the free blocks using pointers
3. [Method 3]() : Segregated free list(Different free lists for different size classes)
4. [Method 4]() : Blocks sorted by size (Can use balanced tree(e.g. Red-Black tree)

## Score board
|method|find_fit|total score|util|thru|
|------|--------|-----------|----|----|
|[Implicit list](https://github.com/gon2gon2/malloclab-jungle/issues/3)|first fit|**58**|44|14|
|[Implicit list](https://github.com/gon2gon2/malloclab-jungle/issues/2)|best fit|**58**|45|13|
