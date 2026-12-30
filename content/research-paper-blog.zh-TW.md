# 我們真能分得公平嗎？

_當資源不能任意切開，我們該怎麼決定，誰拿哪一份。_

---

兩個孩子分一塊糕，大人常說：「一個人切，另一個人先挑。」執刀的人不敢偏，先挑的人也不必吃虧。

這辦法靈，是靈在糕切得開。換作房子、電腦，或一門課的座位，刀就無處落下。公平分配最難的地方，往往不是人心，而是東西切不開。

## 一、切得開的時候

一九四八年，數學家 Hugo Steinhaus 在 _The Problem of Fair Division_ 裡，把分糕一事擺上數學的桌面，成為現代公平分配研究的重要起點之一。[^1]

「一人切、一人挑」並不要求兩人口味相同，卻能保證每個人拿到自己眼中至少一半的價值。人多了、東西可切了，Fisher market 便以預算和價格調和眾人的需求；Eisenberg–Gale 的最佳化形式，後來成了研究這類市場均衡的重要工具。[^2]

只是，不可分割的物品必須整件交到某一個人手上。連續市場裡那些漂亮的方法，也就隔著這道門檻，套不過來。

## 二、切不開的時候

物品切不開，便未必能分得人人無羨。所謂無羨，是說每個人 $i$ 面對任何一個人 $j$，都覺得

$$
v_i(A_i)\geq v_i(A_j),
$$

可東西既不可分，這樣的結果未必存在。

### EF1 與 EFX

二〇〇四年，Lipton、Markakis、Mossel 與 Saberi 提出後來與 EF1 密切相關的近似公平概念；二〇一一年，Budish 正式命名並推廣 envy-free up to one good。[^3][^4]

EF1 的要求是：即使 $i$ 羨慕 $j$，也總能從 $j$ 的那一份裡挑出一件物品 $g$，使得

$$
v_i(A_i)\geq v_i(A_j\setminus\{g\}).
$$

我們並沒有真把東西拿走，只是低頭查一查：這份羨慕，是否多半繫於某一件不可分割的物品。對非負加總估值而言，EF1 分配一定存在，而且可以有效率地找出來。

EFX 更嚴：不是拿走「某一件」便罷，而是要拿走任何一件羨慕者看重的物品之後，羨慕都消散。目前三位參與者已有存在性結果；一般四位參與者、加總估值下是否一定有 EFX 分配，仍是公開問題。[^5]

### NSW：把效率與均衡放進同一個分數

Nash social welfare（NSW，納許社會福利）的念頭，起於 John Nash 一九五〇年論談判的文章。[^6] 對一個分配 $A$，NSW 通常定義為

$$
\operatorname{NSW}(A)
=\left(\prod_{i=1}^{n}v_i(A_i)\right)^{1/n}.
$$

Alice 得 12、Bob 得 3，NSW 是 6；若換成 8 與 7，兩人所加仍是 15，NSW 卻升到約 7.48。一乘起來，一個人的高分便遮不住另一個人的低分。

二〇一六年，Caragiannis 等人的會議論文證明：對不可分割物品與加總估值，最大 NSW 分配同時合乎 EF1 與 Pareto optimality；完整期刊版本於二〇一九年刊出。[^7]

> 本站有時直接顯示 Nash product，也就是 $\prod_i v_i(A_i)$。人數固定時，最大化乘積與最大化幾何平均會挑出同一個分配，只是數值尺度不同。

## 三、為什麼 NSW 很難？

$m$ 件物品分與 $n$ 人，候選的分配共有 $n^m$ 種。物品不可分，每挪動一件，羨慕關係與 NSW 都可能一齊改觀。

一般加總估值下，最大化 NSW 是 NP-hard；Euiwoong Lee 在 2017 年更進一步證明它是 APX-hard。[^8] 難處不只在求一個完全正確的最佳解，連任意逼近最佳解，也受著理論的限制。

我們的論文把問題收窄到**相同加總估值**：眾人對每件物品的評分一致，剩下的難題，只是怎樣把這份人人公認的價值分得均衡。即使如此，要判斷是否存在一個 EF1 分配使

$$
\operatorname{NSW}(A)\geq T
$$

仍是 strongly NP-complete。[^9]

最大 NSW 分配本就合乎 EF1。所以真正的難，不在公平的規矩擋住了最好的解，而在「最好的平衡」本身難尋。

## 四、我們的論文做了什麼？

論文 _EF1-Constrained Nash Social Welfare with Identical Additive Valuations: Complexity, Guarantees, and Experiments_ 要問的是：一個分配若守住了 EF1，它的 NSW 至少能保住幾分？

### 物品越小，EF1 越接近最佳 NSW

已知在相同加總估值、且最佳 NSW 為正時，任何 EF1 分配至少能達到最佳值的

$$
e^{-1/e}\approx0.6922
$$

倍。這是最壞情形下的保證，並非說一般結果只得 69.22%。

論文又證：

- 若每件物品價值相同，每一個 EF1 分配都是 NSW 最佳解。
- 若最大單件價值 $\Delta$ 相對於平均份額 $\mu$ 甚小，即 $\Delta\leq\varepsilon\mu$，任意 EF1 分配都會靠近最佳 NSW。

當參與者人數固定、$\varepsilon$ 趨近 0 時，近似比例滿足

$$
\rho_n(\varepsilon)=1-O(\varepsilon^2).
$$

道理不深：一件極貴重的物品，足以撐出天大的落差；單件越輕，EF1 越能逼著每個人的總值彼此相傍。

### 不只最後公平，每一步都公平

現實裡的工作與物資，常常一件一件到來。只保證最後結果 EF1，中途仍可能長久失衡。於是論文改看 **prefix-wise EF1**：每分完一件，當下的分配都得合乎 EF1。

PriorityNet 以 Proximal Policy Optimization（PPO）訓練策略，再添一道 prospective EF1 action masking。系統先把下一步可能破壞 EF1 的選擇擋在門外，再讓模型在餘下的公平動作裡，尋 NSW 較高的分配。

公平於是不再是模型「學得像不像」的事，而是直接刻進可行的動作裡；學習只管在公平的選項中，挑一個較好的。

### 實驗結果

論文在離線完整資訊與隨機順序線上兩種情境，各測 3,000 個實例，涵蓋 2–20 位參與者、5–100 件物品。[^9]

| 情境 | 平均 normalized NSW | 比較基準 | Win-minus-loss |
| --- | ---: | --- | ---: |
| 離線完整資訊 | 0.9911 | Offline LPT | +27.10% |
| 隨機順序線上 | 0.9701 | Least-valued-bundle rule | +17.87% |

Normalized NSW 是相對於可連續均分時理想上界的比值。Win-minus-loss 則是逐實例比較中勝率減去敗率，不是 NSW 增加的百分比。

PriorityNet 在離線整體福利上，與 LPT 相較到小數第四位仍相同；線上情境則由 0.9694 微升至 0.9701。較穩妥的說法是：PriorityNet 能保證每一步 EF1，並在測試的範圍內，把 NSW 維持在貼近理想上界之處。

## 五、紙上的問題，落在人間

同樣的題目，也見於許多地方：

- **課程名額**：學生偏好各異，每門課的座位有限。
- **工作與運算資源**：任務逐一到達，過程不能長久偏向某個人或某台機器。
- **公共物資**：醫療設備、共享空間與救援物資，多半不能任意切割。

數學模型不能替社會裁定誰更值得；它能做的是把話說清——這條規則保住了什麼，又犧牲了什麼，爭議究竟出在哪一個標準上。

## 六、數學上的公平，和人心中的公平一樣嗎？

且看一個例子。兩個人都覺得豪宅值 100、水桶值 1。Alice 拿了豪宅，Bob 拿了水桶。

Bob 當然羨慕 Alice。可 EF1 檢查時，拿走 Alice 唯一的豪宅，她的組合價值便成 0；Bob 的水桶值 1。差距如此之大，結果依然合乎 EF1。

EF1 只說羨慕可以歸因於一件不可分割的物品，並未說兩人過得一樣好。

Pareto optimality 也可能寬鬆得很。若 Alice 拿走全部物品，而她對每件都有正價值，那麼把任何一件讓給 Bob，都會使 Alice 變差。於是「一人獨得」竟也可能 Pareto optimal——但這並不意味著結果平等，或容易被人接受。

舉這些例子，不是要否定數學的標準，而是提醒：每個定義，只照亮公平的一角。人還在意的，是需求、是產權、是程序是否透明，也是不平等會不會日積月累。

這也是本站先請讀者憑直覺判斷，再揭示 EF1、EFX 與 NSW 的緣故。公式不是最後的裁判，而是一面鏡子，讓人照見自己的公平直覺究竟在乎什麼。

## 結語

切得開的糕，教我們設計漂亮的程序；切不開的物，逼我們接受近似公平；NSW 在效率與均衡之間立起一把可計算的尺；PriorityNet 則要分配的每一步都守住 EF1。

我們的論文畫下幾條界線：最佳 NSW 仍難尋，任意 EF1 已有基本的福利保證，物品越輕，這保證越貼近最佳值，而公平的限制，也能直接寫進學習系統的可行動作裡。

公平分配沒有唯一的公式。要緊的是把話說得誠實：我們選擇保護什麼，又甘願承擔哪些代價。

## 閱讀完整論文

_EF1-Constrained Nash Social Welfare with Identical Additive Valuations: Complexity, Guarantees, and Experiments_

作者：Zih-Sian Yang、Yi-Hao Chen、Yu-Te Kuan、Cheng-Jui Wu、Chuang-Chieh Lin、Po-An Chen

- [閱讀 arXiv 摘要並下載全文](https://arxiv.org/abs/2609.03846v4)
- [閱讀 arXiv HTML 版本](https://arxiv.org/html/2609.03846v4)

## 參考資料

[^1]: Steinhaus, H. (1948). “The Problem of Fair Division.” _Econometrica_, 16(1), 101–104. <https://www.jstor.org/stable/1914289>

[^2]: Eisenberg, E., & Gale, D. (1959). “Consensus of Subjective Probabilities: The Pari-Mutuel Method.” _The Annals of Mathematical Statistics_, 30(1), 165–168. <https://doi.org/10.1214/aoms/1177706369>

[^3]: Lipton, R. J., Markakis, E., Mossel, E., & Saberi, A. (2004). “On Approximately Fair Allocations of Indivisible Goods.” _EC ’04_, 125–131. <https://doi.org/10.1145/988772.988792>

[^4]: Budish, E. (2011). “The Combinatorial Assignment Problem: Approximate Competitive Equilibrium from Equal Incomes.” _Journal of Political Economy_, 119(6), 1061–1103. <https://doi.org/10.1086/664613>

[^5]: Ashuri, A., Gkatzelis, V., & Sgouritsa, A. (2025). “EF2X Exists For Four Agents.” _arXiv:2412.00254v2_. <https://arxiv.org/abs/2412.00254v2>

[^6]: Nash, J. F. (1950). “The Bargaining Problem.” _Econometrica_, 18(2), 155–162. <https://doi.org/10.2307/1907266>

[^7]: Caragiannis, I., Kurokawa, D., Moulin, H., Procaccia, A. D., Shah, N., & Wang, J. (2019). “The Unreasonable Fairness of Maximum Nash Welfare.” _ACM Transactions on Economics and Computation_, 7(3), Article 12. <https://doi.org/10.1145/3355902>

[^8]: Lee, E. (2017). “APX-Hardness of Maximizing Nash Social Welfare with Indivisible Items.” _Information Processing Letters_, 122, 17–20. <https://doi.org/10.1016/j.ipl.2017.01.012>

[^9]: Yang, Z.-S., Chen, Y.-H., Kuan, Y.-T., Wu, C.-J., Lin, C.-C., & Chen, P.-A. (2026). “EF1-Constrained Nash Social Welfare with Identical Additive Valuations: Complexity, Guarantees, and Experiments.” _arXiv:2609.03846v4_. <https://arxiv.org/abs/2609.03846v4>
