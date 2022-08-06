Welcome to the GPisMap wiki!

# Basics

Update functions

$$
\begin{aligned}
\bar{f}_{*} &=\mathbf{k}_{*}^{\top}\left(K+K_{x}\right)^{-1} \mathbf{y} \\
\mathbb{V}\left[f_{*}\right] &=k\left(\mathbf{x}_{*}, \mathbf{x}_{*}\right)-\mathbf{k}_{*}^{\top}\left(K+K_{x}\right)^{-1} \mathbf{k}_{*} .
\end{aligned} \\
\begin{aligned}
\boldsymbol{x}_{k}^{2+} &=\frac{\tilde{\sigma}_{x_{k}}^{2} \boldsymbol{x}_{k}^{-}+\sigma_{x_{k}}^{2-} \tilde{\boldsymbol{x}}_{k}}{\tilde{\sigma}_{x_{k}}^{2}+\sigma_{x_{k}}^{2-}} \\
\left(\sigma_{x_{k}}^{2+}\right)^{-1} &=\left(\tilde{\sigma}_{x_{k}}^{2}\right)^{-1}+\left(\sigma_{x_{k}}^{2-}\right)^{-1}
\end{aligned} 
$$

# Overall Pipelines

## Measurement regression

## Update old map

## Insert new points

## Update tree

# Q&As

Q: How to find the corresponding points between two frames?

A: Search from 4d-tree. 

Q: How is the surface is represented?

A: SDF, something like implicit surface. 

Q: What is the difference between this approach with other GPIS approaches?

A: Online Update. Using trees to match points. 

Q: What is the difference between the SDF and the implicit surface representation?

A: SDF needs distance to the surface, while IS only needs boolean values. 

