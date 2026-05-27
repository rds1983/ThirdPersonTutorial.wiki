# Third Person Controller in MonoGame — Part I

## Introduction

In this series of tutorials, we will implement a simple Third Person Controller using MonoGame.

The series is designed for readers who are already familiar with the basics of MonoGame and 3D graphics.

For comfortable understanding of the material, it is recommended to have knowledge in the following areas:

- C#
- MonoGame
- Fundamentals of 3D geometry — matrices, vectors, transformations
- Understanding how the camera works in a 3D scene and what the `world`, `view`, and `projection` matrices are
- Basic 3D rendering in MonoGame (`BasicEffect`, `SkinnedEffect`)
- Skeletal animation (not required for the first part)

If you are not yet familiar with any of these topics, there are plenty of good resources available online. In particular, I recommend the famous Reimers Tutorials:

https://github.com/simondarksidej/XNAGameStudio/wiki/RiemersArchiveOverview

## DigitalRiseModel

Throughout this series, we will use my library:

https://github.com/rds1983/DigitalRiseModel

This is an attempt to create a more convenient API for working with 3D models in MonoGame.

The library allows you to:

- Create 3D primitives (cubes, spheres, capsules, etc.) directly in code
- Load models in `gltf/glb` formats
- Work with skeletal animation

## No Content Pipeline

It is also important to note that in this series we will not use the Content Pipeline.

I explained in detail why I prefer not to use the Content Pipeline here:

https://dev.to/rds1983/content-pipeline-in-monogame-why-i-dont-use-it-4f8n

Instead, we will use another library of mine:

https://github.com/rds1983/XNAssets

It allows loading assets directly in their raw form.

## Part I

In the first part, the hero will be represented as a capsule. We will implement rendering, movement, and jumping.

The final result will look like this:



In the following parts, we will replace the capsule with a full character model and add animations.

# Tutorial

## Project Setup

Create a new MonoGame project for any platform (for example, `DesktopGL`).

Then add the following NuGet package:

https://www.nuget.org/packages/DigitalRiseModel.MonoGame/

It will automatically pull in `XNAssets` as well.

Download this archive:

https://github.com/rds1983/ThirdPersonTutorial/raw/refs/heads/master/Step1-Capsule/Assets.zip

Unzip it (it contains only one file `checker.dds`) into the project folder and add the following code to your `.csproj` file:

```xml
<ItemGroup>
  <None Update="Assets\**\*.*">
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
  </None>
</ItemGroup>