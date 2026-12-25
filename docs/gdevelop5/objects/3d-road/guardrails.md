---
title: Guardrail
---
# Guardrail

The **guardrail** object puts barriers along the sides of a [3D road](index.md): on bridges, in dangerous bends, or all around a race track. It follows the road automatically, including when you move the road later.

![Guardrails on both sides of a bridge](guardrail-bridge.jpg)

## Add guardrails

1. In the objects list, add a new object and choose **Guardrail** in the "New object from scratch" tab. Ready-to-use guardrails are available in metal, in wood, or striped for race tracks and road works.
1. If the scene has several roads, write the name of the one to follow in the **Road** property. Otherwise, the first road of the scene is used.
1. Put an instance in the scene. It doesn't have to be close to the road: the guardrail is always drawn along it.
1. Select the guardrail and choose the **Add guardrails** tool, then **drag along a side of the road** to paint where the guardrail is. **Erase guardrails** removes it in the same way.

A single guardrail object can have as many sections as you want, on both sides of the road.

If the guardrail is on the road or too far from it, change the **distance from the center of the road**: it should be a bit more than half the width of the road.

## Stop the cars

Add the [3D physics behavior](/gdevelop5/behaviors/physics3d) to the guardrail, with the "Static" type. Cars and characters then bump into it instead of falling from the bridge.
