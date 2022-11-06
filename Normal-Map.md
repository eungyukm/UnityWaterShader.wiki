01. Normal Map이란?        
 - Normal Map은 물체가 울퉁 불퉁한 것을 보여주기 위해서 모델위에 쓰이는 특별한 Texture Map을 말합니다.          
 - 범프 맵핑(Bumpped Mapping)이라고도 합니다.       

02. Normal Mapping의 작동 원리       
 - 벽돌을 예로 들었을 경우, 벽돌의 튀어나온 부분과 들어간 부분들을 표현할 경우, 폴리곤 수가 너무 많아 집니다.       
 - 정면을 가리키는 것이 아니라 약간 아래를 가리킨다고 표현하는 것이 Normal Mapping입니다.       

03. Normal Map이 파란 이유        
 - 표면의 바깥쪽으로 나가는 걸 우리가 이걸 XYZ에서 3D 좌표에서 Z로 둔거입니다.          
 - Z가 바깥으로 가는걸 100%로 설정합니다.        
 - Z가 뒤로 가는걸 -100%로 설정합니다.       
 - RGB를 XYZ에 대입한하여, Z가 Blue입니다.       
 - 1이면 255, -1이면 0으로 RGB에 넣습니다.       
 - Normal은 뒤로 가지 않기 때문에 Z는 언제나 127이상 이여야만 합니다.      

Reference
============          
<https://www.youtube.com/watch?v=Y3rn-4Nup-E>    
<https://www.youtube.com/watch?v=Y3rn-4Nup-E>      