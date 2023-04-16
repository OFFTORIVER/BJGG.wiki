### Discussion list
- 코드 형식 etc 관련 논의 이슈를 저장합니다.

|Discussion|Result|Issue|Ref|
|:---|:---|:---:|:---:|
|**Extension 파일명 논의**|`extension의 내용이 많아질 것을 고려해 '(Component명)+.swift' 로 변경`|[#182](https://github.com/OFFTORIVER/BJGG/issues/182)|[#181](https://github.com/OFFTORIVER/BJGG/pull/181)|
|**configureComponent 내부 기타 환결설정 코드 관리**|`TapGesture와 같은 Action은 configureAction으로 메소드를 분리`|[#183](https://github.com/OFFTORIVER/BJGG/issues/183)|[#181](https://github.com/OFFTORIVER/BJGG/pull/181)|
|**View 내부 UI Component의 디자인 설정 순서**|`configureStyle, configureComponent 내부에서 호출하던 요소를 클로저로 호출`|[#184](https://github.com/OFFTORIVER/BJGG/issues/184)|[#181](https://github.com/OFFTORIVER/BJGG/pull/181)|
|**View 선언방식에 대한 논의**|`lazy var : 변하는 컴포넌트들` <br>`let : 변하지 않는 컴포넌트들`|[#185](https://github.com/OFFTORIVER/BJGG/issues/185)|[#181](https://github.com/OFFTORIVER/BJGG/pull/181)|
|**Action 처리방식에 대한 논의**|`기존과 그대로 configureAction에서 tapPublisher etc Action과 관련된 사항을 처리`|[#196](https://github.com/OFFTORIVER/BJGG/issues/196)|[#194](https://github.com/OFFTORIVER/BJGG/pull/194)|
|**VC 내 bind 메소드 위치**|`viewDidLoad`|[#197](https://github.com/OFFTORIVER/BJGG/issues/197)|[#194](https://github.com/OFFTORIVER/BJGG/pull/194)|
