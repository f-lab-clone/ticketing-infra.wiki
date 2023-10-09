
## CD Pipeline

![](https://user-images.githubusercontent.com/41976906/257441896-d9ae7fdd-f320-49c4-b032-ca982ebab214.png)

## Infra

![제목 없음-2023-10-09-1510](https://github.com/f-lab-clone/ticketing-infra/assets/41976906/90244a3c-f861-4ef0-bdaf-c21246792726)

> [NAT Gateway 비용 이슈](https://github.com/f-lab-clone/ticketing-infra/issues/61#issuecomment-1748931936)로 Public Subnet 사용

> [ALB 비용 이슈](https://github.com/f-lab-clone/ticketing-infra/issues/42#issue-1878969608)로 Ingress-Nginx (Baremetal) 사용

## Performance Test (K6)

### DB init 

<img src="https://github.com/f-lab-clone/ticketing-infra/assets/41976906/62424d9d-0215-4071-99df-ae689ae6416a"/>

### K6 Performance Test

<img src="https://github.com/f-lab-clone/ticketing-infra/assets/41976906/eca6a0ca-2a7c-4b7d-b608-e1e653580184"/>

### Monitoring

<img src="https://github.com/f-lab-clone/ticketing-infra/assets/41976906/a339e687-bd8c-4662-938b-3fe2500406cd"/>

> 시나리오에 대한 자세한 내용은 [링크](https://github.com/f-lab-clone/ticketing-infra/wiki/Desired-State%EB%A5%BC-%EC%A4%91%EC%8B%AC%EC%9C%BC%EB%A1%9C-%EC%82%B4%ED%8E%B4%EB%B3%B4%EB%8A%94-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%98%EA%B2%BD#%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%84%B1%EB%8A%A5-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%99%98%EA%B2%BD%EC%9D%84-%EA%B5%AC%EC%84%B1%ED%96%88%EB%8A%94%EA%B0%80) 참고

> 성능 테스트 환경 구축에 대한 고민은 [링크](https://github.com/f-lab-clone/ticketing-infra/issues/32) 참고