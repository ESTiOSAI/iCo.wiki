동일한 feature를 다른 feature에서 사용할 때, 그리고 iPad / iOS에서 다른 디자인을 가질 때<br>
컴포넌트를 설계와 분기 처리한 경험을 공유한 글입니다.

## 문제 상황

- Dashboard, Market, Bookmark에서 동일한 CoinDetail을 사용
- iPad / iOS에서 다른 present 방식

#### 4가지 case 처리

<table>
<tr>
<th></th>
<th>Dashboard</th>
<th>Market</th>
<th>Bookmark</th>
</tr>

<tr>
<td>iOS</td>
<td>Push</td>
<td>Push</td>
<td>Push</td>
</tr>

<tr>
<td>iPadOS</td>
<td>Sheet</td>
<td>SplitView Detail</td>
<td>SplitView Detail's Push</td>
</tr>

</table>

### 고민한 사항
- 누가 책임을 져야할까? parent | CoinDetail | HeaderView
- component는 어떻게 설계할까?
- headerView를 누가 가지고 있게 할까?