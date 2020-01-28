### 체감 난이도: :star::star::star:

푸는데 이해가 잘 되지 않았다. 그래서 풀이를 검색해서 봤는데도 이해가 잘 되지 않았다. 며칠을 머리를 싸매고 나서야 이제 좀 이해가 될 것 같다. 비슷한 상황의 문제를 풀 때 동일한 아이디어를 생각해낼 수 있도록 해야겠다.

***
# 문제

> n가지 종류의 동전이 있다. 각각의 동전이 나타내는 가치는 다르다. 이 동전을 적당히 사용해서, 그 가치의 합이 k원이 되도록 하고 싶다. 그 경우의 수를 구하시오. 각각의 동전은 몇 개라도 사용할 수 있다.\
\
사용한 동전의 구성이 같은데, 순서만 다른 것은 같은 경우이다.

# 풀이 방법

- Dynamic Programming으로 접근한다.
- 첫 번째 동전만 사용하여 각 k값 마다 가능한 경우의 수를 찾는다.
- 첫 번째~두 번째 동전만 사용하였을 때, 각k 값 마다 가능한 경우의 수를 찾는다.이 때, 첫 번째 동전만 사용해서 구했던 경우의 수를 활용한다.
- 첫 번째~n 번째 동전을 사용하였을 때까지 반복한다.

![](https://t1.daumcdn.net/cfile/tistory/99B6F9405A93EBD808)

# 전체 코드
<pre><code>
#include &lt;iostream&gt;

using namespace std;

int coin[101];
int dp[10001];

int main() {
	ios::sync_with_stdio(false);
	cin.tie(NULL);
	
</code></pre>

아무것도 사용하지 않는 것도 하나의 방법으로 치므로, 0번째 dp 원소에 1을 넣는다.

<pre><code>
	dp[0] = 1;
</code></pre>

n과 k를 받고, code 배열의 값들을 초기화한다.

<pre><code>
	int n, k;
	cin >> n >> k;

	for (int i = 1; i <= n; ++i) {
		cin >> coin[i];
	}
</code></pre>

이제 모든 coin에 대해 다음 연산을 수행한다.

<pre><code>
	for (int i = 1; i <= n; ++i) {
</code></pre>

모든 coin들을 1부터 k까지의 dp 배열에 적용한다.

<pre><code>
		for (int j = 1; j <= k; ++j) {
</code></pre>

만약 j번째 dp 배열의 원소가 i번째 coin보다 크다면,

<pre><code>
            if (j >= coin[i]) {
</code></pre>

해당 j번째 dp 배열의 원소에 j에서 i번째 coin의 값만큼 뺀 인덱스의 dp 원소의 값을 더한다.

<pre><code>
                dp[j] += dp[j - coin[i]];
            }
		}
	}

	cout << dp[k] << '\n';
    
    return 0;
}
</code></pre>