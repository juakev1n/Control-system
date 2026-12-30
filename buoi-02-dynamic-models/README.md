# Buổi 2 — Chương 2: Mô Hình Động Học (Dynamic Models)

> Bản tổng hợp gọn đẹp đi kèm tài liệu PDF: [`Buoi_02_Dynamic_Models_On_Tap.pdf`](./Buoi_02_Dynamic_Models_On_Tap.pdf) (6 trang A4, đầy đủ sơ đồ kỹ thuật & lời giải chi tiết).

---

## 1. Tổng quan & Quy ước ký hiệu

- **Sơ đồ khối vòng kín:** `ref` $\to$ bộ tổng $(+ / -) \to e \to$ `Controller` $\to u \to$ `Plant` (`Actuator A` $\to$ `Process` chịu nhiễu `dist`) $\to y$ (`out`), hồi tiếp qua `Sensor` (chịu `noise`).
- **AE vs DE:**
  - Phương trình đại số (**AE**): không có đạo hàm theo thời gian $t$ (vd: $x^2 + x - 1 = 2$).
  - Phương trình vi phân (**DE**): có đạo hàm theo $t$, mô tả động học `Plant` từ $u$ ra $y$ (vd: $\dot{x} + x = u$).
- **Quy ước ký hiệu theo bài giảng:**
  - $\dot{x} = \dfrac{dx}{dt}$, $\ddot{x} = \dfrac{d^2x}{dt^2}$, $y^{(n)} = \dfrac{d^n y}{dt^n}$.
  - $u$: input (đầu vào), $y$: output (đầu ra), $\underline{x}$: vector cột, $I = ml^2$: mô-men quán tính.
- **Quy trình 3 bước:** (1) Viết định luật vật lý (Newton II / KVL–KCL) $\to$ (2) Thay $u, y$ và các biến trung gian theo $y, \dot{y}, \ddot{y}$ $\to$ (3) Gom $y$ và đạo hàm sang vế trái, $u$ sang vế phải.

---

## 2.1. Hệ cơ học (Mechanical Systems)

| Hệ thống | Input $u$ / Output $y$ | Phương trình cuối | Bậc | Tính chất |
| :--- | :--- | :--- | :--- | :--- |
| **a) Cruise Control** | $u = F$, $y = v$ | $m\dot{y} + by = u$ | Bậc 1 | Tuyến tính |
| **b) Spring–Mass–Damper** | $u = F$, $y = x$ | $m\ddot{y} + b\dot{y} + ky = u$ | Bậc 2 | Tuyến tính |
| **c) Con lắc đơn (gốc)** | $u = T = F\cdot l$, $y = \theta$ | $ml^2\ddot{y} + mgl\sin y = u$ | Bậc 2 | **Phi tuyến** (do $\sin y$) |

**Tuyến tính hóa con lắc đơn góc nhỏ ($\theta < \dfrac{\pi}{11} \implies \sin\theta \approx \theta$), thả tự do ($u = 0$):**

$$ml^2\ddot{y} + mgly = 0 \implies \ddot{y} = -\frac{g}{l}y = -\omega_0^2 y, \quad \omega_0 = \sqrt{\frac{g}{l}}$$

Kiểm chứng nghiệm dao động điều hòa: $y = A\sin(\omega_0 t + \varphi) \implies \dot{y} = A\omega_0\cos(\omega_0 t + \varphi) \implies \ddot{y} = -\omega_0^2 y$.

---

## 2.2. Hệ điện & OP-AMP (Electric Systems)

### Phần tử điện lý tưởng
- **Điện trở $R$:** $u(t) = R i(t)$
- **Tụ điện $C$:** $u(t) = \dfrac{1}{C}\int_0^t i(\tau)\,d\tau \iff i(t) = C\dot{u}(t)$
- **Cuộn cảm $L$:** $u(t) = L\dfrac{di(t)}{dt}$
- **Ghép tổng trở:** $Z_{\text{series}} = Z_1 + Z_2$, $Z_{\text{parallel}} = \dfrac{Z_1 Z_2}{Z_1 + Z_2}$

### a) Mạch RC (Bậc 1 — Tuyến tính)
Từ KVL $u_{\text{in}} = Ri + u_{\text{out}}$ với $y = u_{\text{out}} = \dfrac{1}{C}\int_0^t i(\tau)\,d\tau \implies i = C\dot{y}$:

$$RC\dot{y} + y = u$$

### b) Mạch RLC nối tiếp (Bậc 2 — Tuyến tính)
Từ KVL $u = Ri + L\dfrac{di}{dt} + y$ với $y = u_C \implies i = C\dot{y},\; \dfrac{di}{dt} = C\ddot{y}$:

$$LC\ddot{y} + RC\dot{y} + y = u$$

- **Mạch dao động LC ($R = 0, u = 0$):**

$$LC\ddot{y} + y = 0 \iff \ddot{y} = -\frac{1}{LC}y = -\omega_0^2 y, \quad \omega_0 = \frac{1}{\sqrt{LC}}$$

> ⚠️ **Lưu ý đối chiếu bảng lớp:** Từ $LC\ddot{y} + y = 0$ chia cả hai vế cho $LC$ phải ra $-\dfrac{1}{LC}y$ (kiểm tra thứ nguyên: $[LC] = \text{s}^2 \implies [1/(LC)] = \text{s}^{-2}$). Nét phấn viết nhanh trên bảng dễ nhìn nhầm thành $-\dfrac{L}{C}y$.

### c) Mạch OP-AMP lý tưởng (Ideal OP-AMP)
3 điều kiện vàng: $R_i = \infty \implies i_N = 0$; $A \to \infty \implies v_- \approx v_+$ (đất ảo $v_- = v_+ = 0$ nếu chân $+$ nối đất); $R_o = 0 \implies v_o \approx v_1$.

- **Khuếch đại đảo 1 tầng:** $\dfrac{v_{\text{out}}}{v_{\text{in}}} = -\dfrac{R_2}{R_1}$ (tổng quát với tổng trở: $\dfrac{U_o}{U_i} = -\dfrac{Z_2}{Z_1}$).
- **Khuếch đại đảo 2 tầng nối tiếp:** $\dfrac{v_{\text{out2}}}{v_{\text{in}}} = \left(-\dfrac{R_2}{R_1}\right)\left(-\dfrac{R_4}{R_3}\right) = \dfrac{R_2 R_4}{R_1 R_3}$.
- **Mạch vi phân đảo ($C$ đầu vào, $R$ hồi tiếp):** $i_1 = C\dot{u} = i_2 = -\dfrac{y}{R} \implies y = -RC\dot{u}$.
  *(Mở rộng: đổi chỗ $R, C$ thành mạch tích phân đảo $RC\dot{y} = -u$.)*

---

## 3. Tính tuyến tính & PTVP tuyến tính bậc $n$

Một hàm $f(x)$ tuyến tính khi thỏa cả 2 điều kiện:
1. **Tính cộng:** $f(x_1 + x_2) = f(x_1) + f(x_2)$
2. **Tính đồng nhất:** $f(\alpha x) = \alpha f(x), \;\forall \alpha \in \mathbb{R}$

*(Mẹo nhanh: điều kiện cần là $f(0) = 0$; nếu $f(0) \neq 0$ loại ngay là phi tuyến.)*

| Hàm / Bài tập | Kết luận | Lý do ngắn gọn |
| :--- | :--- | :--- |
| $f(x) = 5x$ | **Linear** ✅ | Thỏa cả tính cộng và đồng nhất |
| $f(x) = \sin(x)$ | **Nonlinear** ❌ | $\sin(\frac{\pi}{2}+\frac{\pi}{6}) = \frac{\sqrt{3}}{2} \neq 1 + \frac{1}{2} = \frac{3}{2}$ |
| $g(\underline{x}) = \begin{bmatrix}1 & 2 \\ 0 & 2\end{bmatrix}\underline{x}$ | **Linear** ✅ | Nhân ma trận hằng với vector luôn tuyến tính |
| $h(x) = 5x + 1$ | **Nonlinear** ❌ | Bẫy: $h(0) = 1 \neq 0$ |
| $f(x) = \int_0^x t\,dt = \dfrac{x^2}{2}$ | **Nonlinear** ❌ | Bẫy cận trên: $f(\alpha x) = \alpha^2 f(x) \neq \alpha f(x)$ |

**PTVP tuyến tính hệ số hằng bậc $n$ tổng quát:**

$$y^{(n)} + a_{n-1}y^{(n-1)} + \dots + a_1\dot{y} + a_0 y = b_m u^{(m)} + b_{m-1}u^{(m-1)} + \dots + b_1\dot{u} + b_0 u$$

với $a_i, b_j$ là hằng số $\implies$ thỏa nguyên lý xếp chồng:
- $u = \alpha u_1 \implies y = \alpha y_1$
- $u = u_1 + u_2 \implies y = y_1 + y_2$

---

## 4. Tương đương Cơ – Điện

- **Bậc 1:** Cruise control ($m\dot{y} + by = u$) $\leftrightarrow$ Mạch RC ($RC\dot{y} + y = u$).
- **Bậc 2:** Spring–Mass–Damper ($m\ddot{y} + b\dot{y} + ky = u$) $\leftrightarrow$ Mạch RLC ($LC\ddot{y} + RC\dot{y} + y = u$), ứng với $m \leftrightarrow LC$, $b \leftrightarrow RC$, $k \leftrightarrow 1$.
- **Dao động tự do không cản:** Con lắc góc nhỏ ($\ddot{y} = -\frac{g}{l}y$) $\leftrightarrow$ Dao động LC ($\ddot{y} = -\frac{1}{LC}y$).

*(Xem thêm 5 câu tự luyện và đáp án trong file PDF ôn tập.)*
