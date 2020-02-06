### 체감 난이도: :star::star:

LCS 알고리즘에 대한 개념을 탑재하고 있다면 쉽게 풀 수 있다. LCS 알고리즘에 대해 짚고 넘어가자.

***
# 문제

> **문제**\
LCS(Longest Common Subsequence, 최장 공통 부분 수열)문제는 두 수열이 주어졌을 때, 모두의 부분 수열이 되는 수열 중 가장 긴 것을 찾는 문제이다.\
\
예를 들어, ACAYKP와 CAPCAK의 LCS는 ACAK가 된다.\
\
**입력**\
첫째 줄과 둘째 줄에 두 문자열이 주어진다. 문자열은 알파벳 대문자로만 이루어져 있으며, 최대 1000글자로 이루어져 있다.

# 풀이 방법

> 참고: https://twinw.tistory.com/126

LCS는 2개의 String을 비교하여 최장 공통 부분 문자열을 구해야한다. substring을 구하는 것과 다르게 연속적이지 않아도 되기 때문에 같은 길이의 다른 해가 나타날 수 있다.

예시를 가지고 생각해 보자. 문자열 'ACAYKP'와 'CAPCAK'가 있다고 가정해보자. 우선 하나의 String을 기준 String, 다른 String을 비교 String으로 둔다. 

![](https://t1.daumcdn.net/cfile/tistory/253B264B5783A0761D)
![](https://t1.daumcdn.net/cfile/tistory/261BEC4B5783A07723)

 위 두표를 보면 알 수 있듯이 가로줄, 즉 행은 이전 행의 값을 기반으로 해서 계산된다. 위의 두 표 중 1번째 표는 'CA'와 'ACAYKP'의 subsequence를 구한것이고, 2번째 표는 'CAP'와 'ACAYKP'의 subsequence를 구한 것이다.

 우리는 여기에서 표의 값을 구할 때 같은 문자가 나오면 이전까지의 LCS의 길이에 +1을 하는 것을 알 수 있다. 여기에서 이전까지의 LCS의 길이란 왼쪽값이 아니라 대각선(왼쪽 위)값을 말한다. 이는 두 문자열에서 해당 두 문자를 비교하기 전의 LCS의 길이에 +1을 하기 위해서 이다.

 또한 비교한 문자가 다르다면, 비교한 문자가 포함되어 있는 직전 LCS, 즉 표에서는 위와 왼쪽 값중 큰 값이 오게된다. 예를 들면 위의 2번째 표에서 [P,Y]의 값은 'CAP'와 'ACAY'를 비교한 값이 오게 되고, 'P'와 'Y'는 다르기 때문에 'CA'와 'ACAY'의 LCS의 길이와 'CAP'와 'ACA'의 LCS의 길이중 큰 값이 오게된다. 

# 전체 코드
<pre><code>
#include &lt;iostream&gt;
#include &lt;string&gt;
#include &lt;algorithm&gt;

using namespace std;

int pre[1001];
int arr[1001];

int main() {
    ios::sync_with_stdio(false);
    cin.tie(NULL);
    
    string a, b;
    cin >> a >> b;
    
    //cout << "  " << b << '\n';
    for(int i = 0; i < a.size(); ++i) {
        //cout << a[i] << ' ';
        for(int j = 0; j < b.size(); ++j) {
            if(a[i] == b[j]) {
                arr[j + 1] = pre[j] + 1;
            }
            else {
                arr[j + 1] = max(arr[j], pre[j + 1]);
            }
            //cout << arr[j + 1];
        }
        //cout << '\n';
        
        for(int j = 0; j < 1001; ++j) {
            pre[j] = arr[j];
        }
    }
    //cout << '\n';

    cout << arr[b.size()] << '\n';
}

</code></pre>