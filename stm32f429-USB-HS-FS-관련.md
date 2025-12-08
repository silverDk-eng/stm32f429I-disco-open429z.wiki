Welcome to the stm32f429I-disco-open429z wiki!

_# **STM32F429 USB_OTG_HS mode and internal FS Phy select Device_Only can work!!**_
**<br>다음 설정으로 진행해야 정상 인식이 가능하다.**

1. 우선 다음 설정에서 internal DMA를 미사용하는 형식으로 진행해보자. 
2. To Do, 1번 No DMA에서 DMA 방식으로 진행해보자.
<br><img width="196" height="91" alt="image" src="https://github.com/user-attachments/assets/3990ed31-1137-4995-a492-40263bd55b3f" />
<img width="331" height="103" alt="image" src="https://github.com/user-attachments/assets/68791425-dee0-4a66-9c5e-7cc4f8f36fa5" />
<img width="280" height="137" alt="image" src="https://github.com/user-attachments/assets/6ee1812c-5200-487c-b79a-9693731a5845" /> 
<img width="298" height="175" alt="image" src="https://github.com/user-attachments/assets/67bc32b6-628a-42e3-b1f3-ab8cbe27f07e" />
<img width="751" height="541" alt="image" src="https://github.com/user-attachments/assets/659d5ddf-9015-4605-ac36-0faa9b84d05a" />
<br><img width="697" height="854" alt="image" src="https://github.com/user-attachments/assets/3fa7f063-7725-4da5-ab28-9ecc04ab36a9" />

USB OTG 모드를 HS로 설정하여도 내부 파이 사용시에는 최대 12Mbit/s 속도로 제공되며, 외부 파이를 사용할 경우에는60Mbit/s 속도를 제공하나 내부 파이를 사용하기 때문에 HS 모드를 사용하여도 USB 속도는 최대 12Mbit로 제한된다.
<br><img width="209" height="80" alt="image" src="https://github.com/user-attachments/assets/1cb2c02d-22b4-44a7-a18b-48b648670740" />
<br><img width="812" height="550" alt="image" src="https://github.com/user-attachments/assets/ffee7bc4-7cac-4ace-97ec-14893f8c8d66" />
<br><img width="393" height="256" alt="image" src="https://github.com/user-attachments/assets/bbedec9b-502e-493a-9125-4c9d83f0c851" />
<br><img width="400" height="343" alt="image" src="https://github.com/user-attachments/assets/c612758f-9fcc-4772-a643-3cffdb45060e" />

