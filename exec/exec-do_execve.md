# 断点调试 shell 执行过程

以 `cat` 这个指令为例，调试linux 内核执行过程。

## shell 指令

```shell
(initramfs) echo "Hello World" > hello.txt
(initramfs) cat hello.txt
```

## kernel 执行过程

### 系统调用部分

<details>
  <summary>Click to expand</summary>

```c
__visible noinstr void do_syscall_64(struct pt_regs *regs, int nr) {
    if (!do_syscall_x64(regs, nr) && !do_syscall_x32(regs, nr) && nr != -1) {
		/* Invalid system call, but still a system call. */
		regs->ax = __x64_sys_ni_syscall(regs);
	}
}
// arch/x86/entry/common.c
```

```c
extern const sys_call_ptr_t sys_call_table[];
static __always_inline bool do_syscall_x64(struct pt_regs *regs, int nr) {
    unsigned int unr = nr;

	if (likely(unr < NR_syscalls)) {
        unr = array_index_nospec(unr, NR_syscalls);
        regs->ax = sys_call_table[unr](regs);
		return true;
    }
    return false;
}
// arch/x86/entry/common.c
```

```c
SYSCALL_DEFINE3(execve,
		const char __user *, filename,
		const char __user *const __user *, argv,
		const char __user *const __user *, envp)
{
	return do_execve(getname(filename), argv, envp);
}
// fs/exec.c
```

```c
static int do_execve(struct filename *filename,
	const char __user *const __user *__argv,
	const char __user *const __user *__envp)
{
	struct user_arg_ptr argv = { .ptr.native = __argv };
	struct user_arg_ptr envp = { .ptr.native = __envp };
	return do_execveat_common(AT_FDCWD, filename, argv, envp, 0);
}
// fs/exec.c
```

```c
static int do_execve(struct filename *filename,
	const char __user *const __user *__argv,
	const char __user *const __user *__envp)
{
	struct user_arg_ptr argv = { .ptr.native = __argv };
	struct user_arg_ptr envp = { .ptr.native = __envp };
	return do_execveat_common(AT_FDCWD, filename, argv, envp, 0);
}
// fs/exec.c
```

</details>

### 开始执行

<details>
    <summary>Click to expand</summary>

```c
static int do_execveat_common(int fd, struct filename *filename,
			      struct user_arg_ptr argv,
			      struct user_arg_ptr envp,
			      int flags)
{
    struct linux_binprm *bprm;
    int retval;
    bprm = alloc_bprm(fd, filename);
    retval = count(argv, MAX_ARG_STRINGS); // retval: 2
    bprm->argc = retval;
    retval = count(envp, MAX_ARG_STRINGS); // retval: 37
    bprm->envc = retval;
    // 设置栈的限制
    retval = bprm_stack_limits(bprm); // retval: 0
    // 将 filename= /proc/self/exe，这个字符串压栈
    retval = copy_string_kernel(bprm->filename, bprm); // retval: 0
    // bprm->p: 是栈顶，exec: 应该就是程序执行的位置
    bprm->exec = bprm->p;
    //压环境变量入栈 envp= "BOOT=local,DEVICE=,rootmnt=/root,ROOT=,readonly=y,IP=,PWD=/
    // MODPROBE_OPTIONS=-qb,noresume=,resume_offset=,blacklist=
    // BOOTIF=,BOOTIF=,resume=,PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
    // drop_caps=,quiet=n,UBIMTD=,break=,TERM=linux,panic=,
    // ROOTDELAY=,ROOTDELAY=,REASON=No root device specified. Boot arguments must include a root= parameter.
    // local_top_time=9,debug=,ROOTFLAGS=,NETWORK_SKIP_ENSLAVED=
    // init=/sbin/init, IP6=,PS1=(initramfs), forcefsck=n,
    // DPKG_ARCH=amd64, HOME=/,ROOTFSTYPE=,VLAN=,fsckfix=,fastboot=n"
    retval = copy_strings(bprm->envc, envp, bprm); // retval: 0
    // 压入参数，argv="hello.txt, cat"
    retval = copy_strings(bprm->argc, argv, bprm); // retval: 0
    // fd: -100，flags: 0，filename=/proc/self/exe
    retval = bprm_execve(bprm, fd, filename, flags); // retval: 0
    free_bprm(bprm);
    putname(filename);
	return retval;
}
```

</details>

## alloc_bprm

<details>
    <summary>Click to expand</summary>

```c
#define AT_FDCWD		-100    /* Special value used to indicate
                                           openat should use the current
                                           working directory. */
static struct linux_binprm *alloc_bprm(int fd, struct filename *filename)
{
    // fd: -100，filename->name: /proc/self/exe
    struct linux_binprm *bprm = kzalloc(sizeof(*bprm), GFP_KERNEL);
    if (fd == AT_FDCWD || filename->name[0] == '/') {
		bprm->filename = filename->name;
	}
    bprm->interp = bprm->filename;
    retval = bprm_mm_init(bprm);
    return bprm;
}
// fs/exec.c
```

```c
static int bprm_mm_init(struct linux_binprm *bprm) {
    struct mm_struct *mm = NULL;
    bprm->mm = mm = mm_alloc();
    task_lock(current->group_leader);
    bprm->rlim_stack = current->signal->rlim[RLIMIT_STACK];
	task_unlock(current->group_leader);
    __bprm_mm_init(bprm);
    return 0;
}
// fs/exec.c
```

```c
static int __bprm_mm_init(struct linux_binprm *bprm) {
    struct vm_area_struct *vma = NULL;
	struct mm_struct *mm = bprm->mm;
    bprm->vma = vma = vm_area_alloc(mm);
    vma_set_anonymous(vma);
    mmap_write_lock_killable(mm);
    // vm_end= 140737488351232; 对应的是虚拟地址的最大地址
    vma->vm_end = STACK_TOP_MAX;
    // vm_start= 140737488347136; PAGE_SIZE= 4096
    vma->vm_start = vma->vm_end - PAGE_SIZE;
    // vm_page_prot= 9223372036854775845
    vma->vm_page_prot = vm_get_page_prot(vma->vm_flags);
    insert_vm_struct(mm, vma);
    mm->stack_vm = mm->total_vm = 1;
    mmap_write_unlock(mm);
    // sizeof(void *)= 8
    bprm->p = vma->vm_end - sizeof(void *);
    return 0;
}
// fs/exec.c
```
> 由于栈是自顶向下的，vm_end 是栈底，而 bprm->p 是栈的起始位置

以下是 STACK_TOP_MAX 内联后的代码

```c
static __always_inline unsigned long task_size_max(void) {
    unsigned long ret;
	alternative_io("movq %[small],%0","movq %[large],%0",
			X86_FEATURE_LA57,
			"=r" (ret),
			[small] "i" ((1ul << 47)-PAGE_SIZE),
			[large] "i" ((1ul << 56)-PAGE_SIZE));
    // 1ul<<47: 1.407374884×10¹⁴
    // 1ul<<56: 7.205759404×10¹⁶
	return ret;
} 
// arch/x86/include/asm/page_64.h
```


### mm_alloc

<details>
    <summary>Click to expand</summary>

```c
#define allocate_mm()	(kmem_cache_alloc(mm_cachep, GFP_KERNEL))
struct mm_struct *mm_alloc(void) {
    struct mm_struct *mm;
    mm = allocate_mm();
    memset(mm, 0, sizeof(*mm));
    return mm_init(mm, current, current_user_ns());
}
// kernel/fork.c
```
</details>

### mm_init

<details>
    <summary>Click to expand</summary>

```c
static struct mm_struct *mm_init(struct mm_struct *mm, struct task_struct *p,
	    struct user_namespace *user_ns) {
    mm->mmap = NULL;
    mm->mm_rb = RB_ROOT;
    mm->vmacache_seqnum = 0;
    atomic_set(&mm->mm_users, 1);
    atomic_set(&mm->mm_count, 1);
    seqcount_init(&mm->write_protect_seq);
    mmap_init_lock(mm);
    INIT_LIST_HEAD(&mm->mmlist);
    mm->core_state = NULL;
    mm_pgtables_bytes_init(mm);
    mm->map_count = 0;
	mm->locked_vm = 0;
    atomic64_set(&mm->pinned_vm, 0);
    memset(&mm->rss_stat, 0, sizeof(mm->rss_stat));
    spin_lock_init(&mm->page_table_lock);
    spin_lock_init(&mm->arg_lock);
    mm_init_cpumask(mm);
    mm_init_aio(mm);
    mm_init_owner(mm, p);
    mm_init_pasid(mm);
    RCU_INIT_POINTER(mm->exe_file, NULL);
    mmu_notifier_subscriptions_init(mm);
	init_tlb_flush_pending(mm);
    mm_init_uprobes_state(mm);
	hugetlb_count_init(mm);
    if (current->mm) {
		mm->flags = current->mm->flags & MMF_INIT_MASK;
		mm->def_flags = current->mm->def_flags & VM_INIT_DEF_MASK;
	}
    mm_alloc_pgd(mm);
    init_new_context(p, mm);
    mm->user_ns = get_user_ns(user_ns);
    return mm;
}
// mm/mmap.c
```

</details>

### bprm_stack_limits()

<details>
    <summary>Click to expand</summary>

```c
#define _STK_LIM	(8*1024*1024)
#define ARG_MAX       131072
static int bprm_stack_limits(struct linux_binprm *bprm) {
    unsigned long limit, ptr_size;
    // _STK_LIM: 8Mb，limit： 6Mb
    limit = _STK_LIM / 4 * 3;
    // bprm->rlim_stack.rlim_cur= 8Mb, limit= 2Mb
    limit = min(limit, bprm->rlim_stack.rlim_cur / 4);
    // ARG_MAX: 128Kb
    limit = max_t(unsigned long, limit, ARG_MAX);
    // 指针数量。 bprm->argc= 2，bprm->envc= 36，ptr_size: 304
    ptr_size = (max(bprm->argc, 1) + bprm->envc) * sizeof(void *);
    // limit= 2096848
    limit -= ptr_size;
    // 设置参数的最大结束地址。bprm->argmin= 140737486254376
    bprm->argmin = bprm->p - limit;
}
```

</details>

### copy_string_kernel()

<details>
    <summary>Click to expand</summary>

```c
int copy_string_kernel(const char *arg, struct linux_binprm *bprm) {
    // arg= /proc/self/exe，len=15
    int len = strnlen(arg, MAX_ARG_STRLEN) + 1;
    unsigned long pos = bprm->p;
    
    arg += len;
    // 栈向下增长 15 字节
    bprm->p -= len;
    // 判断栈顶是否超出了限制
    if (IS_ENABLED(CONFIG_MMU) && bprm->p < bprm->argmin)
		return -E2BIG;
    while (len > 0) {
        // bytes_to_copy= 15
        unsigned int bytes_to_copy = min_t(unsigned int, len,
				min_not_zero(offset_in_page(pos), PAGE_SIZE));
        pos -= bytes_to_copy;
		arg -= bytes_to_copy;
		len -= bytes_to_copy;
        page = get_arg_page(bprm, pos, 1);
        kaddr = kmap_atomic(page);
        memcpy(kaddr + offset_in_page(pos), arg, bytes_to_copy);
    }
    return 0;
}
```
</details>

</details>


## bprm_execve


<details>
  <summary>Click to expand</summary>

```c
static int bprm_execve(struct linux_binprm *bprm,
		       int fd, struct filename *filename, int flags) {
    struct file *file;
    int retval;
    current->in_execve = 1;
    file = do_open_execat(fd, filename, flags);
    sched_exec();
    bprm->file = file;
    retval = exec_binprm(bprm);
    current->fs->in_exec = 0;
	current->in_execve = 0;
	rseq_execve(current);
    return retval;
}
```



</details>

## sched_exec（进程调度）

```c
void sched_exec(void) {
    struct task_struct *p = current;
    unsigned long flags;
    int dest_cpu;
    
    // 对当前进程上自旋锁，防止其他 cpu 来操作这个进程
    raw_spin_lock_irqsave(&p->pi_lock, flags);
    
    dest_cpu = p->sched_class->select_task_rq(p, task_cpu(p), WF_EXEC);
}
// kernel/sched/core.c
```

### select_task_rq

```c
static int
select_task_rq_fair(struct task_struct *p, int prev_cpu, int wake_flags) {
    
}
```