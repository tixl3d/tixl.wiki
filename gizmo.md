## BoundingSphere

<img src="https://user-images.githubusercontent.com/56783893/176703721-c4200f63-870a-4ef1-b1fc-aa5eb0d622a8.png" width="20%">
<br>
<img src="https://user-images.githubusercontent.com/56783893/176707222-262cc1e4-e3f7-4901-8db0-a2a1222595c4.png" width="20%">

## GridPlaneGizmo

<img src="https://user-images.githubusercontent.com/56783893/176705627-f21bde78-7d47-41e8-8c05-8cc61cb86fb8.png" width="20%">
<br>
<img src="https://user-images.githubusercontent.com/56783893/176705847-f5ceae2f-5caf-42a4-89cc-0011300687dd.png" width="20%">

It simply displays the grid, as if it would when "grid view" was enabled (Refer to [`User Interafce`](https://github.com/still-scene/t3/wiki/user-interface)
for more info).

## Locator

<img src="https://user-images.githubusercontent.com/56783893/176706585-471fb134-489a-4f46-a5a8-06f5711da58c.png" width="20%">
<br>
<img src="https://user-images.githubusercontent.com/56783893/176707032-b882d735-d463-4911-b16f-05849c87efad.png" width="20%">

Here you can see one of the many use-cases of the locator.
We used the locator to drive the center of the cube 5 units on the X-axis.

<img src="https://user-images.githubusercontent.com/56783893/176709049-3d104c40-2bc0-47ca-8383-5d546b3476f2.png" width="70%">

## SphereGizmo

<img src="https://user-images.githubusercontent.com/56783893/176715962-f32cc648-ee4a-43c2-a16f-6e0ced00d0dc.png" width="20%">

Unlike the BoundingSphere, the SphereGizmo does not render as a mesh.

## VisibleGizmos

<img src="https://user-images.githubusercontent.com/56783893/176719800-33e53bdd-f604-458a-8f77-7c88b4e5061c.png" width="20%">

The VisibleGizmos does not render anything by itself.

But if you have a mesh and a gizmos connected, this operator will render both.
Here is the basic setup that we have discovered.

<img src="https://user-images.githubusercontent.com/56783893/176837215-c7314f52-2c20-4886-bc5d-7347c5873861.png" width="70%">

## VisualizePoints

<img src="https://user-images.githubusercontent.com/56783893/176749783-a91f4dc9-e5d8-41f4-9e16-9587fc80dc14.png" width="20%">

As the name says, this operator takes in points and displays them.

<img src="https://user-images.githubusercontent.com/56783893/176751627-0bbfdc69-c098-47d6-8ded-02428d1b38f7.png" width="70%">

Setting the `scale` value to 0 will hide the local point coordinates.

<img src="https://user-images.githubusercontent.com/56783893/176751950-9b618c2e-f33c-4b22-971f-19e9cc1ac3af.png" width="40%">







