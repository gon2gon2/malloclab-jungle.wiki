Welcome to the malloclab-jungle wiki!

## 4 Methods for Keeping Track of Free Blocks
1. [Method 1](https://github.com/gon2gon2/malloclab-jungle/wiki/%EA%B0%81-%EA%B5%AC%ED%98%84-%EB%B0%A9%EC%8B%9D-%EC%A0%95%EB%A6%AC#1-implicit-list-using-length-links-all-blocks) : Implicit list using length-links all blocks
2. [Method 2](https://github.com/gon2gon2/malloclab-jungle/wiki/%EA%B0%81-%EA%B5%AC%ED%98%84-%EB%B0%A9%EC%8B%9D-%EC%A0%95%EB%A6%AC#2-explicit-list-among-the-free-blocks-using-pointers) : Explicit list among the free blocks using pointers
3. [Method 3](https://github.com/gon2gon2/malloclab-jungle/wiki/%EA%B0%81-%EA%B5%AC%ED%98%84-%EB%B0%A9%EC%8B%9D-%EC%A0%95%EB%A6%AC#3-segregated-free-list) : Segregated free list(Different free lists for different size classes)
4. [Method 4](https://github.com/gon2gon2/malloclab-jungle/wiki/%EA%B0%81-%EA%B5%AC%ED%98%84-%EB%B0%A9%EC%8B%9D-%EC%A0%95%EB%A6%AC#4-blocks-sorted-by-size) : Blocks sorted by size (Can use balanced tree(e.g. Red-Black tree)

## Score board
|method|total score|util|thru|
|------|-----------|----|----|
|[Implicit list + first fit](https://github.com/gon2gon2/malloclab-jungle/issues/3)|first fit|**58**|44|14|
|[Implicit list + next fit](https://github.com/gon2gon2/malloclab-jungle/issues/2)|best fit|**58**|45|13|
|[Explicit list(LIFO)](https://github.com/gon2gon2/malloclab-jungle/issues/2)|best fit|**82**|42|40|
|[Explicit list(Address ordered)](https://github.com/gon2gon2/malloclab-jungle/issues/2)|best fit|**82**|42|40|
