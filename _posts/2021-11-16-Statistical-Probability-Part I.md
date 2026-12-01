---
layout: post
title: "Xác suất thống kê: Từ nền tảng lý thuyết đến ứng dụng trong Data Science và Research"
date: 23-12-2022
author: Nguyen Thanh Luan
categories:
  - Mathematics
---
## Lời mở đầu

Là một Data Scientist, đồng thời là một Researcher, tôi nhận thấy việc ôn tập và hệ thống hóa các kiến thức về xác suất thống kê là điều cần thiết để hỗ trợ quá trình làm việc, học tập và nghiên cứu.

Trong công việc, xác suất thống kê giúp tôi phân tích dữ liệu, đánh giá tần suất xuất hiện của các mẫu, tìm kiếm các quy luật (patterns), hình thành giả thuyết và kiểm định liệu những insight quan sát được có thực sự mang ý nghĩa thống kê trong các bài toán của doanh nghiệp hay không.

Tương tự, trong nghiên cứu, xác suất thống kê đóng vai trò nền tảng trong việc xây dựng các mô hình thống kê, mô phỏng các hiện tượng ngẫu nhiên, định lượng sự bất định (uncertainty), cũng như phát triển các phương pháp tối ưu dựa trên Gaussian Process, Bayesian Optimization và nhiều kỹ thuật khác.

Đây chính là động lực để tôi thực hiện bài viết này, với mục tiêu hệ thống hóa kiến thức cho bản thân, từ những khái niệm cơ bản đến các phương pháp hiện đại và ứng dụng thực tiễn.

## A. Tổng quan về xác suất thống kê

Xác suất thống kê là lĩnh vực nghiên cứu các hiện tượng ngẫu nhiên, từ việc mô tả sự bất định đến suy luận về các quy luật tiềm ẩn đằng sau dữ liệu quan sát được.

Hai thành phần chính của lĩnh vực này là lý thuyết xác suất (Probability Theory) và thống kê (Statistics).

### A.1. Lý thuyết xác suất (Probability Theory)

Lý thuyết xác suất nghiên cứu các mô hình toán học của hiện tượng ngẫu nhiên.

Khi biết mô hình sinh dữ liệu và các tham số của mô hình, lý thuyết xác suất cho phép tính toán khả năng xuất hiện của các kết quả.

Ví dụ:

- Xác suất xuất hiện mặt ngửa khi tung đồng xu.
- Xác suất một khách hàng thực hiện giao dịch.
- Xác suất một hệ thống xảy ra lỗi trong một khoảng thời gian.
- Xác suất giá trị dự đoán của mô hình nằm trong một khoảng nhất định.

Có thể biểu diễn hướng tiếp cận này như sau:

**Mô hình xác suất → Dữ liệu và kết quả có thể quan sát.**

### A.2. Thống kê (Statistics)

Thống kê nghiên cứu các phương pháp thu thập, mô tả, phân tích và suy luận từ dữ liệu.

Khác với lý thuyết xác suất, thống kê thường bắt đầu từ dữ liệu quan sát được để suy luận về mô hình hoặc quy luật sinh ra dữ liệu đó.

**Dữ liệu quan sát → Suy luận về mô hình và tổng thể.**

Thống kê được chia thành hai nhóm chính:

- **Thống kê mô tả (Descriptive Statistics):** mô tả các đặc điểm của dữ liệu.
- **Thống kê suy diễn (Inferential Statistics):** suy luận về tổng thể dựa trên dữ liệu mẫu.

### A.3. Các trường phái tiếp cận

#### A.3.1. Xác suất cổ điển (Classical Probability)

Xác suất cổ điển dựa trên giả định rằng không gian mẫu hữu hạn và tất cả các kết quả đều đồng khả năng.

Cách tiếp cận này thường xuất hiện trong các bài toán tổ hợp, xúc xắc, đồng xu và lá bài.

#### A.3.2. Lý thuyết xác suất hiện đại (Modern Probability Theory)

Lý thuyết xác suất hiện đại được xây dựng trên hệ tiên đề Kolmogorov và lý thuyết độ đo (Measure Theory).

Cách tiếp cận này cho phép mô hình hóa:

- Không gian mẫu vô hạn.
- Biến ngẫu nhiên liên tục.
- Các biến ngẫu nhiên phụ thuộc.
- Các quá trình ngẫu nhiên.
- Các hệ thống biến động theo thời gian.

#### A.3.3. Thống kê Frequentist

Trong trường phái Frequentist, tham số của mô hình được xem là các đại lượng cố định nhưng chưa biết.

Dữ liệu được xem là kết quả ngẫu nhiên của quá trình lấy mẫu.

Các phương pháp tiêu biểu:

- Maximum Likelihood Estimation.
- Confidence Interval.
- Hypothesis Testing.
- Regression Analysis.
- Analysis of Variance.

#### A.3.4. Thống kê Bayesian

Trong trường phái Bayesian, sự bất định về tham số được biểu diễn thông qua phân phối xác suất.

Khi có dữ liệu mới, phân phối xác suất của tham số được cập nhật dựa trên định lý Bayes.

Các phương pháp tiêu biểu:

- Bayesian Inference.
- Maximum A Posteriori.
- Bayesian Regression.
- Gaussian Process.
- Bayesian Optimization.

Lưu ý rằng xác suất cổ điển và xác suất hiện đại là các cách xây dựng lý thuyết xác suất, trong khi Frequentist và Bayesian là hai trường phái suy luận thống kê. Chúng không phải các cặp khái niệm tương đương.

---

## B. Nền tảng lý thuyết xác suất

### B.1. Định nghĩa xác suất cổ điển

Xác suất cổ điển được định nghĩa là tỷ lệ giữa số kết quả thuận lợi cho một biến cố và tổng số kết quả có thể xảy ra của một phép thử, với điều kiện tất cả các kết quả đều đồng khả năng.

$$
P(A) = \frac{n(A)}{n(\Omega)}
$$

Trong đó:

- $A$: biến cố đang xét.
- $n(A)$: số kết quả thuận lợi cho biến cố $A$.
- $\Omega$: không gian mẫu.
- $n(\Omega)$: tổng số kết quả có thể xảy ra.

Ví dụ, khi tung một con xúc xắc cân đối:

$$
\Omega = \{1,2,3,4,5,6\}
$$

Xác suất xuất hiện số chẵn:

$$
P(A) = \frac{3}{6} = \frac{1}{2}
$$

### B.2. Không gian mẫu và biến cố

#### Phép thử ngẫu nhiên (Random Experiment)

Phép thử có kết quả không thể được dự đoán chính xác trước khi thực hiện.

#### Không gian mẫu (Sample Space)

Tập hợp tất cả các kết quả có thể xảy ra của một phép thử.

Ký hiệu:

$$
\Omega
$$

#### Biến cố (Event)

Biến cố là một tập con đo được của không gian mẫu.

$$
A \subseteq \Omega
$$

Phân loại biến cố:

- Biến cố chắc chắn: $A = \Omega$.
- Biến cố không thể xảy ra: $A = \varnothing$.
- Biến cố đơn: chỉ gồm một kết quả.
- Biến cố phức: gồm nhiều kết quả.

### B.3. Hệ tiên đề Kolmogorov

Trong lý thuyết xác suất hiện đại, một không gian xác suất được biểu diễn dưới dạng:

$$
(\Omega, \mathcal{F}, P)
$$

Trong đó:

- $\Omega$: không gian mẫu.
- $\mathcal{F}$: sigma-algebra, tập hợp các biến cố đo được.
- $P$: độ đo xác suất.

Xác suất thỏa mãn ba tiên đề cơ bản.

#### Tiên đề 1: Tính không âm

$$
P(A) \geq 0
$$

#### Tiên đề 2: Tính chuẩn hóa

$$
P(\Omega) = 1
$$

#### Tiên đề 3: Tính cộng đếm được

Với một dãy các biến cố đôi một xung khắc:

$$
P\left(\bigcup_{i=1}^{\infty} A_i\right)
=
\sum_{i=1}^{\infty} P(A_i)
$$

Từ các tiên đề trên, có thể suy ra:

$$
0 \leq P(A) \leq 1
$$

$$
P(\varnothing) = 0
$$

$$
P(A^c) = 1 - P(A)
$$

### B.4. Các phép toán trên biến cố

#### Phép hợp (Union)

Biến cố ít nhất một trong hai biến cố $A$ hoặc $B$ xảy ra.

$$
A \cup B
=
\{\omega \in \Omega : \omega \in A
\text{ hoặc } \omega \in B\}
$$

#### Phép giao (Intersection)

Biến cố cả $A$ và $B$ cùng xảy ra.

$$
A \cap B
=
\{\omega \in \Omega : \omega \in A
\text{ và } \omega \in B\}
$$

#### Biến cố đối (Complement)

$$
A^c = \Omega \setminus A
$$

#### Biến cố xung khắc (Mutually Exclusive Events)

Hai biến cố không thể xảy ra đồng thời.

$$
A \cap B = \varnothing
$$

### B.5. Quy tắc cộng và nhân xác suất

#### Quy tắc cộng xác suất

Với hai biến cố bất kỳ:

$$
P(A \cup B)
=
P(A) + P(B) - P(A \cap B)
$$

Nếu hai biến cố xung khắc:

$$
P(A \cup B) = P(A) + P(B)
$$

#### Quy tắc nhân xác suất

$$
P(A \cap B)
=
P(A)P(B \mid A)
$$

Tổng quát cho nhiều biến cố, khi các xác suất có điều kiện được xác định:

$$
P\left(\bigcap_{i=1}^{n} A_i\right)
=
P(A_1)
\prod_{i=2}^{n}
P(A_i \mid A_1,\ldots,A_{i-1})
$$

Công thức này còn được gọi là Chain Rule of Probability.

### B.6. Xác suất có điều kiện (Conditional Probability)

Xác suất của biến cố $B$ khi đã biết biến cố $A$ xảy ra:

$$
P(B \mid A)
=
\frac{P(A \cap B)}{P(A)}
$$

Với điều kiện:

$$
P(A) > 0
$$

Ứng dụng:

- Xác suất khách hàng mua sản phẩm sau khi xem quảng cáo.
- Xác suất giao dịch gian lận khi xuất hiện một số đặc trưng bất thường.
- Xác suất một đối tượng thuộc một lớp khi biết các features của đối tượng.

Trong bài toán classification:

$$
P(Y = y \mid X = x)
$$

Đây là xác suất có điều kiện mà nhiều mô hình phân loại hướng đến việc ước lượng.

### B.7. Biến cố độc lập (Independent Events)

Hai biến cố $A$ và $B$ độc lập nếu:

$$
P(A \cap B) = P(A)P(B)
$$

Nếu các mẫu số tương ứng khác 0, điều này tương đương với:

$$
P(B \mid A) = P(B)
$$

Hoặc:

$$
P(A \mid B) = P(A)
$$

Lưu ý:

- Độc lập không đồng nghĩa với xung khắc.
- Hai biến cố xung khắc có xác suất dương không thể độc lập.
- Độc lập từng đôi không nhất thiết dẫn đến độc lập đồng thời.

### B.8. Công thức xác suất toàn phần (Law of Total Probability)

Giả sử:

$$
\{A_1,A_2,\ldots,A_n\}
$$

Là một phân hoạch của không gian mẫu $\Omega$, với $P(A_i)>0$.

Khi đó:

$$
P(B)
=
\sum_{i=1}^{n}P(B \mid A_i)P(A_i)
$$

Công thức này cho phép tính xác suất của một biến cố thông qua nhiều trường hợp hoặc nhóm nguyên nhân khác nhau.

### B.9. Định lý Bayes (Bayes' Theorem)

$$
P(A \mid B)
=
\frac{P(B \mid A)P(A)}{P(B)}
$$

Với $P(B)>0$.

Trong trường hợp có nhiều biến cố tạo thành một phân hoạch:

$$
P(A_k \mid B)
=
\frac{P(B \mid A_k)P(A_k)}
{\sum_{i=1}^{n}P(B \mid A_i)P(A_i)}
$$

Trong đó:

- $P(A)$: Prior Probability.
- $P(B \mid A)$: Likelihood.
- $P(B)$: Evidence.
- $P(A \mid B)$: Posterior Probability.

Định lý Bayes cho phép cập nhật xác suất của một giả thuyết khi có thêm dữ liệu hoặc bằng chứng mới.

---

## C. Biến ngẫu nhiên và các đặc trưng thống kê

### C.1. Biến ngẫu nhiên (Random Variable)

Biến ngẫu nhiên là một hàm đo được ánh xạ kết quả của phép thử ngẫu nhiên thành một giá trị số.

$$
X:\Omega \rightarrow \mathbb{R}
$$

Biến ngẫu nhiên thường được chia thành:

- Biến ngẫu nhiên rời rạc (Discrete Random Variable).
- Biến ngẫu nhiên liên tục (Continuous Random Variable).

Ví dụ:

- Số lượng giao dịch trong một ngày: biến rời rạc.
- Thời gian phản hồi của API: thường được mô hình hóa bằng biến liên tục.
- Giá trị doanh thu: có thể được xấp xỉ bằng biến liên tục.

### C.2. PMF, PDF và CDF

#### Probability Mass Function (PMF)

Hàm khối xác suất của biến ngẫu nhiên rời rạc:

$$
p_X(x) = P(X=x)
$$

Thỏa mãn:

$$
\sum_x p_X(x) = 1
$$

#### Probability Density Function (PDF)

Hàm mật độ xác suất của biến ngẫu nhiên liên tục có mật độ:

$$
f_X(x) \geq 0
$$

$$
\int_{-\infty}^{+\infty} f_X(x)\,dx = 1
$$

Xác suất biến ngẫu nhiên nằm trong một khoảng:

$$
P(a \leq X \leq b)
=
\int_a^b f_X(x)\,dx
$$

Lưu ý: giá trị PDF tại một điểm không phải là xác suất tại điểm đó.

#### Cumulative Distribution Function (CDF)

Hàm phân phối tích lũy:

$$
F_X(x) = P(X \leq x)
$$

Với biến ngẫu nhiên liên tục có mật độ:

$$
F_X(x)
=
\int_{-\infty}^{x}f_X(t)\,dt
$$

### C.3. Kỳ vọng (Expectation)

Kỳ vọng biểu diễn giá trị trung bình theo lý thuyết của biến ngẫu nhiên.

Đối với biến rời rạc:

$$
E[X] = \sum_x xp_X(x)
$$

Đối với biến liên tục có mật độ:

$$
E[X]
=
\int_{-\infty}^{+\infty}xf_X(x)\,dx
$$

Tính chất tuyến tính:

$$
E[aX+bY+c]
=
aE[X]+bE[Y]+c
$$

Tính chất này không yêu cầu $X$ và $Y$ độc lập, miễn là các kỳ vọng tồn tại hữu hạn.

### C.4. Phương sai và độ lệch chuẩn

#### Phương sai (Variance)

Phương sai đo lường mức độ phân tán của biến ngẫu nhiên quanh kỳ vọng.

$$
\operatorname{Var}(X)
=
E[(X-E[X])^2]
$$

Công thức tương đương:

$$
\operatorname{Var}(X)
=
E[X^2]-E[X]^2
$$

#### Độ lệch chuẩn (Standard Deviation)

$$
\sigma_X
=
\sqrt{\operatorname{Var}(X)}
$$

#### Tính chất

$$
\operatorname{Var}(aX+b)
=
a^2\operatorname{Var}(X)
$$

$$
\operatorname{Var}(X+Y)
=
\operatorname{Var}(X)
+
\operatorname{Var}(Y)
+
2\operatorname{Cov}(X,Y)
$$

### C.5. Hiệp phương sai và hệ số tương quan

#### Hiệp phương sai (Covariance)

$$
\operatorname{Cov}(X,Y)
=
E[(X-E[X])(Y-E[Y])]
$$

- Covariance dương: hai biến có xu hướng biến động cùng chiều.
- Covariance âm: hai biến có xu hướng biến động ngược chiều.
- Covariance bằng 0: không có tương quan tuyến tính.

#### Hệ số tương quan Pearson

$$
\rho_{X,Y}
=
\frac{\operatorname{Cov}(X,Y)}
{\sigma_X\sigma_Y}
$$

Với $\sigma_X,\sigma_Y>0$:

$$
-1 \leq \rho_{X,Y} \leq 1
$$

Lưu ý:

- Correlation không đồng nghĩa với Causation.
- Không tương quan tuyến tính không đồng nghĩa với độc lập.
- Pearson Correlation chủ yếu đo lường quan hệ tuyến tính.

### C.6. Phân phối đồng thời, biên và có điều kiện

#### Joint Distribution

Mô tả phân phối đồng thời của nhiều biến ngẫu nhiên:

$$
p(x,y)
$$

#### Marginal Distribution

Phân phối biên được xác định bằng cách loại bỏ các biến không quan tâm.

Đối với biến liên tục:

$$
p(x)
=
\int p(x,y)\,dy
$$

Đối với biến rời rạc:

$$
p(x)
=
\sum_y p(x,y)
$$

#### Conditional Distribution

$$
p(y \mid x)
=
\frac{p(x,y)}{p(x)}
$$

Với $p(x)>0$.

Các khái niệm này là nền tảng của probabilistic modeling, Bayesian inference và generative models.

---

## D. Các phân phối xác suất

Phân phối xác suất mô tả cách các giá trị của một biến ngẫu nhiên xuất hiện cùng với xác suất hoặc mật độ xác suất tương ứng.

### D.1. Các phân phối xác suất rời rạc

#### D.1.1. Phân phối Bernoulli

Bernoulli mô hình hóa một phép thử chỉ có hai kết quả: thành công hoặc thất bại.

$$
X \sim \operatorname{Bernoulli}(p)
$$

Hàm khối xác suất:

$$
P(X=x)
=
p^x(1-p)^{1-x}
$$

Với $x \in \{0,1\}$ và $0 \leq p \leq 1$.

Kỳ vọng:

$$
E[X] = p
$$

Phương sai:

$$
\operatorname{Var}(X) = p(1-p)
$$

Ứng dụng:

- Binary Classification.
- Click-through Rate.
- Conversion Rate.
- Fraud Detection.
- A/B Testing.

#### D.1.2. Phân phối Binomial (Nhị thức)

Mô hình hóa số lần thành công trong $n$ phép thử Bernoulli độc lập có cùng xác suất thành công $p$.

$$
X \sim \operatorname{Binomial}(n,p)
$$

PMF:

$$
P(X=k)
=
\binom{n}{k}p^k(1-p)^{n-k}
$$

Với $k=0,1,\ldots,n$.

Kỳ vọng:

$$
E[X]=np
$$

Phương sai:

$$
\operatorname{Var}(X)=np(1-p)
$$

Ứng dụng:

- Số lượng khách hàng chuyển đổi.
- Số lượng mẫu được phân loại đúng.
- Số lượng sản phẩm lỗi trong một lô hàng.

#### D.1.3. Phân phối Geometric (Hình học)

Mô hình hóa số lần thử cần thực hiện cho đến khi xuất hiện thành công đầu tiên.

$$
X \sim \operatorname{Geometric}(p)
$$

PMF:

$$
P(X=k)
=
(1-p)^{k-1}p
$$

Với $k=1,2,\ldots$ và $0<p\leq1$.

Kỳ vọng:

$$
E[X]=\frac{1}{p}
$$

Phương sai:

$$
\operatorname{Var}(X)
=
\frac{1-p}{p^2}
$$

Ứng dụng:

- Số lần retry trước khi API request thành công.
- Số lần thử nghiệm trước khi đạt kết quả mong muốn.

#### D.1.4. Phân phối Poisson

Mô hình hóa số lượng sự kiện xuất hiện trong một khoảng thời gian hoặc không gian cố định.

$$
X \sim \operatorname{Poisson}(\lambda)
$$

PMF:

$$
P(X=k)
=
\frac{\lambda^ke^{-\lambda}}{k!}
$$

Với $k=0,1,2,\ldots$ và $\lambda>0$.

Kỳ vọng:

$$
E[X]=\lambda
$$

Phương sai:

$$
\operatorname{Var}(X)=\lambda
$$

Ứng dụng:

- Số lượng API requests trong một phút.
- Số lượng giao dịch trong một giờ.
- Số lượng lỗi hệ thống trong một ngày.
- Số lượng sự kiện bất thường.

Trong thực tế, cần kiểm tra các giả định của mô hình Poisson. Nếu dữ liệu có phương sai lớn hơn đáng kể so với kỳ vọng, có thể cân nhắc Negative Binomial Distribution.

#### D.1.5. Phân phối Categorical

Mô hình hóa một phép thử có nhiều hơn hai kết quả có thể xảy ra.

$$
X \sim \operatorname{Categorical}(p_1,\ldots,p_K)
$$

$$
P(X=k)=p_k
$$

Trong đó:

$$
\sum_{k=1}^{K}p_k=1
$$

Ứng dụng:

- Multi-class Classification.
- Phân loại nhóm khách hàng.
- Mô hình hóa token trong Language Models.

#### D.1.6. Phân phối Multinomial

Là sự tổng quát hóa của phân phối Binomial cho nhiều nhóm kết quả.

$$
(X_1,\ldots,X_K)
\sim
\operatorname{Multinomial}(n,\mathbf{p})
$$

$$
P(X_1=x_1,\ldots,X_K=x_K)
=
\frac{n!}{x_1!\cdots x_K!}
\prod_{k=1}^{K}p_k^{x_k}
$$

Với:

$$
\sum_{k=1}^{K}x_k=n
$$

Ứng dụng:

- Phân tích tần suất các nhóm dữ liệu.
- Natural Language Processing.
- Topic Modeling.

### D.2. Các phân phối xác suất liên tục

#### D.2.1. Phân phối Uniform (Đều)

Mọi khoảng có cùng độ dài nằm trong miền $[a,b]$ đều có cùng xác suất.

$$
X \sim U(a,b)
$$

PDF:

$$
f(x)=
\begin{cases}
\frac{1}{b-a}, & a\leq x\leq b\\
0, & \text{otherwise}
\end{cases}
$$

Với $a<b$.

Kỳ vọng:

$$
E[X]=\frac{a+b}{2}
$$

Phương sai:

$$
\operatorname{Var}(X)
=
\frac{(b-a)^2}{12}
$$

Ứng dụng:

- Random Sampling.
- Monte Carlo Simulation.
- Random Search.
- Khởi tạo tham số.

#### D.2.2. Phân phối Normal (Gaussian)

Phân phối chuẩn là một trong những phân phối quan trọng nhất trong xác suất thống kê.

$$
X \sim \mathcal{N}(\mu,\sigma^2)
$$

PDF:

$$
f(x)
=
\frac{1}{\sqrt{2\pi\sigma^2}}
\exp\left(
-\frac{(x-\mu)^2}{2\sigma^2}
\right)
$$

Trong đó:

- $\mu$: kỳ vọng.
- $\sigma^2$: phương sai.
- $\sigma$: độ lệch chuẩn.

Kỳ vọng và phương sai:

$$
E[X]=\mu
$$

$$
\operatorname{Var}(X)=\sigma^2
$$

Phân phối chuẩn tắc (Standard Normal Distribution):

$$
Z \sim \mathcal{N}(0,1)
$$

Chuẩn hóa biến ngẫu nhiên:

$$
Z=\frac{X-\mu}{\sigma}
$$

Quy tắc 68–95–99.7:

- Khoảng 68% dữ liệu nằm trong $\mu\pm\sigma$.
- Khoảng 95% dữ liệu nằm trong $\mu\pm2\sigma$.
- Khoảng 99.7% dữ liệu nằm trong $\mu\pm3\sigma$.

Ứng dụng:

- Gaussian Noise.
- Linear Regression.
- Gaussian Mixture Model.
- Gaussian Process.
- Anomaly Detection.
- Statistical Inference.

Không phải mọi dữ liệu thực tế đều tuân theo phân phối chuẩn. Cần đánh giá giả định phân phối trước khi áp dụng.

#### D.2.3. Phân phối Exponential (Mũ)

Mô hình hóa thời gian chờ giữa các sự kiện trong một quá trình Poisson thuần nhất.

$$
X \sim \operatorname{Exponential}(\lambda)
$$

PDF:

$$
f(x)=\lambda e^{-\lambda x}
$$

Với $x\geq0$ và $\lambda>0$.

CDF:

$$
F(x)=1-e^{-\lambda x}
$$

Kỳ vọng:

$$
E[X]=\frac{1}{\lambda}
$$

Phương sai:

$$
\operatorname{Var}(X)
=
\frac{1}{\lambda^2}
$$

Tính chất không nhớ (Memoryless Property):

$$
P(X>s+t \mid X>s)
=
P(X>t)
$$

Ứng dụng:

- Thời gian giữa hai sự kiện.
- Reliability Analysis.
- Queueing Theory.
- Survival Analysis với hazard rate không đổi.

#### D.2.4. Phân phối Gamma

Phân phối Gamma là sự tổng quát hóa của phân phối Exponential.

Sử dụng tham số shape-rate:

$$
X \sim \operatorname{Gamma}(\alpha,\beta)
$$

PDF:

$$
f(x)
=
\frac{\beta^\alpha}{\Gamma(\alpha)}
x^{\alpha-1}e^{-\beta x}
$$

Với $x>0$, $\alpha>0$ và $\beta>0$.

Kỳ vọng:

$$
E[X]=\frac{\alpha}{\beta}
$$

Phương sai:

$$
\operatorname{Var}(X)
=
\frac{\alpha}{\beta^2}
$$

Ứng dụng:

- Mô hình hóa thời gian chờ.
- Mô hình hóa dữ liệu dương và lệch phải.
- Bayesian Prior cho Poisson Rate.

#### D.2.5. Phân phối Beta

Phân phối Beta được định nghĩa trên khoảng $[0,1]$, phù hợp để mô hình hóa sự bất định của tỷ lệ và xác suất.

$$
X \sim \operatorname{Beta}(\alpha,\beta)
$$

PDF:

$$
f(x)
=
\frac{x^{\alpha-1}(1-x)^{\beta-1}}
{B(\alpha,\beta)}
$$

Với $0<x<1$ và $\alpha,\beta>0$.

Kỳ vọng:

$$
E[X]
=
\frac{\alpha}{\alpha+\beta}
$$

Phương sai:

$$
\operatorname{Var}(X)
=
\frac{\alpha\beta}
{(\alpha+\beta)^2(\alpha+\beta+1)}
$$

Ứng dụng:

- Bayesian A/B Testing.
- Conversion Rate Estimation.
- Multi-Armed Bandit.
- Bayesian Inference cho Bernoulli và Binomial.

#### D.2.6. Phân phối Student's t

Phân phối Student's t có dạng đối xứng tương tự phân phối chuẩn nhưng phần đuôi dày hơn.

$$
X \sim t_\nu
$$

Trong đó $\nu$ là số bậc tự do (Degrees of Freedom).

PDF:

$$
f(x)
=
\frac{
\Gamma\left(\frac{\nu+1}{2}\right)
}{
\sqrt{\nu\pi}
\Gamma\left(\frac{\nu}{2}\right)
}
\left(
1+\frac{x^2}{\nu}
\right)^{-\frac{\nu+1}{2}}
$$

Khi số bậc tự do tiến tới vô hạn:

$$
t_\nu \xrightarrow{d} \mathcal{N}(0,1)
$$

Ứng dụng:

- Student's t-test.
- Confidence Interval cho trung bình khi phương sai tổng thể chưa biết.
- Robust Statistical Modeling.
- Mô hình hóa dữ liệu có heavy tails.

#### D.2.7. Phân phối Chi-square

Nếu $Z_1,\ldots,Z_k$ là các biến ngẫu nhiên chuẩn tắc độc lập:

$$
Z_i \sim \mathcal{N}(0,1)
$$

Khi đó:

$$
X=\sum_{i=1}^{k}Z_i^2
\sim \chi_k^2
$$

Kỳ vọng:

$$
E[X]=k
$$

Phương sai:

$$
\operatorname{Var}(X)=2k
$$

Ứng dụng:

- Chi-square Test.
- Goodness-of-fit Test.
- Test of Independence.
- Ước lượng phương sai của tổng thể chuẩn.

#### D.2.8. Phân phối F

Cho hai biến ngẫu nhiên độc lập:

$$
U\sim\chi_{d_1}^2
$$

$$
V\sim\chi_{d_2}^2
$$

Khi đó:

$$
F=
\frac{U/d_1}{V/d_2}
\sim F(d_1,d_2)
$$

Ứng dụng:

- Analysis of Variance (ANOVA).
- F-test.
- So sánh phương sai.
- Kiểm định các mô hình hồi quy lồng nhau.

#### D.2.9. Phân phối Log-normal

Một biến ngẫu nhiên có phân phối Log-normal nếu logarithm của nó tuân theo phân phối chuẩn.

$$
\log X\sim\mathcal{N}(\mu,\sigma^2)
$$

Khi đó:

$$
X\sim\operatorname{LogNormal}(\mu,\sigma^2)
$$

Ứng dụng:

- Dữ liệu tài chính.
- Thu nhập.
- Response Time.
- Các hiện tượng tăng trưởng theo cơ chế nhân.

#### D.2.10. Phân phối Gaussian đa biến

Phân phối chuẩn đa biến là sự mở rộng của phân phối chuẩn sang không gian nhiều chiều.

$$
\mathbf{X}
\sim
\mathcal{N}(\boldsymbol{\mu},\boldsymbol{\Sigma})
$$

Trong đó:

- $\boldsymbol{\mu}$: vector kỳ vọng.
- $\boldsymbol{\Sigma}$: ma trận hiệp phương sai.

Với ma trận hiệp phương sai xác định dương, PDF được biểu diễn:

$$
p(\mathbf{x})
=
\frac{
\exp\left(
-\frac{1}{2}
(\mathbf{x}-\boldsymbol{\mu})^T
\boldsymbol{\Sigma}^{-1}
(\mathbf{x}-\boldsymbol{\mu})
\right)
}{
(2\pi)^{d/2}|\boldsymbol{\Sigma}|^{1/2}
}
$$

Ứng dụng:

- Gaussian Mixture Model.
- Gaussian Process.
- Multivariate Anomaly Detection.
- Probabilistic Modeling.

### D.3. Mối quan hệ giữa các phân phối

| Phân phối | Mối quan hệ |
|---|---|
| Bernoulli | Trường hợp đặc biệt của Binomial khi $n=1$ |
| Binomial | Tổng của các biến Bernoulli độc lập cùng tham số |
| Poisson | Giới hạn của Binomial khi $n\to\infty$, $p\to0$ và $np\to\lambda$ |
| Exponential | Thời gian giữa các sự kiện của quá trình Poisson thuần nhất |
| Gamma | Tổng của các biến Exponential độc lập cùng rate |
| Beta | Conjugate Prior của Bernoulli và Binomial |
| Chi-square | Tổng bình phương các biến chuẩn tắc độc lập |
| Student's t | Tỷ số giữa biến chuẩn tắc và căn của biến Chi-square đã chuẩn hóa, độc lập |
| F | Tỷ số của hai biến Chi-square độc lập đã chuẩn hóa |
| Log-normal | Hàm exponential của biến Gaussian |

---

## E. Các định lý xác suất nền tảng

### E.1. Luật số lớn (Law of Large Numbers)

Cho các biến ngẫu nhiên độc lập và cùng phân phối (i.i.d.):

$$
X_1,X_2,\ldots,X_n
$$

Có kỳ vọng hữu hạn:

$$
E[X_i]=\mu
$$

Khi kích thước mẫu tăng lên, trung bình mẫu hội tụ về kỳ vọng của tổng thể.

$$
\bar{X}_n
=
\frac{1}{n}\sum_{i=1}^{n}X_i
$$

Luật số lớn yếu:

$$
\bar{X}_n\xrightarrow{P}\mu
$$

Luật số lớn mạnh:

$$
\bar{X}_n\xrightarrow{a.s.}\mu
$$

Ý nghĩa:

- Tần suất thực nghiệm có thể hội tụ về xác suất lý thuyết.
- Trung bình mẫu trở thành một ước lượng nhất quán của kỳ vọng.
- Là nền tảng của Monte Carlo Simulation.

### E.2. Định lý giới hạn trung tâm (Central Limit Theorem)

Cho các biến ngẫu nhiên i.i.d. có kỳ vọng $\mu$ và phương sai hữu hạn, khác 0, $\sigma^2$.

Khi $n$ tiến tới vô hạn:

$$
\frac{\sqrt{n}(\bar{X}_n-\mu)}{\sigma}
\xrightarrow{d}
\mathcal{N}(0,1)
$$

Với kích thước mẫu đủ lớn, có thể xấp xỉ:

$$
\bar{X}_n
\approx
\mathcal{N}\left(
\mu,\frac{\sigma^2}{n}
\right)
$$

Ý nghĩa:

- Phân phối của trung bình mẫu có thể được xấp xỉ bằng phân phối chuẩn ngay cả khi dữ liệu gốc không tuân theo phân phối chuẩn.
- Là nền tảng của nhiều phương pháp ước lượng và kiểm định giả thuyết.
- Hỗ trợ xây dựng Confidence Interval.

Không tồn tại một ngưỡng kích thước mẫu cố định phù hợp cho mọi phân phối. Tốc độ hội tụ phụ thuộc vào đặc điểm của dữ liệu.

---

## F. Thống kê mô tả và thống kê suy diễn

### F.1. Tổng thể và mẫu

#### Population

Tổng thể là toàn bộ các đối tượng hoặc quan sát mà chúng ta quan tâm.

#### Sample

Mẫu là một tập hợp các quan sát được lấy từ tổng thể.

#### Parameter

Tham số mô tả đặc điểm của tổng thể.

Ví dụ:

$$
\mu,\sigma^2,p
$$

#### Statistic

Đại lượng được tính toán từ dữ liệu mẫu.

Ví dụ:

$$
\bar{x},s^2,\hat{p}
$$

Mục tiêu của thống kê suy diễn là sử dụng statistic để suy luận về parameter.

### F.2. Thống kê mô tả (Descriptive Statistics)

#### Trung bình mẫu

$$
\bar{x}
=
\frac{1}{n}\sum_{i=1}^{n}x_i
$$

#### Phương sai mẫu hiệu chỉnh

$$
s^2
=
\frac{1}{n-1}
\sum_{i=1}^{n}(x_i-\bar{x})^2
$$

#### Độ lệch chuẩn mẫu

$$
s=\sqrt{s^2}
$$

Các đặc trưng thống kê khác:

- Median: trung vị.
- Mode: giá trị xuất hiện nhiều nhất.
- Quantile: phân vị.
- Percentile: bách phân vị.
- Interquartile Range (IQR): khoảng tứ phân vị.
- Skewness: độ bất đối xứng.
- Kurtosis: đặc trưng liên quan đến độ nặng của phần đuôi phân phối.

Thống kê mô tả thường được sử dụng trong Exploratory Data Analysis (EDA).

### F.3. Ước lượng tham số (Parameter Estimation)

#### Point Estimation

Ước lượng tham số bằng một giá trị duy nhất:

$$
\hat{\theta}=T(X_1,\ldots,X_n)
$$

Các tiêu chí đánh giá estimator:

- Unbiasedness: tính không chệch.
- Consistency: tính nhất quán.
- Efficiency: tính hiệu quả.
- Mean Squared Error.

$$
\operatorname{Bias}(\hat{\theta})
=
E[\hat{\theta}]-\theta
$$

$$
\operatorname{MSE}(\hat{\theta})
=
\operatorname{Var}(\hat{\theta})
+
\operatorname{Bias}(\hat{\theta})^2
$$

#### Interval Estimation

Ước lượng tham số thông qua một khoảng giá trị thay vì một giá trị duy nhất.

### F.4. Maximum Likelihood Estimation (MLE)

MLE tìm bộ tham số làm cực đại likelihood của dữ liệu quan sát được.

$$
\hat{\theta}_{MLE}
=
\arg\max_\theta p(D\mid\theta)
$$

Với dữ liệu i.i.d.:

$$
L(\theta)
=
\prod_{i=1}^{n}p(x_i\mid\theta)
$$

Log-likelihood:

$$
\ell(\theta)
=
\sum_{i=1}^{n}\log p(x_i\mid\theta)
$$

Do logarithm là hàm đơn điệu tăng:

$$
\hat{\theta}_{MLE}
=
\arg\max_\theta \ell(\theta)
$$

MLE là nền tảng của nhiều thuật toán Machine Learning.

Ví dụ:

- Linear Regression với Gaussian Noise.
- Logistic Regression với Bernoulli Likelihood.
- Poisson Regression với Poisson Likelihood.

### F.5. Khoảng tin cậy (Confidence Interval)

Khi phương sai tổng thể đã biết, khoảng tin cậy cho kỳ vọng của tổng thể chuẩn, hoặc xấp xỉ với mẫu đủ lớn, được xác định:

$$
\bar{x}
\pm
z_{1-\alpha/2}
\frac{\sigma}{\sqrt{n}}
$$

Khi phương sai tổng thể chưa biết và dữ liệu là mẫu i.i.d. từ tổng thể chuẩn:

$$
\bar{x}
\pm
t_{1-\alpha/2,n-1}
\frac{s}{\sqrt{n}}
$$

Ý nghĩa của khoảng tin cậy 95%:

Nếu lặp lại quá trình lấy mẫu và xây dựng khoảng tin cậy nhiều lần theo cùng một phương pháp, khoảng 95% các khoảng được xây dựng sẽ chứa tham số thực sự của tổng thể, khi các giả định của phương pháp được thỏa mãn.

Không nên diễn giải rằng tham số cố định có xác suất 95% nằm trong một khoảng tin cậy Frequentist cụ thể đã quan sát được.

---

## G. Kiểm định giả thuyết thống kê

### G.1. Giả thuyết thống kê (Hypothesis Testing)

Kiểm định giả thuyết là phương pháp sử dụng dữ liệu mẫu để đánh giá bằng chứng chống lại một giả thuyết về tổng thể.

Hai giả thuyết cơ bản:

- $H_0$: Null Hypothesis — giả thuyết gốc.
- $H_1$: Alternative Hypothesis — giả thuyết thay thế.

Ví dụ, kiểm tra sự khác biệt về conversion rate giữa hai phiên bản sản phẩm:

$$
H_0:p_A=p_B
$$

$$
H_1:p_A\neq p_B
$$

Quy trình thực hiện:

1. Xác định câu hỏi nghiên cứu.
2. Xây dựng giả thuyết $H_0$ và $H_1$.
3. Xác định mức ý nghĩa $\alpha$.
4. Lựa chọn phương pháp kiểm định phù hợp.
5. Kiểm tra các giả định của phương pháp.
6. Tính test statistic và p-value.
7. Đưa ra kết luận.
8. Đánh giá ý nghĩa thực tiễn của kết quả.

### G.2. P-value và mức ý nghĩa

P-value là xác suất, dưới giả thuyết $H_0$ và các giả định của mô hình kiểm định, quan sát được test statistic có mức độ cực đoan ít nhất bằng giá trị đã quan sát.

Mức ý nghĩa:

$$
\alpha=0.05
$$

Quy tắc quyết định thông thường:

- Nếu $p\text{-value}\leq\alpha$: bác bỏ $H_0$.
- Nếu $p\text{-value}>\alpha$: chưa đủ bằng chứng để bác bỏ $H_0$.

Lưu ý:

- P-value không phải xác suất $H_0$ đúng.
- P-value nhỏ không đồng nghĩa với hiệu ứng lớn.
- Không bác bỏ $H_0$ không có nghĩa là chứng minh $H_0$ đúng.
- Statistical Significance không đồng nghĩa với Practical Significance.

### G.3. Sai lầm loại I và loại II

#### Type I Error

Bác bỏ $H_0$ khi $H_0$ thực sự đúng.

Xác suất sai lầm loại I được kiểm soát bởi mức ý nghĩa $\alpha$.

#### Type II Error

Không bác bỏ $H_0$ khi một giả thuyết thay thế cụ thể thực sự đúng.

$$
P(\text{Type II Error})=\beta
$$

| Quyết định | $H_0$ đúng | $H_0$ sai |
|---|---|---|
| Không bác bỏ $H_0$ | Quyết định đúng | Type II Error |
| Bác bỏ $H_0$ | Type I Error | Quyết định đúng |

### G.4. Statistical Power

Độ mạnh kiểm định là xác suất bác bỏ $H_0$ khi một giả thuyết thay thế cụ thể đúng.

$$
\operatorname{Power}=1-\beta
$$

Statistical Power phụ thuộc vào:

- Sample Size.
- Effect Size.
- Significance Level.
- Data Variability.
- Phương pháp kiểm định.

Power Analysis giúp xác định kích thước mẫu cần thiết trước khi thực hiện thí nghiệm.

### G.5. Các phương pháp kiểm định thống kê

| Phương pháp | Mục đích |
|---|---|
| Z-test | Kiểm định trung bình hoặc tỷ lệ trong các điều kiện phù hợp |
| One-sample t-test | So sánh trung bình mẫu với một giá trị |
| Independent t-test | So sánh trung bình hai nhóm độc lập |
| Welch's t-test | So sánh trung bình hai nhóm không giả định phương sai bằng nhau |
| Paired t-test | So sánh trung bình của các quan sát theo cặp |
| Chi-square Test | Kiểm định độ phù hợp hoặc tính độc lập của biến phân loại |
| ANOVA | So sánh trung bình giữa nhiều nhóm |
| F-test | Kiểm định phương sai hoặc mô hình hồi quy |
| Mann–Whitney U Test | So sánh phân phối hoặc xu hướng thứ hạng của hai nhóm độc lập |
| Wilcoxon Signed-rank Test | Kiểm định sự khác biệt theo cặp dưới các giả định phù hợp |
| Kruskal–Wallis Test | So sánh thứ hạng giữa nhiều nhóm độc lập |
| Kolmogorov–Smirnov Test | So sánh các hàm phân phối tích lũy |
| Shapiro–Wilk Test | Kiểm định giả định phân phối chuẩn |
| Fisher's Exact Test | Kiểm định liên hệ giữa các biến phân loại, thường dùng với bảng 2x2 |

Việc lựa chọn phương pháp kiểm định cần dựa trên:

- Kiểu dữ liệu.
- Mục tiêu nghiên cứu.
- Kích thước mẫu.
- Tính độc lập của các quan sát.
- Giả định về phân phối.
- Thiết kế thí nghiệm.

### G.6. Multiple Testing

Khi thực hiện nhiều kiểm định giả thuyết đồng thời, nguy cơ xuất hiện các kết quả dương tính giả sẽ tăng lên.

Ví dụ, với $m$ kiểm định độc lập, tất cả giả thuyết gốc đều đúng và mỗi kiểm định có xác suất sai lầm loại I bằng $\alpha$:

$$
P(\text{At least one false positive})
=
1-(1-\alpha)^m
$$

Nếu thực hiện 20 kiểm định với $\alpha=0.05$:

$$
1-0.95^{20}\approx0.642
$$

Các phương pháp hiệu chỉnh:

- Bonferroni Correction.
- Holm Correction.
- Benjamini–Hochberg Procedure.

Bonferroni kiểm soát Family-wise Error Rate bằng cách sử dụng ngưỡng:

$$
\alpha_{\text{adjusted}}
=
\frac{\alpha}{m}
$$

Benjamini–Hochberg hướng đến kiểm soát False Discovery Rate dưới các điều kiện phù hợp.

Đây là vấn đề đặc biệt quan trọng khi thực hiện Pattern Mining, Feature Selection và Exploratory Data Analysis trên dữ liệu có số chiều lớn.

### G.7. Effect Size

Effect Size đo lường độ lớn của hiệu ứng hoặc sự khác biệt giữa các nhóm.

Ví dụ, Cohen's d:

$$
d=
\frac{\bar{x}_1-\bar{x}_2}{s_{\text{pooled}}}
$$

Trong đó:

$$
s_{\text{pooled}}
=
\sqrt{
\frac{
(n_1-1)s_1^2+(n_2-1)s_2^2
}{
n_1+n_2-2
}
}
$$

Một kết quả nghiên cứu nên được đánh giá đồng thời dựa trên:

- P-value.
- Effect Size.
- Confidence Interval.
- Practical Significance.

---

## H. Thống kê Bayesian

### H.1. Prior, Likelihood và Posterior

Bayesian Statistics sử dụng phân phối xác suất để biểu diễn sự bất định về tham số.

$$
p(\theta\mid D)
=
\frac{
p(D\mid\theta)p(\theta)
}{
p(D)
}
$$

Trong đó:

- $p(\theta)$: Prior Distribution.
- $p(D\mid\theta)$: Likelihood.
- $p(D)$: Evidence hoặc Marginal Likelihood.
- $p(\theta\mid D)$: Posterior Distribution.

Có thể viết dưới dạng tỷ lệ:

$$
p(\theta\mid D)
\propto
p(D\mid\theta)p(\theta)
$$

Evidence đối với tham số liên tục:

$$
p(D)
=
\int p(D\mid\theta)p(\theta)\,d\theta
$$

### H.2. Maximum A Posteriori (MAP)

MAP tìm giá trị tham số làm cực đại posterior distribution.

$$
\hat{\theta}_{MAP}
=
\arg\max_\theta p(\theta\mid D)
$$

Tương đương:

$$
\hat{\theta}_{MAP}
=
\arg\max_\theta
\left[
\log p(D\mid\theta)
+
\log p(\theta)
\right]
$$

So sánh:

- MLE chỉ sử dụng likelihood của dữ liệu.
- MAP kết hợp likelihood với prior knowledge.
- Full Bayesian Inference quan tâm đến toàn bộ posterior distribution.

Trong Machine Learning, một số phương pháp regularization có thể được diễn giải dưới góc nhìn MAP:

- Gaussian Prior tương ứng với L2 Regularization.
- Laplace Prior tương ứng với L1 Regularization.

### H.3. Bayesian Inference

Ví dụ, cần ước lượng xác suất chuyển đổi $p$ của khách hàng.

Giả sử prior:

$$
p\sim\operatorname{Beta}(\alpha,\beta)
$$

Quan sát $k$ lượt chuyển đổi trong $n$ khách hàng:

$$
k\mid p\sim\operatorname{Binomial}(n,p)
$$

Posterior:

$$
p\mid D
\sim
\operatorname{Beta}
(\alpha+k,\beta+n-k)
$$

Đây là một ví dụ về Conjugate Prior.

#### Posterior Predictive Distribution

Phân phối dự đoán cho một quan sát mới:

$$
p(y_*\mid D)
=
\int
p(y_*\mid\theta)
p(\theta\mid D)
\,d\theta
$$

Cách tiếp cận này cho phép tích hợp sự bất định của tham số vào quá trình dự đoán.

#### Credible Interval

Bayesian Credible Interval biểu diễn một khoảng chứa một tỷ lệ xác suất posterior nhất định.

Ví dụ:

$$
P(a\leq\theta\leq b\mid D)=0.95
$$

Credible Interval và Confidence Interval có cách diễn giải khác nhau.

---

## I. Các phương pháp xác suất thống kê nâng cao

### I.1. Monte Carlo Simulation

Monte Carlo là nhóm phương pháp sử dụng lấy mẫu ngẫu nhiên để xấp xỉ các đại lượng khó tính toán trực tiếp.

Giả sử cần tính:

$$
I=E_{X\sim p(x)}[f(X)]
$$

Lấy $N$ mẫu độc lập từ phân phối $p(x)$:

$$
x_1,x_2,\ldots,x_N\sim p(x)
$$

Khi đó:

$$
\hat{I}
=
\frac{1}{N}
\sum_{i=1}^{N}f(x_i)
$$

Theo Luật số lớn, với các điều kiện phù hợp:

$$
\hat{I}\rightarrow I
$$

Nếu phương sai hữu hạn, sai số chuẩn Monte Carlo có tốc độ:

$$
O\left(\frac{1}{\sqrt{N}}\right)
$$

Ứng dụng:

- Numerical Integration.
- Risk Analysis.
- Uncertainty Estimation.
- Simulation-based Optimization.
- Bayesian Inference.

### I.2. Bootstrap

Bootstrap là phương pháp resampling nhằm xấp xỉ phân phối lấy mẫu của một statistic.

Quy trình Non-parametric Bootstrap:

1. Cho tập dữ liệu ban đầu có $n$ quan sát.
2. Lấy mẫu có hoàn lại $n$ quan sát từ tập dữ liệu.
3. Tính statistic trên mẫu bootstrap.
4. Lặp lại quá trình $B$ lần.
5. Sử dụng phân phối thực nghiệm để đánh giá sự bất định.

$$
\hat{\theta}^{*(1)},
\hat{\theta}^{*(2)},
\ldots,
\hat{\theta}^{*(B)}
$$

Ứng dụng:

- Confidence Interval.
- Standard Error Estimation.
- Đánh giá độ ổn định của mô hình.
- So sánh hiệu năng giữa các thuật toán.

Với dữ liệu phụ thuộc theo thời gian hoặc theo nhóm, cần sử dụng các phương pháp resampling phù hợp như Block Bootstrap hoặc Cluster Bootstrap.

### I.3. Markov Chain

Markov Chain là một quá trình ngẫu nhiên có tính chất Markov: phân phối của trạng thái tiếp theo chỉ phụ thuộc vào trạng thái hiện tại khi đã biết trạng thái đó.

$$
P(X_{t+1}\mid X_t,\ldots,X_0)
=
P(X_{t+1}\mid X_t)
$$

Ma trận chuyển trạng thái:

$$
P_{ij}
=
P(X_{t+1}=j\mid X_t=i)
$$

Với Markov Chain thuần nhất:

$$
\sum_jP_{ij}=1
$$

Phân phối dừng (Stationary Distribution):

$$
\boldsymbol{\pi}
=
\boldsymbol{\pi}P
$$

Ứng dụng:

- Sequential Modeling.
- Customer Journey Modeling.
- Reinforcement Learning.
- Markov Chain Monte Carlo.

### I.4. Markov Chain Monte Carlo (MCMC)

MCMC sử dụng Markov Chain để tạo ra các mẫu từ một phân phối mục tiêu khó lấy mẫu trực tiếp.

Trong Bayesian Inference, phân phối mục tiêu thường là:

$$
p(\theta\mid D)
$$

Các thuật toán phổ biến:

- Metropolis–Hastings.
- Gibbs Sampling.
- Hamiltonian Monte Carlo.
- No-U-Turn Sampler (NUTS).

MCMC cho phép xấp xỉ posterior expectation:

$$
E[g(\theta)\mid D]
\approx
\frac{1}{N}
\sum_{i=1}^{N}g(\theta_i)
$$

Cần đánh giá sự hội tụ và chất lượng lấy mẫu thông qua các chỉ số như:

- Trace Plot.
- Effective Sample Size.
- R-hat.
- Autocorrelation.

### I.5. Stochastic Process

Quá trình ngẫu nhiên là một tập hợp các biến ngẫu nhiên được đánh chỉ số theo thời gian hoặc không gian.

$$
\{X_t:t\in T\}
$$

Các quá trình ngẫu nhiên phổ biến:

- Bernoulli Process.
- Poisson Process.
- Markov Process.
- Brownian Motion.
- Gaussian Process.

Ứng dụng:

- Time Series Analysis.
- Financial Modeling.
- Queueing Theory.
- Spatial Modeling.
- Dynamic Systems.

### I.6. Gaussian Process (GP)

Gaussian Process là một quá trình ngẫu nhiên mà mọi tập hữu hạn các giá trị của quá trình đều có phân phối Gaussian đa biến.

Gaussian Process định nghĩa một phân phối trên không gian các hàm số.

$$
f(x)\sim\mathcal{GP}(m(x),k(x,x'))
$$

Trong đó:

#### Mean Function

$$
m(x)=E[f(x)]
$$

#### Covariance Function (Kernel)

$$
k(x,x')
=
\operatorname{Cov}(f(x),f(x'))
$$

Với một tập hữu hạn các điểm đầu vào:

$$
X=\{x_1,x_2,\ldots,x_n\}
$$

Ta có:

$$
\mathbf{f}
\sim
\mathcal{N}(\mathbf{m},K)
$$

Trong đó:

$$
K_{ij}=k(x_i,x_j)
$$

#### I.6.1. Các Kernel phổ biến

#### RBF Kernel

$$
k(x,x')
=
\sigma_f^2
\exp\left(
-\frac{\|x-x'\|^2}{2\ell^2}
\right)
$$

Trong đó:

- $\sigma_f^2$: signal variance.
- $\ell$: length scale.

#### Linear Kernel

$$
k(x,x')
=
\sigma_b^2+\sigma_v^2x^Tx'
$$

Các kernel khác:

- Matérn Kernel.
- Periodic Kernel.
- Rational Quadratic Kernel.

Kernel thể hiện các giả định về độ trơn, tính tuần hoàn và cấu trúc phụ thuộc của hàm số cần mô hình hóa.

#### I.6.2. Gaussian Process Regression

Giả sử mô hình quan sát:

$$
y=f(x)+\epsilon
$$

Với nhiễu Gaussian độc lập:

$$
\epsilon\sim\mathcal{N}(0,\sigma_n^2)
$$

Cho tập dữ liệu:

$$
D=\{X,\mathbf{y}\}
$$

Với giả định zero-mean prior, posterior predictive mean của hàm tiềm ẩn tại $X_*$:

$$
\boldsymbol{\mu}_*
=
K_{*X}
(K_{XX}+\sigma_n^2I)^{-1}
\mathbf{y}
$$

Posterior predictive covariance:

$$
\Sigma_*
=
K_{**}
-
K_{*X}
(K_{XX}+\sigma_n^2I)^{-1}
K_{X*}
$$

Nếu dự đoán quan sát mới có nhiễu, cần cộng thêm $\sigma_n^2I$ vào predictive covariance.

Gaussian Process không chỉ đưa ra giá trị dự đoán mà còn cung cấp thông tin về sự bất định của dự đoán.

Ứng dụng:

- Regression.
- Surrogate Modeling.
- Uncertainty Quantification.
- Spatial Prediction.
- Bayesian Optimization.
- Scientific Machine Learning.

Hạn chế của Exact Gaussian Process:

- Time Complexity: $O(n^3)$.
- Space Complexity: $O(n^2)$.

Với dữ liệu lớn, có thể sử dụng Sparse Gaussian Process, Inducing Points hoặc Variational Gaussian Process.

### I.7. Bayesian Optimization

Bayesian Optimization là phương pháp tối ưu hóa các hàm mục tiêu khó đánh giá, có chi phí tính toán cao hoặc không có biểu thức đạo hàm rõ ràng.

Bài toán:

$$
x^*
=
\arg\max_{x\in\mathcal{X}}f(x)
$$

Bayesian Optimization thường bao gồm hai thành phần chính:

- Surrogate Model: mô hình xấp xỉ hàm mục tiêu.
- Acquisition Function: hàm lựa chọn điểm cần đánh giá tiếp theo.

Gaussian Process là một trong những surrogate model phổ biến.

#### I.7.1. Exploration và Exploitation

- Exploration: khám phá các vùng có độ bất định cao.
- Exploitation: khai thác các vùng có giá trị dự đoán tốt.

Mục tiêu là cân bằng hai chiến lược để tìm nghiệm tốt với số lần đánh giá hàm mục tiêu hạn chế.

#### I.7.2. Upper Confidence Bound (UCB)

$$
a_{UCB}(x)
=
\mu(x)+\kappa\sigma(x)
$$

Trong đó:

- $\mu(x)$: giá trị dự đoán trung bình.
- $\sigma(x)$: độ bất định của dự đoán.
- $\kappa$: hệ số điều chỉnh exploration.

#### I.7.3. Expected Improvement (EI)

Đối với bài toán cực đại hóa:

$$
EI(x)
=
E[\max(f(x)-f_{\text{best}},0)]
$$

Với predictive distribution Gaussian và $\sigma(x)>0$:

$$
EI(x)
=
(\mu(x)-f_{\text{best}})\Phi(z)
+
\sigma(x)\phi(z)
$$

Trong đó:

$$
z=
\frac{\mu(x)-f_{\text{best}}}{\sigma(x)}
$$

- $\Phi(z)$: CDF của phân phối chuẩn tắc.
- $\phi(z)$: PDF của phân phối chuẩn tắc.

#### I.7.4. Quy trình Bayesian Optimization

1. Khởi tạo một số điểm đánh giá ban đầu.
2. Đánh giá hàm mục tiêu tại các điểm đó.
3. Huấn luyện surrogate model.
4. Tối ưu acquisition function.
5. Lựa chọn điểm đánh giá tiếp theo.
6. Đánh giá hàm mục tiêu tại điểm mới.
7. Cập nhật dữ liệu và surrogate model.
8. Lặp lại cho đến khi hết ngân sách hoặc đạt tiêu chí dừng.

Ứng dụng:

- Hyperparameter Optimization.
- Algorithm Configuration.
- Engineering Design Optimization.
- Simulation Optimization.
- Experimental Design.
- Black-box Optimization.

---

## J. Ứng dụng trong Data Science và Research

### J.1. Exploratory Data Analysis

Sử dụng xác suất thống kê để:

- Phân tích phân phối dữ liệu.
- Đánh giá tần suất xuất hiện của các mẫu.
- Phát hiện outliers.
- Phân tích correlation.
- Kiểm tra sự phụ thuộc giữa các features.
- Phát hiện Data Drift.

### J.2. Pattern Discovery và Insight Validation

Một pattern xuất hiện trong dữ liệu không nhất thiết phản ánh một quy luật thực sự của tổng thể.

Quy trình đề xuất:

1. Khám phá dữ liệu.
2. Phát hiện pattern.
3. Hình thành giả thuyết.
4. Xác định phương pháp kiểm định.
5. Kiểm định trên dữ liệu độc lập nếu có thể.
6. Đánh giá Effect Size và Confidence Interval.
7. Kiểm soát Multiple Testing.
8. Đánh giá ý nghĩa nghiệp vụ.

Cần phân biệt giữa Exploratory Analysis và Confirmatory Analysis để hạn chế Selection Bias và False Discovery.

### J.3. A/B Testing và Experimental Design

Xác suất thống kê hỗ trợ:

- Xây dựng giả thuyết.
- Xác định kích thước mẫu.
- Randomization.
- Đánh giá Conversion Rate.
- So sánh các nhóm thí nghiệm.
- Kiểm soát sai lầm thống kê.
- Đánh giá tác động của sản phẩm.

### J.4. Machine Learning

Nhiều mô hình Machine Learning có thể được xây dựng hoặc diễn giải dưới góc nhìn xác suất.

| Mô hình | Nền tảng xác suất thống kê |
|---|---|
| Linear Regression | Least Squares, Gaussian Likelihood |
| Logistic Regression | Bernoulli Likelihood |
| Softmax Regression | Categorical Likelihood |
| Naive Bayes | Bayes' Theorem, Conditional Independence |
| Gaussian Mixture Model | Gaussian Distribution, MLE, EM |
| Poisson Regression | Poisson Distribution |
| Gaussian Process | Multivariate Gaussian, Kernel |
| Bayesian Neural Network | Bayesian Inference |
| Variational Autoencoder | Latent Variable Model, Variational Inference |
| Diffusion Model | Stochastic Process, Gaussian Noise trong nhiều mô hình phổ biến |

Lưu ý: OLS không bắt buộc nhiễu phải có phân phối Gaussian để thực hiện ước lượng. Giả định Gaussian chủ yếu hỗ trợ diễn giải likelihood và một số kết quả suy luận thống kê chính xác trong mẫu hữu hạn.

### J.5. Model Evaluation và Benchmarking

Khi so sánh các mô hình hoặc thuật toán, không nên chỉ dựa trên một giá trị metric duy nhất.

Ví dụ:

$$
\operatorname{Accuracy}_A=0.92
$$

$$
\operatorname{Accuracy}_B=0.93
$$

Sự khác biệt 1% chưa đủ để kết luận mô hình B thực sự tốt hơn mô hình A.

Cần xem xét:

- Kích thước tập đánh giá.
- Confidence Interval của metric.
- Sự phụ thuộc giữa các kết quả dự đoán.
- Statistical Significance.
- Effect Size.
- Độ ổn định qua các random seeds.
- Độ ổn định trên các tập dữ liệu khác nhau.
- Chi phí tính toán và inference latency.

Một số phương pháp đánh giá:

- Paired Bootstrap.
- McNemar's Test.
- Permutation Test.
- Repeated Experiments.
- Cross-validation với phương pháp suy luận phù hợp.

### J.6. Uncertainty Quantification

Sự bất định trong Machine Learning thường được phân thành hai nhóm.

#### Aleatoric Uncertainty

Sự bất định nội tại của dữ liệu hoặc quá trình sinh dữ liệu.

Ví dụ:

- Measurement Noise.
- Label Noise.
- Randomness trong môi trường.

#### Epistemic Uncertainty

Sự bất định do thiếu kiến thức hoặc dữ liệu về mô hình.

Có thể giảm bớt bằng cách thu thập thêm dữ liệu phù hợp hoặc cải thiện mô hình.

Các phương pháp định lượng uncertainty:

- Bayesian Models.
- Gaussian Process.
- Deep Ensembles.
- Monte Carlo Dropout.
- Quantile Regression.
- Conformal Prediction.

### J.7. Statistical Monitoring

Ứng dụng xác suất thống kê trong giám sát các hệ thống Machine Learning sau triển khai:

- Data Quality Monitoring.
- Data Drift Detection.
- Concept Drift Detection.
- Model Performance Monitoring.
- Anomaly Detection.
- Statistical Process Control.

Các chỉ số và phương pháp thường gặp:

- Population Stability Index (PSI).
- Kolmogorov–Smirnov Statistic.
- Wasserstein Distance.
- KL Divergence.
- Jensen–Shannon Divergence.
- Control Charts.

Cần kết hợp kết quả kiểm định với độ lớn của drift, kích thước mẫu và tác động thực tế đến hệ thống.

### J.8. Research và Optimization

Trong nghiên cứu, xác suất thống kê hỗ trợ toàn bộ vòng đời phát triển thuật toán:

1. Problem Formulation.
2. Data Analysis.
3. Hypothesis Formulation.
4. Probabilistic Modeling.
5. Simulation.
6. Parameter Estimation.
7. Optimization.
8. Experimental Evaluation.
9. Statistical Validation.
10. Uncertainty Quantification.

Một kết quả nghiên cứu tốt không chỉ cần đạt hiệu năng cao mà còn cần có khả năng tái lập (Reproducibility), độ ổn định (Robustness) và bằng chứng thống kê phù hợp.

---

## K. Kết luận

Xác suất thống kê không chỉ là một lĩnh vực toán học nền tảng mà còn là một hệ thống tư duy giúp phân tích dữ liệu, mô hình hóa sự bất định và đưa ra quyết định trong điều kiện thông tin không hoàn hảo.

Đối với một Data Scientist, xác suất thống kê giúp chuyển đổi dữ liệu quan sát thành những insight có cơ sở, đánh giá chất lượng mô hình và kiểm chứng các giả thuyết nghiệp vụ.

Đối với một Researcher, xác suất thống kê cung cấp nền tảng để xây dựng mô hình, thiết kế thí nghiệm, mô phỏng các hiện tượng ngẫu nhiên, phát triển thuật toán và đánh giá độ tin cậy của kết quả nghiên cứu.

Có thể tổng quát hóa quá trình này như sau:

$$
\text{Data}
\rightarrow
\text{Hypothesis}
\rightarrow
\text{Modeling}
\rightarrow
\text{Inference}
\rightarrow
\text{Validation}
\rightarrow
\text{Decision}
$$

Việc nắm vững các kiến thức từ Probability Theory, Statistical Inference đến Bayesian Modeling, Stochastic Process và Gaussian Process không chỉ hỗ trợ giải quyết các bài toán hiện tại mà còn tạo nền tảng để tiếp cận các phương pháp Machine Learning và Optimization nâng cao.

Điều quan trọng không chỉ là biết cách áp dụng một công thức hay một phương pháp kiểm định, mà còn phải hiểu rõ các giả định, giới hạn và ý nghĩa của kết quả thu được.

---

## L. Tài liệu tham khảo

### Probability Theory và Mathematical Statistics

1. Sheldon Ross — A First Course in Probability.
2. Joseph K. Blitzstein, Jessica Hwang — Introduction to Probability.
3. Larry Wasserman — All of Statistics: A Concise Course in Statistical Inference.
4. George Casella, Roger L. Berger — Statistical Inference.

### Bayesian Statistics

5. Andrew Gelman et al. — Bayesian Data Analysis.
6. Richard McElreath — Statistical Rethinking.

### Machine Learning và Probabilistic Modeling

7. Christopher M. Bishop — Pattern Recognition and Machine Learning.
8. Kevin P. Murphy — Probabilistic Machine Learning: An Introduction.
9. Kevin P. Murphy — Probabilistic Machine Learning: Advanced Topics.

### Gaussian Process và Bayesian Optimization

10. Carl Edward Rasmussen, Christopher K. I. Williams — Gaussian Processes for Machine Learning.
11. Roman Garnett — Bayesian Optimization.

### Monte Carlo và Stochastic Process

12. Christian P. Robert, George Casella — Monte Carlo Statistical Methods.
13. Sheldon Ross — Introduction to Probability Models.
