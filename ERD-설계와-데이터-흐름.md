## ERD 설계
<img width="1186" alt="ERD" src="https://github.com/f-lab-edu/order-service/assets/93423346/aa1c84e5-8f1e-4365-835a-e3c33d044727">

[ERD Cloud](https://www.erdcloud.com/d/CqhuDw6KNL3eSveXs)

## 주문&주문취소 데이터 흐름
<img width="424" alt="image" src="https://github.com/f-lab-edu/order-service/assets/93423346/fac054b0-7457-4d2e-afeb-ee3cf6195aac">
<img width="419" alt="image" src="https://github.com/f-lab-edu/order-service/assets/93423346/c570e86f-b4a3-4262-8e9e-80c593e3a3f5">

결제의 경우 다양한 pg사를 지원해주는 아임포트라는 솔루션을 채택하려고 합니다. 하지만 성능 부하 테스트를 진행할 때 외부와의 연동이 필요한 부분은 Mock 객체를 통해 특정 기대치를 반환한다는 가정 하에 진행할 것 같습니다. 그에 따라 필수적인 시스템은 아니라는 생각이 들어 구현 상황에 따라 추상화된 api로 구현할 수도 있을 것 같습니다.
