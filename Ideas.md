# 아이디어 정리

## Sub-PFP
Daily PFP에서 매일 만들어지는 PFP를 NFT로 발급하는 방법에 대한 고민

### 문제
* NFT를 발급하는데 수수료(Gas비)가 든다
* 매일 하나의 NFT를 매번 발급하면 핵 손해

### 방안 1
* Daily PFP를 Minting 할 때, 나머지 Sub-PFP도 같이 Minting 한다. (예를 들면, 365 * 10년해서 3650개를)
* Sub-PFP는 지정된 image 주소를 미리 가지고, 정해진 날짜가 되어서 Daily PFP가 PFP를 만들면 해당 주소의 image를 그걸로 대체한다
* 질문1) 한번에 minting하면 Gas비가 감당 가능할 정도인가?
* 질문2) 미리 할당된 주소가 깨지면 어떻게 하지? -> 이건 원래 답이 없었긴 하다.



