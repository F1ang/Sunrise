// 调试串口-usart1  115200
// ROS上位机串口-usart2  115200
1、ROS端接收数据的帧格式：帧头0x55 0xaa 长度2*24+7  命令0x06  数据2*24字节  校验码1字节  帧尾0x0d 0x0a
	1.1、ROS端接收数据(int16_t)：陀螺仪角速度(3) = (gyro/32768) * 2000  加速度(3) = (acc/32768) * 2G  姿态角度(3) = (angle/100)  
	里程计坐标x(m) y(m) yaw(rad)    里程计坐标变化量d_x(m) d_y(m) d_yaw(rad)   编码器当前值(4)  编码器目标值(4)  电池
	
	1.2、校验CRC8
	使用：SendBuf[2 * 24 + 4] = CalCrc(SendBuf,2 * MessageLenth + 4); // 即除开校验码1字节+帧尾2字节，帧格式的全参与CRC8
	
	// 8位循环冗余校验计算函数
	unsigned char CalCrc(unsigned char *VectorData, unsigned short len)
	{
		unsigned char crc;
		crc = 0Xff;
		
		while (len--) {
			crc ^= (*VectorData++);
			for (int i = 0; i < 8; i++) {
				if (crc & 0x80)
					crc = (crc << 1) ^ 0x1d;
				else
					crc <<= 1;
			}
		}
		
		return crc;
	}

2、ROS端发送数据的帧格式(int8_t)：帧头0x55 0xAA  数据长度 命令1字节 n*数据  校验码1字节(CRC8同上) 帧尾0x0D 0x0A
	2.1、命令1字节：0x0B(X Y Z速度 ,单位m/s*1000)  
	数据int16_t(short)：如0.5m/s，需要发0.5*1000=500,数据类型为short
	
	2.2、校验CRC8同上
