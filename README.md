
# RUST-RL

**Robotic Reinforcement Learning under Unreliable Sensor Observations**

Official repository for the paper:

**When Does Multimodal Fusion Hurt? Performance Guarantees for Robotic Reinforcement Learning under Sensor Noise**

---

## 📢 News

- The research code will be made publicly available in a future release.
- The repository will be updated with theoretical implementations, numerical experiments, and robotic simulation environments.

## 📖 Overview

Multimodal reinforcement learning enables robotic agents to integrate diverse sensory observations for decision-making. However, incorporating unreliable sensory modalities may degrade policy performance, even when additional observations provide useful information.

This project investigates a fundamental question:

**Under what conditions does multimodal fusion improve or impair robotic decision-making?**

We establish a theoretical framework for reinforcement learning under noisy multimodal observations. By formulating multimodal fusion as a weighted state estimation problem, we analyze the impact of sensor noise, fusion weights, cross-modal noise correlation, and reliability estimation errors on policy performance.

The theoretical findings are examined through controlled numerical experiments and a lightweight two-dimensional robotic reaching simulation.

## ✨ Research Contributions

- **Performance Analysis:** Derive an explicit expression for the expected performance difference between unimodal and multimodal policies sharing the same feedback controller under linear dynamics and quadratic costs.

- **Critical Noise Threshold:** Characterize the noise threshold beyond which uniform multimodal fusion becomes detrimental to policy performance.

- **Optimal Fusion Weight:** Derive the optimal fusion weight for minimizing observation-induced performance degradation.

- **Cross-Modal Noise Correlation:** Investigate how correlated sensor noise influences multimodal fusion and policy performance.

- **Reliability Estimation:** Analyze the impact of imperfect sensor reliability estimation on fusion effectiveness.

- **Experimental Validation:** Examine the analytical predictions through controlled numerical experiments and two-dimensional robotic reaching simulations.

## 🔬 Research Framework

The proposed framework investigates the relationship between:

- Heterogeneous sensory noise
- Multimodal state estimation
- Weighted sensor fusion
- Feedback control
- Reinforcement learning policy performance

The analysis focuses on identifying when additional sensory information is beneficial and when unreliable modalities should be suppressed.

## 📂 Planned Repository Structure

```text
RUST-RL/
├── theory/                 # Theoretical analysis implementations
├── fusion/                 # Multimodal fusion methods
├── experiments/            # Controlled numerical experiments
├── simulation/             # 2D robotic reaching environment
├── visualization/          # Visualization and plotting scripts
├── configs/                # Experimental configurations
├── results/                # Experimental results
└── README.md
```

*The repository structure is preliminary and may change upon release.*

## 🚧 Code Availability

**The source code is not yet publicly available.**

The following materials are planned for release:

- Implementation of multimodal fusion methods
- Theoretical performance analysis scripts
- Numerical experiments under different sensor noise levels
- Fusion weight optimization
- Cross-modal noise correlation experiments
- Reliability estimation experiments
- Two-dimensional robotic reaching simulation
- Experimental configurations and visualization scripts

The code will be released upon completion of the implementation and documentation.

## 📄 Citation

If you find this work relevant to your research, please consider citing our paper.

```bibtex
@misc{rust_rl,
  title  = {When Does Multimodal Fusion Hurt? Performance Guarantees
            for Robotic Reinforcement Learning under Sensor Noise},
  note   = {Manuscript}
}
```

The citation information will be updated when the paper is publicly available.

## 📬 Contact

For questions regarding the research or implementation, please feel free to open an issue in this repository.

## 📝 License

The license will be specified upon the public release of the source code.
