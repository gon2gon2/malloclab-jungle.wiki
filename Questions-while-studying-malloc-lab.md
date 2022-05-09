## explicit
> free 될 때, 이전의 free block과 다음의 free block의 위치를 헤더 뒤에 기록해줘야 한다. 이때 현재 블록에서 왼쪽과 오른쪽으로 순차탐색을 하면서 하는 건가? 그림에선 순차적으로 다음 블록을 가리키는 게 아니고 뒤엉켜있다(blocks can be in any order). 어떻게 넣는 거임? 
- Insertion policy라고도 하는데 두가지 방법이 있다. LIFO와 Address-ordered policy
- LIFO policy: 새로 free된 블록을 list의 맨 앞에 insert한다.
    - Pro: 간단하고 상수시간에 끝남
    - Con: 주소 순서를 사용하는 것보다 단편화 worse
- Address-ordered policy
    - Pro: LIFO policy보다 단편화 better
    - Con: requires search


> 그럼 free block list라는 배열을 또 만들어서 갖고 있어야 함? 아니면 방금 free하기 이전의 free 블록만 알고 있으면 되나?
- ㄴㄴ 구현방법을 자세히 알아보면 이해할 수 있음. 실제 파이썬 리스트같은 게 있는 게 아니고 이중연결리스트를 활용한 묵시적인 구조임.
[구현방법]()







