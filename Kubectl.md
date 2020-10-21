## kubectl

### Cheat sheet

* 쿠버네티스를 사용하고 운영하는 기본적인 커맨드 사용과 설정법
* [[공식문서]](https://kubernetes.io/ko/docs/reference/kubectl/cheatsheet/)의 내용을 정리함

1. 자동완성
    * 커맨드에 대한 자동완성을 설정하여 반복적인 커맨드 사용의 도움을 받을 수 있다.

    * 셸의 kubectl의 자동완성을 등록하는 방법
        * sources < (kubectl completion **bash** 또는 **zsh**)

    * 해당 명령의 가능 옵션 등을 탭으로 확인 및 미리보기 가능

    * kubectl을 치기 싫을 정도로 귀찮다면 alias로 약칭 지정을 사용해보자

2. Kubeconfig 설정
    * kubeconfig는 클러스터와 클라이언트 인증 정보등이 담겨있다

    * 보통 kubectl을 설치하면 ~/.kube/config에 위치에 있다

    * 한가지 클라이언트를 통해 여러 개의 인증받은 클러스터를 제어가 가능하다.

    * EKS의 경우 IAM role을 사용하여 쿠버네티스의 RBAC 인증을 하기때문에 aws-iam-authenticator로 kubeconfig를 인증 및 갱신해야함

3. Apply
    * 오브젝트 생성을 할 때 사용하는 명령

    * kubectl apply -f <?>
        * 경로를 포함한 파일 (ex. ./application.yaml)

        * url를 통한 파일 스트림 (ex. app.repo/application)

        * 폴더 하위 다수 매니페스트 파일 (ex ./applicationFolder)

4. Viewing, Finding resources
    * get
        * 오브젝트의 기본 조회를 위한 명령   
            * kubectl get <오브젝트리소스> (오브젝트 목록 조회)

            * kubectl get <오브젝트카테고리> <오브젝트이름> (해당 오브젝트 이름의 조회)
        * 주로 쓰이는 옵션
            * kubectl get <오브젝트카테고리> <오브젝트이름> **-o yaml** (오브젝트 yaml 조회)

            * kubectl get <오브젝트리소스명> **-o wide** (상세옵션)

            * kubectl get <오브젝트리소스명> --all-namespaces (모든 네임스페이스의 오브젝트리소스 조회)
    * describe
        * 오브젝트의 상새 출력을 위한 명령

            * kubectl describe <오브젝트카테고리> <오브젝트이름>
5. Updating resources
    * 주로 쓰이는 명령어
        * label (라벨 추가)

        * set (수정)

        * replace (교체)    
    * <details>
      <summary> 예제모음 </summary>
      <p>

      ```shell
      kubectl set image deployment/frontend www=image:v2               # "frontend" 디플로이먼트의 "www" 컨테이너 이미지를 업데이트하는 롤링 업데이트
      kubectl rollout history deployment/frontend                      # 현 리비전을 포함한 디플로이먼트의 이력을 체크
      kubectl rollout undo deployment/frontend                         # 이전 디플로이먼트로 롤백
      kubectl rollout undo deployment/frontend --to-revision=2         # 특정 리비전으로 롤백
      kubectl rollout status -w deployment/frontend                    # 완료될 때까지 "frontend" 디플로이먼트의 롤링 업데이트 상태를 감시
      kubectl rollout restart deployment/frontend                      # "frontend" 디플로이먼트의 롤링 재시작

      cat pod.json | kubectl replace -f -                              # std로 전달된 JSON을 기반으로 파드 교체

      # 리소스를 강제 교체, 삭제 후 재생성함. 이것은 서비스를 중단시킴.
      kubectl replace --force -f ./pod.json

      # 복제된 nginx를 위한 서비스를 생성한다. 80 포트로 서비스하고, 컨테이너는 8000 포트로 연결한다.
      kubectl expose rc nginx --port=80 --target-port=8000

      # 단일-컨테이너 파드의 이미지 버전(태그)을 v4로 업데이트
      kubectl get pod mypod -o yaml | sed 's/\(image: myimage\):.*$/\1:v4/' | kubectl replace -f -

      kubectl label pods my-pod new-label=awesome                      # 레이블 추가
      kubectl annotate pods my-pod icon-url=http://goo.gl/XXBTWq       # 어노테이션 추가
      kubectl autoscale deployment foo --min=2 --max=10                # 디플로이먼트 "foo" 오토스케일
      ```
      </p>
      </details>
6. Patching resources
    * patch

    * <details>
      <summary> 예제모음 </summary>
      <p>

      ```shell
      kubectl patch node k8s-node-1 -p '{"spec":{"unschedulable":true}}' # 노드를 부분적으로 업데이트

      # 컨테이너의 이미지를 업데이트. 병합(merge) 키이므로, spec.containers[*].name이 필요.
      kubectl patch pod valid-pod -p '{"spec":{"containers":[{"name":"kubernetes-serve-hostname","image":"new image"}]}}'

      # 위치 배열을 이용한 json 패치를 사용하여, 컨테이너의 이미지를 업데이트.
      kubectl patch pod valid-pod --type='json' -p='[{"op": "replace", "path": "/spec/containers/0/image", "value":"new image"}]'

      # 위치 배열을 이용한 json 패치를 사용하여 livenessProbe 디플로이먼트 비활성화.
      kubectl patch deployment valid-deployment  --type json   -p='[{"op": "remove", "path": "/spec/template/spec/containers/0/livenessProbe"}]'

      # 위치 배열에 새 요소 추가
      kubectl patch sa default --type='json' -p='[{"op": "add", "path": "/secrets/1", "value": {"name": "whatever" } }]'
      ```
      </p>
      </details>
7. Editing resources
    * edit

    * <details>
      <summary> 예제모음 </summary>
      <p>

      ```shell
      kubectl edit svc/docker-registry                      # docker-registry라는 서비스 편집
      KUBE_EDITOR="nano" kubectl edit svc/docker-registry   # 다른 편집기 사용
      ```
      </p>
      </details>
8. Scaling resources
    * scale

    * <details>
      <summary> 예제모음 </summary>
      <p>

      ```shell
      kubectl scale --replicas=3 rs/foo                                 # 'foo'라는 레플리카 셋을 3으로 스케일
      kubectl scale --replicas=3 -f foo.yaml                            # "foo.yaml"에 지정된 리소스의 크기를 3으로 스케일
      kubectl scale --current-replicas=2 --replicas=3 deployment/mysql  # mysql이라는 디플로이먼트의 현재 크기가 2인 경우, mysql을 3으로 스케일
      kubectl scale --replicas=5 rc/foo rc/bar rc/baz                   # 여러 개의 레플리케이션 컨트롤러 스케일
      ```
      </p>
      </details>
9. Deleting resources
    * delete

    * <details>
      <summary> 예제모음 </summary>
      <p>

      ```shell
      # pod.json에 지정된 유형 및 이름을 사용하여 파드 삭제
      kubectl delete -f ./pod.json
      # "baz", "foo"와 동일한 이름을 가진 파드와 서비스 삭제
      kubectl delete pod,service baz foo
      # name=myLabel 라벨을 가진 파드와 서비스 삭제
      kubectl delete pods,services -l name=myLabel
      # 초기화되지 않은 것을 포함하여, name=myLabel 라벨을 가진 파드와 서비스 삭제
      kubectl delete pods,services -l name=myLabel --include-uninitialized
      # 초기화되지 않은 것을 포함하여, my-ns 네임스페이스 내 모든 파드와 서비스 삭제
      kubectl -n my-ns delete pod,svc --all
      # awk pattern1 또는 pattern2에 매칭되는 모든 파드 삭제
      kubectl get pods  -n mynamespace --no-headers=true | awk '/pattern1|pattern2/{print $1}' | xargs  kubectl delete -n mynamespace pod                                                                  
      ```
      </p>
      </details>
10. Interacting with running Pods
    * <details> <summary> 예제모음 </summary>
      <p>

      ```shell
      # 파드 로그(stdout) 덤프
      kubectl logs my-pod
      # name이 myLabel인 파드 로그 덤프 (stdout)
      kubectl logs -l name=myLabel
      # 컨테이너의 이전 인스턴스 생성에 대한 파드 로그(stdout) 덤프
      kubectl logs my-pod --previous
      # 파드 로그(stdout, 멀티-컨테이너 경우) 덤프
      kubectl logs my-pod -c my-container
      # name이 myLabel인 파드 로그 덤프 (stdout)
      kubectl logs -l name=myLabel -c my-container
      # 컨테이너의 이전 인스턴스 생성에 대한 파드 로그(stdout, 멀티-컨테이너 경우) 덤프
      kubectl logs my-pod -c my-container --previous
      # 실시간 스트림 파드 로그(stdout)
      kubectl logs -f my-pod
      # 실시간 스트림 파드 로그(stdout, 멀티-컨테이너 경우)
      kubectl logs -f my-pod -c my-container
      # name이 myLabel인 모든 파드의 로그 스트리밍 (stdout)
      kubectl logs -f -l name=myLabel --all-containers
      # 대화형 셸로 파드를 실행
      kubectl run -i --tty busybox --image=busybox -- sh
      # 실행중인 컨테이너에 연결
      kubectl attach my-pod -i
      # 로컬 머신의 5000번 포트를 리스닝하고, my-pod의 6000번 포트로 전달
      kubectl port-forward my-pod 5000:6000
      # 기존 파드에서 명령 실행(한 개 컨테이너 경우)
      kubectl exec my-pod -- ls /
      # 기존 파드에서 명령 실행(멀티-컨테이너 경우)
      kubectl exec my-pod -c my-container -- ls /
      # 특정 파드와 해당 컨테이너에 대한 메트릭 표시
      kubectl top pod POD_NAME --containers
      ```
      </p>
      </details>

11. Interacting with Nodes and Cluster
    * <details> <summary> 예제모음 </summary>
      <p>

      ```shell
      # my-node를 스케줄링할 수 없도록 표기
      kubectl cordon my-node
      # 유지 보수를 위해서 my-node를 준비 상태로 비움
      kubectl drain my-node
      # my-node를 스케줄링할 수 있도록 표기
      kubectl uncordon my-node
      # 주어진 노드에 대한 메트릭 표시
      kubectl top node my-node
      # 마스터 및 서비스의 주소 표시
      kubectl cluster-info
      # 현재 클러스터 상태를 stdout으로 덤프
      kubectl cluster-info dump
      # 현재 클러스터 상태를 /path/to/cluster-state으로 덤프
      kubectl cluster-info dump --output-directory=/path/to/cluster-state

      # key와 effect가 있는 테인트(taint)가 이미 존재하면, 그 값이 지정된 대로 대체된다.
      kubectl taint nodes foo dedicated=special-user:NoSchedule
      ```
      </p>
      </details>

12. ~~resources type~~
