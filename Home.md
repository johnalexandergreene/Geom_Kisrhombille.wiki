Welcome to the Geom_Kisrhombille wiki!

# KGrid
A KGrid is a component of Fleen geometry.<br>
It is a system of vertices in the plane.<br> 
It is based on a kisrhombille tesselation.<br>
#### This is a kisrhombille tesselation.

[[https://github.com/johnalexandergreene/Geom_Kisrhombille/blob/master/img/kisrhombilletesselation.png|alt=kisrhombilletesselation]]

A kisrhombille tesselation is a hexagon grid with each hexagon split up into 12 triangles.
The triangles are like this.

[[https://github.com/johnalexandergreene/Geom_Kisrhombille/blob/master/img/kistriangle.png|alt=kistriangle]]

The lengths of the sides are **1, √3, 2** ( aka *fish, goat and hawk*, respectively ).<br>
The angles are **π/2, π/3, π/6**.<br>
The number of connections at each vertex is **4, 6, 12**.

#### A KGrid addresses the kisrhombille tesselation vertices.

The black dots are the vertices.

[[https://github.com/johnalexandergreene/Geom_Kisrhombille/blob/master/img/kiswithhighlightedvertices.png|alt=kiswithhighlightedvertices]]

To address the vertices we first address the hexagons.<br>
To do that we use a 3-integer address :<br> 
** ( ant, bat, cat ) ** <br>

[[https://github.com/johnalexandergreene/Geom_Kisrhombille/blob/master/img/hexgridwithcoorsandarrows.png|alt=hexgridwithcoorsandarrows]]

In the kisrhombille tesselation each hexagon is like a clock face. 1 center vertex and 12 edge vertices. 13 vertices total. Let's call it a **hexclock**.

[[https://github.com/johnalexandergreene/Geom_Kisrhombille/blob/master/img/clock.png|alt=clock]]

We address 6 vertices within each hexclock.<br>
We do it using another integer-address : **dog**.<br>
We address the vertices in each hexclock in a way that does not interfere with its neighboring hexclocks.

[[https://github.com/johnalexandergreene/Geom_Kisrhombille/blob/master/img/kgriddetailedlocaladdresses.png|alt=kgriddetailedlocaladdresses]]

Therefor a vertex in the KGrid is addressed : **( ant, bat, cat, dog )**.<br>
**Ant, bat and cat** are any integer (tho some combinations of integer values are invalid).<br>
**Dog** is an integer in range [0,5].

[[https://github.com/johnalexandergreene/Geom_Kisrhombille/blob/master/img/kisgridcoors.png|alt=kisgridcoors]]

#### Definition of a KGrid in the plane.

A KGrid is defined with 4 objects.

**ORIGIN** A point on the plane. The location of KVertex(0,0,0,0).<br>
[[https://github.com/johnalexandergreene/Geom_Kisrhombille/blob/master/img/origin.png|alt=origin]]

**FORWARD** Aka *north*. A direction. A floating point value in range [0,2π].<br>
[[https://github.com/johnalexandergreene/Geom_Kisrhombille/blob/master/img/forward.png|alt=forward]]

**FISH** : The unit interval of the kisrhombille system. The shortest side in our unit triangle. The other sides are of length ** Fish x √3** and **Fish x 2**.

[[https://github.com/johnalexandergreene/Geom_Kisrhombille/blob/master/img/kistrianglefish.png|alt=kistrianglefish]]

**TWIST** : The direction in which we address vertices about the hexclock edge. The direction of positive index. Counterclockwise or clockwise.

[[https://github.com/johnalexandergreene/Geom_Kisrhombille/blob/master/img/kis%20twist%20mirror.png|alt=kis%20twist%20mirror]]

#### Advantages of KGrid geometry.

The geometry delivers much graphical power without getting too crazy complex in the implementation.

We have 6 axes. That's a lot of design freedom.

It's smooth scaling. That is to say we can describe the same form at arbitrary resolution, just like with squaregrid and trianglegrid. (TODO need an illustration here)  

Our angles and proportions are constrained. It makes for a unified graphic design. It looks good.

We can have equilateral triangles and rectanguloids in the same system, which is useful.
