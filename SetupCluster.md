## How to setup EKS cluster
---

### 0. Prepare to Bastion Node
    * 클러스터는 해당 노드에서만 접근 가능하게 하기위해 (보안이슈)

    * 클러스터 구성을 외부에 노출을 지양 (Private Network)

    * 쿠버네티스 클러스터 API를 사용하기 위한 툴들을 모아놓는 장비가 필요하다

### 1. How To create EKS cluster [[공식문서링크]](https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/getting-started-eksctl.html)

1. #### Install AWS CLIv2
    * [Document](https://docs.aws.amazon.com/ko_kr/cli/latest/userguide/install-cliv2.html)

2. #### Install kubectl
    * [Document](https://kubernetes.io/ko/docs/tasks/tools/install-kubectl/)
    * [AWS guide](https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/install-kubectl.html)
    * aws-iam-authenicator 설치
        * [Document](https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/install-aws-iam-authenticator.html)

3. #### eksctl install
    * [Document](https://eksctl.io)
    * [AWS guide](https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/eksctl.html)

4. #### write to eksctl script (Cluster, WorkerNode)

    * <details>
      <summary> 예제 스크립트 </summary>
      <p>

      ```yaml
      apiVersion: eksctl.io/v1alpha5
      kind: ClusterConfig
      metadata:
        # 클러스터 이름
        name: dmp-cluster
        # 리전
        region: ap-northeast-1

      # 클러스터에 사용될 VPC를 만들어놨다면 해당 vpc ID 입력
      vpc:
        id: "vpc-27825042"
      nat:
        gateway: HighlyAvailable
          # 클러스터에 사용될 서브넷 정보를 입력
          subnets:
            private:
              ap-northeast-1a: { id: subnet-011c441ffd6efb070 }
              ap-northeast-1c: { id: subnet-07b09ea3e4d31c7f8 }
            public:
              ap-northeast-1a: { id: subnet-04def9d5b9ff86cdb }
              ap-northeast-1c: { id: subnet-08a950d78f661b1d2 }

      # 클러스터 로그를 cloudwatch 연결하는 옵션
      cloudWatch:
        clusterLogging:
          enableTypes: ["*"]
      ```
     </p>  
     </details>

    * 그 외 옵션은 [문서참조](https://eksctl.io)  
    * CLI option 형식으로 명령을 실행 가능 하나 많은 옵션을 직접 줘야하는 경우 스크립트 작성을 권장
    ![image](https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/images/eksctl-create-cluster.gif)

5. #### execute to eksctl (create cluster)
    * 해당 스크립트을 파일로 저장하여 **eksctl create -f <경로를 포함한 스크립트위치>** 명령 실행

6. #### Test to Connect EKS Cluster
    * **kubectl get all --all-namespaces** 클러스터 모든 오브젝트 정보가 표시되는지 확인
    * **kubectl get nodes** 노드 그룹을 추가 했다면 노드그룹이 정상적으로 연결 되어있는지 노드정보 표시확인
