#  SDK  Debug 常见错误
- [SDK  Debug 常见错误](#sdk--debug-常见错误)
  - [卡在某 一个while循环](#卡在某-一个while循环)
    - [\_exit() 卡住](#_exit-卡住)
      - [原因](#原因)
    - [Xil\_Assert 卡住](#xil_assert-卡住)
      - [原因](#原因-1)
      - [三个断言：](#三个断言)
    - [卡在  Xil\_DataAbortHandler](#卡在--xil_dataaborthandler)
      - [1️⃣我将](#1️⃣我将)
      - [删除，2️⃣然后定义了：](#删除2️⃣然后定义了)
      - [分析](#分析)
      - [3️⃣ Data Abort 的本质](#3️⃣-data-abort-的本质)
      - [4️⃣ 正确做法](#4️⃣-正确做法)
      - [方法1：继续用原来的 DDR/OCM 固定地址](#方法1继续用原来的-ddrocm-固定地址)
      - [方法2：在堆/栈上分配](#方法2在堆栈上分配)


##  卡在某 一个while循环

###  _exit() 卡住
```
__attribute__((weak)) void _exit(sint32 status)
{
    (void)status;
    while(1) {
        ; // 无限循环
    }
}

```


####  原因

在裸机程序下,使用while(1)进行循环,在while(1) 末尾处添加了return 0;(执行后就会返回main),所以会导致在裸机环境（Bare-metal，没操作系统）下，C 运行时库（newlib）会调用 _exit(status) 来结束程序:所以你看到程序“卡住”，实际上是 正常的裸机退出行为.


### Xil_Assert 卡住

这个问题是出现在调试uart时,使用XUartPs_Send语句时,会卡在:

```
void Xil_Assert(const char8 *File, s32 Line) { 
    /* if the callback has been set then invoke it */ 
    if (Xil_AssertCallbackRoutine != 0) 
    { 
        (*Xil_AssertCallbackRoutine)(File, Line); } 
        /* if specified, wait indefinitely such that the assert will show up * in testing */ 
        while (Xil_AssertWait != 0) 
        { } 
    }
```
运行原始函数为
```
u32 XUartPs_Send(XUartPs *InstancePtr, u8 *BufferPtr,
			   u32 NumBytes)
{
	u32 BytesSent;

	/* Asserts validate the input arguments */
	Xil_AssertNonvoid(InstancePtr != NULL);
	Xil_AssertNonvoid(BufferPtr != NULL);
	Xil_AssertNonvoid(InstancePtr->IsReady == XIL_COMPONENT_IS_READY);

	/*
	 * Disable the UART transmit interrupts to allow this call to stop a
	 * previous operation that may be interrupt driven.
	 */
	XUartPs_WriteReg(InstancePtr->Config.BaseAddress, XUARTPS_IDR_OFFSET,
					  (XUARTPS_IXR_TXEMPTY | XUARTPS_IXR_TXFULL));

	/* Setup the buffer parameters */
	InstancePtr->SendBuffer.RequestedBytes = NumBytes;
	InstancePtr->SendBuffer.RemainingBytes = NumBytes;
	InstancePtr->SendBuffer.NextBytePtr = BufferPtr;

	/*
	 * Transmit interrupts will be enabled in XUartPs_SendBuffer(), after
	 * filling the TX FIFO.
	 */
	BytesSent = XUartPs_SendBuffer(InstancePtr);

	return BytesSent;
}
```
#### 原因
不是 UART 真正“卡住”，而是断在了 Xil_Assert 里，也就是程序触发了 断言失败。这意味着 XUartPs_Send() 的输入参数或状态不满足条件。

XUartPs_Send 的断言
```
Xil_AssertNonvoid(InstancePtr != NULL);
Xil_AssertNonvoid(BufferPtr != NULL);
Xil_AssertNonvoid(InstancePtr->IsReady == XIL_COMPONENT_IS_READY);
```
#### 三个断言：

InstancePtr != NULL
你传进去的是 &Uart_Ps_0，这是局部定义的结构体，非 NULL ✅

BufferPtr != NULL
你传进去的是 (u8 *)sendBufferPtr->DCData，只要 sendBufferPtr 不为 NULL，这也没问题 ✅

你是直接把 DDR 地址 0xFFFC0000 转为指针，这是合理的，只要 OCM/DDR 可访问 ✅

**InstancePtr->IsReady == XIL_COMPONENT_IS_READY**

这里最可能出问题。

你定义了 XUartPs Uart_Ps_0; 但是从未调用初始化函数。

对于 XUartPs，官方初始化函数是：

XUartPs_Config *Config;

Config = XUartPs_LookupConfig(XPAR_XUARTPS_0_DEVICE_ID);

XUartPs_CfgInitialize(&Uart_Ps_0, Config, Config->BaseAddress);

如果你不初始化，Uart_Ps_0.IsReady 默认是 0，不会等于 XIL_COMPONENT_IS_READY → 触发断言。


### 卡在  Xil_DataAbortHandler

```
void Xil_DataAbortHandler(void *CallBackRef){
	(void) CallBackRef;
#ifdef DEBUG
	u32 FaultStatus;

        xdbg_printf(XDBG_DEBUG_ERROR, "Data abort \n");
        #ifdef __GNUC__
	FaultStatus = mfcp(XREG_CP15_DATA_FAULT_STATUS);
	    #elif defined (__ICCARM__)
	        mfcp(XREG_CP15_DATA_FAULT_STATUS,FaultStatus);
	    #else
	        { volatile register u32 Reg __asm(XREG_CP15_DATA_FAULT_STATUS);
	        FaultStatus = Reg; }
	    #endif
	xdbg_printf(XDBG_DEBUG_GENERAL, "Data abort with Data Fault Status Register  %lx\n",FaultStatus);
	xdbg_printf(XDBG_DEBUG_GENERAL, "Address of Instruction causing Data abort %lx\n",DataAbortAddr);
#endif
	while(1) {
		;
	}
}
```

这个问题很典型，也是裸机嵌入式开发中常见的“野指针访问 DDR/OCM”错误。我们来仔细分析。

#### 1️⃣我将 
```
volatile COMM_SendBuffer *sendBufferPtr = (COMM_SendBuffer*)DDR_BASE_ADDR;
```
#### 删除，2️⃣然后定义了：


``` 
COMM_SendBuffer * sendBufferPtr ;
```
#### 分析
```
volatile COMM_SendBuffer *sendBufferPtr = (COMM_SendBuffer*)DDR_BASE_ADDR;
```
sendBufferPtr 指向一个 固定的物理地址，在你的板子上是 DDR/OCM 的有效区域
你直接访问它（sendBufferPtr->DCData[i].bit.DCDC_1 = ...）是合法的

```
COMM_SendBuffer *sendBufferPtr;
```
你只是声明了一个指针，但没有初始化
默认值是 随机的栈值/未定义值
当你访问：
```
sendBufferPtr->DCData[i].bit.DCDC_1 = 0xAA;
```
就相当于访问 任意内存地址

ARM CPU 检测到非法访问 → 触发 Data Abort Exception
所以才会跑到：
```
void Xil_DataAbortHandler(void *CallBackRef)
```
这正是 访问非法地址时 CPU 的硬件异常。

#### 3️⃣ Data Abort 的本质
ARM 的 Data Abort 是内存访问异常
原因通常有：

* 指针未初始化（你的情况）
* 指针指向不存在或不可访问的地址
* 访问了只读或受保护的区域
  
**FaultStatus 可以看到具体原因，但在你的例子里就是 访问了未映射/未初始化的 DDR 地址。**

#### 4️⃣ 正确做法
#### 方法1：继续用原来的 DDR/OCM 固定地址
```
volatile COMM_SendBuffer *sendBufferPtr = (COMM_SendBuffer*)DDR_BASE_ADDR;
```
确保 DDR_BASE_ADDR 对应的内存已经被 CPU 映射并可访问
使用 volatile 防止编译器优化掉读写
#### 方法2：在堆/栈上分配

如果你不想用固定地址，可以在栈或堆上分配：
```
COMM_SendBuffer sendBufferInstance;
COMM_SendBuffer *sendBufferPtr = &sendBufferInstance;
```
这样指针就合法了
但是注意：如果你后来要 DMA 或 FPGA/外设直接访问该结构体，就必须使用 物理地址可访问的区域（DDR 或 OCM），不能用栈

