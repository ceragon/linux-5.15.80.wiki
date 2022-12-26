# 理解linux内核-内存

## 宏定义

### page 相关

在内核中，page 的宏定义比较分散，做下整理

- PAGE_SHIFT

```c
#define PAGE_SHIFT		12      // 决定了每一页的大小, 2^12 = 4096字节 = 4Kb
#define PAGE_SIZE		(_AC(1,UL) << PAGE_SHIFT) // 1 << 12 = 4096字节 = 4Kb
#define PAGE_MASK		(~(PAGE_SIZE-1))  // 0xFFFFFC00
// page_types.h
```

- PMD_SHIFT

```c
#define PMD_SHIFT	21          // Page Middle Directory, PMD_SHIFT - PAGE_SHIFT = 21 - 12 = 9
#define PMD_SIZE	(_AC(1, UL) << PMD_SHIFT)  // 1 << 21 = 2097152 = 2048 Kb = 2Mb
#define PMD_MASK	(~(PMD_SIZE - 1)) // 
// pgtable_64_types.h
```

- PUD_SHIFT

```c
#define PUD_SHIFT	30          // Page Upper Directory, PUD_SHIFT - PMD_SHIFT = 30 - 21 = 9
#define PUD_SIZE	(_AC(1, UL) << PUD_SHIFT)  // 1 << 30 = 1073741824 = 1024Mb = 1Gb
#define PUD_MASK	(~(PUD_SIZE - 1))
// pgtable_64_types.h
```

- PGDIR_SHIFT

```c
#define PGDIR_SHIFT	pgdir_shift // Page Global Directory, 值是 39
#define PGDIR_SIZE	(_AC(1, UL) << PGDIR_SHIFT) // 1 << 39 = 
#define PGDIR_MASK	(~(PGDIR_SIZE - 1))
// pgtable_64_types.h
```

```c
unsigned int pgdir_shift __ro_after_init = 39; // 
```