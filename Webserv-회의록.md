전체 회의록을 정리하는 공간입니다. 

<details>
<summary>2023년 1월 1주차 회의</summary>

# 2023년 1월 1주차 회의

## 참여자 

* seojin
* silee
* jinhokim
* dongchoi
* haryu
* seongyle

- - - 

## 회의 내용

1. 목표 정하기 
    - 보너스 구현 여부는 추후 학습을 하면서 결정하자. 

2. 과제 기간정하기
    - 설 연휴를 고려하여 2월 17일 전후까지 마무리 지어보자. 

3. 과제 세부 진행방식 정하기 
    * 장소 : 
      * 2층 회의실 선점하기(7~8시 ㅎㅎ)
      * 3층 구석 공간 
      * 지하공간에서 모여서 스터디 
    * 학습 시간 : 평일 진행하는 것을 기준으로 한다. 
      * **코어 시간 : 필수로 와서 학습을 하고, 나누는 시간 (및 회의) (19시 ~ 22시)**
      * 자율 시간 : 개인 일정 여부로 학습 장소로 오는 것이 자유로운 시간(오전 ~ 정오) 
    * 지각비 
      * 주중 분당 지각시 1000원, 분당 요금은 최대 5분까지 매김. 이후 30분 초과가 발생하면 10,000원 벌금 
      * 관리 : 페이지로 정리하고 마지막 회식에서 쓰기 
    * 내일 코어 목표 : 
      * 서브젝트 분석 후 학습 방향 정하기 위한 준비 할 것
      * 깃헙 레포 관리 및 컨벤션 읽고 머릿속에 넣어 오기 

4. 일정 정리 
    * 설 연휴 : 1월 19일 ~ 1월 24일 
    * haryu : 1월 10일 법원 방문
    * silee : 1월 17일 개인 약속

5. 깃헙 사용 관련 내용 정리 
    * Organization 깃헙 프로젝트 관리 진행 
    * 깃헙에서 프로젝트 관련 자료들 seonglye 님이 제공 
</details>

<details>
<summary>2023년 1월 3일 회의</summary>
# 2023 / 01 /03 

## 학습 목표설정 
    - Echo server를 허용함수로 만드는 것. (허용함수로 파악)
    - HTTP 완벽가이드 웹서버 150p 읽기
    - 본 학습목표는 다음주 화요일까지 진행하며, 매일 코어 학습 시간에는 학습한 내용을 짝에게 설명하고, 남은 시간 중에는 질문이나 어려운 내용등을 논의한다. 
## code style 
    - reference와 포인터 모두 자료형에 붙혀서 작성.
 ```cpp
 ⭕️ : int& foo;
 ❌ : int & bar; or int &bar;
 ```
    - return 괄호 없이
    - void 반환 함수 일 때, return 사용 필수!
    - tab 간격은 4칸.
    - doxygen (vscode extension) 을 사용하여 작성한다.
    - 주석은 함수 내부 말고 함수 선언 위에 작성할 것.
    - 클래스 생성 시 public, protected, private 순서로 작성
    - define 말고 enum 사용하기
    - 일반변수는 snake case 
    - 멤버변수는 snake case. 하지만 끝에 언더바 붙힘. (Ex. int this_is_example_)
    - 모든 함수는 Pascal case. (Ex. void Example_Fun)
```cpp
int num; // 일반변수 snake case

class example {

  int test_; // 멤버변수 snake case + _

  void Example_Function(); // 함수는 Pascal case

}
```

</details>