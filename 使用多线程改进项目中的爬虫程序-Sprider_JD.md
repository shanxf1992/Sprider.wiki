1.为什么要改进?

原始的执行流程:
	1)获取pid: 一次获取30个
        -----慢的步骤----
        2)依次进行获取pid的商品详情页
        3)依次进行数据封装
        4)依次进行保存
	
原始的方法, 先获取页面, 解析页面, 获取pid, 访问商品详情页, 解析商品, 保存数据, 整个流程一步一步的执行, 导致整个爬取的数据非常的缓慢
	问题细节: 解析页面一次可以解析出很多的pid, 但是处理pid的速度异常的缓慢, 需要一个一个的来
	
2.如何改进?

采用多线程的程序进行数据爬取

改进方案:
	将解析pid的内容,设置为多线程的, 当程序启动时,开启多个线程一同来处理pid
需要考虑: 当多个线程一同去获取pid就会出现以下两个问题:
	1) pid的存储问题
	2) 线程安全的问题
解决问题:  
	需要寻找一个容器, 并且这个容器是线程安全的, 容器的特性先进先出的

3.多线程

实现多线程的方式

	1)继承Thread类, 重写其run方法
    new Thread(){
        public void run(){
            //线程执行的代码
        }
    }.start();

	2)实现runnable接口, 实现其run方法
    new Thread(new Runnable(){
        
        public void  run(){
            //线程执行的代码
        };
    }).start();

	3)创建一个有返回值的线程, 通过collable和future来实现的
	public static void main(String[] args) throws ExecutionException {
		//Callable的返回值就要使用Future对象，Callable负责计算结果，Future负责拿到结果
		//1、实现Callable接口
		Callable<Integer> callable = new Callable<Integer>() {
			public Integer call() throws Exception {
				int i=999;
				//do something
				// eg request http server and process
				return i;
			}
		};
		//2、使用FutureTask启动线程
		FutureTask<Integer> future = new FutureTask<Integer>(callable);
		new Thread(future).start();
		//3、获取线程的结果
		try {
			Thread.sleep(5000);// 可能做一些事情
			System.out.println(future.get());
		} catch (InterruptedException e) {
			e.printStackTrace();
		} catch (ExecutionException e) {
			e.printStackTrace();
		}
	}
		
	
3.1多线程的对于系统资源的消耗
		
	-关于时间，创建线程使用是直接向系统申请资源的，对操作系统来说,创建一个线程的代价是十分昂贵的,
	需要给它分配内存、列入调度,同时在线程切换的时候还要执行内存换页,CPU 的缓存被 清空,
	切换回来的时候还要重新从内存中读取信息,破坏了数据的局部性。
	
	-关于资源,Java线程的线程栈所占用的内存是在Java堆外的，所以是不受java程序控制的，只受系统资源限制，
	默认一个线程的线程栈大小是1M（当让这个可以通过设置-Xss属性设置，但是要注意栈溢出问题），
	但是，如果每个用户请求都新建线程的话，1024个用户光线程就占用了1个G的内存，
	如果系统比较大的话，一下子系统资源就不够用了，最后程序就崩溃了。
	
	-总结一句话: 频繁的创建线程是非常的耗费资源和时间的
	-希望能够在程序启动的时候, 创建好所需要的线程, 方便程序的后期使用, 提高效率
	
3.2线程池的概念

在java中提供了Executors类, 用来创建线程池, 大体分为如下几类:
	
1)创建一个固定大小的线程池

	static ExecutorService newFixedThreadPool(int nThreads);
	
	public static  void testFixedThreadPool() {
		//创建固定的线程池，使用3个线程来并发执行提交的任务。底层是个无界队列
		ExecutorService executorService = Executors.newFixedThreadPool(6);
		executorService.execute(new MyThread());
		executorService.execute(new MyRunnable());
		executorService.execute(new MyRunnable());
	}

2)创建一个可缓存的线程池

	static ExecutorService newCachedThreadPool()  
	
	public static void testCacheThreadPool() {
		//创建非固定数量，可缓存的线程池。当提交的任务数量起起伏伏时，会自动创建或者减少执行线程的数量。
		//当然，重用线程是线程池的基本特征。
		ExecutorService executorService = Executors.newCachedThreadPool();
		executorService.execute(new MyThread());
		executorService.execute(new MyRunnable());
	}

3)创建一个定时执行的线程池
	
	#scheduleAtFixedRate()
	#scheduleWithFixedDelay()
	#区别:  
	#scheduleAtFixedRate 固定周期执行, 不管上次的线程执行完成没有
	#scheduleWithFixedDelay 固定周期执行, 此方法会等待上次线程执行完成后按照周期执行
	
	static ScheduledExecutorService newScheduledThreadPool(int corePoolSize)  
	
4)创建一个单线程执行的线程池

    static ExecutorService newSingleThreadExecutor()  
	
	public static void testSingleThreadPool() {
		//创建单线程,在任务执行时，会依次执行任务。底层是个无界队列。
		ExecutorService executorService = Executors.newSingleThreadExecutor();
		executorService.execute(new MyThread());
		executorService.execute(new MyRunnable());
	}

5)创建一个单线程定时执行的线程池

    static ScheduledExecutorService newSingleThreadScheduledExecutor()    

	public static void testSingleCacheThreadPool(){
		//创建一个单个线程执行的定时器
		ScheduledExecutorService executorService = Executors.newSingleThreadScheduledExecutor();
		//scheduleAtFixedRate 固定周期执行完毕
		executorService.scheduleAtFixedRate(new MyRunnable(),0,1000,TimeUnit.MILLISECONDS);
		//scheduleWithFixedDelay 上一次执行完毕之后下一次开始执行
		executorService.scheduleWithFixedDelay(new MyRunnable(),0,1000,TimeUnit.MILLISECONDS);
	}

4.队列

在java中提供了一个类, queue用来模拟普通队列的

普通队列的特性:
	1)先进先出
	2)队列的头部保存的应该是在队列中存储时间最长的, 队尾应该是存储时间最短的
	3)新的元素应该插入的队列的尾部, 取出的元素应该是队列的头部
	4)队列一般不允许随机访问其中的某个元素
	
双端队列
	在java中, 使用Deque双端队列, 顾名思义, 可以分别在队列的两边进行插入和移除数据
	
其实在java中针对于原生queue的线程不安全性, 还提供了一种队列, 称为阻塞队列, 用来解决线程的安全
	
4.1阻塞队列

	在java中, 有一个接口, 用来模拟阻塞队列:  BlockingQueue
                                 
			抛出异常 	特殊值 	 阻塞 	 超时
	插入	add(e)		offer(e) put(e)	 offer(e, time, unit)
	移除	remove()	poll()	 take()	 poll(time, unit)
	检查	element()	peek()	 不可用	 不可用
                                         
	如果使用阻塞队列, 建议使用阻塞的方法或者是超时的方法
	
5.进行jd爬虫改进
	
具体的代码在为项目中的 sprider_JD_MT 包下