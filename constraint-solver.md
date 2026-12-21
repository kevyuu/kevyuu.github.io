# Understanding Constraint Solver in Physics Engine

Kevin Yudi Utama · 17 January 2018 · Physics

> The Falton demo survived. The contact diagram and two animations are missing. [Archived source, 30 Nov 2023](https://web.archive.org/web/20231130134200/https://kevinyu.net/2018/01/17/understanding-constraint-solver-in-physics-engine/)

Out of various phases of the physics engine, Constraint Resolution was the hardest for me to understand personally. I need to read many different papers and articles to fully understand how constraint resolution works. Therefore, I decided to write this article to help me understand it more easily in the future if, for instance, I forget how this works.

This article will tackle this problem by giving an example, then make a general formula out of it. Now, let us delve into a pretty common scenario when two of our rigid bodies collide and penetrate each other as depicted below.

> Image missing from archive

From the scenario above we can formulate

$$
d=\bigl((\vec p_1+\vec r_1)-(\vec p_2+\vec r_2)\bigr)\cdot\vec n
$$

We do not want our rigid bodies to intersect each other, thus we construct a constraint where the penetration depth must be more than zero.

$$
C:\quad d\geq 0
$$

This is an inequality constraint. We can transform it to a simpler equality constraint by only solving it if two bodies are penetrating each other. If two rigid bodies don’t collide with each other, we don’t need any constraint resolution. So:

$$
\begin{aligned}\text{if }d\geq 0&,\ \text{then do nothing}\\\text{else if }d<0&,\ \text{solve }C:\ d=0\end{aligned}
$$

Next, we can solve this constraint by calculating $\Delta \vec{p}_1,\Delta \vec{p}_2,\Delta \vec{r}_1,\ \text{and }\Delta \vec{r}_2$ that cause the constraint above satisfied. This method is called the position-based method. This will satisfy the above constraint immediately in the current frame. But, in the next frame, the constraint will be violated again due to the velocity still not being corrected. This velocity will keep growing.

A much more modern and preferable method that is used in Box2d, Chipmunk, Bullet and my physics engine is called the impulse-based method. In this method, we derive a velocity constraint equation from the position constraint equation above.

$$
\dot C:\quad\dot d=0
$$

$$
\Rightarrow\quad\dot C:\quad \bigl(\vec v_1+w_1\times\vec r_1-\vec v_2-w_2\times\vec r_2\bigr)\cdot\vec n=0
$$

$$
\Rightarrow\quad\dot C:\quad \begin{bmatrix}\vec n^{\,T} & \lVert\vec r_1\times\vec n\rVert^{T} & -\vec n^{\,T} & -\lVert\vec r_2\times\vec n\rVert\end{bmatrix}\begin{bmatrix}\vec v_1\\w_1\\\vec v_2\\w_2\end{bmatrix}=0
$$

$$
\text{If}\quad J=\begin{bmatrix}\vec n^{\,T} & \lVert\vec r_1\times\vec n\rVert^{T} & -\vec n^{\,T} & -\lVert\vec r_2\times\vec n\rVert^{T}\end{bmatrix}
$$

$$
\text{and}\quad V=\begin{bmatrix}\vec v_1\\w_1\\\vec v_2\\w_2\end{bmatrix},\quad\text{then}
$$

$$
\dot C:\quad JV=0\qquad (1)
$$

$$
V=V_{\mathrm{prev}}+\Delta v
$$

$$
\Rightarrow\quad\dot C:\quad J(V_{\mathrm{prev}}+\Delta v)=0
$$

We are working in 2D so angular velocity and the cross result of two vectors are scalars.

Next, we need to find $\Delta V$ or impulse to satisfy the velocity constraint. This $\Delta V$ is caused by a force. We call this force ‘constraint force’. Constraint force only exerts a force on the direction of illegal movement in our case the penetration normal. We don’t want this force to do any work, contribute or restrict any motion of legal direction.

$$
F_{\mathrm{constraint}}=J^T\lambda
$$

$\lambda$ is a scalar, called Lagrangian multiplier. To understand why constraint force working on $J^{T}$ direction (remember J is a 12 by 1 matrix, so $J^{T}$ is a 1 by 12 matrix or a 12-dimensional vector), try to remember the equation for a three-dimensional plane.

$$
ax+by+cz=0
$$

$$
\text{If}\quad\vec n=\begin{bmatrix}a\\b\\c\end{bmatrix}\quad\text{and}\quad\vec v=\begin{bmatrix}x\\y\\z\end{bmatrix},\quad\text{then}
$$

$$
\vec n^{\,T}\vec v=0\qquad(2)
$$

We can draw similarity between equation(1) and equation(2), where $\vec{n}^{T}$ is similar to** J** and $\vec{v}$ is similar to** V.** Consequently, we can interpret equation(1) as a 12 dimensional plane, we can conclude that $J^{T}$ as the normal of this plane. If a point is outside a plane, the shortest distance from this point to the surface is the normal direction.

$$
\text{If}\quad V=\begin{bmatrix}\vec v_1\\w_1\\\vec v_2\\w_2\end{bmatrix},\qquad A=\begin{bmatrix}\vec a_1\\\alpha_1\\\vec a_2\\\alpha_2\end{bmatrix},
$$

$$
M=\begin{bmatrix}m_1&0&0&0&0&0\\0&m_1&0&0&0&0\\0&0&I_1&0&0&0\\0&0&0&m_2&0&0\\0&0&0&0&m_2&0\\0&0&0&0&0&I_2\end{bmatrix},
$$

$$
F=\begin{bmatrix}\vec f_1\\\tau_1\\\vec f_2\\\tau_2\end{bmatrix},\quad\text{then}
$$

$$
\begin{aligned}\Delta V&=At\\[4pt]\Rightarrow\quad\Delta V&=\frac{F}{M}\\[4pt]\Rightarrow\quad\Delta V&=\frac{J^T\lambda}{M}\\[4pt]\Rightarrow\quad\Delta V&=M^{-1}J^T\lambda\qquad(3)\end{aligned}
$$

$$
\text{Next we substitute this to previous equation}
$$

$$
J(V+\Delta V)=0
$$

$$
\Rightarrow\quad J(V+M^{-1}J^T\lambda)=0
$$

$$
\Rightarrow\quad\lambda=\frac{-(JV)}{JM^{-1}J^T}\qquad(4)
$$

After we calculate the Lagrangian multiplier, we have a way to get back the impulse from equation(3). Then, we can apply this impulse to each rigid body.

## Baumgarte Stabilization

Note that solving the velocity constraint doesn’t mean that we satisfy the position constraint. When we solve the velocity constraint, the position constraint is already violated. We call this violation position drift. What we achieve is stopping the two bodies from penetrating deeper (The penetration depth will stop growing). It might be fine for a slow-moving object as the positional drift is not visually noticeable, but it will be a problem as the object moving faster. The animation below demonstrates what happens when we solve the velocity constraint.

> Image missing from archive

_There is still penetration or positional drift after we solve the velocity constraint._

Thus, instead of purely solving the velocity constraint, we add a bias term to fix any violation that happens in the position constraint.

$$
\dot C:\quad J(V_{\mathrm{prev}}+\Delta V)+b\geq 0,\quad\text{where }b=\mathrm{bias}
$$

$$
\Rightarrow\quad \lambda=\frac{-(JV+b)}{JM^{-1}J^T}\qquad(5)
$$

So, what is the value of the bias? As mentioned before we need this bias to fix positional drift. So we want this bias to be in proportion to penetration depth.

$$
b=-\frac{\beta}{\Delta t}d
$$

This method is called Baumgarte Stabilization and $\beta$ is a baumgarte term. The right value for this term might differ for different scenarios. We need to tweak this value between 0 and 1 to find the right value that makes our simulation stable.

> Image missing from archive

## Sequential Impulse

If our world consists only of two rigid bodies and one contact constraint, the above method will work decently. But in most games, there are more than two rigid bodies. One body can collide and penetrate with two or more bodies. We need to satisfy all the contact constraint simultaneously. For a real-time application, solving all these constraints simultaneously is not feasible. Erin Catto proposes a practical solution, called sequential impulse. The idea here is similar to Project Gauss-Seidel. We calculate $\lambda$ and $\Delta V$ for each constraint one by one, from constraint one to constraint n(n = number of constraint). After we finish iterating through the constraints and calculate $\Delta V$, we repeat the process from constraint one to constraint n until the specified number of iteration. This algorithm will converge to the actual solution.The more we repeat the process, the more accurate the result will be. In Box2d, Erin Catto set ten as the default for the number of iteration.

Another thing to notice is that while we satisfy one constraint we might unintentionally satisfy another constraint. Say for example that we have two different contact constraint on the same rigid body.

$$
\text{Constraint that we need to solve:}
$$

$$
\begin{aligned}\dot C_1:\quad\dot d_1&\geq 0\\\dot C_2:\quad\dot d_2&\geq 0\end{aligned}
$$

$$
\text{Initially:}\quad\dot d_1<0\quad\text{and}\quad\dot d_2<0
$$

When we solve $\dot{C}_1$, we might incidentally make $\dot{d}_2 \geq 0$. Remember that equation(5), is a formula for $\dot{C}: \dot{d} = 0$ not $\dot{C}: \dot{d} \geq 0$. So we don’t need to apply it to $\dot{C}_2$ anymore. We can detect this by looking at the sign of $\lambda$. If the sign of $\lambda$ is negative, that means the constraint is already satisfied. If we use this negative lambda as an impulse, it means we pull it closer instead of pushing it apart. It is fine for individual $\lambda$ to be negative. But, we need to make sure the accumulation of $\lambda$ is not negative. In each iteration, we add the current lambda to *normalImpulseSum*. Then we clamp the *normalImpulseSum* between 0 and positive infinity. The actual Lagrangian multiplier that we will use to calculate the impulse is the difference between the new* normalImpulseSum* and the previous *normalImpulseSum*

$$
\sum\lambda\geq 0
$$

## Restitution

Okay, now we have successfully resolve contact penetration in our physics engine. But what about simulating objects that bounce when a collision happens. The property to bounce when a collision happens is called restitution. The coefficient of restitution, denoted $C_{r}$, is the ratio of the parting speed after the collision and the closing speed before the collision.

$$
C_r=\frac{V_{\mathrm{final}}}{V_{\mathrm{initial}}}
$$

$$
\Rightarrow\quad V_{\mathrm{final}}=C_r\times V_{\mathrm{initial}}
$$

The coefficient of restitution only affects the velocity along the normal direction. Therefore, we need to do the dot operation with the normal vector.

$$
V_{\mathrm{initial}}=(V_{1,\mathrm{initial}}-V_{2,\mathrm{initial}})\cdot\vec n
$$

$$
\Rightarrow\quad V_{\mathrm{initial}}=\bigl(\vec v_1+w_1\times\vec r_1-\vec v_2-w_2\times\vec r_2\bigr)\cdot\vec n
$$

Notice that in this specific case the $V_{\mathrm{initial}}$ is similar to **JV**. If we look back at our constraint above, we set $\dot{d}$ to zero because we assume that the object does not bounce back($C_{r}=0$).So, if $C_{r} \ne 0$, instead of 0, we can modify our constraint so the desired velocity is $V_{\mathrm{final}}$.

$$
\begin{aligned}\dot C:\quad JV+b&=V_{\mathrm{final}}\\\Rightarrow\quad\dot C:\quad JV+b-V_{\mathrm{final}}&=0\\\Rightarrow\quad\dot C:\quad JV+b-(C_r V_{\mathrm{initial}})&=0\\\Rightarrow\quad\dot C:\quad JV+b-(C_r JV)&=0\end{aligned}
$$

We can merge our old bias term with the restitution term to get a new bias value.

$$
\dot C:\quad JV+b_{\mathrm{new}}=0,\qquad\text{where}\quad b_{\mathrm{new}}=-\frac{\beta}{\Delta t}d-C_r JV
$$

Final Result:

[if lt IE 9]><script>document.createElement('video');</script><![endif]
[Video](assets/falton.mp4)

Final Code:

```cpp
// init constraint
// Calculate J(M^-1)(J^T). This term is constant so we can calculate this first
for (int i = 0; i < constraint->numContactPoint; i++)
{
    ftContactPointConstraint *pointConstraint = &constraint->pointConstraint[i];

    pointConstraint->r1 = manifold->contactPoints[i].r1 - (bodyA->transform.center + bodyA->centerOfMass);
    pointConstraint->r2 = manifold->contactPoints[i].r2 - (bodyB->transform.center + bodyB->centerOfMass);

    real kNormal = bodyA->inverseMass + bodyB->inverseMass;

    // Calculate r X normal
    real rnA = pointConstraint->r1.cross(constraint->normal);
    real rnB = pointConstraint->r2.cross(constraint->normal);

    // Calculate J(M^-1)(J^T).
    kNormal += (bodyA->inverseMoment * rnA * rnA + bodyB->inverseMoment * rnB * rnB);

    // Save inverse of J(M^-1)(J^T).
    pointConstraint->normalMass = 1 / kNormal;

    pointConstraint->positionBias = m_option.baumgarteCoef *

    manifold->penetrationDepth[i];

    ftVector2 vA = bodyA->velocity;
    ftVector2 vB = bodyB->velocity;
    real wA = bodyA->angularVelocity;
    real wB = bodyB->angularVelocity;
    ftVector2 dv = (vB + pointConstraint->r2.invCross(wB) - vA - pointConstraint->r1.invCross(wA));
    //Calculate JV
    real jnV = dv.dot(constraint->normal);
    pointConstraint->restitutionBias = -restitution * (jnV);

}

// solve constraint
while (numIteration > 0)
{

    for (int i = 0; i < m_constraintGroup.nConstraint; ++i) { 
        ftContactConstraint *constraint = &(m_constraintGroup.constraints[i]); int32 bodyIDA = constraint->bodyIDA;
        int32 bodyIDB = constraint->bodyIDB;
        ftVector2 normal = constraint->normal;
        ftVector2 tangent = normal.tangent();

        for (int j = 0; j < constraint->numContactPoint; ++j)
        {
            ftContactPointConstraint *pointConstraint = &(constraint->pointConstraint[j]);

            ftVector2 vA = m_constraintGroup.velocities[bodyIDA];
            ftVector2 vB = m_constraintGroup.velocities[bodyIDB];
            real wA = m_constraintGroup.angularVelocities[bodyIDA];
            real wB = m_constraintGroup.angularVelocities[bodyIDB];

            //Calculate JV. (jnV = JV, dv = derivative of d, JV = derivative(d) dot normal))
            ftVector2 dv = (vB + pointConstraint->r2.invCross(wB) - vA - pointConstraint->r1.invCross(wA));
            real jnV = dv.dot(normal);

            //Calculate Lambda ( lambda
            real nLambda = (-jnV + pointConstraint->positionBias / dt + pointConstraint->restitutionBias) *
            pointConstraint->normalMass;

            // Add lambda to normalImpulse and clamp
            real oldAccumI = pointConstraint->nIAcc;
            pointConstraint->nIAcc += nLambda;
            if (pointConstraint->nIAcc < 0) { 
                pointConstraint->nIAcc = 0;
            }
            // Find real lambda
            real I = pointConstraint->nIAcc - oldAccumI;

            // Calculate linear impulse
            ftVector2 nLinearI = normal * I;

            // Calculate angular impulse
            real rnA = pointConstraint->r1.cross(normal);
            real rnB = pointConstraint->r2.cross(normal);
            real nAngularIA = rnA * I;
            real nAngularIB = rnB * I;

            // Apply linear impulse
            m_constraintGroup.velocities[bodyIDA] -= constraint->invMassA * nLinearI;
            m_constraintGroup.velocities[bodyIDB] += constraint->invMassB * nLinearI;

            // Apply angular impulse
            m_constraintGroup.angularVelocities[bodyIDA] -= constraint->invMomentA * nAngularIA;
            m_constraintGroup.angularVelocities[bodyIDB] += constraint->invMomentB * nAngularIB;
        }
    }
    --numIteration;
}
```

## General Step to Solve Constraint

In this article, we have learned how to solve contact penetration by defining it as a constraint and solve it. But this framework is not only used to solve contact penetration. We can do many more cool things with constraints like for example implementing hinge joint, pulley, spring, etc.

So this is the step-by-step of constraint resolution:

1. Define the constraint in the form $\dot{C}: JV + b = 0$. **V **is always $\begin{bmatrix} \vec{v}_1 \\ w_1 \\ \vec{v}_2 \\ w_2\end{bmatrix}$ for every constraint. So we need to find **J **or the Jacobian Matrix for that specific constraint.
2. Decide the number of iteration for the sequential impulse.
3. Next find the Lagrangian multiplier by inserting velocity, mass, and the Jacobian Matrix into this equation:  
  
  
  
  $$
  \lambda=\frac{-(JV+b)}{JM^{-1}J^T}
  $$
4. Do step 3 for each constraint, and repeat the process as much as the number of iteration.
5. Clamp the Lagrangian multiplier if needed.

This marks the end of this article. Feel free to ask if something is still unclear. And please inform me if there are inaccuracies in my article. Thank you for reading.

NB: Box2d use sequential impulse, but does not use baumgarte stabilization anymore. It uses full NGS to resolve the position drift. Chipmunk still use baumgarte stabilization.

## Reference

1. [Allen Chou’s post on Constraint Resolution](http://allenchou.net/2013/12/game-physics-resolution-contact-constraints/)
2. [A Unified Framework for Rigid Body Dynamics](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.476.6683&rep=rep1&type=pdf)
3. [An Introduction to Physically Based Modeling: Constrained Dynamics](https://www.cs.cmu.edu/~baraff/pbm/constraints.pdf)
4. Erin Catto’s [Box2d](https://github.com/erincatto/Box2D) and [presentation](http://box2d.org/downloads/) on constraint resolution
