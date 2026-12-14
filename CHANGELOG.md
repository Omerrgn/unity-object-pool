# Changelog

## 1.1.1 (not released yet)

- The sample scene has its own GUID. It used to have the same one as the `SampleScene` that Unity's project templates create, so importing the sample into a project that still had that scene logged a GUID conflict and Unity gave the sample scene a new GUID.

## 1.1.0 (2026-11-17)

- The pool is now a Unity package, `com.omerrgn.objectpool`. Install it from the Package Manager with the git URL in the README instead of copying files.
- The sample scene is imported from the package's Samples tab in the Package Manager.
- The scripts compile into their own assembly, `Omerrgn.ObjectPooling`.
- Requires Unity 6 (6000.0) or newer.
- Play mode tests cover reuse, growing, Max Size, rejected releases, delayed releases, `IPoolable` and `PooledObject`.
- The instances now stay in the pool's scene. A pool marked `DontDestroyOnLoad` used to lose them on the next scene load, and a pool in an additively loaded scene put them into the active scene.
- An exception thrown by an `IPoolable` method is logged and no longer leaves the instance stuck between the pool and the game.
- `CountInactive` no longer counts an instance that was destroyed while it waited in the pool.
- Delayed releases are timed in the pool's own `Update` instead of a coroutine per release. An instance due back is now in the pool before other scripts' `Update` asks for one in the same frame, so the pool no longer creates an extra instance at that moment. Each delayed release no longer allocates, and the timers wait instead of being lost while the pool's GameObject is inactive.
- The sample uses the default material of the project's render pipeline instead of the Built-in one, which URP and HDRP cannot draw. Its cubes are blue on a dark ground, and the camera watches their flight from the side.

## 1.0.0 (2026-10-03)

First release.

- `ObjectPool` component: one pool per prefab, set up in the Inspector with an initial size and an optional maximum size.
- `Get()` and `Get(position, rotation)` return an active instance; `Release(instance)` and `Release(instance, delay)` put it back.
- The pool grows when it runs out of instances and keeps the new ones.
- `IPoolable` lets components reset themselves when their instance is taken from or returned to the pool.
- `PooledObject` lets an instance release itself without a reference to its pool.
- `CountActive`, `CountInactive` and `CountAll` report what the pool is doing.
- Sample scene with a launcher that fires pooled cubes.
