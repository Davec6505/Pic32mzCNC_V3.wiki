# S‑Curve Motion Planning

The planner uses a **7‑phase S‑curve** profile for smooth, jerk‑limited motion.

---

## Why S‑Curves?
- Reduced vibration
- Better surface finish
- Lower mechanical stress
- Improved high‑speed stability

---

## 7‑Phase Profile
1. Jerk‑limited acceleration ramp‑up  
2. Constant jerk acceleration  
3. Jerk‑limited acceleration ramp‑down  
4. Constant velocity  
5. Jerk‑limited deceleration ramp‑up  
6. Constant jerk deceleration  
7. Jerk‑limited deceleration ramp‑down  

---

## Lookahead
- Multi‑segment analysis
- Junction deviation algorithm
- Ensures smooth transitions between moves

---

## More Detail
See **CNC_FIRMWARE_BOOK.md → S‑Curve Planning**.
