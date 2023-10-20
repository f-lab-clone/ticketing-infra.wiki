## [aws-cli 설치](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

```bash
# Linux
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```
> https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

## aws-cli 설정

```bash
aws configure
```
- 해당 설정은 [eks_admin.tf](https://github.com/f-lab-clone/ticketing-infra/blob/main/src/terraform/iam_eks_admin.tf) 를 통해 생성한 유저의 키값을 주입 (인프라 엔지니어에게 문의)


설정 확인 
```bash
cat ~/.aws/credentials
aws sts get-caller-identity
```

## [kubectl 설치](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)

```bash
# Linux
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```
> https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

## [eksctl 설치](https://eksctl.io/installation/)

```bash
# Linux
ARCH=amd64
PLATFORM=$(uname -s)_$ARCH
curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$PLATFORM.tar.gz"
# (Optional) Verify checksum
curl -sL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_checksums.txt" | grep $PLATFORM | sha256sum --check
tar -xzf eksctl_$PLATFORM.tar.gz -C /tmp && rm eksctl_$PLATFORM.tar.gz
sudo mv /tmp/eksctl /usr/local/bin
```
> https://eksctl.io/installation/

## [kubectl 설정](https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/install-kubectl.html)

```bash
aws eks update-kubeconfig --region ap-northeast-2 --name ticketing-main-eks
```
> https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/install-kubectl.html

설정 확인

```bash
kubectl get node
```

## kubectl 기본 명령어

검색을 통해 학습
- 다만 `get`, `log`, `describe` 등을 중심으로 확인
- `apply`, `delete` 등은 사용하지 않는다

## 현재 Endpoint 확인

`EXTERNAL-IP` 를 통해 확인 가능

```bash
$ kubectl get node -o wide -l role=ingress
NAME                                             STATUS   ROLES    AGE     VERSION               INTERNAL-IP   EXTERNAL-IP   OS-IMAGE         KERNEL-VERSION                  CONTAINER-RUNTIME
ip-10-0-108-56.ap-northeast-2.compute.internal   Ready    <none>   2d22h   v1.27.5-eks-43840fb   10.0.108.56   3.37.46.92    Amazon Linux 2   5.10.192-183.736.amzn2.x86_64   containerd://1.6.19
```

> 머니 이슈로 SPOT 인스턴스를 사용해서 Ingress용 Node가 매번 새로할당됩니다. 따라서 IP가 매번 바뀝니다.

- Grafana 접속 경로: `http://EXTERNAL-IP:30000/`
- ArgoCD 접속 경로: `http://EXTERNAL-IP:30001/`
- Application 접속 경로: `http://EXTELRNAL-IP/`


# K6 성능테스트 사용법

[README](https://github.com/f-lab-clone/ticketing-backend/blob/main/src/performanceTest/README.md) 를 통해 확인 가능
