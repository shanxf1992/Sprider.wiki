
1.使用redis保存分布式爬虫程序中的pid

1.1redis的基本的概述

	redis是一个内存数据库, redis会将数据全部保存到内存当中, redis提供了丰富的数据类型(String, hash, list, set,sortedSet), 
	redis是一个key-value 的形式进行存储

1.2redis的基本特点

	redis由于是将数据保存到内存当中, 所以读取数据是非常快的, 读的速度大约是每秒11万次,写的速度是8万每秒
	redis提供了五种的数据类型, string  hash list  set sortedSet
	redis的数据类型指定的是 redis中value的类型
	redis支持在任意一台服务器上进行数据存储和转移
	redis操作是原子性的, 来保证数据的完整性

2.在Java中使用redis

2.1redis中java客户端 jedis

	public static void main(String[] args) {
        //1. 创建jedis的客户端
        Jedis jedis = new Jedis("192.168.72.144",6379);
        //2. 检测是否连通
        String pong = jedis.ping();
        System.out.println(pong);//linux的防火墙导致的
    }
	
2.2jedis的连接池
	
	public class JedisUtils {
		private static  JedisPool jedisPool;
		static{
			//jedis的配置类: 
			JedisPoolConfig config = new JedisPoolConfig();
			config.setMaxIdle(5);//最大空闲的数量
			config.setMaxTotal(20);//最大存储的连接
			jedisPool = new JedisPool(config,"192.168.72.144",6379);
		}
		
		//用于获取链接的方法
		public static Jedis getJedis(){
			Jedis jedis = jedisPool.getResource();
			return jedis;
		}
	}
	
3.分布式爬虫的开发

	1)将获取pid的方法独立出来,作为 master主程序, 将获取的pid存入redis当中
	2)将解析pid的方法独立出来, 作为salves程序, 从redis中获取pid, 然后解析
	3)将不同的程序布置到不同的服务器中

这部分程序具体对应到sprider_JD_Cluster 包下