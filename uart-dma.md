uart5 command line 으로 동작. 
1. 명령어 : "led_on", led_off" 으로 Led on/off 테스트. 
2. uart는 인터럽트 방식으로 '1' byte 당, 인터럽트 발생. 
 2.1 receive interrupt -> FIFO buffer push
 2.2 FIFO buffer에서 POP해서 command parse.
3. tx는 어떤 방식으로 데이타를 건내줄까? 
 -> DMA로 보낼지, polling으로 보낼지. 

<br>uart1_rx : DMA2, stream5, channel4
<br>uart5_rx : DMA1, stream0, channel4 
<br><img width="537" height="217" alt="image" src="https://github.com/user-attachments/assets/a5b1a85f-42a2-4e49-998f-9840690a30c9" />
<img width="537" height="217" alt="image" src="https://github.com/user-attachments/assets/42dda94d-354d-4a1c-94a1-ee8ce8b2ef4b" />

<img width="691" height="539" alt="image" src="https://github.com/user-attachments/assets/e866a674-289c-471d-bb21-a4cdf8534a4c" />
<img width="596" height="535" alt="image" src="https://github.com/user-attachments/assets/ef2e1952-f0a3-4466-bb5b-39e009896bba" />
<img width="328" height="266" alt="image" src="https://github.com/user-attachments/assets/be616ec0-5753-4451-9f05-16c284253120" />


<img width="470" height="331" alt="image" src="https://github.com/user-attachments/assets/5d5f5967-9082-4202-bc05-d5d5ce86b71c" />
<img width="470" height="331" alt="image" src="https://github.com/user-attachments/assets/5d210773-4b97-4270-a139-6fc16bd16212" />
<img width="470" height="331" alt="image" src="https://github.com/user-attachments/assets/cfcab654-5aea-4f71-89b9-36cda7fc6d30" />
