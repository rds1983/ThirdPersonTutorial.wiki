## Introduction

In this series of tutorials, we will implement a simple Third Person Controller based on MonoGame.

This series is intended for readers already familiar with the basics of MonoGame and 3D graphics.

For comfortable understanding of the material, it is recommended to be familiar with the following topics:

- C#
- MonoGame
- Basics of 3D geometry — matrices, vectors, transformations
- Understanding how the camera works in a 3D scene and what `world`, `view`, and `projection` matrices are
- Basic 3D rendering in MonoGame (`BasicEffect`, `SkinnedEffect`)
- Skeletal animation (optional for the first part)

If you are not yet familiar with something from this list — there are plenty of good materials on the Internet. In particular, I recommend the famous Reimers Tutorials:

https://github.com/simondarksidej/XNAGameStudio/wiki/RiemersArchiveOverview

## DigitalRiseModel

Throughout this series, we will use my library:

https://github.com/rds1983/DigitalRiseModel

This is an attempt to create a more convenient API for working with 3D models in MonoGame.

The library allows:

- Creating 3D primitives (cubes, spheres, capsules, etc.) directly in code
- Loading models in `gltf/glb` formats
- Working with skeletal animation

## No Content Pipeline

It is also important to note that in this series we will not use the Content Pipeline.

Why I prefer not to use the Content Pipeline is described in detail here:

https://dev.to/rds1983/content-pipeline-in-monogame-why-i-dont-use-it-4f8n

Instead, we will use another library of mine:

https://github.com/rds1983/XNAssets

It allows loading assets directly in raw form.

## Part I

In the first part, the hero will be represented as a capsule. We will implement rendering, movement, and jumping.

The final result will look like this:

https://github.com/user-attachments/assets/1e2ff661-c444-4e37-a3e7-44ada9612a67

In the following parts, we will replace the capsule with a full-featured character model and add animations.

# Tutorial

## Creating a Project

Create a new MonoGame project for any platform (for example `DesktopGL`).

Then add the NuGet package:

https://www.nuget.org/packages/DigitalRiseModel.MonoGame/

It will automatically pull in `XNAssets` as well.

Download this archive:

https://github.com/rds1983/ThirdPersonTutorial/raw/refs/heads/master/Step1-Capsule/Assets.zip

Then unpack it (it contains only one file `checker.dds`) into your project folder and add the following code to `.csproj`:

```xml
<ItemGroup>
  <None Update="Assets\**\*.*">
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

This way, the assets of our project will always be copied to the Output Directory.

## Initialization and Content Loading

For simplicity, we will write all the code directly in our `Game` class.

First, let's add a constant that sets the standard height of the character:

```csharp
// Hero ground height
private const float DefaultY = 1;
```

Now let's declare the following fields:

```csharp
// Stock effect with directional lighting and texturing
private BasicEffect _basicEffect;

// Ground plane texture
private Texture2D _textureGround;

// Ground plane mesh
private DrMesh _meshGround;

// Capsule mesh for the player
private DrMesh _meshHero;

// Hero position in world space
private Vector3 _heroPosition;
```

`DrMesh` is a class from `DigitalRiseModel`. Essentially it is an analogue of the regular `ModelMesh` from MonoGame.

Now let's implement `LoadContent`:

```csharp
protected override void LoadContent()
{
	base.LoadContent();

	// Load ground texture
	var assetManager = AssetManager.CreateFileAssetManager(Path.Combine(AppContext.BaseDirectory, "Assets"));
	_textureGround = assetManager.LoadTexture2D(GraphicsDevice, "Textures/checker.dds");

	// Create ground and hero meshes
	_meshGround = MeshPrimitives.CreatePlaneMesh(GraphicsDevice, uScale: 50, vScale: 50, normalDirection: NormalDirection.UpY);
	_meshHero = MeshPrimitives.CreateCapsuleMesh(GraphicsDevice);

	// Set up rendering effect with lighting
	_basicEffect = new BasicEffect(GraphicsDevice) { LightingEnabled = true };
	_basicEffect.DirectionalLight0.Enabled = true;
	_basicEffect.DirectionalLight0.Direction = new Vector3(-1, -1, -1);
	_basicEffect.DirectionalLight0.DiffuseColor = Color.White.ToVector3();

	// Start hero at world center
	_heroPosition = new Vector3(0, DefaultY, 0);
}
```

Everything here is quite straightforward:

- load the ground texture
- create a ground mesh
- create a character capsule
- set up lighting
- set the starting position of the hero

## Helper Methods

Let's add a couple of utility methods: DrawMesh and ToMatrix

### DrawMesh

```csharp
/// <summary>Render a mesh with color and texture.</summary>
private void DrawMesh(DrMesh mesh, Matrix world, Color color, Texture2D texture)
{
	_basicEffect.DiffuseColor = color.ToVector3();
	_basicEffect.TextureEnabled = texture != null;
	_basicEffect.Texture = texture;
	_basicEffect.World = world;

	var device = GraphicsDevice;
	foreach (var part in mesh.MeshParts)
	{
		device.SetVertexBuffer(part.VertexBuffer);
		device.Indices = part.IndexBuffer;

		foreach (EffectPass pass in _basicEffect.CurrentTechnique.Passes)
		{
			pass.Apply();
			device.DrawIndexedPrimitives(PrimitiveType.TriangleList, 0, 0, part.PrimitiveCount);
		}
	}
}
```

This method draws a mesh with a given transformation matrix, color, and texture.

### ToMatrix

```csharp
/// <summary>Build transform matrix from position, scale, and rotation (TRS order).</summary>
private static Matrix ToMatrix(Vector3 position, Vector3 scale, float yaw, float pitch, float roll)
{
	var scaleTransform = Matrix.CreateScale(scale);
	var rotation = Matrix.CreateFromYawPitchRoll(MathHelper.ToRadians(yaw), MathHelper.ToRadians(pitch), MathHelper.ToRadians(roll));
	var translation = Matrix.CreateTranslation(position);

	return scaleTransform * rotation * translation;
}
```

This method assembles a standard transformation matrix.

It is important to understand the order of operations:

```text
Scale -> Rotate -> Translate
```

In MonoGame/XNA, matrices are multiplied left to right, so the object is first scaled, then rotated, and only then moved into the world.

---

## Hero, Camera Mount, and Camera

I warn you right away that this is the most complex section in the tutorial.

We want to get a classic third-person camera that:

- Always follows the character
- Allows rotating the character with the mouse horizontally
- Allows tilting the camera up and down (as in most modern games)

In other words, we want such a construction:

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/f5a43aed-bcfa-4191-b2fa-47f4a8a176a5" />

It consists of 3 objects:
- `Hero` (capsule) - the character
- `Camera Mount` — a rigid "tripod" attached to the character's head. At its very base there is a hinge that allows up-down rotation
- `Camera` - the camera itself, which is at the other end of the tripod. It is always rotated 180 degrees on the Y axis to look at the character's back.

When the character turns left-right — the entire tripod rotates with the camera. When we tilt the tripod — the camera tilts with it, but the character itself does not roll.

This entire construction is defined by three variables:

- The position of the `Hero` in the world (`Vector3 _heroPosition`)
- The angle of rotation of the hero around the Y axis (`float _heroYaw`)
- The angle of rotation of the `Camera Mount` around the X axis (`float _cameraMountPitch`)

We already set the first one. Now let's add the rest:

```csharp
// Hero body yaw rotation in degrees
private float _heroYaw;

// Camera mount pitch rotation in degrees
private float _cameraMountPitch;
```

The entire proposed construction is a hierarchy of transformations.

If we want to calculate the final transformation of the camera (and we do, in order to calculate the camera view matrix), we need to calculate the transformations of all objects in the chain.

## Computing the Transformation Hierarchy and Rendering the Scene

Let's declare camera constants:

```csharp
// Camera near clipping plane
private const float NearPlaneDistance = 0.1f;
// Camera far clipping plane
private const float FarPlaneDistance = 1000.0f;
// Camera field of view in degrees
private const float ViewAngle = 60.0f;
```

Now we can implement `Draw`, in which the entire transformation hierarchy will be calculated:

```csharp
protected override void Draw(GameTime gameTime)
{
	base.Draw(gameTime);

	var device = GraphicsDevice;
	device.Clear(Color.Black);

	// Set GPU states
	device.DepthStencilState = DepthStencilState.Default;
	device.RasterizerState = RasterizerState.CullCounterClockwise;
	device.BlendState = BlendState.AlphaBlend;
	device.SamplerStates[0] = SamplerState.LinearWrap;

	// Set projection
	var projection = Matrix.CreatePerspectiveFieldOfView(
		MathHelper.ToRadians(ViewAngle),
		device.Viewport.AspectRatio,
		NearPlaneDistance, FarPlaneDistance);
	_basicEffect.Projection = projection;

	// Build camera hierarchy: hero body -> camera mount (head) -> camera
	var heroTransform = ToMatrix(_heroPosition, Vector3.One, _heroYaw, 0, 0);

	var cameraMountOffset = new Vector3(0, 1f, 0); // Camera mount is on the head level - 1 unit above hero position
	var cameraMountTransform = ToMatrix(cameraMountOffset, Vector3.One, 0, _cameraMountPitch, 0) * heroTransform;

	var cameraOffset = new Vector3(0, 0, -5); // Camera is 5 units behind the mount
	var cameraTransform = ToMatrix(cameraOffset, Vector3.One, 180, 0, 0) * cameraMountTransform; // Rotate 180 degrees to look at the back of the hero

	_basicEffect.View = Matrix.Invert(cameraTransform);

	// Draw ground and hero
	DrawMesh(_meshGround, Matrix.CreateScale(200, 1, 200), Color.White, _textureGround);
	DrawMesh(_meshHero, heroTransform, Color.Green, null);
}
```

The camera transformation is calculated in stages.

First, the character's transformation `heroTransform` is calculated.

Then, on its basis, `cameraMountTransform` is calculated. It is offset by 1 on the Y axis (cameraMountOffset) to be at the head level.

After that, `cameraTransform` is calculated. It is offset by -5 on the Y axis and rotated 180 degrees to always look at the character's back from a distance.

## Why the View Matrix is Inverted

Consider this line:

```csharp
_basicEffect.View = Matrix.Invert(cameraTransform);
```

It is important to understand:

The `View Matrix` is not the transform of the camera.

Rather, it is a matrix that transforms the world relative to the camera.

In other words, the camera in 3D graphics actually "moves the world" around the observer.

Therefore, to obtain the `View Matrix`, it is necessary to invert the world transformation of the camera.

## Intermediate Result

If we run the game now, we will get the following picture:

<img width="1202" height="832" alt="image" src="https://github.com/user-attachments/assets/f7bf516d-3c23-4228-93bd-92dca832089e" />

Rendering is already working, but the camera remains stationary for now.

## Camera Movement

Let's add a constant that denotes mouse sensitivity:
```csharp
// Mouse look sensitivity multiplier
private const float MouseSensitivity = 0.2f;
```

Let's add a field to store the last state of the mouse:
```csharp
// Previous mouse state for delta calculation
private MouseState? _oldMouse = null;
```

Now let's add the following code to Update:
```csharp
protected override void Update(GameTime gameTime)
{
	base.Update(gameTime);

	// Handle mouse input for camera rotation
	var mouse = Mouse.GetState();

	if (_oldMouse != null)
	{
		// Rotate hero by mouse X delta
		var horizontalRotation = -(int)((mouse.X - _oldMouse.Value.X) * MouseSensitivity);
		_heroYaw += horizontalRotation;

		// Tilt camera by mouse Y delta
		var verticalRotation = -(int)((mouse.Y - _oldMouse.Value.Y) * MouseSensitivity);
		_cameraMountPitch += verticalRotation;

		// Clamp pitch to valid range (-20 to 70 degrees)
		_cameraMountPitch = MathHelper.Clamp(_cameraMountPitch, -20, 70);
	}

	_oldMouse = mouse;
}
```

The code itself is quite obvious. We change the previously set _heroYaw and _cameraMountPitch by the corresponding changes in the mouse coordinates (horizontal for _heroYaw and vertical for _cameraMountPitch).

Let's run the game and make sure the camera rotation works:

https://github.com/user-attachments/assets/83ca49c0-d689-4732-afe3-f7a32f4f65b5

## Character Movement
Let's add a constant that denotes the speed of movement:
```csharp
// Movement speed per frame
private const float MovementSpeed = 0.1f;
```

Now let's add code to Update that implements this movement when pressing WASD keys:
```csharp
// WASD movement
var velocity = Vector3.Zero;
var heroTransform = ToMatrix(_heroPosition, Vector3.One, _heroYaw, 0, 0);
var keyboard = Keyboard.GetState();

if (keyboard.IsKeyDown(Keys.W))
	velocity = heroTransform.Forward * -MovementSpeed;
else if (keyboard.IsKeyDown(Keys.S))
	velocity = heroTransform.Forward * MovementSpeed;
else if (keyboard.IsKeyDown(Keys.A))
	velocity = heroTransform.Right * MovementSpeed;
else if (keyboard.IsKeyDown(Keys.D))
	velocity = heroTransform.Right * -MovementSpeed;

_heroPosition += velocity;
```

Here we calculate the Hero's transformation matrix to get the Forward vector from it (needed for forward-backward movement) and Right (for left-right movement). Then we use these vectors to calculate the character's new position.

Let's run the game and make sure the character movement works:

https://github.com/user-attachments/assets/9a78096f-0cf8-4c99-91b5-c0a5ffa937ba

## Jumping
The last thing we will add is jumping.

Let's say right away that we want to preserve momentum during jumps. 

Let's start as usual by setting new constants:
```csharp
// Jump gravity acceleration per second
private const float Gravity = 12f;
// Jump initial velocity
private const float JumpForce = 10f;
```

As well as a couple of fields that define the jump state:
```csharp
// Jump state and physics
private DateTime? _jumpStarted;
private Vector3 _jumpMovement;
```

Finally, let's rewrite the above movement code like this:
```csharp
// Handle movement and jumping
if (_jumpStarted == null)
{
	// WASD movement
	var velocity = Vector3.Zero;
	var heroTransform = ToMatrix(_heroPosition, Vector3.One, _heroYaw, 0, 0);
	var keyboard = Keyboard.GetState();

	if (keyboard.IsKeyDown(Keys.W))
		velocity = heroTransform.Forward * -MovementSpeed;
	else if (keyboard.IsKeyDown(Keys.S))
		velocity = heroTransform.Forward * MovementSpeed;
	else if (keyboard.IsKeyDown(Keys.A))
		velocity = heroTransform.Right * MovementSpeed;
	else if (keyboard.IsKeyDown(Keys.D))
		velocity = heroTransform.Right * -MovementSpeed;

	_heroPosition += velocity;

	if (keyboard.IsKeyDown(Keys.Space))
	{
		// Jump
		_jumpStarted = DateTime.Now;
		_jumpMovement = velocity;
	}
}
else
{
	// When moving with acceleration
	// Formula for the jump height: h = h0 + v0 * t - 0.5 * g * t^2
	// Where h0 is the initial height(DefaultY), v0 is the initial jump velocity(JumpForce), g is the gravity(JumpGravity), and t is the time passed since jump started

	var t = (float)(DateTime.Now - _jumpStarted.Value).TotalSeconds;

	var jumpHeight = DefaultY + (JumpForce * t) - (0.5f * Gravity * t * t);
	_heroPosition.Y = jumpHeight;
	_heroPosition += _jumpMovement;

	// Land when reaching ground
	if (_heroPosition.Y <= DefaultY)
	{
		_heroPosition.Y = DefaultY;
		_jumpStarted = null;
	}
}
```

Everything is quite obvious. When pressing the spacebar, we set the jump start time and momentum.

During the jump itself, we calculate the character's height using the well-known formula of motion with acceleration. When we fall below DefaultY, we end the jump.

The tutorial is complete. Our game should match the video from the beginning of this article.

## Conclusion

The complete source code for this part can be found here:

https://github.com/rds1983/ThirdPersonTutorial/blob/master/Step1-Capsule/MyGame.cs
