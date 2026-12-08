# Issue 03.02: BMW X2 Maximum Speed Estimation

Estimate whether the BMW X2 models can reach their advertised maximum speeds.

### 1. Given Parameters & Constants
- **Rolling resistance coefficient ($C_r$):** $0.01$
- **Drag coefficient ($C_D$):** $0.3$
- **Total mass ($m$):** $2180\text{ kg}$
- **Air density ($\rho$):** $1.225\text{ kg/m}^3$
- **Frontal area ($A$):** $2.37\text{ m}^2$ (BMW X2 F39: width $1.824\text{ m}$, height $1.526\text{ m}$)
- **Rolling resistance force ($F_R$):**
  $$F_R = C_r \cdot m \cdot g = 0.01 \times 2180 \times 9.81 = 213.86\text{ N}$$

---

### 2. Calculations

#### **BMW X2 xDrive 25d**
- **Max Engine Power:** $170\text{ kW}$
- **Advertised Top Speed:** $237\text{ km/h} = 65.83\text{ m/s}$
- **Aerodynamic Drag Force ($F_D$):**
  $$F_D = \frac{1}{2} (0.3)(1.225)(65.83)^2(2.37) = 1887.4\text{ N}$$
- **Required Power at Wheels ($P_{\text{req}}$):**
  $$P_{\text{req}} = (F_R + F_D) \cdot v = (213.86 + 1887.4) \times 65.83 = 138.3\text{ kW}$$

#### **BMW X2 sDrive 18i**
- **Max Engine Power:** $103\text{ kW}$
- **Advertised Top Speed:** $205\text{ km/h} = 56.94\text{ m/s}$
- **Aerodynamic Drag Force ($F_D$):**
  $$F_D = \frac{1}{2} (0.3)(1.225)(56.94)^2(2.37) = 1412.1\text{ N}$$
- **Required Power at Wheels ($P_{\text{req}}$):**
  $$P_{\text{req}} = (F_R + F_D) \cdot v = (213.86 + 1412.1) \times 56.94 = 92.6\text{ kW}$$

---

### 3. Conclusion
**Yes, both cars can reach their advertised maximum speeds.**
