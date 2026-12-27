---
title: "Reinforcement Learning for Combinatorial Optimization"
description: "Notes on Dimitri Bertsekas's RL course: dynamic programming, value approximation, and multi-agent rollout."
topic: Reinforcement learning
math: true
---

According to the course of reinforcement learning (RL) taught by Prof. Dimitri P. Bertsekas, we try to take some notes to further understand how to use RL to solve decision problems, especially the combination optimization problem and discrete problem.

## Reinforcement Learning Basis

System

$$
\begin{align}
x_{k+1}=f_k(x_k,u_k), ~~ k=0,1,\dots,N-1,
\end{align}
$$

where $$x_k$$: State, $$u_k$$: Control chosen from some set $$U_k(x_k)$$.

Given initial state $$x_0$$, minimize cost function $$\eqref{obj:22}$$ over control sequences $$\{u_0,\dots,u_{N-1}\}$$

$$
\begin{align}
J(x_0;u_0,\dots,u_{N-1})=g_N(x_N)+\sum_{k=0}^{N-1}g_k(x_k,u_k)
\label{obj:22}
\end{align}
$$

whose optimal cost function is

$$
\begin{align}
J^*(x_0)=\min_{\begin{aligned}u_k\in U_k(x_k), \\ k=0,\dots,N-1\end{aligned}} J(x_0;u_0,\dots,u_{N-1})
\end{align}
$$

#### Dynamic Programming Algorithm for Deterministic Problems

**Go backward** to compute the optimal costs $$J_k^*(x_k)$$ of the $$x_k$$-tail subproblems (**off-line training** - involves lots of computation)  

 Start with 

$$
\begin{align}
J_N^*(x_N)=g_N(x_N), \quad \forall x_N,
\end{align}
$$

and for $$k=N-1,\dots,0$$, let

$$
\begin{align}
J_k^* = \min_{u_k\in U_k(x_k)}\left[g_k(x_k, u_k) + J_{k+1}^*(f_k(x_k, u_k))\right], \quad \forall x_k.
\end{align}
$$

Then optimal cost $$J^*(x_0)$$ is obtained at the last step: $$J_0^*(x_0)=J^*(x_0)$$

**Go forward** to construct optimal control sequence $$\{u_0^*,\dots,u_{N-1}^*\}$$ (**on-line play**)

Start with

$$
\begin{align}
u_0^*\in \arg \min_{u_0\in U_0(u_0)} \left[g_0(x_0, u_0) + J_1^*(f_0(x_0, u_0))\right], \quad x_1^*=f_0(x_0, u_0^*)
\end{align}
$$

Sequentially, going forward, for $$k=1,2,\dots,N-1$$, set

$$
\begin{align}
u_k^*\in \arg \min_{u_k\in U_k(x_k^*)} \left[g_k(x_k^*, u_0) + J_{k+1}^*(f_k(x_k^*, u_0))\right], \quad x_{k+1}^*=f_k(x_k^*, u_k^*)
\end{align}
$$

#### Approximation in Policy Space

We replace $$J_k^*$$ with an approximation $$\tilde{J}_{k}$$ during on-line play.

$$
\begin{align}
\tilde{u}_0 \in \arg \min_{u_0\in U_0(u_0)} \left[g_0(x_0, u_0) + \tilde{J}_1(f_0(x_0, u_0))\right], \quad \tilde{x}_1=f_0(x_0, \tilde{u}_0)
\end{align}
$$

Sequentially, going forward, for $$k=1,2,\dots,N-1$$, set

$$
\begin{align}
\tilde{u}_k\in \arg \min_{u_k\in U_k(\tilde{x}_k)} \left[g_k(\tilde{x}_k, u_0) + \tilde{J}_{k+1}(f_k(\tilde{x}_k, u_0))\right], \quad \tilde{x}_{k+1}=f_k(\tilde{x}_k, \tilde{u}_k)
\end{align}
$$

How to compute $$\tilde{J}_{k+1}(x_{k+1})$$? This is one of the **principal issues** in RL.

- **Off-line problem approximation**: Use as $$\tilde{J}_{k+1}$$ the optimal cost function of a simpler problem, computed off-line by exact DP.
- **Parametric cost approximation**: Obatin $$\tilde{J}_{k+1}(x_{k+1})$$ from a parametric class of functions $$J(x_{k+1}, r)$$, where $$r$$ is a parameter, e.g., training using data and a NN.
- **Rollout with a heuristics**

**Note**: 1) the first method approximate the problem; 2) the second method approximate the problem and the search policy; 3) the third method approximate the search policy (seems safer).

#### Stochastic DP problem - Perfect State Observation (We Know $$X_k$$)

System $$x_{k+1}=f_k(x_k, u_k, w_k)$$ with random disturbance $$w_k$$ and Random Cost $$g_k(x_k, u_k, w_k)$$.

Cost function:

$$
\begin{align}
E\left\{ g_N(x_N) + \sum_{k=0}^{N-1}g_k(x_k, u_k, w_k) \right\}
\end{align}
$$

**Policies $$\pi=\{\mu_0, \dots, \mu_{N-1}\}$$, where $$\mu_k$$ is a "closed-loop control law" or "feedback policy" or a function of $$x_k$$. A "lookup table" for the control $$u_k=\mu_k(x_k)$$ to apply at $$x_k$$.** (The control sequence is not predetermined at $$x_0$$, we need to **Wait and See**)

Given initial state $$x_0$$, minimize cost function $$\eqref{obj:2}$$ over control sequences $$\{\mu_0,\dots,\mu_{N-1}\}$$

$$
\begin{align}
J_{\pi}(x_0;u_0,\dots,u_{N-1}) = E \left\{ g_N(x_N)+\sum_{k=0}^{N-1}g_k(x_k,\mu(x_k), w_k)\right\}
\label{obj:2}
\end{align}
$$

whose optimal cost function is **$$J^*(x_0)=\min_{\pi} J_{\pi}(x_0)$$** and optimal policy is **$$J_{\pi^*}(x_0)=J^*(x_0)$$**.

$$
\begin{align}
J^*(x_0)=\min_{\pi} J(x_0;u_0,\dots,u_{N-1})
\end{align}
$$

#### Linear Quadratic Problem is a starting point for:

- **Problem with safety/state constraints**
- **Problem with control constraints**
- **Unknown or changing system parameter**

![Approximations.png](https://s2.loli.net/2024/03/10/RBOCvYDESidATu7.png)

#### Multi-agent vs. Combination Optimization

Very interesting, we found that the action combinations of multi-agent problem can be reduced from $$n^m$$ to $$n \times m$$ by "unfolding" the control actions. where $$n$$: the number of actions an agent can select and $$m$$: the number of agent. As a result, the state space increases. (**Trading Off Control and State Complexity**)

![multi-agent.png](https://s2.loli.net/2024/03/11/GLpelskBZQvrhKA.png)
