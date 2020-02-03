# challenger71498's Algorithm Study

알고리즘 공부하면서 알게 된 이것저것을 위키로 정리했습니다.

## 1. 일반

### 1.1. 사전 준비

다음 두 문장을 `main()` 함수 안에 제일 먼저 써 주자.

`ios::sync_with_stdio(false);`

`cin.tie(NULL);`

### 1.2. `endl` 사용 금지!

`endl` 대신 `'\n'`을 사용하자.

## 2. `algorithm.h` 헤더 파일

### 2.1. 세 개 이상의 요소를 비교한다면 `{}` 사용하기

예: a와 b와 c 중 최댓값을 알고 싶다면

`max( { a, b, c } );`

### 2.2. 배열 내의 요소들끼리 비교 시 `max_element()` 함수를 활용하자.

예: arr[10] 내의 모든 element의 최댓값을 알고 싶다면

`*max_element(arr, arr + 10);`

## 3. 자료형

### 3.1. `long long`

분명히 제대로 썼는데 자꾸 중간에 틀리면 자료형을 의심해보자.

## 4. 배열

### 4.1. 양 끝값에 주의

알고리즘이 맞는데 틀리는 것 같으면 양 끝값까지 모두 탐색했는지 다시 보자.

### 4.2. 배열의 총 합

배열의 총 합은 `<numeric>` 헤더 파일을 include한 후 `accumulate()` 함수를 사용한다.

`accumulate(a, a + n, 0)`

## 5. 필수 알고리즘들

### 5.1. 이진 탐색 알고리즘:star:

<pre><code>
int BSearch(int arr[], int target) {
    int low = 0;
    int high = arr.length - 1;
    int mid;

    while(low <= high) {
        mid = (low + high) / 2;

        if (arr[mid] == target)
            return mid;
        else if (arr[mid] > target)
            high = mid - 1;
        else
            low = mid + 1;
    }
    return -1;
}
</code></pre>

## 6. 입력 처리

### 6.1. 문자열을 입력받지만 하나하나 따로 처리하고 싶을 때

`getc(stdin)`을 활용하면 한글자씩 입력받아 `char`형으로 받을 수 있다.