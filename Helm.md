## Helm

### helm이란?
  * 쿠버네티스를 사용하기 위해 앱에 필요한 쿠버네티스 오브젝트 리소스를 패키징하여 관리하는 툴

  * Chart라는 패키지 포맷을 사용하며 다음과 같은 폴더 구조 안에서 작성이 진행

  * 차트 단위 별로 히스토리 및 패키지 관리가 용이


### Usage
  1. Install helm
      * helm version 3.x higher (이하 버전은 tiller 방식이므로 보안문제가 있음)

      * [공식문서](https://helm.sh/ko/docs/intro/install)

      * Bastion Node에 설치된 방법은 스크립트 설치 방법
          * ![image](https://user-images.githubusercontent.com/14990453/86087514-5aad4680-badf-11ea-879c-40ee0d56172c.png)

      * 해당 과정은 kubectl과 클러스터가 연결된 환경을 전제로 진행
  2. Setup Repository
      * helm 설치 되었다면 공개된 레포지토리에서 가져다 사용하거나 프라이빗 레포지토리에서 차트를 관리할 수 있다.

      * <details>
        <summary>레포지토리 추가하는 예제</summary>
        <p>

        ![image](https://user-images.githubusercontent.com/14990453/86087947-50d81300-bae0-11ea-8d22-17ce2ed4820e.png)
        </p>
        </details>
  3. Chart
      * <details><summary>Structure</summary>
        <p>

        ```
        ├── charts (root folder)
        ├── Chart.yaml (차트 정보)
        ├── templates
        │   ├── deployment.yaml (deployment 리소스 정의)
        │   ├── _helpers.tpl (재사용을 위한 템플릿 헬퍼 정의)
        │   ├── ingress.yaml (ingress 리소스 정의)
        │   ├── NOTES.txt (설치시 출력되는 내용)
        │   ├── service.yaml  (service 리소스 정의)
        │   └── tests
        │     └── test-connection.yaml
        └── values.yaml (템플릿 변수 및 사용자 정의 변수 등을 가지고 있는 파일)
        ```
        </p>
        </details>

     * value.yaml 파일은 차트의 변수 값을 정의하고 있으므로 해당 구성정보의 변경이나 다른 옵션등을 선택하고 싶다면 해당 파일을 수정 권장
         * <details>
           <summary>value.yaml 에서 도커이미지 관련 변수 일부</summary>
           <p>

           ![image](https://user-images.githubusercontent.com/14990453/86091399-cf37b380-bae6-11ea-8c43-5c7693888b02.png)
           </p>
           </details>

         * <details>
           <summary>deployment.yaml에서 template/container 섹션의 image 관련 변수를 value.yaml에서 가져다 쓰는 예제</summary>
           <p>

           ![image](https://user-images.githubusercontent.com/14990453/86091525-06a66000-bae7-11ea-8bc6-1a3f7996cc5e.png)
           </p>
           </details>

      * Chart.yaml의 경우도 변수를 가져올 수 있다.

      * 템플릿 리소스 작성은 기본 쿠버네티스의 오브젝트 리소스 매니페스트 작성과 동일하며 변수를 value.yaml로 빼놓은 것이며 해당 작성법은 go template와 동일하다.
  4. cheatsheet
