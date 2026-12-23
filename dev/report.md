# EventForge extraction report - tentacular

source: dump/tentacular\dump.cs
generated: 2026-12-19T09:45:38 by eventforge 0.1.0

types: 14107   methods: 95859   candidates: 1730   kept: 1730

## Categories

| category | events | best |
|---|---|---|
| progression | 470 | CheckpointChecker.VehicleCheckpoint_OnCheckpointReached (0.94) |
| impact | 410 | ActivateHumanMovement.OnTriggerEnter (0.99) |
| ui | 351 | DG.Tweening.DOTweenAnimation.DOPause (0.73) |
| death | 153 | DG.Tweening.DOTweenAnimation.DOKill (0.78) |
| item | 147 | Steamworks.NativeMethods.ISteamInventory_ConsumeItem (0.80) |
| damage | 65 | LevelDirector_C500_housesIntro.VehicleDamage_OnVehicleDamageStatusChange (0.99) |
| combat | 48 | Cannon.ShootCountdown (0.70) |
| movement | 39 | DG.Tweening.DOTweenModulePhysics.DOJump (0.80) |
| signal | 27 | ActionOnGamestate.OnTargetPlacedEvent (0.45) |
| status | 20 | Glue.BurnOutMagnetShock (0.77) |

## Player candidates

- none found (declare the player type by hand in events.json -> "player")

## Top 60 events overall

| score | id | category | signature |
|---|---|---|---|
| 0.99 | `ActivateHumanMovement.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `AutoSpawn.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider col)` |
| 0.99 | `AutoSpawn.OnTriggerExit` | impact | `private void OnTriggerExit(Collider col)` |
| 0.99 | `BirthdayCake.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BlockSliding.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BlockSliding.OnCollisionExit` | impact | `private void OnCollisionExit(Collision collision)` |
| 0.99 | `BossfightHMDRumble.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BumpercarBump.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `ButtonTrigger.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `ButtonTrigger.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `CameraColliderFrustrum.OnTriggerEnter` | impact | `public virtual void OnTriggerEnter(Collider col)` |
| 0.99 | `CameraColliderFrustrum.OnTriggerExit` | impact | `public virtual void OnTriggerExit(Collider col)` |
| 0.99 | `ColliderSFXOneShotTriggerOnExit.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `CollisionBase.OnTriggerEnter` | impact | `public virtual void OnTriggerEnter(Collider col)` |
| 0.99 | `CollisionBase.OnTriggerExit` | impact | `public virtual void OnTriggerExit(Collider col)` |
| 0.99 | `CollisionColliderBase.OnCollisionEnter` | impact | `public virtual void OnCollisionEnter(Collision collision)` |
| 0.99 | `CollisionColliderBase.OnCollisionExit` | impact | `public virtual void OnCollisionExit(Collision collision)` |
| 0.99 | `CollisionKeeper.OnCollisionEnter` | impact | `public void OnCollisionEnter(Collision col)` |
| 0.99 | `CollisionKeeper.OnCollisionExit` | impact | `public void OnCollisionExit(Collision col)` |
| 0.99 | `CollisionKeeper.OnTriggerEnter` | impact | `public void OnTriggerEnter(Collider col)` |
| 0.99 | `CollisionKeeper.OnTriggerExit` | impact | `public void OnTriggerExit(Collider col)` |
| 0.99 | `CollisionTest.OnCollisionEnter` | impact | `public void OnCollisionEnter(Collision collision)` |
| 0.99 | `CollisionTest.OnCollisionExit` | impact | `public void OnCollisionExit(Collision collision)` |
| 0.99 | `CollisionsCatcher.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision _collision)` |
| 0.99 | `CollisionsCatcher.OnCollisionExit` | impact | `private void OnCollisionExit(Collision _collision)` |
| 0.99 | `ConstructionTarget.OnTriggerEnter` | impact | `public virtual void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTarget.OnTriggerExit` | impact | `public virtual void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetAngularVelocity.OnTriggerEnter` | impact | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetAngularVelocity.OnTriggerExit` | impact | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetClearArea.OnTriggerEnter` | impact | `public override void OnTriggerEnter(Collider collider)` |
| 0.99 | `ConstructionTargetClearArea.OnTriggerExit` | impact | `public override void OnTriggerExit(Collider collider)` |
| 0.99 | `ConstructionTargetContainerRescue.OnTriggerEnter` | impact | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetContainerRescue.OnTriggerExit` | impact | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetEntityLoad.OnTriggerEnter` | impact | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetEntityLoad.OnTriggerExit` | impact | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetGForce.OnTriggerEnter` | impact | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetGForce.OnTriggerExit` | impact | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetManual.OnTriggerEnter` | impact | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetManual.OnTriggerExit` | impact | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetRocket.OnTriggerEnter` | impact | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetRocket.OnTriggerExit` | impact | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetSwitch.OnTriggerEnter` | impact | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetSwitch.OnTriggerExit` | impact | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetTriggersChainNoOnStay.OnTriggerEnter` | impact | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetTriggersChainNoOnStay.OnTriggerExit` | impact | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetTriggersNoOnStay.OnTriggerEnter` | impact | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetTriggersNoOnStay.OnTriggerExit` | impact | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ContactTracing.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `ContainmentEffect.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider collider)` |
| 0.99 | `ContainmentEffect.OnTriggerExit` | impact | `private void OnTriggerExit(Collider collider)` |
| 0.99 | `ConveyorBelt.OnCollisionEnter` | impact | `public virtual void OnCollisionEnter(Collision col)` |
| 0.99 | `ConveyorBelt.OnCollisionExit` | impact | `public virtual void OnCollisionExit(Collision col)` |
| 0.99 | `DestroyOnTouch.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `DisableCollisionAgainstID.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `DispenserWheelController.OnCollisionEnter` | impact | `public void OnCollisionEnter(Collision collision)` |
| 0.99 | `DispenserWheelController.OnCollisionExit` | impact | `private void OnCollisionExit(Collision collision)` |
| 0.99 | `DogTrigger.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `DogTrigger.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `DroneRotors.OnTriggerEnter` | impact | `public void OnTriggerEnter(Collider other)` |
| 0.99 | `EMP.OnCollisionEnterCheck` | impact | `private void OnCollisionEnterCheck(Collider collider)` |

## combat (48)

| score | id | signature |
|---|---|---|
| 0.70 | `Cannon.ShootCountdown` | `public void ShootCountdown()` |
| 0.70 | `Sandbox.SandboxPersistence.Reload` | `public void Reload()` |
| 0.65 | `SROptions.SandboxReload` | `public void SandboxReload()` |
| 0.65 | `SaveSlotManager.ReloadRequired` | `public bool ReloadRequired()` |
| 0.65 | `SaveSlotManager.SwitchToSaveAndReload` | `public static void SwitchToSaveAndReload(int saveSlot)` |
| 0.64 | `GloveFileUI.Reload` | `private void Reload()` |
| 0.62 | `BallMachine.Fire` | `public void Fire()` |
| 0.62 | `FireworksManager.StartAutoFire` | `public void StartAutoFire()` |
| 0.62 | `TrackingLaser.FireLaser(bool)` | `public void FireLaser(bool active)` |
| 0.61 | `HazardTrigger.DoSphereCast` | `private void DoSphereCast()` |
| 0.61 | `TumbleArea.DoSphereCast` | `private IEnumerator DoSphereCast()` |
| 0.60 | `Cannon.SpawnProjectile` | `private void SpawnProjectile()` |
| 0.60 | `Steamworks.NativeMethods.ISteamHTMLSurface_Reload` | `public static extern void ISteamHTMLSurface_Reload(IntPtr instancePtr, HHTMLBrowser unBrowserHandle)` |
| 0.60 | `Steamworks.SteamHTMLSurface.Reload` | `public static void Reload(HHTMLBrowser unBrowserHandle)` |
| 0.59 | `Cannon.Shoot` | `private IEnumerator Shoot()` |
| 0.59 | `LevelDirector_Sandbox.SaveReload` | `private void SaveReload()` |
| 0.57 | `StartFire.StartTheFire` | `public void StartTheFire()` |
| 0.56 | `BallLauncher.AutoFire` | `private void AutoFire()` |
| 0.56 | `FireworksManager.FireRocket` | `private void FireRocket()` |
| 0.56 | `TrackingLaser.FireLaser()` | `private void FireLaser()` |
| 0.56 | `VehicleDamage.FireGrows` | `private void FireGrows()` |
| 0.55 | `LevelDirector_C6003_lasers_scrapMilitary.StartCoastalGun` | `private void StartCoastalGun()` |
| 0.55 | `Valve.VR.CVRChaperone.ReloadInfo` | `public void ReloadInfo()` |
| 0.55 | `Valve.VR.CVRChaperoneSetup.ReloadFromDisk` | `public void ReloadFromDisk(EChaperoneConfigFile configFile)` |
| 0.51 | `HazardReceiverHuman.FireHazard` | `private void FireHazard(bool started, HazardTrigger hazard, GameObject go, float timeStep, float factor)` |
| 0.51 | `LevelDirector_C0511_volcano.FireBarrage` | `private void FireBarrage(Transform _target, float _scale, float _delay)` |
| 0.51 | `RubberBand.Fire` | `private void Fire()` |
| 0.51 | `TrackerORB.FireLaser` | `private IEnumerator FireLaser()` |
| 0.51 | `UnityEngine.Physics.SphereCast(Vector3,float,Vector3,RaycastHit,float,int)` | `public static bool SphereCast(Vector3 origin, float radius, Vector3 direction, out RaycastHit hitInfo, float maxDistance, int layerMask)` |
| 0.51 | `UnityEngine.Physics.SphereCast(Vector3,float,Vector3,RaycastHit,float,int,QueryTriggerInteraction)` | `public static bool SphereCast(Vector3 origin, float radius, Vector3 direction, out RaycastHit hitInfo, float maxDistance, int layerMask, QueryTriggerInteraction queryTriggerInteraction)` |
| 0.49 | `Unity.XR.OpenVR.OpenVRLoader.CleanupReloadWatcher` | `private void CleanupReloadWatcher()` |
| 0.49 | `Unity.XR.OpenVR.OpenVRLoader.WatchForReload` | `private void WatchForReload()` |
| 0.49 | `UnityEngine.InputSystem.InputManager.RestoreDevicesAfterDomainReloadIfNecessary` | `private void RestoreDevicesAfterDomainReloadIfNecessary()` |
| 0.49 | `UnityEngine.InputSystem.InputManager.WarnAboutDevicesFailingToRecreateAfterDomainReload` | `private void WarnAboutDevicesFailingToRecreateAfterDomainReload()` |
| 0.49 | `System.Linq.Expressions.Interpreter.InstructionList.EmitCast` | `public void EmitCast(Type toType)` |
| 0.49 | `System.Linq.Expressions.Interpreter.InstructionList.EmitCastReferenceToEnum` | `public void EmitCastReferenceToEnum(Type toType)` |
| 0.49 | `System.Linq.Expressions.Interpreter.InstructionList.EmitCastToEnum` | `public void EmitCastToEnum(Type toType)` |
| 0.47 | `UnityEngine.XR.Interaction.Toolkit.XRRayInteractor.SampleProjectilePoint` | `private static Vector3 SampleProjectilePoint(Vector3 initialPosition, Vector3 initialVelocity, Vector3 constantAcceleration, float time)` |
| 0.47 | `UnityEngine.InputSystem.InputManager.FireStateChangeNotifications()` | `public void FireStateChangeNotifications()` |
| 0.46 | `LevelDirector_C0511_volcano.FireCo` | `private IEnumerator FireCo(float _delay)` |
| 0.46 | `LevelDirector_C0511_volcano.FireSequenceMain` | `private IEnumerator FireSequenceMain()` |
| 0.46 | `LevelDirector_C0511_volcano.FireSequenceMuseum` | `private IEnumerator FireSequenceMuseum()` |
| 0.46 | `RubberBand.TestDelayedFire` | `private IEnumerator TestDelayedFire(bool fire)` |
| 0.45 | `UnityEngine.XR.Interaction.Toolkit.XRRayInteractor.CalculateProjectileParameters` | `private void CalculateProjectileParameters(out Vector3 initialPosition, out Vector3 initialVelocity, out Vector3 constantAcceleration, out float flightTime)` |
| 0.44 | `UnityEngine.SubsystemManager.ReloadSubsystemsCompleted` | `private static void ReloadSubsystemsCompleted()` |
| 0.44 | `UnityEngine.SubsystemManager.ReloadSubsystemsStarted` | `private static void ReloadSubsystemsStarted()` |
| 0.44 | `System.Runtime.Remoting.Proxies.RemotingProxy.CanCastTo` | `public bool CanCastTo(Type fromType, object o)` |
| 0.44 | `System.Runtime.Remoting.TypeInfo.CanCastTo` | `public bool CanCastTo(Type fromType, object o)` |

## damage (65)

| score | id | signature |
|---|---|---|
| 0.99 | `LevelDirector_C500_housesIntro.VehicleDamage_OnVehicleDamageStatusChange` | `private void VehicleDamage_OnVehicleDamageStatusChange(VehicleDamage vehic, VehicleDamage.Status damageStatus)` |
| 0.99 | `VehicleDestructionListener.VehicleDamage_OnVehicleDamageStatusChange` | `private void VehicleDamage_OnVehicleDamageStatusChange(VehicleDamage vehic, VehicleDamage.Status damageStatus)` |
| 0.88 | `DroneRotors.DoDamage` | `public void DoDamage()` |
| 0.80 | `Vehicle.VehicleDamageDestroyCallback` | `public void VehicleDamageDestroyCallback()` |
| 0.80 | `VehicleDamage.HazardDamage` | `public void HazardDamage(float _timeInc)` |
| 0.78 | `BubbleToCharacter.HumanHit` | `public void HumanHit(Collision _collision)` |
| 0.78 | `HumansInteraction.TellHumanHitHuman` | `public void TellHumanHitHuman(Collision _collision, bool _grabbed)` |
| 0.75 | `Drone.DamageRotors` | `public void DamageRotors()` |
| 0.75 | `Drone.ReportRotorsDamage` | `public void ReportRotorsDamage(DroneRotors _rotor)` |
| 0.75 | `Drone.VehicleDamageDestroyCallback` | `public void VehicleDamageDestroyCallback()` |
| 0.75 | `HumansInteraction.CallHurtReaction` | `public void CallHurtReaction()` |
| 0.74 | `DroneRotors.DamageRotors` | `private void DamageRotors()` |
| 0.74 | `KinematicHouseModule.VehicleDamageStatusChange` | `private void VehicleDamageStatusChange(VehicleDamage vehic, VehicleDamage.Status damageStatus)` |
| 0.74 | `VehicleDamage.DamageHandling` | `private void DamageHandling(float distance = 0)` |
| 0.74 | `VehicleDamage.TransferVehicleDamageFXSOSettings` | `private void TransferVehicleDamageFXSOSettings()` |
| 0.73 | `BubbleToCharacter.HitVelocity` | `public bool HitVelocity(Collision _collision)` |
| 0.72 | `VehicleDamage.HitEval` | `private void HitEval(Collision collision)` |
| 0.69 | `Drone.FlightDamage` | `private void FlightDamage()` |
| 0.69 | `GrinderSystem.TentacleHurt` | `private void TentacleHurt()` |
| 0.69 | `LevelDirector_C0203_fishingShips.VehicleDamageStatusChange` | `private void VehicleDamageStatusChange(VehicleDamage vehic, VehicleDamage.Status damageStatus)` |
| 0.66 | `AchievementTrackerHumanPhoto.TakePicture` | `public void TakePicture()` |
| 0.66 | `BubbleToCharacter.HumanHitReaction` | `public void HumanHitReaction(float _velocity = 0)` |
| 0.66 | `ConstructionValidationPhotoCamera.TakeFreePicture` | `public void TakeFreePicture()` |
| 0.66 | `ConstructionValidationPhotoCamera.TakePicture()` | `public void TakePicture()` |
| 0.66 | `ConstructionValidationPhotoCamera.TakePicture(bool)` | `public void TakePicture(bool freePicture)` |
| 0.66 | `DartSegment.SegmentHit` | `public void SegmentHit()` |
| 0.66 | `StepRotate.CoreHit` | `public void CoreHit()` |
| 0.66 | `TakeScreenshot.TakeShot()` | `public void TakeShot()` |
| 0.64 | `HazardReceiverHuman.NewHurtShoutTime` | `private void NewHurtShoutTime()` |
| 0.64 | `HazardReceiverMonsterHead.NewHurtShoutTime` | `private void NewHurtShoutTime()` |
| 0.64 | `HazardReceiverMonsterHead.StartElviraHurt` | `private void StartElviraHurt()` |
| 0.64 | `LevelDirector_C0129_salty_lusk.HurtRB` | `private void HurtRB(Rigidbody _rb)` |
| 0.64 | `LevelDirector_C7001_professor.StartElviraHurt` | `private void StartElviraHurt()` |
| 0.61 | `BossController.WeakPointHit` | `public void WeakPointHit()` |
| 0.61 | `EnergyDisc.CurvedHit` | `public void CurvedHit()` |
| 0.61 | `HazardReceiverCrystal.ScaleHit` | `public void ScaleHit(bool bounceBack = False)` |
| 0.61 | `LevelDirector_C3333_Resetto.BossWeakpointHit` | `public void BossWeakpointHit(int which)` |
| 0.61 | `LevelDirector_C514_kinematic_resolve.CoreHit` | `public void CoreHit()` |
| 0.61 | `LevelDirector_C514_kinematic_resolve.HitRandomSegment` | `public void HitRandomSegment()` |
| 0.61 | `SROptions.TakeScreenshotNow` | `public void TakeScreenshotNow()` |
| 0.61 | `UploadCamera.TakePicture` | `public void TakePicture()` |
| 0.61 | `UploadCameraSteamWorkshop.TakePicture` | `public void TakePicture()` |
| 0.60 | `ConstructionTargetManager.TakePicture` | `private void TakePicture()` |
| 0.60 | `GazeFocusReaction.GazeHitEvent` | `private void GazeHitEvent(HumanGazeCollider humanGazeCollider)` |
| 0.60 | `GoogleSheetsForUnity.ImagesExample.TakeScreenshot` | `private void TakeScreenshot()` |
| 0.60 | `Grabbable.TakeCareOfConnectedSprayGlues` | `private void TakeCareOfConnectedSprayGlues()` |
| 0.60 | `Rocket.HitWater` | `private void HitWater()` |
| 0.60 | `RocketStage.HitWater` | `private void HitWater()` |
| 0.60 | `ScenePhotoCamera.TakePhoto` | `private void TakePhoto()` |
| 0.60 | `TakeScreenshot.TakeSeriesScreenshot` | `private void TakeSeriesScreenshot()` |
| 0.60 | `TakeScreenshot.TakeShot(VRControllerMapper)` | `private void TakeShot(VRControllerMapper vrMapper)` |
| 0.55 | `ConstructionTargetRocket.TakePicture` | `private void TakePicture()` |
| 0.55 | `GoogleSheetsForUnity.ImagesExample.TakeScreenshotManually` | `private IEnumerator TakeScreenshotManually()` |
| 0.55 | `HazardReceiverCrystal.IncScaleHit` | `private void IncScaleHit()` |
| 0.55 | `LevelDirector_C0201_AntiGravReveal.TakePhoto` | `private void TakePhoto()` |
| 0.55 | `LevelDirector_C3333_Resetto.EMPMissileHitEvent` | `private void EMPMissileHitEvent(StabiliserHoming missile)` |
| 0.55 | `LevelDirector_C514_kinematic_resolve.CurvedSegment_OnCurvedSegmentHit` | `private void CurvedSegment_OnCurvedSegmentHit(CurvedSegment segment)` |
| 0.55 | `LevelDirector_C6001_crystals_explode.CrystalHit` | `private void CrystalHit(HazardReceiver crystal)` |
| 0.55 | `LevelDirector_TeamTalk.TakeShot` | `private void TakeShot(VRControllerMapper vrMapper)` |
| 0.55 | `TakeScreenshot.TakeTwoShots` | `private IEnumerator TakeTwoShots()` |
| ... | 5 more | |

## death (153)

| score | id | signature |
|---|---|---|
| 0.78 | `DG.Tweening.DOTweenAnimation.DOKill` | `public override void DOKill()` |
| 0.78 | `DG.Tweening.DOTweenAnimation.DOKillAllById` | `public void DOKillAllById(string id)` |
| 0.78 | `DG.Tweening.DOTweenAnimation.DOKillById` | `public void DOKillById(string id)` |
| 0.75 | `BossLimits.DebugKillLimits` | `public void DebugKillLimits()` |
| 0.75 | `PerformanceTests.KillCanvas` | `public void KillCanvas()` |
| 0.70 | `BossController.KillAllCoroutines` | `public void KillAllCoroutines()` |
| 0.70 | `Glue.KillMyConnections` | `public void KillMyConnections(bool connectedCheck = True)` |
| 0.70 | `SROptions.KILL_Glove` | `public void KILL_Glove()` |
| 0.70 | `SROptions.KillFoamMovement` | `public void KillFoamMovement()` |
| 0.70 | `SROptions.KillWaveMovement` | `public void KillWaveMovement()` |
| 0.69 | `DroneRotors.KillRween` | `private void KillRween()` |
| 0.69 | `HumanRecycler.Kill` | `private void Kill()` |
| 0.68 | `DG.Tweening.DOTweenPath.DOKill` | `public override void DOKill()` |
| 0.68 | `DG.Tweening.DOTweenPath.DOKillAllById` | `public void DOKillAllById(string id)` |
| 0.68 | `DG.Tweening.DOTweenModuleAudio.DOKill` | `public static int DOKill(AudioMixer target, bool complete = False)` |
| 0.65 | `GlueTools.CleanAndKill` | `public static void CleanAndKill(Transform _trans, bool burnout = True, bool flaggedForRecycling = False)` |
| 0.64 | `BossController.KillAllBotConnections` | `private void KillAllBotConnections()` |
| 0.64 | `BossController.KillAttachedPowerslings` | `private void KillAttachedPowerslings()` |
| 0.64 | `LevelDirector_C500_housesIntro.KillTween` | `private void KillTween()` |
| 0.64 | `CreateVisualTarget.DoDestroy` | `private void DoDestroy(Object obj)` |
| 0.64 | `EditorCreateAllEntityDefinitions.DoDestroy` | `private void DoDestroy(Object obj)` |
| 0.64 | `KinematicChecker.OnDestroyerDestroy` | `private void OnDestroyerDestroy(GameObject _gameObject)` |
| 0.63 | `DG.Tweening.TweenParams.OnKill` | `public TweenParams OnKill(TweenCallback action)` |
| 0.62 | `BossBooster.DebugDestroyAll` | `public void DebugDestroyAll()` |
| 0.62 | `BossBoosterWeakpoint.DestroyWeakpoint` | `public void DestroyWeakpoint()` |
| 0.62 | `CrystalEnergyBase.TestDestroy` | `public void TestDestroy()` |
| 0.62 | `LightHouseTurn.DestroyCrankJoint` | `public void DestroyCrankJoint()` |
| 0.62 | `PhysicalRotors.DestroyHinges` | `public void DestroyHinges()` |
| 0.62 | `SpawnPolaroidImage.DestroyJoint` | `public void DestroyJoint()` |
| 0.62 | `StepRotate.DestroyRandomSegment` | `public void DestroyRandomSegment()` |
| 0.62 | `StepRotate.DestroySegments` | `public void DestroySegments()` |
| 0.60 | `System.Diagnostics.Process.Kill` | `public void Kill()` |
| 0.60 | `DG.Tweening.DOTweenModuleUnityVersion.AsyncWaitForKill` | `public static Task AsyncWaitForKill(Tween t)` |
| 0.60 | `DG.Tweening.DOTweenModuleUnityVersion.WaitForKill` | `public static CustomYieldInstruction WaitForKill(Tween t, bool returnCustomYieldInstruction)` |
| 0.59 | `ConstructionTarget.DoDestroy` | `private void DoDestroy(Object obj)` |
| 0.59 | `TreeTrigger.OnDestroyerDestroy` | `private void OnDestroyerDestroy(GameObject _gameObject)` |
| 0.58 | `DG.Tweening.ShortcutExtensions.DOKill(Component,bool complete =)` | `public static int DOKill(Component target, bool complete = False)` |
| 0.58 | `DG.Tweening.ShortcutExtensions.DOKill(Material,bool complete =)` | `public static int DOKill(Material target, bool complete = False)` |
| 0.57 | `AutoSpawn.DestroyerDestroy` | `public void DestroyerDestroy(GameObject _gameObject)` |
| 0.57 | `ConstructionTarget.DestroyerDestroy` | `public virtual void DestroyerDestroy(GameObject _gameObject)` |
| 0.57 | `ConstructionTargetClearArea.DestroyerDestroy` | `public override void DestroyerDestroy(GameObject _gameObject)` |
| 0.57 | `Destroyer.DestroyerDestroy` | `public static void DestroyerDestroy(GameObject _gameObject)` |
| 0.57 | `Destroyer.DestroyerDestroyImmediate` | `public static void DestroyerDestroyImmediate(GameObject _gameObject)` |
| 0.57 | `HazardTrigger.DestroyerDestroy` | `public virtual void DestroyerDestroy(GameObject _gameObject)` |
| 0.57 | `SelectionSpawner.DestroySpawned` | `public void DestroySpawned()` |
| 0.56 | `BossLauncher.DestroyerDestroy` | `private void DestroyerDestroy(GameObject destroyObject)` |
| 0.56 | `BubbleToCharacter.DestroyerDestroy` | `private void DestroyerDestroy(GameObject _gameObject)` |
| 0.56 | `CaptureCameraManager.Destroyer_OnDestroy` | `private void Destroyer_OnDestroy(GameObject _gameObject)` |
| 0.56 | `ConstructionStabiliser.Destroyer_OnDestroy` | `private void Destroyer_OnDestroy(GameObject _gameObject)` |
| 0.56 | `CreateVisualTarget.ComponentDestroy` | `private void ComponentDestroy(Transform _trans)` |
| 0.56 | `CrystalEnergyBase.DestroyerDestroy` | `private void DestroyerDestroy(GameObject _gameObject)` |
| 0.56 | `CrystalLaser.DestroyerDestroy` | `private void DestroyerDestroy(GameObject _gameObject)` |
| 0.56 | `EditorCreateAllEntityDefinitions.ComponentDestroy` | `private void ComponentDestroy(Transform _trans)` |
| 0.56 | `Entity.TestDestroy` | `private void TestDestroy()` |
| 0.56 | `ParachuteStandalone.ReallyDestroy` | `private void ReallyDestroy()` |
| 0.56 | `PasswordAnalyzer.Destroyer_OnDestroy` | `private void Destroyer_OnDestroy(GameObject _gameObject)` |
| 0.56 | `PayloadManager.DestroyerDestroy` | `private void DestroyerDestroy(GameObject _gameObject)` |
| 0.56 | `RecycleAllBelow.Destroyer_OnDestroy` | `private void Destroyer_OnDestroy(GameObject _gameObject)` |
| 0.56 | `RocketLatch.DestroyLatch` | `private void DestroyLatch()` |
| 0.56 | `RocketLatch.DestroyerDestroy` | `private void DestroyerDestroy(GameObject _gameObject)` |
| ... | 93 more | |

## impact (410)

| score | id | signature |
|---|---|---|
| 0.99 | `ActivateHumanMovement.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `AutoSpawn.OnTriggerEnter` | `private void OnTriggerEnter(Collider col)` |
| 0.99 | `AutoSpawn.OnTriggerExit` | `private void OnTriggerExit(Collider col)` |
| 0.99 | `BirthdayCake.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BlockSliding.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BlockSliding.OnCollisionExit` | `private void OnCollisionExit(Collision collision)` |
| 0.99 | `BossfightHMDRumble.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BumpercarBump.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `ButtonTrigger.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `ButtonTrigger.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `CameraColliderFrustrum.OnTriggerEnter` | `public virtual void OnTriggerEnter(Collider col)` |
| 0.99 | `CameraColliderFrustrum.OnTriggerExit` | `public virtual void OnTriggerExit(Collider col)` |
| 0.99 | `ColliderSFXOneShotTriggerOnExit.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `CollisionBase.OnTriggerEnter` | `public virtual void OnTriggerEnter(Collider col)` |
| 0.99 | `CollisionBase.OnTriggerExit` | `public virtual void OnTriggerExit(Collider col)` |
| 0.99 | `CollisionColliderBase.OnCollisionEnter` | `public virtual void OnCollisionEnter(Collision collision)` |
| 0.99 | `CollisionColliderBase.OnCollisionExit` | `public virtual void OnCollisionExit(Collision collision)` |
| 0.99 | `CollisionKeeper.OnCollisionEnter` | `public void OnCollisionEnter(Collision col)` |
| 0.99 | `CollisionKeeper.OnCollisionExit` | `public void OnCollisionExit(Collision col)` |
| 0.99 | `CollisionKeeper.OnTriggerEnter` | `public void OnTriggerEnter(Collider col)` |
| 0.99 | `CollisionKeeper.OnTriggerExit` | `public void OnTriggerExit(Collider col)` |
| 0.99 | `CollisionTest.OnCollisionEnter` | `public void OnCollisionEnter(Collision collision)` |
| 0.99 | `CollisionTest.OnCollisionExit` | `public void OnCollisionExit(Collision collision)` |
| 0.99 | `CollisionsCatcher.OnCollisionEnter` | `private void OnCollisionEnter(Collision _collision)` |
| 0.99 | `CollisionsCatcher.OnCollisionExit` | `private void OnCollisionExit(Collision _collision)` |
| 0.99 | `ConstructionTarget.OnTriggerEnter` | `public virtual void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTarget.OnTriggerExit` | `public virtual void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetAngularVelocity.OnTriggerEnter` | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetAngularVelocity.OnTriggerExit` | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetClearArea.OnTriggerEnter` | `public override void OnTriggerEnter(Collider collider)` |
| 0.99 | `ConstructionTargetClearArea.OnTriggerExit` | `public override void OnTriggerExit(Collider collider)` |
| 0.99 | `ConstructionTargetContainerRescue.OnTriggerEnter` | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetContainerRescue.OnTriggerExit` | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetEntityLoad.OnTriggerEnter` | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetEntityLoad.OnTriggerExit` | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetGForce.OnTriggerEnter` | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetGForce.OnTriggerExit` | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetManual.OnTriggerEnter` | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetManual.OnTriggerExit` | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetRocket.OnTriggerEnter` | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetRocket.OnTriggerExit` | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetSwitch.OnTriggerEnter` | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetSwitch.OnTriggerExit` | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetTriggersChainNoOnStay.OnTriggerEnter` | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetTriggersChainNoOnStay.OnTriggerExit` | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ConstructionTargetTriggersNoOnStay.OnTriggerEnter` | `public override void OnTriggerEnter(Collider col)` |
| 0.99 | `ConstructionTargetTriggersNoOnStay.OnTriggerExit` | `public override void OnTriggerExit(Collider col)` |
| 0.99 | `ContactTracing.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `ContainmentEffect.OnTriggerEnter` | `private void OnTriggerEnter(Collider collider)` |
| 0.99 | `ContainmentEffect.OnTriggerExit` | `private void OnTriggerExit(Collider collider)` |
| 0.99 | `ConveyorBelt.OnCollisionEnter` | `public virtual void OnCollisionEnter(Collision col)` |
| 0.99 | `ConveyorBelt.OnCollisionExit` | `public virtual void OnCollisionExit(Collision col)` |
| 0.99 | `DestroyOnTouch.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `DisableCollisionAgainstID.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `DispenserWheelController.OnCollisionEnter` | `public void OnCollisionEnter(Collision collision)` |
| 0.99 | `DispenserWheelController.OnCollisionExit` | `private void OnCollisionExit(Collision collision)` |
| 0.99 | `DogTrigger.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `DogTrigger.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `DroneRotors.OnTriggerEnter` | `public void OnTriggerEnter(Collider other)` |
| 0.99 | `EMP.OnCollisionEnterCheck` | `private void OnCollisionEnterCheck(Collider collider)` |
| ... | 350 more | |

## item (147)

| score | id | signature |
|---|---|---|
| 0.80 | `Steamworks.NativeMethods.ISteamInventory_ConsumeItem` | `public static extern bool ISteamInventory_ConsumeItem(IntPtr instancePtr, out SteamInventoryResult_t pResultHandle, SteamItemInstanceID_t itemConsume, uint unQuantity)` |
| 0.80 | `Steamworks.NativeMethods.ISteamInventory_SendItemDropHeartbeat` | `public static extern void ISteamInventory_SendItemDropHeartbeat(IntPtr instancePtr)` |
| 0.75 | `TentacleLogic.CollectSuckerTouchMasses` | `public void CollectSuckerTouchMasses()` |
| 0.75 | `Steamworks.NativeMethods.ISteamInventory_TriggerItemDrop` | `public static extern bool ISteamInventory_TriggerItemDrop(IntPtr instancePtr, out SteamInventoryResult_t pResultHandle, SteamItemDef_t dropListDefinition)` |
| 0.68 | `Steamworks.SteamGameServerInventory.TriggerItemDrop` | `public static bool TriggerItemDrop(out SteamInventoryResult_t pResultHandle, SteamItemDef_t dropListDefinition)` |
| 0.68 | `Steamworks.SteamInventory.TriggerItemDrop` | `public static bool TriggerItemDrop(out SteamInventoryResult_t pResultHandle, SteamItemDef_t dropListDefinition)` |
| 0.65 | `ConstructionTargetManager.DropValidationCamera` | `public void DropValidationCamera()` |
| 0.65 | `Grabbable.DropMe` | `public void DropMe(bool fireUngrabCall = False)` |
| 0.65 | `Steamworks.SteamGameServerInventory.ConsumeItem` | `public static bool ConsumeItem(out SteamInventoryResult_t pResultHandle, SteamItemInstanceID_t itemConsume, uint unQuantity)` |
| 0.65 | `Steamworks.SteamGameServerInventory.SendItemDropHeartbeat` | `public static void SendItemDropHeartbeat()` |
| 0.65 | `Steamworks.SteamInventory.ConsumeItem` | `public static bool ConsumeItem(out SteamInventoryResult_t pResultHandle, SteamItemInstanceID_t itemConsume, uint unQuantity)` |
| 0.65 | `Steamworks.SteamInventory.SendItemDropHeartbeat` | `public static void SendItemDropHeartbeat()` |
| 0.65 | `TentacleLogic.DropAll` | `public void DropAll()` |
| 0.65 | `TentacleLogic.DropAllExceptCarryOver` | `public void DropAllExceptCarryOver(bool carrOverActive = False)` |
| 0.63 | `UnityEngine.EventSystems.EventTrigger.OnDrop` | `public virtual void OnDrop(PointerEventData eventData)` |
| 0.60 | `ReplicatorMenuUI.RandomItem` | `public void RandomItem()` |
| 0.60 | `Steamworks.NativeMethods.ISteamInventory_InspectItem` | `public static extern bool ISteamInventory_InspectItem(IntPtr instancePtr, out SteamInventoryResult_t pResultHandle, InteropHelp.UTF8StringHandle pchItemToken)` |
| 0.60 | `Steamworks.NativeMethods.ISteamInventory_LoadItemDefinitions` | `public static extern bool ISteamInventory_LoadItemDefinitions(IntPtr instancePtr)` |
| 0.60 | `Steamworks.NativeMethods.ISteamInventory_RequestEligiblePromoItemDefinitionsIDs` | `public static extern ulong ISteamInventory_RequestEligiblePromoItemDefinitionsIDs(IntPtr instancePtr, CSteamID steamID)` |
| 0.60 | `Steamworks.NativeMethods.ISteamInventory_TransferItemQuantity` | `public static extern bool ISteamInventory_TransferItemQuantity(IntPtr instancePtr, out SteamInventoryResult_t pResultHandle, SteamItemInstanceID_t itemIdSource, uint unQuantity, SteamItemInstanceID_t itemIdDest)` |
| 0.59 | `LevelDirector_base.ToggleAutoDropValidationCamera` | `private void ToggleAutoDropValidationCamera()` |
| 0.59 | `Rocket.DropAstronautPayload()` | `private void DropAstronautPayload()` |
| 0.59 | `Rocket.DropAstronautPayload(bool _isSuccess =,bool _isCheating =)` | `private void DropAstronautPayload(bool _isSuccess = True, bool _isCheating = False)` |
| 0.59 | `RocketLatch.Drop` | `private void Drop()` |
| 0.58 | `UnityEngine.UIElements.ListViewReorderableDragAndDropController.OnDrop` | `public override void OnDrop(IListDragAndDropArgs args)` |
| 0.57 | `UploadCameraSteamWorkshop.HandleCreateItemResult` | `private void HandleCreateItemResult(CreateItemResult_t result, bool bIOFailure)` |
| 0.57 | `UploadCameraSteamWorkshop.HandleItemUpdateResult` | `private void HandleItemUpdateResult(SubmitItemUpdateResult_t result, bool bIOFailure)` |
| 0.55 | `SelectionSpawner.ChangeItem` | `public void ChangeItem(bool forward = True)` |
| 0.55 | `SelectionSpawner.NextItem` | `public void NextItem()` |
| 0.55 | `SelectionSpawner.PrevItem` | `public void PrevItem()` |
| 0.55 | `System.GC.Collect` | `public static void Collect()` |
| 0.55 | `UploadCameraSteamWorkshop.CreateWorkshopItem` | `public void CreateWorkshopItem()` |
| 0.55 | `UploadCameraSteamWorkshop.UpdateWorkshopItem` | `public void UpdateWorkshopItem(PublishedFileId_t itemId, SteamWorkshop.UpdateItemParams updateItemParams)` |
| 0.55 | `Steamworks.NativeMethods.ISteamInventory_DestroyResult` | `public static extern void ISteamInventory_DestroyResult(IntPtr instancePtr, SteamInventoryResult_t resultHandle)` |
| 0.54 | `LevelDirector_C0129_salty_lusk.DropMe` | `private void DropMe()` |
| 0.54 | `LevelDirector_C3333_Resetto.DropIsland` | `private void DropIsland()` |
| 0.54 | `ReplicatorGloveUI.ChangeItemLockState` | `private void ChangeItemLockState()` |
| 0.54 | `ReplicatorMenuUI.AnimateItem` | `private void AnimateItem(GameObject go)` |
| 0.54 | `System.Data.XSDSchema.CollectElementsAnnotations(XmlSchema)` | `private void CollectElementsAnnotations(XmlSchema schema)` |
| 0.54 | `System.Data.XSDSchema.CollectElementsAnnotations(XmlSchema,ArrayList)` | `private void CollectElementsAnnotations(XmlSchema schema, ArrayList schemaList)` |
| 0.53 | `UnityEngine.UIElements.ListViewReorderableDragAndDropController.HandleDragAndDrop` | `public override DragVisualMode HandleDragAndDrop(IListDragAndDropArgs args)` |
| 0.53 | `TMPro.TMPro_EventManager.ON_DRAG_AND_DROP_MATERIAL_CHANGED` | `public static void ON_DRAG_AND_DROP_MATERIAL_CHANGED(GameObject sender, Material currentMaterial, Material newMaterial)` |
| 0.52 | `UnityEngine.Timeline.AnimationPlayableAsset.OnUpgradeFromVersion` | `private void OnUpgradeFromVersion(int oldVersion)` |
| 0.52 | `UnityEngine.Timeline.AnimationTrack.OnUpgradeFromVersion` | `internal override void OnUpgradeFromVersion(int oldVersion)` |
| 0.52 | `UnityEngine.Timeline.TrackAsset.OnUpgradeFromVersion` | `internal virtual void OnUpgradeFromVersion(int oldVersion)` |
| 0.52 | `UnityEngine.UIElements.ListViewDragger.ApplyDragAndDropUI` | `protected void ApplyDragAndDropUI(ListViewDragger.DragPosition dragPosition)` |
| 0.52 | `UnityEngine.UIElements.ListViewDragger.OnDrop` | `protected override void OnDrop(Vector3 pointerPosition)` |
| 0.52 | `UnityEngine.UIElements.ListViewDraggerAnimated.OnDrop` | `protected override void OnDrop(Vector3 pointerPosition)` |
| 0.50 | `Steamworks.NativeMethods.ISteamInventory_CheckResultSteamID` | `public static extern bool ISteamInventory_CheckResultSteamID(IntPtr instancePtr, SteamInventoryResult_t resultHandle, CSteamID steamIDExpected)` |
| 0.50 | `Steamworks.NativeMethods.ISteamInventory_DeserializeResult` | `public static extern bool ISteamInventory_DeserializeResult(IntPtr instancePtr, out SteamInventoryResult_t pOutResultHandle, byte[] pBuffer, uint unBufferSize, bool bRESERVED_MUST_BE_FALSE)` |
| 0.50 | `Steamworks.NativeMethods.ISteamInventory_ExchangeItems` | `public static extern bool ISteamInventory_ExchangeItems(IntPtr instancePtr, out SteamInventoryResult_t pResultHandle, [In] [Out] SteamItemDef_t[] pArrayGenerate, [In] [Out] uint[] punArrayGenerateQuantity, uint unArrayGenerateLength, [In] [Out] SteamItemInstanceID_t[] pArrayDestroy, [In] [Out] uint[] punArrayDestroyQuantity, uint unArrayDestroyLength)` |
| 0.50 | `Steamworks.NativeMethods.ISteamInventory_GenerateItems` | `public static extern bool ISteamInventory_GenerateItems(IntPtr instancePtr, out SteamInventoryResult_t pResultHandle, [In] [Out] SteamItemDef_t[] pArrayItemDefs, [In] [Out] uint[] punArrayQuantity, uint unArrayLength)` |
| 0.50 | `Steamworks.NativeMethods.ISteamInventory_GrantPromoItems` | `public static extern bool ISteamInventory_GrantPromoItems(IntPtr instancePtr, out SteamInventoryResult_t pResultHandle)` |
| 0.50 | `Steamworks.NativeMethods.ISteamInventory_RequestPrices` | `public static extern ulong ISteamInventory_RequestPrices(IntPtr instancePtr)` |
| 0.50 | `Steamworks.NativeMethods.ISteamInventory_SerializeResult` | `public static extern bool ISteamInventory_SerializeResult(IntPtr instancePtr, SteamInventoryResult_t resultHandle, byte[] pOutBuffer, out uint punOutBufferSize)` |
| 0.50 | `Steamworks.NativeMethods.ISteamInventory_StartPurchase` | `public static extern ulong ISteamInventory_StartPurchase(IntPtr instancePtr, [In] [Out] SteamItemDef_t[] pArrayItemDefs, [In] [Out] uint[] punArrayQuantity, uint unArrayLength)` |
| 0.50 | `Steamworks.NativeMethods.ISteamInventory_StartUpdateProperties` | `public static extern ulong ISteamInventory_StartUpdateProperties(IntPtr instancePtr)` |
| 0.50 | `Steamworks.NativeMethods.ISteamInventory_SubmitUpdateProperties` | `public static extern bool ISteamInventory_SubmitUpdateProperties(IntPtr instancePtr, SteamInventoryUpdateHandle_t handle, out SteamInventoryResult_t pResultHandle)` |
| 0.50 | `Steamworks.NativeMethods.ISteamInventory_TradeItems` | `public static extern bool ISteamInventory_TradeItems(IntPtr instancePtr, out SteamInventoryResult_t pResultHandle, CSteamID steamIDTradePartner, [In] [Out] SteamItemInstanceID_t[] pArrayGive, [In] [Out] uint[] pArrayGiveQuantity, uint nArrayGiveLength, [In] [Out] SteamItemInstanceID_t[] pArrayGet, [In] [Out] uint[] pArrayGetQuantity, uint nArrayGetLength)` |
| 0.50 | `UnityEngine.UIElements.GenericDropdownMenu.DropDown` | `public void DropDown(Rect position, VisualElement targetElement, bool anchored = False)` |
| ... | 87 more | |

## movement (39)

| score | id | signature |
|---|---|---|
| 0.80 | `DG.Tweening.DOTweenModulePhysics.DOJump` | `public static Sequence DOJump(Rigidbody target, Vector3 endValue, float jumpPower, int numJumps, float duration, bool snapping = False)` |
| 0.80 | `DG.Tweening.DOTweenModulePhysics2D.DOJump` | `public static Sequence DOJump(Rigidbody2D target, Vector2 endValue, float jumpPower, int numJumps, float duration, bool snapping = False)` |
| 0.80 | `DG.Tweening.DOTweenModuleUI.DOJumpAnchorPos` | `public static Sequence DOJumpAnchorPos(RectTransform target, Vector2 endValue, float jumpPower, int numJumps, float duration, bool snapping = False)` |
| 0.75 | `MenuDirector_base.StopAttractJump` | `public void StopAttractJump()` |
| 0.70 | `HumanController.BlockJump` | `public void BlockJump(bool which)` |
| 0.70 | `HumanController.HitJump` | `public void HitJump(Vector3 _otherPosition, bool forceIt = False, float modifier = 1)` |
| 0.70 | `HumanController.UpJump` | `public void UpJump(float modifier = 1)` |
| 0.70 | `Stacked.Timer.ShowDash` | `public void ShowDash()` |
| 0.70 | `DG.Tweening.ShortcutExtensions.DOJump` | `public static Sequence DOJump(Transform target, Vector3 endValue, float jumpPower, int numJumps, float duration, bool snapping = False)` |
| 0.70 | `DG.Tweening.ShortcutExtensions.DOLocalJump` | `public static Sequence DOLocalJump(Transform target, Vector3 endValue, float jumpPower, int numJumps, float duration, bool snapping = False)` |
| 0.69 | `MenuDirector_base.AttractJump` | `private void AttractJump()` |
| 0.64 | `DogController.Jump` | `private void Jump(float force = 2)` |
| 0.64 | `HumanController.Jump` | `private void Jump()` |
| 0.64 | `LevelDirector_C8001_IslandBooster_Mollusk.JumpOff` | `private void JumpOff()` |
| 0.64 | `Stacked.Timer.Dash` | `private void Dash()` |
| 0.63 | `SandboxFixedUpdate.ChecKFixedStepCurve(int)` | `private void ChecKFixedStepCurve(int amount)` |
| 0.62 | `FloatRigidbody.ForceSkipStep` | `public void ForceSkipStep(int _newSkipStep)` |
| 0.62 | `SwitchButtonPhysical3States.StepSpeedFactor` | `public void StepSpeedFactor()` |
| 0.59 | `HumanController.JumpPhases` | `private IEnumerator JumpPhases(Vector3 _value)` |
| 0.54 | `LogoScreenUFO.PlayerClimbPositionCheck` | `private void PlayerClimbPositionCheck()` |
| 0.54 | `System.Linq.Expressions.Interpreter.LabelInfo.ValidateJump` | `private void ValidateJump(LabelScopeInfo reference)` |
| 0.51 | `BezierSolution.BezierSpline.AccuracyToStepSize` | `private float AccuracyToStepSize(float accuracy)` |
| 0.51 | `Glue.NoSkipStep` | `private void NoSkipStep()` |
| 0.51 | `LevelDirector_C125_CannonStability.StepConvo` | `private void StepConvo(string _locaID, bool isProfessor, bool hasFocus = False)` |
| 0.51 | `SandboxFixedUpdate.ChecKFixedStepCurve()` | `private void ChecKFixedStepCurve()` |
| 0.51 | `SandboxFixedUpdate.DebugChecKFixedStepCurve` | `private void DebugChecKFixedStepCurve()` |
| 0.50 | `UnityEngine.XR.Interaction.Toolkit.TeleportationProvider.QueueTeleportRequest` | `public virtual bool QueueTeleportRequest(TeleportRequest teleportRequest)` |
| 0.49 | `System.Linq.Expressions.Interpreter.InterpretedFrame.IsJumpHappened` | `internal bool IsJumpHappened()` |
| 0.49 | `UnityEngine.XR.Interaction.Toolkit.BaseTeleportationInteractable.SendTeleportRequest` | `private void SendTeleportRequest(IXRInteractor interactor)` |
| 0.49 | `UnityEngine.XR.Interaction.Toolkit.BaseTeleportationInteractable.UpdateTeleportRequestRotation` | `private void UpdateTeleportRequestRotation(IXRInteractor interactor, ref TeleportRequest teleportRequest)` |
| 0.47 | `Mono.Data.Sqlite.SqliteFunction.Step` | `public virtual void Step(object[] args, int stepNumber, ref object contextData)` |
| 0.44 | `System.Linq.Expressions.Error.AmbiguousJump` | `internal static Exception AmbiguousJump(object p0)` |
| 0.44 | `System.Linq.Expressions.Error.NonLocalJumpWithValue` | `internal static Exception NonLocalJumpWithValue(object p0)` |
| 0.44 | `System.Linq.Expressions.Strings.AmbiguousJump` | `internal static string AmbiguousJump(object p0)` |
| 0.44 | `System.Linq.Expressions.Strings.NonLocalJumpWithValue` | `internal static string NonLocalJumpWithValue(object p0)` |
| 0.44 | `UnityEngine.XR.Interaction.Toolkit.BaseTeleportationInteractable.GenerateTeleportRequest(IXRInteractor,RaycastHit,TeleportRequest)` | `protected virtual bool GenerateTeleportRequest(IXRInteractor interactor, RaycastHit raycastHit, ref TeleportRequest teleportRequest)` |
| 0.44 | `UnityEngine.XR.Interaction.Toolkit.BaseTeleportationInteractable.GenerateTeleportRequest(XRBaseInteractor,RaycastHit,TeleportRequest)` | `protected virtual bool GenerateTeleportRequest(XRBaseInteractor interactor, RaycastHit raycastHit, ref TeleportRequest teleportRequest)` |
| 0.44 | `UnityEngine.XR.Interaction.Toolkit.TeleportationAnchor.GenerateTeleportRequest` | `protected override bool GenerateTeleportRequest(IXRInteractor interactor, RaycastHit raycastHit, ref TeleportRequest teleportRequest)` |
| 0.44 | `UnityEngine.XR.Interaction.Toolkit.TeleportationArea.GenerateTeleportRequest` | `protected override bool GenerateTeleportRequest(IXRInteractor interactor, RaycastHit raycastHit, ref TeleportRequest teleportRequest)` |

## progression (470)

| score | id | signature |
|---|---|---|
| 0.94 | `CheckpointChecker.VehicleCheckpoint_OnCheckpointReached` | `private void VehicleCheckpoint_OnCheckpointReached(VehicleCheckpoint checkpoint, GameObject vehicle)` |
| 0.92 | `NavigationManager.LevelCompleteBalloonSpawn` | `public void LevelCompleteBalloonSpawn()` |
| 0.85 | `ActionOnGamestate.OnLevelComplete` | `public virtual void OnLevelComplete()` |
| 0.81 | `WeightGame.SpawnRoundTargets` | `public void SpawnRoundTargets()` |
| 0.81 | `NavigationManager.LevelCompleteBalloonSpawnCoroutine` | `private IEnumerator LevelCompleteBalloonSpawnCoroutine()` |
| 0.80 | `GameManager.CompleteOptionsBackLevel` | `public bool CompleteOptionsBackLevel()` |
| 0.80 | `TFBGames.Platform.PlatformWrapperLegacy.OnLevelComplete` | `public override void OnLevelComplete()` |
| 0.77 | `AchievementSystem.LevelComplete` | `public void LevelComplete(Level level, float completionTime = 3)` |
| 0.77 | `ConstructionPanel.LevelCompleteFX` | `public void LevelCompleteFX()` |
| 0.77 | `GameManager.LevelComplete` | `public void LevelComplete()` |
| 0.77 | `GameManager.LoadNextLevelForQuest` | `public void LoadNextLevelForQuest(string _id)` |
| 0.77 | `HumanCheats.Cheat_CompleteLevel` | `public void Cheat_CompleteLevel()` |
| 0.77 | `RocketPanel.LevelCompleteFX` | `public void LevelCompleteFX()` |
| 0.77 | `RocketTargetManager.CheckLevelComplete` | `public void CheckLevelComplete(Vector3 _position, RocketTarget _rocketTarget, bool _forceTargetOK = False)` |
| 0.77 | `RocketTargetManager.TellScore` | `public virtual void TellScore(int _score, GameObject _rocket, DartTarget _currenttarget, int _targetScore)` |
| 0.75 | `WeightGame.SpawnRoundObjects` | `private void SpawnRoundObjects()` |
| 0.75 | `SaveSystemState.UnlockQuest` | `public void UnlockQuest(string ID)` |
| 0.74 | `PasswordAnalyzer.UnlockReward` | `private void UnlockReward()` |
| 0.74 | `HumanCheats.CompleteLevelLoad` | `private IEnumerator CompleteLevelLoad()` |
| 0.73 | `Containment.OnTargetComplete` | `public void OnTargetComplete(int done, int needed, ConstructionTarget target, bool isPlaced = True)` |
| 0.73 | `LevelDirector_C0062_molluskParty.WinTheLevelFadeout` | `public void WinTheLevelFadeout()` |
| 0.73 | `LevelDirector_Cutscene.WinTheLevelFadeout` | `public void WinTheLevelFadeout(float fadeTime = 1)` |
| 0.73 | `LevelDirector_base.OnGameComplete` | `public virtual void OnGameComplete()` |
| 0.73 | `LevelDirector_base.OnRocketTargetComplete` | `public virtual void OnRocketTargetComplete(int done, int needed)` |
| 0.73 | `LevelDirector_base.OnTargetComplete` | `public virtual void OnTargetComplete(int done, int needed, ConstructionTarget target, bool isPlaced = True)` |
| 0.73 | `LittleRobotFlightHelper.OnGameComplete` | `public virtual void OnGameComplete()` |
| 0.73 | `LittleRobotFlightHelper.OnTargetComplete` | `public virtual void OnTargetComplete(int done, int needed, ConstructionTarget target, bool isPlaced = True)` |
| 0.73 | `RapController.OnTargetComplete` | `public virtual void OnTargetComplete(int done, int needed, ConstructionTarget target, bool isPlaced = True)` |
| 0.73 | `SpawnPrefab.DoSpawnPrefab` | `public void DoSpawnPrefab()` |
| 0.73 | `UnlockTrigger.TriggerUnlock()` | `public void TriggerUnlock()` |
| 0.73 | `UnlockTrigger.TriggerUnlock(bool)` | `public void TriggerUnlock(bool active)` |
| 0.72 | `DartGameController.TellScore` | `public override void TellScore(int _score, GameObject _rocket, DartTarget _currenttarget, int _rocketScore)` |
| 0.72 | `SROptions.MarkThisLevelAsComplete` | `public void MarkThisLevelAsComplete()` |
| 0.72 | `SROptions.SpawnLevelEndBalloon` | `public void SpawnLevelEndBalloon()` |
| 0.72 | `SROptions.UnlockAllAndResetLevel` | `public void UnlockAllAndResetLevel()` |
| 0.72 | `TFBGames.Platform.PlatformWrapperLegacy.ActivityCompleteTimeTrial` | `public override void ActivityCompleteTimeTrial(TentacularActivity activity, float time)` |
| 0.72 | `ActionOnGamestate.OnLevelCompleteEvent` | (UnityEvent field) |
| 0.71 | `AchievementConnections.LevelComplete` | `private void LevelComplete()` |
| 0.71 | `ContainerRescueManager.LevelComplete` | `private void LevelComplete()` |
| 0.71 | `LevelDirector_base.ToggleSpawnNextButtonAfterLevelDone` | `private void ToggleSpawnNextButtonAfterLevelDone()` |
| 0.70 | `WaterInterface.UpdateWaveMovement` | `public void UpdateWaveMovement()` |
| 0.70 | `GameManager.DoLoadLevel` | `public void DoLoadLevel(Level level, bool asTimeTrial = False)` |
| 0.70 | `GameManager.PlayLevelDoneSFX` | `public void PlayLevelDoneSFX()` |
| 0.69 | `LevelDirector_C101_simpleThrowing_resetto.SpawnResetti_OnPostSpawnResetti` | `private void SpawnResetti_OnPostSpawnResetti(LevelDirector_Resetti resettiLevelDir)` |
| 0.69 | `PasswordAnalyzer.ParachuteRespawnManager_OnOutOfBounds` | `private void ParachuteRespawnManager_OnOutOfBounds(ParachuteRespawnTracker tracker, bool _adddebris = False, bool _useReplacer = True)` |
| 0.69 | `RecycleAllBelow.ParachuteRespawnManager_OnOutOfBounds` | `private void ParachuteRespawnManager_OnOutOfBounds(ParachuteRespawnTracker tracker, bool _adddebris, bool _useReplacer)` |
| 0.69 | `WindZone.ParachuteRespawnManager_OnOutOfBounds` | `private void ParachuteRespawnManager_OnOutOfBounds(ParachuteRespawnTracker tracker, bool _adddebris = False, bool _useReplacer = True)` |
| 0.69 | `GameManager.CurrentLevelIsMenuLevel` | `public bool CurrentLevelIsMenuLevel()` |
| 0.68 | `LevelDirector_base.ToggleAutoLoadNextLevelAfterLevelDone` | `private void ToggleAutoLoadNextLevelAfterLevelDone()` |
| 0.68 | `DG.Tweening.DOTweenAnimation.DOComplete` | `public override void DOComplete()` |
| 0.68 | `LevelDirector_C0049_ResettoHelp.OnGameComplete` | `public override void OnGameComplete()` |
| 0.68 | `LevelDirector_C0050_satellite2.OnGameComplete` | `public override void OnGameComplete()` |
| 0.68 | `LevelDirector_C0050_satellite2.OnTargetComplete` | `public override void OnTargetComplete(int done, int needed, ConstructionTarget target, bool isPlaced = True)` |
| 0.68 | `LevelDirector_C0102.OnGameComplete` | `public override void OnGameComplete()` |
| 0.68 | `LevelDirector_C0102.OnTargetComplete` | `public override void OnTargetComplete(int done, int needed, ConstructionTarget target, bool isPlaced = True)` |
| 0.68 | `LevelDirector_C0200_AntiGravExperiment.OnTargetComplete` | `public override void OnTargetComplete(int done, int needed, ConstructionTarget target, bool isPlaced = True)` |
| 0.68 | `LevelDirector_C0201_AntiGravReveal.OnGameComplete` | `public override void OnGameComplete()` |
| 0.68 | `LevelDirector_C0201_AntiGravReveal.OnTargetComplete` | `public override void OnTargetComplete(int done, int needed, ConstructionTarget target, bool isPlaced = True)` |
| 0.68 | `LevelDirector_C0511_volcano.OnGameComplete` | `public override void OnGameComplete()` |
| 0.68 | `LevelDirector_C0556_Host.OnTargetComplete` | `public override void OnTargetComplete(int done, int needed, ConstructionTarget target, bool isPlaced = True)` |
| ... | 410 more | |

## signal (27)

| score | id | signature |
|---|---|---|
| 0.45 | `ActionOnGamestate.OnTargetPlacedEvent` | (UnityEvent field) |
| 0.45 | `ActionOnGamestate.OnTargetsIncompleteEvent` | (UnityEvent field) |
| 0.45 | `BezierSolution.BezierWalkerWithSpeed.onPathCompleted` | (UnityEvent field) |
| 0.45 | `BezierSolution.BezierWalkerWithTime.onPathCompleted` | (UnityEvent field) |
| 0.45 | `ButtonTrigger.ButtonDown` | (UnityEvent field) |
| 0.45 | `ButtonTrigger.ButtonUp` | (UnityEvent field) |
| 0.45 | `CrystalEnergyBase.OffEvent` | (UnityEvent field) |
| 0.45 | `CrystalEnergyBase.OnEvent` | (UnityEvent field) |
| 0.45 | `DeactivateInWater.OnEvent` | (UnityEvent field) |
| 0.45 | `DispenserWheelController.leverBackward` | (UnityEvent field) |
| 0.45 | `DispenserWheelController.leverForward` | (UnityEvent field) |
| 0.45 | `GenericPhysicalButtonListener.pressEvent` | (UnityEvent field) |
| 0.45 | `HingeSnap.Close` | (UnityEvent field) |
| 0.45 | `HingeSnap.Open` | (UnityEvent field) |
| 0.45 | `HumanCheats.HumanCheat.cheatEvent` | (UnityEvent field) |
| 0.45 | `JointBreakCallback.JointBreak` | (UnityEvent field) |
| 0.45 | `RemoteDetonator.OnDetonation` | (UnityEvent field) |
| 0.45 | `Stacked.Timer.TimeOver` | (UnityEvent field) |
| 0.45 | `SwitchButtonPhysical.OffEvent` | (UnityEvent field) |
| 0.45 | `SwitchButtonPhysical.OnEvent` | (UnityEvent field) |
| 0.45 | `TentacleTriggerButton.ButtonDown` | (UnityEvent field) |
| 0.45 | `TentacleTriggerButton.ButtonUp` | (UnityEvent field) |
| 0.45 | `TentacleTriggerButtonNew.ButtonDown` | (UnityEvent field) |
| 0.45 | `TentacleTriggerButtonNew.ButtonUp` | (UnityEvent field) |
| 0.45 | `TimeChanger.TimeChanged` | (UnityEvent field) |
| 0.45 | `UniversalRemote.pressEvent` | (UnityEvent field) |
| 0.45 | `VehicleDestructionListener.DestructionEvent` | (UnityEvent field) |

## status (20)

| score | id | signature |
|---|---|---|
| 0.77 | `Glue.BurnOutMagnetShock` | `public void BurnOutMagnetShock()` |
| 0.70 | `EntityLoadManager.Freeze` | `public void Freeze()` |
| 0.70 | `EntityLoadManager.UnFreeze` | `public void UnFreeze()` |
| 0.67 | `GlueTools.BurnOutIfMagnetShock` | `public static bool BurnOutIfMagnetShock(Transform _trans)` |
| 0.64 | `EntityLoadManager.FreezeEntities` | `private void FreezeEntities()` |
| 0.61 | `Glue.BurnOutMagnet` | `public void BurnOutMagnet()` |
| 0.61 | `Glue.ShockDeactivation` | `public void ShockDeactivation(bool _disconnect = False)` |
| 0.61 | `Glued.GluedBurnOutConnectedMagnets` | `public void GluedBurnOutConnectedMagnets()` |
| 0.59 | `ConstructionTargetSpawnFreeze.UnSpawnFreeze` | `private void UnSpawnFreeze(Grabbable _grabbable)` |
| 0.58 | `ElectricalShock.DoShock` | `private IEnumerator DoShock()` |
| 0.56 | `GlueTools.BurnOutConnected` | `public static void BurnOutConnected(Transform _trans)` |
| 0.56 | `GlueTools.BurnOutIfMagnet` | `public static void BurnOutIfMagnet(Transform _trans)` |
| 0.55 | `Glue.VisualBurnOut` | `private void VisualBurnOut()` |
| 0.55 | `System.Runtime.Remoting.Contexts.Context.Freeze` | `public virtual void Freeze()` |
| 0.50 | `PXR_Plugin.System.UPxr_FreezeScreen` | `public static void UPxr_FreezeScreen(bool freeze)` |
| 0.50 | `Unity.XR.PXR.PXR_System.FreezeScreen` | `public static void FreezeScreen(bool freeze)` |
| 0.44 | `System.Xml.XmlTextReaderImpl.ParseAttributeValueSlow` | `private void ParseAttributeValueSlow(int curPos, char quoteChar, XmlTextReaderImpl.NodeData attr)` |
| 0.42 | `Internal.Runtime.Augments.RuntimeThread.Sleep` | `public static void Sleep(int millisecondsTimeout)` |
| 0.42 | `PXR_Plugin.System.UPxr_Sleep` | `public static void UPxr_Sleep()` |
| 0.42 | `System.Threading.Thread.Sleep` | `public static void Sleep(int millisecondsTimeout)` |

## ui (351)

| score | id | signature |
|---|---|---|
| 0.73 | `DG.Tweening.DOTweenAnimation.DOPause` | `public override void DOPause()` |
| 0.73 | `DG.Tweening.DOTweenAnimation.DOPauseAllById` | `public void DOPauseAllById(string id)` |
| 0.73 | `DG.Tweening.DOTweenAnimation.DOTogglePause` | `public override void DOTogglePause()` |
| 0.72 | `HumanWaypointController.EndPause` | `private void EndPause()` |
| 0.72 | `ReplicatorGloveUI.HandleMenuTween` | `private void HandleMenuTween(bool show, bool immediate = False, bool setMode = False)` |
| 0.70 | `BubbleToCharacter.PauseMainConvoAfterInsert()` | `public void PauseMainConvoAfterInsert()` |
| 0.70 | `BubbleToCharacter.PauseMainConvoAfterInsert(bool fullPause =)` | `public void PauseMainConvoAfterInsert(bool fullPause = False)` |
| 0.70 | `GameManager.LoadMainMenuScene` | `public void LoadMainMenuScene()` |
| 0.70 | `GameManager.LoadMenuScene` | `public void LoadMenuScene(bool forceReload = False)` |
| 0.70 | `NavigationManager.MenuDown` | `public void MenuDown(VRControllerMapper controller)` |
| 0.70 | `ReplicatorGloveUI.ChangeMenu` | `public void ChangeMenu(bool immediate = False)` |
| 0.70 | `rotation.clickOff` | `public void clickOff()` |
| 0.70 | `rotation.clickOn` | `public void clickOn()` |
| 0.68 | `TMPro.TMP_ScrollbarEventHandler.OnPointerClick` | `public void OnPointerClick(PointerEventData eventData)` |
| 0.68 | `Technie.VirtualConsole.VrDebugDisplay.OnNextPanel` | `public void OnNextPanel()` |
| 0.68 | `Technie.VirtualConsole.VrDebugDisplay.OnPrevPanel` | `public void OnPrevPanel()` |
| 0.68 | `UnityEngine.EventSystems.EventTrigger.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.68 | `Valve.VR.Extras.SteamVR_LaserPointer.OnPointerClick` | `public virtual void OnPointerClick(PointerEventArgs e)` |
| 0.65 | `GameAnalyticsSDK.GameAnalytics.PauseTimer` | `public static void PauseTimer(string key)` |
| 0.65 | `LevelDirector_C7001_Sister.PauseConvo` | `public void PauseConvo(LevelDirector_base _levelDirector)` |
| 0.65 | `LevelDirector_Sandbox.ButtonMenu` | `public void ButtonMenu()` |
| 0.65 | `SROptions.LoadMenu` | `public void LoadMenu()` |
| 0.65 | `SROptions.UnlockAllToMenu` | `public void UnlockAllToMenu()` |
| 0.64 | `GloveDependantVisibility.ReplicatorGloveUI_OnMenuChange` | `private void ReplicatorGloveUI_OnMenuChange(bool isOpen, ReplicatorGloveUI.Item mode)` |
| 0.64 | `GloveFileUI.MenuChange` | `private void MenuChange(bool isOpen, ReplicatorGloveUI.Item mode)` |
| 0.64 | `GloveFileUI.ToMenu` | `private void ToMenu()` |
| 0.64 | `GloveHelpUI.MenuChange` | `private void MenuChange(bool isOpen, ReplicatorGloveUI.Item mode)` |
| 0.64 | `HumanWaypointLines.ReplicatorGloveUI_OnMenuChange` | `private void ReplicatorGloveUI_OnMenuChange(bool isOpen, ReplicatorGloveUI.Item mode)` |
| 0.64 | `LaserWatch.MenuChange` | `private void MenuChange(bool isOpen, ReplicatorGloveUI.Item mode)` |
| 0.64 | `PauseManager.PauseCheck` | `private void PauseCheck()` |
| 0.64 | `PauseManager.PauseGame` | `private void PauseGame(bool paused = True)` |
| 0.64 | `RecyclerMenuUI.MenuChange` | `private void MenuChange(bool isOpen, ReplicatorGloveUI.Item mode)` |
| 0.64 | `ReplicatorGloveUI.HideMenu` | `private void HideMenu()` |
| 0.64 | `ReplicatorMenuUI.MenuChange` | `private void MenuChange(bool isOpen, ReplicatorGloveUI.Item mode)` |
| 0.64 | `SandboxSelector.CheckForMenu` | `private void CheckForMenu()` |
| 0.64 | `TimeChanger.PauseManager_OnGamePaused` | `private void PauseManager_OnGamePaused(bool isPaused)` |
| 0.63 | `DG.Tweening.DOTweenPath.DOPause` | `public override void DOPause()` |
| 0.63 | `DG.Tweening.DOTweenPath.DOTogglePause` | `public override void DOTogglePause()` |
| 0.63 | `SRDebugger.UI.Controls.MultiTapButton.OnPointerClick` | `public override void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `SRF.UI.Layout.VirtualVerticalLayoutGroup.OnPointerClick` | `public void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `SRF.UI.LongPressButton.OnPointerClick` | `public override void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `SRF.UI.SRNumberSpinner.OnPointerClick` | `public override void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `TMPro.TMP_Dropdown.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `TMPro.TMP_InputField.OnControlClick` | `public void OnControlClick()` |
| 0.63 | `TMPro.TMP_InputField.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `UnityEngine.Playables.PlayableBehaviour.OnBehaviourPause` | `public virtual void OnBehaviourPause(Playable playable, FrameData info)` |
| 0.63 | `UnityEngine.Timeline.ActivationControlPlayable.OnBehaviourPause` | `public override void OnBehaviourPause(Playable playable, FrameData info)` |
| 0.63 | `UnityEngine.Timeline.BasicPlayableBehaviour.OnBehaviourPause` | `public virtual void OnBehaviourPause(Playable playable, FrameData info)` |
| 0.63 | `UnityEngine.Timeline.DirectorControlPlayable.OnBehaviourPause` | `public override void OnBehaviourPause(Playable playable, FrameData info)` |
| 0.63 | `UnityEngine.Timeline.ParticleControlPlayable.OnBehaviourPause` | `public override void OnBehaviourPause(Playable playable, FrameData info)` |
| 0.63 | `UnityEngine.Timeline.PrefabControlPlayable.OnBehaviourPause` | `public override void OnBehaviourPause(Playable playable, FrameData info)` |
| 0.63 | `UnityEngine.Timeline.TimeControlPlayable.OnBehaviourPause` | `public override void OnBehaviourPause(Playable playable, FrameData info)` |
| 0.63 | `UnityEngine.Timeline.TimeNotificationBehaviour.OnBehaviourPause` | `public override void OnBehaviourPause(Playable playable, FrameData info)` |
| 0.63 | `UnityEngine.UI.Button.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `UnityEngine.UI.Dropdown.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `UnityEngine.UI.InputField.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `UnityEngine.UI.Toggle.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `DG.Tweening.DOTweenModuleAudio.DOPause` | `public static int DOPause(AudioMixer target)` |
| 0.63 | `DG.Tweening.DOTweenModuleAudio.DOTogglePause` | `public static int DOTogglePause(AudioMixer target)` |
| 0.62 | `Unity.XR.PXR.DemoController.OnClick` | `private void OnClick(GameObject btnObj)` |
| ... | 291 more | |

