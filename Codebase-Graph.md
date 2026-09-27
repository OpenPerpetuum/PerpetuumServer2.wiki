# Graph Report - src  (2026-09-27)

## Summary
- 20656 nodes · 34887 edges · 2723 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `ILootItemRepository` - 3 edges
2. `PackItems` - 3 edges
3. `IWeatherService` - 3 edges
4. `UnpackItems` - 3 edges
5. `ListContainer` - 3 edges
6. `RelocateItems` - 3 edges
7. `LootItemRepository` - 3 edges
8. `UnstackAmount` - 3 edges
9. `Perpetuum.Items.Helpers` - 2 edges
10. `Perpetuum.Modules` - 2 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, SetMaxSessions(), Secure(), ZoneDrawBlockingByDefinition(), ZoneDisableDegrade(), ListRelics(), ZoneSetTilesAntiPlant(), ZoneSetPlantSpeed() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, ApplyPvPEffect(), ApplyEffect(), ApplyEffectPropertyModifiers(), AddToZone(), ActualMassProperty(), AddProperty() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, AddToSelectedTargets(), AddToSelectedPlantMinerals(), CollectActiveCPRGDefinitions(), CalculateEp(), GenerateSuccessInfoForTest(), GenerateStructureHash(), CreateFromRecord() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, ReferenceEquals(), Perpetuum.Accounting.Characters, IsInTraining(), IsFriend(), TransferCredit(), TechTreeNodeUnlocked(), ToString() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, WriteFQLog(), UpdateVisibilityOf(), OnBroadcastPacket(), LoadPlayerAndAddToZone(), OnAggression(), TeleportToPositionAsync(), SetSession() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, HarvestPlantRandomTarget(), GenerateResearchResultAsSecondaryDefinition(), GetLevelMultiplier(), KillRandomTarget(), ItemSupplyRandomTarget(), if() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, return(), RemoveMember(), GetTransactionHistory(), GetOrThrow(), GetRoleFromSql(), GetMembersByRole() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, SendPacketToLooters(), SendLootListToLooters(), SendLootListToPlayer(), LootListPacketBuilder(), Looters() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, ToDictionary(), SwitchEventInfo(), OnHandleMissionEvent(), LootZoneTarget(), SummonNpcEggZoneTarget(), SummonEggEventInfo() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, Dispose(), Decode(), ReadPositionArray(), ReadPosition(), ReadPoint(), while() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, GetWallet(), GetTransactionHistory(), FreeLockedEp(), foreach(), AddExtensionPoints(), AccountTransactionLogEvent() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, OnDispose(), OnDisconnected(), HandleModuleUse(), HandleLockUnit(), HandleRemoveLock(), HandleReleaseLoot(), HandleTakeLoot() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, HarvestPlantMissionTarget(), GenerateMissionTargetFromConfigRecord(), FindArtifactRandomTarget(), DrillMineralMissionTarget(), DockInMissionTarget(), ScanMineralRandomTarget() (+37 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, GetJoinTime(), GetJoinEnd(), IsStandingMatch(), IsJoinPeriodExpired(), CleanUpCharacterLeave(), AddLeaveEntry() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): Outpost.cs, IsDockingAllowed(), IntrusionEvent(), IntrusionLogEvent, GetInfoDictionary(), GetFacilityLevelFromStack(), GetFacilityPointsSpent(), GetEffectBonusStabilityThreshold() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, LoadConnectionsFromSql(), LazyInitConstructionRadiusByEgg(), LazyInitBlockingRadiusByEgg(), IsUnitOrEggOwnedByCorp(), IsAnyBlockingInRangeWithBeams(), HandleNodeDead(), GetUpdateDictionary() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, RealMaxSlotsPerCharacter(), ProcessConnectionInfo(), ProcessInfo(), PrepareResearchKitMerge(), PerpetuumException(), PBSResearchLabFacility() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, ResolveLocation(), ResolveGenericLocation(), SearchForMinimalAmountOfStructures(), SearchForMinimalAmountOfSpots(), Scale(), PostLoadedAsConfigTarget(), Perpetuum.Services.MissionEngine.MissionTargets (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, while(), using(), Reprocess(), ResearchItem(), return(), CalculateEp(), ActivityEvent() (+36 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, Update(), ToVulnerable(), VulnerableState(), ModifyReinforceEnd(), IReinforceState, Init() (+35 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, Factory(), AdvanceTarget_Teleport(), CreateDeliveryHelper(), AdvanceTarget_Research(), AdvanceTarget_ReachPosition(), AdvanceTarget_Prototype(), AdvanceTarget_PopNpc() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, GetCorporationPostFixByMissionCategory(), GetBonusMultiplierDictionary(), GetCompleteMissionLine(), FilterStartItems(), CreateSlimMissionInfo(), CreateLocationsDictionary(), FilterRequiredExtensions() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_fetch_item(), Visit_MissionTarget_dock_in(), Visit_MissionTarget_drill_mineral(), Visit_MissionTarget_loot_item(), Visit_MissionTarget_kill_definition(), Visit_MissionTarget_lock_unit(), Visit_MissionTarget_reach_position() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, GetVendorEid(), GetWeekStart(), GetTax(), IsVisible(), InsertVendorBuyOrder(), IsOnTrainingZone(), IsOnGammaZone() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, AcceptVisitor(), GenerateTerritoryDictionary(), foreach(), DoExplosion(), DoCleanUpWork(), GetOwnerRefundMultiplier() (+30 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.05
Nodes (37): Position.cs, CompareTo(), Abs(), AddToZ(), Clamp(), GetPositionTowards2D(), GetHashCode(), GetEightNeighbours() (+29 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, ActiveModule, ActiveState(), CheckAmmo(), AmmoUnloadState(), catch(), AmmoLoadState() (+29 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): Robot.cs, VisitRobotComponents(), UpdateVisibilityOf(), VisitModules(), UseItem(), OnLockError(), OnEnterZone(), OnDeleteFromDb() (+28 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, DeleteParticipants(), CreateTargetsInProgress(), ComputeParticipantBonusMultiplier(), GetFinalReward(), foreach(), for(), MissionInProgress() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, using(), SignOut(), Start(), catch(), OnCharacterDeselected(), ISession (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, GetChar(), GetByte(), GetBytes(), GetBoolean(), GetDataTypeName(), GetData() (+25 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, BreakConnection(), AttachConnection(), ContainsConnection(), DebugInfo(), CollectNodes(), GetConnectionByObject() (+25 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreateDecorBlockingMap(), CreateControlFlagMap(), CreateControlMap(), CreateMineralsToNormalizedBitmap(), CreateIslandMaskMap(), CreateMineralBitmaps(), CreateGroundTypeMap() (+24 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, AcceptVisitor(), GenerateMyDictionary(), Filter(), FilterWork(), DeleteByStrucureEid(), MissionTargetInProgressFactory(), MakeName() (+24 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, ProcessSeasonEnd(), OnSessionAdded(), Perpetuum.Services.Seasons, NotifyOnlinePlayersSeasonStarted(), foreach(), if() (+24 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, InvalidOperationException(), MarkLeaderboardDelivered(), MarkObjectiveBonusAwarded(), InsertRedeemableItems(), HasFutureClone(), InsertRedeemableItem(), foreach() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, CheckOwner(), DeleteAllByFacilityEid(), CountLinesForCharacter(), CreateCalibratedLine(), DecreaseRounds(), Factory(), DeleteById() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, ShouldFlee(), switch(), Position(), Perpetuum.Zones.NpcSystem, ProcessIndustrialTarget(), GetActiveHostiles(), CalculateMaxCombatRange() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): Mill.cs, OnRemoveFromGame(), PerpetuumException(), Perpetuum.Services.ProductionEngine.Facilities, CalculateFinalProductionTimeSeconds(), CalculateFinalMaterialMultiplier(), using(), RemoveStorage() (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, GetItemShop(), GetDockingBaseDetails(), Exists(), GetCharacters(), GetPublicCorporationHangarStorage(), GetPublicContainer() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, OnUpdate(), OnEnterZone(), LogTransaction(), Kill(), SetConfig(), Rift() (+23 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, fixed(), AppendUtf8String(), AtEnd(), AppendObject(), AppendPoint(), AppendDouble(), Perpetuum (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): Outpost.cs, InformPlayersOnZone(), InformAllPlayers(), if(), InsertIntrusionLog(), InsertDockingRightsLog(), InsertIntrusionEffectLog(), SetProductionPoints() (+22 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, GetSlotExtensionBonus(), GetProductionTimeSeconds(), GetShortenedProductionTime(), EndProduction(), AddChild(), CancelProduction(), MyMissionLocationId() (+21 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, WarmupEnergyState(), OnUpdateToDb(), OnEnterZone(), OnOnlineStatusChanged(), OnUpdate(), RefreshInfo() (+21 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, IsInLockingRange(), GetSecondaryLocks(), if(), while(), OnOwnerPropertyChanged(), OnLockError() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionTargets, MissionTargetRunsOnZone(), MissionTargetProduction(), MassproduceMissionTarget(), ReachPositionMissionTarget() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, DeliverTransportAssignmentAsync(), ContainerDestroyed(), CleanUpExpiredAssignmentsAsync(), CleanUpExpiredAssignments(), GetRunningTransportAssignmentWrapperEids(), GetRunningTransportAssignments(), GetOrCreateTransportStorage() (+20 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, NotImplementedException(), MarketOrderRepository(), Insert(), IMarketOrderRepository, Perpetuum.Services.MarketEngine, UpdatePrice() (+20 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, OnUpdate(), OnDeviceCreated(), OnInsertToDb(), OnEnterZone(), OnDead(), ICharactersRegistered, Init() (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, GetInfoDictionaryForMember(), foreach(), Get(), DeleteVote(), GetVoteEntries(), GetVote(), GetOrThrow() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, lock(), if(), GetTargetInProgress_and_missionInProgressByTargetType(), MissionTargetAdvancedSingle(), MissionTargetAdvanced(), MissionTargetAdvancedAsync() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, SendNodeDead(), Perpetuum.Zones.PBS, return(), IPBSObject, IPBSFeedable, IPBSCorePump (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, ZoneSession(), WriteFQLog(), WriteLocalChatLog(), WritePacketLog(), OnStopped(), LogoutRequest(), LogGenxyException() (+19 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, Announcement(), DeleteChannel(), CreateChannel(), GetChannelByName(), GetAllChannels(), GetBannedCharacters(), DiscordPinnableMessage() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.08
Nodes (26): Container.cs, CheckAccessAndThrowIfFailed(), AddChild(), CheckAccess(), AcceptVisitor(), UnstackItem(), OnDeleteFromDb(), IsLogging() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, RemoveViewer(), UnRegisterCharacterFromDocument(), CorporationDocumentViewer, CashInCreditForDocument(), CheckOwnerAccess(), CheckRegisteredAccess() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertPositionArray(), ConvertNumber(), ConvertPoint(), ConvertPosition(), ConvertULong(), ConvertString(), ConvertStringArray() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, GetMaterialExtensionBonus(), GetFacilityInfo(), GetAdditiveComponentForTime(), GetAdditiveComponentForMaterial(), StartPrototype(), return() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, GetBulletinList(), GetBulletin(), foreach(), GetBulletinEntries(), UpdateEntry(), ToDictionary() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.08
Nodes (26): Zone.cs, Update(), Stop(), ToString(), OnGangCreate(), OnConnectionAccepted(), OnCharacterDeselected(), LoadUnits() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): Character.cs, GetCurrentDockingBase(), GetCorporation(), GetCacheKey(), Get(), WriteValueToDb(), SetExtensions(), SetExtension() (+18 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): Entity.cs, ClearChildren(), AcceptVisitor(), AddManyChild(), AddChild(), RebuildTree(), Save(), Perpetuum.EntityFramework (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, OnIsRecurringChanged(), OnCurrentStepChanged(), OnEndTimeTextChanged(), OnEndTimeChanged(), Back(), ApplyTimeText(), Finish() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, CalculateDurationSeconds(), cast(), PerpetuumException(), LoadReservedItems(), IProductionInProgressRepository, Perpetuum.Services.ProductionEngine, GetCorporationPaidProductionsByCharacter() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (25): SAP.cs, GetWinnerCorporationEid(), GetPlayersWithScore(), GetWinnerCorporation(), GetPlayerTopScores(), SAP(), Perpetuum.Zones.Intrusion, RemoveFromZone() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, ScalePrimaryQuantityByType(), ScaleMineralAmount(), ScaleNpcAmount(), ScalePlantFruitAmount(), GetDefinitionFromMissionItemsPool(), CopyZoneInfo(), GetCalibrationProgramFromPool() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, OnDeath(), OnAggro(), OnDamageTaken(), OnDeAggro(), CommunicateAggression(), CommunicateDeath() (+17 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, SelectPrimaryTarget(), RunModules(), Perpetuum.Zones.NpcSystem.AI, SetLock(), IsLockValidTarget(), if() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, ToDictionary(), TakeOver(), SetPBSObjectHelper(), SaveHelpersToDb(), SendNodeUpdate(), SetOnlineStatus() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, ThrowIfError_invokes_the_exception_action_before_throwing(), ThrowIfEqual_invokes_the_exception_action_before_throwing(), ThrowIfEqual_throws_on_equality_and_returns_the_value_otherwise(), Perpetuum.Tests.Unit, ThrowIfTrue_and_ThrowIfFalse_are_mirror_images(), ThrowIfNotNull_throws_when_the_value_is_present() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, SaveGeneral(), SeasonDetailViewModel(), AddTier(), Activate(), AddLeaderboardReward(), AddObjective(), RemoveObjective() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, FindMissionInProgressByMissionId(), for(), GetBonusMultiplierForMissionStart(), GetMissionCountData(), Factory(), CollectRunningGangMissions(), DecreaseBonus() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, while(), switch(), Update(), using(), ResetState(), PopulateZone() (+16 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, Update(), Perpetuum.Robots, RobotComponent(), ToDictionary(), UpdateRelatedProperties(), UpdateAllProperties(), IsValidModuleSlot() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, HasAnyCachedTarget(), IsMissionTargetLoadedForPositionAndDefinition(), InitMissions(), GetTargetsForMissionStructure(), SignalParticipationByLocking(), TryGetLinkedTargetOrderForContainer(), TryGetLinkedTargetOrder() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, DrawResultOnBitmap(), CleanUpOneSpot(), CheckConditionsAroundPosition(), DrawEllipseOnPoint(), if(), foreach() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, IsInRange(), NullRoamingState(), IsValidSpawnPosition(), IsDeadAndExiting(), Enter(), DoSpawning() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, WriteLog(), UpdateHostile(), Update(), ReturnToHomePosition(), SetPrimaryDwellTime(), TryMakeFreeLockSlotFor(), SelectPrimaryTarget() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, GetCleanDamages(), DealDamageToPosition(), DoAction(), GenerateHeat(), DoDamageToPosition(), Perpetuum.Modules.Weapons (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, GetVotesByGroup(), GetVote(), GetVoteEntries(), GetMyOpenVotes(), ToDictionary(), Perpetuum.Groups.Corporations (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, GetChannelByName(), GetBannedCharacters(), CreateChannel(), DeleteChannel(), GetAllChannels(), Talk() (+15 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, GetConditions(), foreach(), CountInsurances(), CleanUpOnCorporationLeave(), CheckInsuranceOnDeath(), AddInsurance(), GetInsuranceState() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, catch(), ApplyEffect(), PBSEffectNode(), OnUpdate(), OnUpdateToDb(), OnWarmUpCycle(), foreach() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, select(), TryGetDockingBaseEidForMarketEid(), Perpetuum.Services.MarketEngine, Init(), InsertAveragePrice(), MarketHandler() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, CollectHangarRentAsync(), CheckAccessAndThrowIfFailed(), CollectHangarRent(), catch(), AddItem(), AcceptVisitor(), TryFindContainerRoot() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, TileUpdateInfo(), UnsubscribeLayerUpdatedEvents(), SubscribeLayerUpdatedEvents(), Perpetuum.Zones.Terrains, TerrainUpdateInfo(), switch() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, GetAdditiveComponentForTime(), CreateWithRandomEID(), EndProduction(), GetAdditiveComponent(), CalculateNominalResearchTimeSeconds(), Perpetuum.Services.ProductionEngine.Facilities, MoveItemsToStorage() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals, SetValue(), Update(), GetNearestMineralPosition(), GetHashCode(), for() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): Player.cs, using(), ApplyPvPEffect(), AddInCombatWith(), ApplyEffect(), ApplyHighwayEffect(), foreach(), DieAndDropLoot() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, ToDictionary(), Perpetuum.Modules, SendAmmoUpdatePacketToPlayer(), switch(), Update(), UpdateRelatedProperties(), UpdateAllProperties() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, InitProductionDescriptions(), if(), GetFacility(), InitLoadFacilities(), ProductionProcessor(), PerpetuumException(), LoadProductionsInProgress() (+14 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, PackageRepository(), MainViewModel(), OnCurrentModeChanged(), OpenSettings(), ApplyPendingTranslationKeys(), AutoMarketRepository(), AddStubChange() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, SetTriggeredMissions(), MissionDataCache(), ResetMissionDataCache(), PerpetuumException(), CollectRandomMissionsByLocation(), CheckSuccessAndFailMissions(), CollectConfigMissionByLocation() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, IsPlayer(), GetTransmitRadius(), IsCoreFull(), IsPlaceableOutsideOfDockingbaseRange(), GetMiniDebugInfo(), GetCoreTransferred(), GetItemWorkRangeOrDefault() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_kill_definition(), Visit_MissionTarget_RND_find_artifact(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget(), Perpetuum.Services.MissionEngine.MissionTargets (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, FreeLockedEp(), ExtensionSubscriptionStart(), CalculateCurrentEp(), AddExtensionPointsSpent(), UnlockEpAndReset(), Perpetuum.Accounting (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, AddMissionInProgress(), UpdateExpiredMissions(), using(), SpawnStartItemsForConfigMissions(), MissionExpireCycle(), SetMissionBonus(), RemoveCollector() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, lock(), OnSave(), OnUnitDamageTaken(), ModifyConstructionLevel(), RemoveFromZone(), Perpetuum.Zones.PBS, PBSObjectHelper() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, VisitWarmUpState(), Update(), VisitActiveState(), VisitEnergyState(), WarmUpRawCoreState(), Perpetuum.Zones.PBS, IEnergyStateFactory (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, action(), ForEachAll(), CountPlantsInArea(), BuildLayerUpdatePacket(), areaAction(), DamageToPlant(), GetMaterialTypeAtPosition() (+13 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, AddEquipmentSetsMergeAsync(), AddActivityRatesAsync(), AddEquipmentSetMembersAsync(), var(), if(), Perpetuum.AdminTool.Export (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.10
Nodes (21): Item.cs, BuildPropertiesDictionary(), AddProperty(), AcceptVisitor(), CheckOwnerCharacterAndCorporationAndThrowIfFailed(), Initialize(), GetChangedProperties(), GetPropertyModifier() (+13 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, foreach(), Enter(), FillModuleActivators(), FindNewAttackPosition(), FindNewAttackPositionAsync(), ToEscortCombatDroneAI(), ReturnToHomePosition() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, Exception(), ArgumentOutOfRangeException(), catch(), ReadMissionInProgressByGuid(), PlaceRandomPoint(), UpdateMissionStructure(), RenumberDisplayOrders() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): Channel.cs, SendAddMemberToAll(), Perpetuum.Services.Channels, RemoveMember(), IsOnline(), SetId(), SendMessageToAll(), SendMemberOnlineStateToAll() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, CreateWarmUpEnergyState(), AcceptVisitor(), CreateActiveEnergyState(), LockHostile(), GetCoreMinimumFromModules(), GetDebugInfo(), HandlePBSEvent() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, GetContainer(), CashInOnSubmit(), Expired(), PayOutReward(), InsertToDb(), GiveUpAssignment(), PayCollateralToPrincipal() (+12 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, UnsubscribeLockEvents(), Perpetuum.Robots, ResetLocks(), SetPrimaryLock(), SubscribeLockEvents(), IsLocked() (+12 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, SteamEncryptedAppTicket_GetTicketAppID(), SteamEncryptedAppTicket_BUserIsVacBanned(), SteamEncryptedAppTicket_BUserOwnsAppInTicket(), SteamEncryptedAppTicket_BIsTicketForApp(), GetSteamIdAsString(), GetSteamId() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.11
Nodes (19): Mission.cs, Perpetuum.Services.MissionEngine.Missions, MatchStandingToLevel(), ToDictionary(), RandomMission(), GetTypeRelatedExtensionBonus(), GetHitMitigationBonus(), GetMissionAverageSeconds() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, Repair(), Perpetuum.Items, SendErrorMessageToOwner(), StackMany(), GetOwnerAsCharacter(), CheckEnablerExtensionsAndThrowIfFailed() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, SendLootListToLooters(), PinCodePacketBuilder(), PutLoots(), OnEnterZone(), HasAccess() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, GenerateHeat(), CreateBeam(), DoHarvesting(), foreach(), catch(), AddProperty() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, ProcessAll(), return(), Perpetuum.Zones.Terrains, IsCloserThan(), GetPlantTypeCountFromRange(), GetBlockInfo(), GetNewPlantRule() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, return(), OnUpdate(), PBSActiveObjectAction(), Perpetuum.Zones.PBS.HighwayNode, OnOnlineStatusChanged(), OnEnterZone(), OnConnectionDeleted() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, OnCompleted(), GetPlayer(), HandleRequest(), GetContainer(), CheckContainer(), CheckActiveModules() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, GetRemoteChannelByEid(), foreach(), GetRemoteChannel(), GetRemoteChannelByUnit(), while(), ReleaseRemoteChannel() (+11 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, PushPlayersFromPosition(), InsertPBSLog(), if(), LogDockingBaseLoot(), CollectConditions(), CheckRangeToOtherBases(), CheckZoneForDeployment() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, foreach(), CorporationMessageSender(), Enqueue(), Perpetuum, MessageInfo, lock() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, ToDictionary(), Perpetuum.Groups.Gangs, SetMember(), RemoveMember(), CanInvite(), Gang() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, RemoveItemsByCategoryFlags(), RemoveAll(), MarketHelper(), InsertGammaPlasmaOrders(), Init(), LoadDefaultMarketsToDictionary() (+11 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, IsWallInLastFewStates(), IsHealthOnMaximum(), if(), IsPlantOnMaximumState(), HealPlant(), UnHealPlant() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Update(), IsEmpty(), GetAll(), GetByDefinition(), ILootItemRepository (+10 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, OnCloneInventoryChanged(), OnCloneHeadChanged(), nameof(), NewRobotDialogViewModel(), OnCloneChassisChanged(), BuildPartItems(), SeedTranslations() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, AddDirectPresenceToPosition(), DropLootFromSecondaryDefinition(), AttachToNpc(), AddToDictionary(), CanHandleMissionEvent(), SendReportToMissionEngine(), Log() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, Timeout(), ToDictionary(), ToString(), FromRecrod(), DecreaseBonus(), AdvanceBonus() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, WithOk(), WithException(), ToOnlineCharacters(), WithEmpty(), ToClient(), WrapToResult(), ToAll() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.11
Nodes (18): NewRobotDialog.xaml.cs, PickCategoryMain_Click(), PickPrototypeAttribute_Click(), PickPrototypeCategory_Click(), PickCategoryLeg_Click(), PickCategoryChassis_Click(), PickCategoryInventory_Click(), PickCategoryHead_Click() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, return(), RunModules(), WriteLog(), ToGatheringIndustrialDroneAI() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, if(), ExportAsync(), foreach(), AddTechTreeNodePricesAsync(), while(), VarName() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, IUnitDespawnHelper, DespawnStrategy(), Create(), HasEffectOrPending(), if(), UnitDespawnStrategy() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, if(), GetOutpostName(), GetStateMessage(), HandleMessage(), SapStateAnnouncer(), Strip() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, GetFiles(), CreateDirectory(), Exists(), CreatePath(), FileSystem(), ReadAllLines() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.11
Nodes (18): Npc.cs, OnEnterZone(), HandleNpcDead(), IsHostileFor(), OnDead(), HandleNpcDeadAsync(), return(), ShouldFlee() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, while(), unchecked(), RotateLeft(), Normalize(), Perpetuum, Ratio(), ToInt() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, SendEntryMessage(), OnPlayerExitZone(), OnPlayerEnterZone(), Perpetuum.Services.Strongholds, UpdatePlayerState(), StrongholdPlayerStateManager() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, UpdatePresence(), SpawnRandom(), ToString(), Update(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, IsSpawned() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, for(), AcceptVisitor(), CreateNode(), GetNodesWithinRange(), HasMineral(), GetNode(), IsNPCSpawningOre() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithSapDefinition(), WithSapEntityID(), WithOverrideRelations(), WithPoints(), StabilityAffectingEvent, Perpetuum.Services.EventServices.EventMessages (+10 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, GetChildrenCount(), GetChildByDefinition(), Delete(), Update(), Perpetuum.EntityFramework, LoadRawTree() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.12
Nodes (17): Market.cs, PayOutToSeller(), return(), SeasonActivityEvent(), RecordWeeklyRawMatPurchase(), BuyOrderFulfilledToCharacter(), FiniteVendorBuyOrderTakesTheItem(), ForceInsertAveragePrice() (+9 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, Perpetuum.Zones.Terrains.Terraforming.Operations, GetSlopeFromBuffer(), for(), ITerraformingOperation, TryDoOperationAndCheckAffectedBySlope(), TerraformingOperationVisitor, tileAction() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, UseRemoteChannel(), Perpetuum.Modules, SetupEffect(), RemoteControllerModule(), OnAction(), HasFreeBandwidthFor() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, CalculateAllRewards(), MissionRewardItemSelector(), if(), Init(), MissionRewardCalculator(), CollectStandingChanges() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, Add(), Delete(), CreateLootItemFromRecord(), Update(), LootItemRepository (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, HandleLottery(), HandlePaint(), HandleRequest(), HandleRespecToken(), UseLotteryItem(), using() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, OnUpdate(), if(), OnActiveCycle(), GetCoreDemand(), GetKickStartCoreRatio(), WarmUpCycleWork(), ToActiveState() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, GetFacilityInfo(), foreach(), GetAdditiveComponent(), GetDockingBase(), Repair, return() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.12
Nodes (17): Container.cs, if(), GetItem(), GetItems(), foreach(), RemoveItemOrThrow(), RelocateItem(), RelocateItems() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, Node(), GetNeighbors(), HasPath(), if(), foreach(), CompareTo() (+9 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, LoadStorageEid(), InsertProductionComponentsForRobotComponent(), LoadFacilityEidsFromActiveZones(), LoadAllLiveFacilityEids(), GetComponentAmountFromSql(), DeleteAllComponentsFromSql(), FindResearchKitDefinitionByLevel() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, TranslatedName(), OpenNewRobotDialogAsync(), RemoveRow(), Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged(), OnFilterTextChanged(), OnSelectedCategoryNodeChanged() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, PublicAPIAttribute(), UsedImplicitlyAttribute(), StringFormatMethodAttribute(), PathReferenceAttribute(), LocalizationRequiredAttribute(), NotifyPropertyChangedInvocatorAttribute() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, ToHomeAI(), SelectSupportTarget(), ToAggressorAI(), SnapshotFriendlyPositions(), RunModules(), HasScreeningFriendly(), Perpetuum.Zones.NpcSystem.AI (+9 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, Factory(), Cancel(), IsAffectsAverage(), GetMarket(), if(), GetValidModifyInfo() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, DrillMineralEventInfo(), catch(), ConsumeAmmo(), CreateBeam(), using(), CalculateEp(), AddProperty() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, RegisterCreator(), foreach(), GenerateNewFlagsMap(), if(), DrawStringTopLeft(), DrawNpcPresencesOnGraphic(), DrawPassableInGreen() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, OreNpcSpawner(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, if(), ComputeFieldPercentConsumed(), CheckReinforcements(), CheckState() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder(), if(), LootItem(), Create(), SetRepackaged() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, ReadAllBytes(), IFileSystem, Perpetuum.IO, MoveFile(), WriteAllLines(), WriteAllBytes() (+8 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, SetTurretType(), using(), Perpetuum.Zones.RemoteControl, OnBeforeRemovedFromZone(), OnUnitLockStateChanged(), OnUpdate() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, UpdateVisibility(), SentryTurret(), Perpetuum.Zones.RemoteControl, UpdateUnitVisibility(), OnUnitLockStateChanged(), Kill() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, for(), Check(), DamageWall(), CleanPlantOnTile(), RenewMaterial(), SpawnPlants(), SetBlockInfo() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, foreach(), CleanValidSessions(), DoUpdate(), Equals(), ReferenceEquals(), Perpetuum.Zones (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, CreateBeam(), catch(), CheckEnablerEffect(), while(), OnGathererMaterial(), using() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionStructureTarget(), GenerateFakeInfoUseMissionLocation(), Perpetuum.Services.MissionEngine.MissionTargets, Init(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_pop_npc() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, NextBytes(), NextByte(), NextDouble(), NextFloat(), return(), NextString() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, CountSelectableByType(), switch(), SetSelectableSpotAmount(), SetFindRadius(), LoadByZoneId(), Perpetuum.Services.MissionEngine, Init() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, Perpetuum.Groups.Corporations, IsRegistered(), OnCreate(), OnCreateTerraformProject(), GetRegisteredDictionary(), CreateNewToSql(), Delete() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, GetTargetUnits(), EmitState(), Enter(), Exit(), Update(), WriteLog() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, ZoneRelicManager(), Start(), Stop(), Update(), Perpetuum.Services.Relics.RelicManagers, RefreshBeam() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, ToDictionary(), SetItemName(), SetAllowDelete(), SetRandomName(), OnDeleteFromDb(), PerpetuumException(), IsDeleteAllowed() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.12
Nodes (16): Flock.cs, ToDictionary(), SpawnOriginSelector(), SpawnAllMembers(), switch(), GetBehavior(), FlockFactory(), foreach() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, RemoveFlock(), OnPresenceExpired(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences, OnFlockAllMembersDead(), foreach() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, MissionProcessor(), MissionStartFromFieldTerminal(), NpcPresenceExpired(), FindMissionInProgress(), AbortMissionByRequest() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, LoadIntrusionLootInfos(), Init(), LoadFlockLootInfosFromDb(), IntrusionLootInfo(), LootService, Perpetuum.Services.Looting (+8 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, GetRelicInfo(), AbstractRelic, GetLifeSpan(), GetPosition(), BuildAndAddToZone(), OnUpdate(), isLifeSpanExpired() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, Perpetuum.Zones.FieldEffectGenerators, if(), GetTargetUnits(), OnEnterZone(), OnUpdate(), CheckDeploymentAndThrow() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, LoadAll(), GetByEid(), GetEnablerAndRequiredExtensions(), Init(), TryGet(), EntityDefaultReader() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, PerpetuumException(), IsSparkUnlocked(), Perpetuum.Services.Sparks, GetUnlockedSparkData(), switch(), UnlockedSpark(), GetUnlockedSpark() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, An_unparseable_string_reports_nothing(), Absent_or_blank_input_reports_nothing(), A_quoted_value_containing_the_separator_does_not_invent_a_keyword(), A_reported_keyword_can_be_found_in_the_original_string(), A_string_the_driver_accepts_reports_nothing(), The_keyword_the_installer_writes_is_reported() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, GetTeleportDescriptions(), ApplyTeleportCooldownEffect(), CheckDeploymentAndThrow(), AcceptVisitor(), ApplyEffect(), Perpetuum.Zones.Teleporting (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.13
Nodes (15): Gate.cs, UseItem(), ToDictionary(), Save(), GetDebugInfo(), GetUnitsWithinRange2D(), IsVisible(), IsHostileFor() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, Set(), LayerTypeFlags(), Perpetuum.Zones.Terrains, return(), if(), for() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, WeatherInfo(), Update(), WeatherService(), if(), GetCurrentWeather(), GetRandomWeather() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, RobotTemplatesViewModel(), OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels, ReloadAsync(), RemoveRow(), Save(), TryAddNew() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, UpdateSinkWarning(), ReloadAsync(), if(), catch(), EconomyInsuranceViewModel(), foreach() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, AppendTarget(), AppendLong(), AppendByte(), AppendInt(), if(), CreatePacketHeader() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, AcceptVisitor(), ConsumeAmmo(), AddProperty(), BlobEmissionRadiusProperty(), CalculateValue(), BlobEmissionProperty() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, ZoneUnitService, ZoneUnitServiceFactory(), UpdateDefaultUnit(), RemoveUnit(), Perpetuum.Zones.ZoneEntityRepositories, IZoneUnitService (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildUpsertActivityRate(), Perpetuum.AdminTool.Seasons, BuildUpdateTier(), BuildInsertLeaderboardReward(), BuildDeleteObjective(), BuildInsert(), BuildDeleteTier() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteLong(), WriteInteger(), WriteFloatBytes(), WriteEscapedString(), Dispose(), WriteToken(), WriteULong() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, AreaTestProgramCodeSourceMethod(), foreach(), CalculateSlopeByAltitude(), CheckOneTileBySlope(), for(), ZoneTerraformTest, while() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, FindRelicPosition(), catch(), GetRelicListDictionary(), ForceSpawnRelicAt(), GetNextRelicType(), GetRelicCount(), RollNextSpawnTime() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, SapAttackerSpawner(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, if(), GetNextWave(), foreach(), GetHomePos() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, if(), GetLines(), AllowExtras(), Clamp(), AllowAscii(), Perpetuum (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, ProcessNewEffects(), GetEffectsByType(), Perpetuum.Zones.Effects, ProcessExpiredEffects(), RemoveEffectsByType(), GetEffectByToken(), CanApplyEffect() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, foreach(), CreateSparkTeleport(), DeleteAllSparkTeleports(), DeleteAndInform(), GetMaxSparkTeleportCount(), GetCommon() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, Stop(), while(), Update(), return(), RemovePBSBase(), RefreshPBSFacility() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, Perpetuum.AdminTool.Views, RobotTemplatesView(), while(), OnDiscardClick(), catch(), if() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadLeaderboardRewardsAsync(), LoadEquipmentSetsAsync(), LoadAvgPointsPerDayAsync(), LoadAllSeasonsAsync(), LoadActivityRatesAsync(), LoadTodaysDailyObjectivesAsync(), LoadTop10LeaderboardAsync() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, foreach(), BuildTopicFromState(), for(), BuildChatAnnouncement(), IsUpdatable(), GetStateMessage(), GetNpcName() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, OnRowPropertyChanged(), MatchesFilter(), FlocksViewModel(), OnFilterTextChanged(), ResolveEntityName(), Perpetuum.AdminTool.ViewModels, ReloadAsync() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, SetType(), Perpetuum.Zones.Effects, SetOwnerToSource(), SetSource(), EnableModifiers(), WithRadius(), WithCorporationEid() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, Perpetuum.Services.MissionEngine, while(), RunTestParallel(), LoadTerminalPositions(), if(), InsertChunk() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, OnFlockAdded(), foreach(), LoadFlocks(), if(), RandomPresence(), OnUpdate() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, if(), EntityRepository(), foreach(), while(), Perpetuum.AdminTool.Entities, GetFirstLevelChildren_() (+7 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, DeleteNeutralStandings(), CreateStandingInfoFromRecord(), Delete(), InsertOrUpdate(), GetAll(), GetStandingForCharacter() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, DeleteSet(), AddThreshold(), CreateSet(), EquipmentSetsViewModel(), LoadSetDetailAsync(), RemoveThreshold(), ReloadAsync() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, RelicInfo(), ToDictionary(), SetPosition(), Perpetuum.Services.Relics, GetPosition(), GetID() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, ToInt(), TrySerialize(), while(), CategoryFlagsMask(), for(), ModuleData, OnChassisDefinitionChanged() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, Perpetuum.EntityFramework, ToDictionary(), ToString(), TryGet(), EntityDefault(), CalculateVolume() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, OnProcessNode(), PathFinderNodePassableHandler(), PathFinderDebugHandler(), OnPathFinderDebug(), PathFinderNode(), ToString() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, LoadFlocks(), foreach(), if(), GrowingPresence(), InitStateMachine(), IGrowingPresence (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, CreateDelayState(), CreateWaveState(), DynamicPoolPresence(), for(), CreatePortalState(), Perpetuum.Zones.NpcSystem.Presences (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, InsertDecorSql(), DeleteDecorSql(), DeleteDecor(), DrawDecorEnvironment(), IDecorHandler, UpdateDecorSql() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, UpdateAllProperties(), UpdateCleanDamages(), WeaponAmmo, GetCleanDamages(), AddProperty(), CalculateCleanDamages() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, GetStandingsList(), CreateStandingsHolder(), GetReputationFor(), GetStandingLogs(), AddMany(), TryGetStanding(), ReloadStandingForCharacter() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, RedeemableItem(), SetRedeemed(), RedeemPackBySelection(), ToDictionary(), ListGoodiePacks(), GetAll(), GetGoodiePacks() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, NormalizeNoise(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, while(), switch(), FindStartPosition(), CreateMineralNode(), KeepOutDist() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, GetDefaultDockingBases(), GetDockingBase(), GetItemShop(), foreach(), Perpetuum.Units.DockingBases, LoadUnitOrThrow(), GetTrainingDockingBase() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, TryAddNew(), NpcLootViewModel(), MatchesFilter(), catch(), OnFilterTextChanged(), OnRowPropertyChanged(), SuggestNextDefinition() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): Egg.cs, SendBeamToPlayer(), Perpetuum.Zones.Eggs, OnUpdate(), RemoveSummoner(), RemoveFromZone(), Egg(), AcceptVisitor() (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, ResolveTemplateName(), TryAddNew(), ResolveEntityName(), SaveAll(), RobotTemplateRelationsViewModel(), MatchesFilter(), catch() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, OnAction(), Perpetuum.Modules.Terraforming, PerpetuumException(), SimpleTileTerraformingOperation(), switch(), BlurTerraformingOperation() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, CreateFromRecord(), DeleteAll(), DeleteById(), Factory(), MoveToFolderById(), if() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, if(), GetAll(), GravelRepository(), GravelLayer(), GravelConfiguration(), for() (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetActive(), Build(), Factory(), if(), Perpetuum.Zones.Teleporting, SelectTypeByZones(), SetTargetRange() (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, Position(), GetRelicInfo(), if(), Perpetuum.Services.Relics, HasPosition(), RelicSpawnInfo() (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.14
Nodes (14): Area.cs, Perpetuum, ToString(), Point(), Position(), AddBorder(), ContainsInInnerCircle(), IntersectsWith() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, GetDockingBaseEid(), GetBySchool(), AddNewCharacter(), AddMember(), DefaultCorporation(), GetDockingBase() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, OnEffectRemoved(), if(), OnEffectChanged(), Init(), OnApplyEffect(), SaveToDb(), WarmUpEnergyState() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, A_null_parameter_value_is_sent_as_DBNull(), Parameters_are_passed_through_by_name(), Execute_on_no_rows_returns_an_empty_list(), ExecuteSingleRow_returns_the_first_row_and_null_when_there_are_none(), ExecuteScalar_returns_the_first_column_of_the_first_row(), Execute_returns_one_record_per_row() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, if(), HasMembers(), Delete(), GetAllByCharacter(), GetAllChannelNamesByCharacter(), Get() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, Create(), DefaultAlliance, GetByCorporation(), PrivateAlliance, return(), Perpetuum.Groups.Alliances (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonAddRate(), SeasonActivate(), Perpetuum.Services.Channels.ChatCommands, SeasonAddObjective(), SeasonAddLeaderboard(), var(), SeasonRedeliverLeaderboard() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.14
Nodes (14): SessionManager.cs, switch(), Remove(), Start(), OnSessionRsaKeyReceived(), OnSessionDisconnected(), Perpetuum.Services.Sessions, OnConnectionAccepted() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, OnDataContextChanged(), foreach(), InitializeComponent(), OnAddLanguageClick(), OnAddKeyClick(), Perpetuum.AdminTool.Views, OnReloadClick() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, FindScreenPath(), IsValidCoverPosition(), FindNewCoverPositionAsync(), IsAtScreenTarget(), Perpetuum.Zones.NpcSystem.AI, Exit(), Enter() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, UseItem(), FieldTerminal(), AcceptVisitor(), catch(), SendInfoToCharacter(), Perpetuum.Units.FieldTerminals (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, EscalatingFlocksReader, GetMaxLevelForPresence(), GetByPresence(), GetFlocksForPresenceLevel(), EscalationInfo, foreach() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, RemoveEffect(), OnZoneEffectRemoved(), Perpetuum.Zones.Effects.ZoneEffects, OnZoneEffectAdded(), OnEnterZone(), InitCollection() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, WriteCommandsToFile(), using(), TryInitUpnp(), WaitForStop(), TerrainFactory(), Init(), GetContainer() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, SeasonRepository(), if(), using(), TierDistributionRow(), ObjectiveCompletionRow(), public(), return() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, Finish(), DisbandGang(), CreateGang(), GangManager(), if(), SetRole() (+6 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, LoadByOwner(), GetFirstLevelChildrenByCategoryflags(), GetFirstLevelChildrenByOwner(), GetName(), Insert(), Update(), Perpetuum.EntityFramework (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.15
Nodes (13): Position.cs, for(), Equals(), DirectionTo(), Point(), if(), GetUlongHashCode(), IsWithinRangeOf2D() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, SaveLayers(), Position(), if(), IsWalkableForNpc(), Perpetuum.Zones, IsWalkable() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, SearchForAvailableComponents(), ProcessComponentRequirement(), SpawnRequiredComponentsAdmin(), Perpetuum.Services.ProductionEngine, ScaleComponents(), UpdateUsedComponents(), ToString() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, UpdateDecorSql(), SampleDecorEnvironment(), SpreadDecorChanges(), SpreadDecorDelete(), Perpetuum.Zones.Decors, foreach(), Initialize() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.29
Nodes (13): ConnectionActivityTests.cs, ConnectionActivityTests.cs, Silence_is_measured_from_the_last_received_data(), Silence_is_reported_against_a_threshold(), ConnectionActivityTests, Receiving_data_resets_the_silence(), Perpetuum.Tests.Unit, The_longest_gap_is_the_widest_interval_between_two_receives() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, Perpetuum.Host, HostShutDownManager(), if(), CreateShutdownTask(), CancelShutdown(), SendToAll() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, Increase(), lock(), if(), Decrease(), ItemPropertyModifier(), Perpetuum.Robots (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, switch(), Update(), DoBeams(), Perpetuum.Services.MissionEngine, if(), foreach() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, using(), UpdateCorporation(), ToWorldPosition(), Perpetuum.Zones, IsValidPosition(), ILayerFileIO, FindPassablePointInRadius() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Unsubscribe(), OnSubscribe(), Subscribe(), OnError(), Perpetuum.Reactive, OnNext() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, ChatCommand(), CheckRequiredArgLength(), catch(), foreach(), CheckZoneId(), ZoneSetTilesControl(), LockOrUnlockZoneLayers() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, HandleMessage(), OnPresenceExpired(), NpcSpawnEventHandler(), GetNextWave(), CheckState(), FindSpawnPosition() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, LoadAll(), GetMegaCorporationEids(), GetPureCorporationFromAllianceByPostFix(), IsAllianceDefault(), GetPureCorpsByAlliance(), GetByAlliance(), GetAllianceEidByCorporationEid() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): FakeSession.cs, FakeSession.cs, SignOut(), Start(), SignIn(), CreateLocalRequest(), SelectCharacter(), Perpetuum.Tests.Fakes.Sessions (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, ToString(), OnInsertToDb(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, LookUpTargetFromConfig(), SetTargetFromConfig(), ToDictionary() (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, SaveNewPackage(), OnSelectedPackageChanged(), RemoveItem(), Perpetuum.AdminTool.ViewModels, PackagesViewModel(), NewPackage(), DeletePackage() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, PresencesViewModel(), Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged(), OnRowPropertyChanged(), ReloadAsync(), SaveAll(), TryAddNew() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): Guard.cs, Guard.cs, ThrowIfNullOrEmpty(), ThrowIfTrue(), ThrowIfZero(), ThrowIfNotNull(), return(), ThrowIfFalse() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, TerrainUpdateNotifier(), Update(), UpdateHolderCell(), Perpetuum.Zones.Terrains, UpdateGrid(), EnqueueNewUpdates() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, catch(), OpenMail(), foreach(), if(), NewMassMailCount(), ListFolder() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, ReceiveCallback(), StartSending(), Send(), switch(), Dispose(), CreatePacket(), OnProcessOutputPacketData() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, return(), while(), Perpetuum.AdminTool.Economy, var(), LoadVelocityAsync(), LoadPriceIndexAsync() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, AppendTopScoresToPacket(), GenerateSpecimenProcessingItemList(), AppendPlayerTopScoresToPacket(), GetItemInfo(), IncrementPlayerScore(), while(), PlayerItemProgress (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, ToDebugDictionary(), IRelic, GetPosition(), Init(), GetRelicInfo(), SetAlive() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, foreach(), AllianceRoleHistory(), AllianceNameOrNickTaken(), switch(), Perpetuum.Groups.Alliances, if() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, Reset(), RemoveMissionInProgress(), NofRunningMissions(), GetMissionsInProgress(), IsMissionCurrentlyRunning(), MissionInProgressCollector (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, InitializeAsync(), foreach(), BuildSummary(), Cancel(), CanSave(), SeedTranslations(), SaveAsync() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, OnApplyingEffect(), OnStateChanged(), ItemPropertyModifier(), OnAction(), Perpetuum.Modules.RemoteControl, SetupEffect() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.15
Nodes (13): Area.cs, Clamp(), Contains(), Area(), Union(), SqrDistance(), FromRadius(), Intersect() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, Factory(), DoTeleport(), CreateRewardItems(), CharacterWizardInfo(), switch(), HardcodedLookUp() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, catch(), EconomyMarketHealthViewModel(), CanRefresh(), AddBasketItem(), QueueSaveBasketItem(), RefreshAsync() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, lock(), if(), catch(), ActiveLayer(), while(), Update() (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, while(), IsUniqueCategoryFlags(), IsAny(), GetCategoryFlagsTree(), IsCategory(), IsCategoryExists() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, GetFieldTerminal(), Perpetuum.RequestHandlers.Zone.Containers, InRange(), HandleRequest(), if(), CheckContainerType() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, AddProperty(), AddEffectModifier(), switch(), UpdateProperty(), OnAction(), if() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, switch(), LoadPricingTraceAsync(), LoadTradeListAsync(), RefreshNowAsync(), Perpetuum.AdminTool.AutoMarket, LoadNicFlowAsync(), LoadConfigAsync() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, Perpetuum.Tests.Fakes.Data, Prepare(), RemoveAt(), FakeDbCommand(), Dispose(), ExecuteReader() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, UpdatePseudoThreats(), RemovePseudoThreat(), SmartCreature(), return(), RecalculateMaxCombatRange(), foreach(), CallingForHelp() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, Update(), Perpetuum.Zones.Terrains.Materials.Minerals, using(), MineralNodeRepository(), GetAll(), Delete() (+5 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, RealMaxSlotsPerCharacter(), GetMaterialMultiplier(), GetMaterialExtensionBonus(), Perpetuum.Services.ProductionEngine.Facilities, GetFacilityInfo(), Refinery (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, SendTerrainData(), SendPacket(), Stop(), CancelLogout(), SendBeamIfVisible(), Perpetuum.Zones (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, RefreshAsync(), Perpetuum.Services.Insurance, if(), Refresh(), InsurancePriceRefreshService, using() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, valueFactory(), ToInsertString(), RecordsToDictionary(), GetValue(), GetStepper(), Perpetuum.Data, IsDBNull() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, Perpetuum.Zones.PlantTools, WallHealer, OnUpdate(), Kill(), HealWallsInRadius(), Initialize(), IsMedicineLeft() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, while(), switch(), SendBitmapFinished(), MissionTargetSuccessLogEntry, FromRecord(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawOneCategory() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, PresencesView(), while(), Perpetuum.AdminTool.Views, InitializeComponent(), OnAddClick(), OnSaveClick() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, SetRole(), RemoveMember(), Perpetuum.Groups.Gangs, IGangManager, GetGang(), DisbandGang() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, UpdateUnitRelations(), Perpetuum.Zones, IsUnitWithCategoryInRange(), GetBuildingsDictionaryForCharacter(), IsOverlappingWithCategory(), GetUnits(), IsAnyConstructibleWithinRadius2D() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, ToDictionary(), PublicCorporationHangarStorage(), PerpetuumException(), if(), CorporationHangarRentInfo, GetCorporationHangarRentInfo() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, SendTerrainData(), SendPacket(), Stop(), SendBeam(), EnqueueLayerUpdates(), IZoneSession (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToClient(), SendToCharacters(), SendToOnlineCharacters(), ICorporationMessageSender, SendToCharacter(), SendByCorporationRole() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, RemovePlayer(), Update(), QueueItem, ProcessQueueAsync(), foreach(), Perpetuum.Zones, ProcessQueue() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, ToDebugString(), Remove(), foreach(), GetMostValuableTarget(), IndustrialValueManager, Contains() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, VisitTerraformingOperation(), VisitSingleTileTerraformingOperation(), using(), switch(), Point(), Update(), Perpetuum.Zones.Terrains.Terraforming (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, ToString(), UpdateWeightToSql(), Perpetuum.Zones.PBS.Connections, GetAsUnit(), GetDisplayType(), InsertToDb(), Equals() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, Build(), Beam(), WithState(), WithBulletTime(), Perpetuum.Zones.Beams, WithSource(), WithSlot() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, Unit, UnitStates(), SetFlag(), if(), return(), Perpetuum.Units (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, GetHashCode(), FindSpawnPosition(), Distance(), for(), FindNextRoamingPosition(), CalculateCost(), while() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, Perpetuum.Collections.Spatial, GetCells(), GetCell(), foreach(), GetCellCoordIndex(), for() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, Update(), TakeSnapshotAsync(), Stop(), Perpetuum.Services.Economy, Init(), Start() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, using(), RelocateItems, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, ToString(), ToDictionary(), Perpetuum.Services.MissionEngine.Missions, Init(), GetConfigMissionsByCategoryAndLevel(), FromRecord() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, values(), return(), GetProximityProbeEids(), Get(), GetLandMineEids(), GetOrThrow() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, using(), HandleRequest(), if(), ChangeAmmo(), Perpetuum.RequestHandlers (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, UnequipAmmo, using(), Perpetuum.RequestHandlers.Zone.Containers, HandleRequest(), CheckContainerType(), CheckFieldTerminalRange() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, Perpetuum.Items.Ammos, ModifyOptimalRange(), ModifyCycleTime(), GetParentModule(), GetParentRobot(), if() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, SendHandshake(), SendHandshakeAsync(), Send(), EnqueueCompletionSource(), Perpetuum.Network, if() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, switch(), ToDictionary(), ResumeProduction(), ProductionInProgressRepository(), GetAllByFacility(), ProductionInProgress(), if() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.17
Nodes (12): Presence.cs, Update(), ToString(), RemoveFlock(), FlockFactory(), Perpetuum.Zones.NpcSystem.Presences, LoadFlocks(), OnFlockNpcCreated() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, if(), HandleRequest(), UnstackAmount, using(), Perpetuum.RequestHandlers (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, SapAttackers(), ToString(), NotImplementedException(), GetAllActivePresences(), if(), HasActivePresence() (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, SendWelcomeMailExitTutorial(), using(), Perpetuum.Services.Mail, ListUsedFolders(), OpenMail(), MoveToFolder(), NewMailCount() (+4 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, TrySpawnRift(), IN(), IsExcluded(), ICustomRiftConfigReader, GetPosition(), Perpetuum.Services.RiftSystem, GetDestinations() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, LoadAllValidators(), if(), IsTargetSelectionValid(), ITargetSelectionValidator, foreach(), TwoPointIslandValidator() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, PostCurrentServerInfoToWebService(), GetServerInfo(), if(), Perpetuum.Services.Relay, IServerInfoManager, Serialize() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, while(), Perpetuum.AdminTool.Economy, LoadTop10CorpAsync(), LoadSnapshotsAsync(), LoadIdleNicAsync(), LoadTop10Async() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, SetIdExpr(), RawSqlChange(), BuildUpsertThreshold(), BuildInsertSet(), BuildInsertMember(), BuildRenameSet() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, SetDespawnTime(), SendDeviceDead(), SendDeviceCreated(), OnUnitsFound(), IsAllProbesVisible(), if(), OnDeviceDead() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, Perpetuum.Items.Templates, if(), GetStarterMaster(), GetRelatedTemplate(), GetRandomDummyDecoyOthers(), GetRandomByMissionLevelAndRaceID() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, ToString(), return(), ReadAll(), MineralConfigurationReader, IMineralConfigurationReader, IMineralConfiguration (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, Use(), Update(), OnUpdate(), CreateSuccessBeam(), IsInAlarmSwitchRange(), CreateInteractionBeam(), GetUseResult() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, ToDictionary(), ToString(), Perpetuum.Services.MissionEngine.Missions, MissionStandingChange(), MissionIssuer(), MissionProgressUpdate (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, SpawnNextWave(), Update(), SetSpawnDelay(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, foreach(), IsLocalRadiusClearForBase(), IsValidSpawnPosition() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.17
Nodes (12): Damage.cs, WithDamages(), WithAllDamageTypes(), IDamageBuilder, DamageBuilder, DamageInfo(), foreach(), Damage() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, Perpetuum.Zones.PBS.ProductionNodes, ToDictionary(), TryCollectCoreConsumption(), OnEnterZone(), GetDebugInfo(), GetLevelIncrease(), IsContributing() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, SetDockingBaseVisibleOnMap(), SetNetworkVisibleOnTerritoryMap(), Perpetuum.Zones.PBS, OnSave(), if(), Init() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetExtensionByID(), Extension(), Perpetuum.Services.ExtensionService, GetRequiredExtensions(), GetExtensionsByAggregateField(), GetExtensionIDsByName(), GetExtensionIDByName() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, TypedParameter(), return(), Stop(), Map(), InitContainer(), if(), InitRelayManager() (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, Perpetuum.Modules.EffectModules, if(), ApplyEffect(), OnApplyingEffect(), CanApplyEffect(), SetRenewRequired() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, TryGet(), Perpetuum.EntityFramework, IEntityDefaultReader, GetByName(), GetAll(), GetByCategoryFlags() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, PerpetuumException(), using(), Perpetuum.Zones.PBS, OnRemovedFromZone(), Initialize(), GetConstructionRadius(), OnDead() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, SetLogging(), return(), Perpetuum.Groups.Corporations, CreateCorporateHangarFolder(), if(), OnLoadFromDb() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, UpdateVisibility(), UpdateUnitVisibility(), OnUpdate(), OnAggression(), IsHostilePlayer(), OnUnitLockStateChanged(), IsHostileFor() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, while(), Update(), StackFSM, Pop(), OnStateChanged(), if() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, while(), ToVector2(), return(), OffsetInDirection(), GetNonDiagonalNeighbours(), GetNearestPoint(), IsInRange() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, UpdateVisibility(), UpdatePlayerVisibility(), UpdateVisibilityOf(), IsVisible(), GetVisibleUnits(), GetVisibility(), IsInRangeOf3D() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, ToPropertyModifier(), ToString(), UpdateIfRelated(), ToDebugString(), IsRelated(), ItemProperty(), Perpetuum.Items (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, Perpetuum.RequestHandlers, Visit(), InfoBuilder(), HandleRequest(), AddItemInfo(), Build() (+4 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, if(), OnSubscribe(), Perpetuum.Zones.Beams, Subscribe(), Remove(), foreach() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, ToDictionary(), GetChargeAmount(), GetDebugInfo(), PostCoreSubtract(), Perpetuum.Zones.PBS.ArmorRepairers, OnEnterZone(), OnUpdate() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, GetHighestContainerAccess(), CleanUpCharacterPBSRoles(), ClearRole(), CleanUpHangarAccess(), HasRole(), SetRole(), Perpetuum.Groups.Corporations (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Stop(), Start(), RemoveFirstProcess(), foreach(), AddProcess(), IProcessManager (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, GetStrategy(), TargetClosest(), Perpetuum.Zones.NpcSystem.TargettingStrategies, primaryLockSelectionStrategy(), TargetMostHatedOrClosest(), TargetPropagatedPrimary(), TryInvokeStrategy() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, Perpetuum.Units, if(), OptionalPropertyChangeEventHandler(), OnPropertyChanged(), OptionalPropertyCollection, GetEnumerator() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, ComputeChanges(), ComputeDeleteChanges(), AddIfChanged(), BuildInsertEntityWithStats(), BuildStatChanges(), foreach() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, if(), Perpetuum.Threading.Process, AsyncProcess(), TimedProcess(), CompositeProcess(), ToCompositeProcess() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), CharacterTechTreeLogger(), Perpetuum.Services.TechTree, LogEventBase(), Perpetuum.Log (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, Update(), Perpetuum.Data, if(), ToDictionary(), Insert(), InsertAndGetIdentity() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, Delete(), Get(), GetGangIDByMember(), DeleteMember(), GetAll(), Update(), UpdateMemberRole() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, return(), GetHashCode(), Perpetuum.EntityFramework, CompareTo(), if(), Equals() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, ApplyBlobPenalty(), CalculateValue(), Update(), if(), Perpetuum.Zones.Blobs, BlobHandler() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, GetSourceList(), AcceptVisitor(), TeleportColumn(), OnEnterZone(), if(), OnRemovedFromZone() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, RollNextSpawnTime(), RefreshBeam(), GetNextRelicType(), OutpostRelicManager(), Perpetuum.Services.Relics, MakeRelic() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, GetZoneConfig(), CreateRelicZoneConfigFromRecord(), GetTimeSpan(), GetMax(), RelicZoneConfigReader(), RelicZoneConfig() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, ToString(), Perpetuum.Services.MissionEngine.MissionStructures, Insert(), ToDictionary(), switch(), DeleteFromDb(), Init() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, Update(), Start(), _updater(), Stop(), Perpetuum.Threading.Process, foreach() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, if(), CanTransfer(), GetMemberRole(), CanPayOut(), CancelAllCorporationOrders(), AddMember(), PrivateCorporation() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, switch(), PlantHarvester(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, return(), PerpetuumException(), HarvestPlant() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, TopicChanged(), MemberJoin(), Log(), Perpetuum.Services.Channels, MemberLeft(), IChannelLogger (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindNextRoamingPosition(), GetHashCode(), foreach(), FindSpawnPosition(), TryGetMaxHomeRange(), while() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, OnAction(), SetupEffect(), OnError(), Perpetuum.Modules, ConsumePlasma(), AddProperty() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, GetMySitesLog(), DoSiegeCorporationSharePayOut(), foreach(), DoSiegeCorporationSharePayOutAsync(), catch(), Perpetuum.Zones.Intrusion (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, SetBandwidthUsage(), SetCommandRobot(), Scoop(), RemoteChannelDeactivated(), OnBeforeRemovedFromZone(), Perpetuum.Zones.RemoteControl, OnUpdate() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, SubmitMore(), using(), Update(), Start(), IsPointWithinRange(), Factory(), HighwaySegmentInfo (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, while(), ServerStart(), StopServer(), StartServer(), PerpetuumServerService2(), if() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, TryGetStanding(), Perpetuum.Services.Standing, SetStanding(), ReloadStandingForCharacter(), IStandingHandler, GetStandingLogs() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, while(), RoutineNames(), Every_documented_stored_procedure_exists(), ProcedureNameFromDocumentedFileName(), Perpetuum.Tests.Integration.Schema, for() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, using(), while(), catch(), PerpetuumException(), foreach(), GetTargetPlantType(), Perpetuum.Zones.PlantTools (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.18
Nodes (11): SAP.cs, SAPPlayerInfo(), using(), SendSAPPlayerInfoPacketToPlayer(), OnRemove(), BroadcastSAPInfoPacket(), if(), ExtendTimerOnce() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, ToHomeAI(), WriteLog(), Update(), ToAggressorAI(), FillModuleActivators(), ComputeRetreatDestination(), ComputeRetreatDistance() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, UpdateVisibility(), IsQualifyingTarget(), IsInRangeOf3D(), Perpetuum.Zones.RemoteControl, UpdateUnitVisibility(), IsDetected() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, Perpetuum.Services.Standing, GetStandingForCharacter(), InsertStandingLog(), InsertOrUpdate(), GetStandingLogs(), IStandingRepository (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, Visit(), Perpetuum.Zones.Scanning.Modules, foreach(), ContainerScannerModule, OnTargetScanned(), if() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, switch(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, WriteReportByType(), DrawEllipseOnPoint(), GetColorBySpotType(), DrawWorstSpotsMap() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, for(), LootGenerator(), foreach(), GetGenerators(), GetInfos(), if() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): StaleLoginReportingTests.cs, StaleLoginReportingTests.cs, A_stale_login_still_holding_its_session_is_reported_with_its_silence(), StaleLoginReportingTests(), LoadAccount(), private(), return(), Perpetuum.Tests.Unit (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, while(), OnSaveClick(), OnRemoveClick(), OnReloadClick(), OnAddClick(), InitializeComponent() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, UpdateIndustrialTarget(), WriteLog(), Update(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, if() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, Perpetuum.AdminTool.Views, while(), OnPickCategoryClick(), OnAddStatClick(), InitializeComponent(), OnDeleteEntityClick(), OnDiscardClick() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, ToPosition(), Tile, ToDictionary(), SampleEnvironment(), Perpetuum.Zones.Environments, CollectBlockingHeight(), ListEnvironmentDescriptions() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, LoadFromClone(), Initialize(), Perpetuum.AdminTool.NewItem, RemoveComponent(), UpdateCategory(), HasDuplicateIngredients() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, ZoneRiftConfigReader(), GetZoneConfig(), Perpetuum.Services.RiftSystem, ZoneRiftConfig(), GetMaxRifts(), GetMaxLevel() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, ToDictionary(), OnHandleMissionEvent(), HandleMissionEvent(), if(), ProgressCounter(), DropLootFromSecondaryDefinitionToZone(), AttachToUnit() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.18
Nodes (11): Presence.cs, Presence(), OnUpdate(), OnFlockRemoved(), foreach(), if(), OnFlockAdded(), Log() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, WhenNonQuery(), When(), Record(), Install(), lock(), if() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, InitConnected(), OnRemoveFromGame(), if(), return(), GetStorage(), CreateSystemStorage(), GetDockingBase() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, LoadRawmatLast30Async(), Perpetuum.AdminTool.Economy, LoadNicOutLast30Async(), while(), LoadInsuranceCoverageAsync(), EconomySinkRepository() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Update(), IChannelMemberRepository, Insert(), Perpetuum.Services.Channels, IsMember(), GetAllByCharacter() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, Update(), Perpetuum.Accounting, Insert(), return(), PerpetuumException(), GetAll(), Delete() (+3 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, Equals(), return(), FromDbDataRecord(), Perpetuum, if(), GetHashCode() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, Clear(), Remove(), GetOrAddHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging, if(), foreach() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, switch(), if(), ConvertInt(), foreach(), ConvertLong(), ConvertIntArray(), converter() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, ToString(), ToDictionary(), ResetToDefaultValue(), Multiply(), Perpetuum.Items, NormalizeExtensionBonus(), ArgumentOutOfRangeException() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, TryGet(), SelectById(), Perpetuum.Services.ExtensionService, GetEnumerator(), if(), GetLevel() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, PwdBox_PasswordChanged(), Perpetuum.AdminTool.Views, OnSaveClick(), if(), OnCancelClick(), InitializeComponent() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.18
Nodes (11): Egg.cs, Summoner(), WaitForSummonersState(), Update(), OnSummonSuccess(), foreach(), BeginSummonState(), Exit() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, RawSqlChange(), BuildUpdatePackage(), Perpetuum.AdminTool.Packages, foreach(), BuildInsertPackageWithItems(), BuildInsertPackage() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, Update(), if(), RemoveEffects(), Remove(), OnEffectChanged(), EffectHandler(), ContainsToken() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, SendModuleStateToPlayer(), ModifyValueByOptimalRange(), GetLineOfSight(), IsInRange(), if(), HandleOffensivePVPCheck(), AddProperty() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, RobotTemplateFactory(), ToDictionary(), OnValidate(), ItemsFromDictionary(), OnBuild(), ModulesFromDictionary(), ItemScoreSum() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Update(), Save(), Log(), CombatLogger(), if(), Factory() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.18
Nodes (11): Module.cs, ToDictionary(), UpdateProperty(), Unequip(), SimulateRobotPropertyModifiers(), ParentIsPlayer(), AcceptVisitor(), BuildModuleInfoPacket() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, Perpetuum.Collections.Spatial, while(), ToString(), IsNeighbouring(), ToArea(), GetNeighbours(), GetHashCode() (+3 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, HandleRequest(), foreach(), BackgroundProcess(), if(), catch(), using() (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, SetOnlineStatus(), Perpetuum.Zones.PBS.EnergyWell, PBSActiveObjectAction(), ToDictionary(), OnUpdateToDb(), ExtractWithinRange(), OnLoadFromDb() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Rc4InitializeByte(), Perpetuum, for(), lock(), Encrypt(), Decrypt() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, OnRemoved(), CorporationEffect, GetTargets(), if(), SetCorporationEid(), SetupEffect() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.20
Nodes (10): Item.cs, UpdateAllProperties(), Unstack(), CheckOwnerOnlyCharacterAndThrowIfFailed(), foreach(), if(), GetBasePropertyModifier(), CanStackTo() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, AttachListener(), foreach(), Stop(), while(), Update(), OnMessageReceived(), Perpetuum.Services.EventServices (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, TryAddKey(), UnusedLanguages(), while(), TryAddLanguage(), RemoveRow(), Load(), Perpetuum.AdminTool.Translations (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, QuadTreeNode(), GetItems(), if(), Perpetuum.Collections.Spatial, GetNodes(), TryAdd() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, AggregateFieldExtensions(), switch(), IsPublic(), if(), return(), GetFormula() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, OnReloadClick(), OnFirstLoaded(), Perpetuum.AdminTool.Views, OnAddMemberClick(), EquipmentSetsView(), InitializeComponent() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, AddChild(), CheckLoadableAmmo(), ClearChildren(), InitAmmo(), GetAmmo(), ConsumeAmmo(), VisitAmmo() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, CamouflageUpdate(), CamouflageBonus(), BuildPropertiesDictionary(), UpdateRelatedProperties(), CheckPowerGridForModule(), InitProperties(), GetPropertyModifier() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, if(), GetPlantInfoForClient(), foreach(), GetPlantRule(), GetSpreadingBasedWinnerPlantType(), GetWinnerPlantTypeBasedOnFertility() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, Save(), using(), Perpetuum.Zones.RemoteControl, SetTurretType(), OnUpdate(), IsHostileFor(), OnBeforeRemovedFromZone() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, ApplySnapshot(), RefreshOriginalFromCurrent(), OnIsQueuedChanged(), EntityDefaultSnapshot, EntityDefaultRow(), Perpetuum.AdminTool.Entities (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, Initialize(), if(), HasDuplicateConfigColumns(), foreach(), Perpetuum.AdminTool.NewItem, LoadFromClone() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, Perpetuum.Zones.Scanning.Scanners, CalculateTime(), BuildIntrusionPacket(), GetRandomModifier(), BuildReinforcePacket(), if() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, InsertArtifact(), DeleteArtifact(), GetArtifacts(), DeleteArtifactsByMissionGuid(), GetArtifactInfo(), GetArtifactLoots() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, Load(), foreach(), if(), WeatherEventListener(), WeatherService(), ZonesModule (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, foreach(), GenerateFakeInfoForFetch(), GenerateFakeInfoForArtifact(), GenerateFakeInfoByChoosenPosition(), MissionTargetSuccessInfoGenerator(), PickClosestMissionLocation(), if() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetSlotExtensionBonus(), GetTimeExtensionBonus(), InsuranceQuery(), GetInsuranceDays(), GetFeeExtensionBonus(), Perpetuum.Services.ProductionEngine.Facilities, catch() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, catch(), OnCommitClick(), Perpetuum.AdminTool.Views, OnOpenSettingsClick(), MainWindow(), OnLogoutClick() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, TransportAssignment(), WriteLog(), ReturnToLocalPublicContainer(), PaybackHalfCollateral(), DeleteFromDb(), GetLocalPublicContainer(), PaybackCollateral() (+2 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SetToDeconstruct(), SetOnlineStatus(), SendAttackAlert(), if(), ForceDeconstruct(), OnOrphanedStateChanged(), OnOnlineStatusChanged() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, JoinChannel(), AuthorizedCorpOfficers(), foreach(), IsDeconstructAllowed(), OnUpdate(), Perpetuum.Zones.PBS.DockingBases, SetDeconstructionRight() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, Update(), CleanUp(), if(), foreach(), Perpetuum.Services.MarketEngine, MarketCleanUpService() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, IsWallAmountMatch(), IsPositionValidForPlantingOrThrow(), CheckNonConcreteAndThrow(), for(), if(), PlantSeedDeployer(), IsWallConditionsMatch() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, ProductionLine(), SetRounds(), return(), if(), CalculateDecalibrationPenalty(), CreateFromRecord(), GetDecalibratedEfficiencies() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, Clear(), SetRadiusOnTeleports(), HandleRequest(), for(), Perpetuum.RequestHandlers.Zone, if() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, AttributeFlagsCatalog(), Bit(), if(), foreach(), Describe(), Perpetuum.AdminTool.Entities (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetActiveReinforcments(), GetNextWave(), ExpireWave(), OnSpawning(), FindSpawnPosition(), CheckReinforcements() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Perpetuum.Items.Templates, DeleteByID(), GetAll(), Insert(), Delete() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, ReadLock(), Dispose(), if(), Read(), Perpetuum.Threading, WriteLock() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, ToDictionary(), GetBonusWithConditions(), MissionBonusCollector, Perpetuum.Services.MissionEngine.MissionBonusObjects, RemoveBonus(), foreach() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, SetLockForHostile(), ProcessHostiles(), if(), CombatAI(), BuildPath(), while(), UpdatePrimaryTarget() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, ReadBytes(), for(), AppendGuid(), AppendLong(), AppendByteArray(), BinaryStream(), AppendInt() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, GetHashCode(), Extension(), CreateFromDataRecord(), GetEnablerExtension(), ToDictionary(), while(), ToString() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.20
Nodes (10): Flock.cs, OnNpcCreated(), RemoveMember(), OnAllMembersDead(), CreateMemberInZone(), LootGenerator(), if(), Flock() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, TradeAccept(), Perpetuum.RequestHandlers.Trades, if(), HandleRequest(), CheckTradersAndThrowIfFailed(), catch() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, PackItems, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers, Perpetuum.RequestHandlers (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, OnReceived(), while(), OnProcessReceivedRawData(), Receive(), TcpConnection(), OnHandleSocketException(), Disconnect() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, HandleRequest(), SetItemName(), using(), Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, Perpetuum.RequestHandlers.Socials, if(), CreateMessageToClient(), HandleRequest(), SocialConfirmPendingFriendRequest, using() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, AddVolunteer(), TakeOverCeoRole(), GetVolunteer(), SendVolunteerStatusToMembers(), Perpetuum.Groups.Corporations, IVolunteerCEOService (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, Perpetuum.Services.MarketEngine, PerpetuumException(), SparkActivator(), if(), ExtensionPointActivator(), CreditActivator() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetItemReserchLevelByCalibrationProgram(), IsItemResearchable(), GetProductionPriceModifier(), GetProductionDuration(), GetResultingDefinitionFromCalibrationDefinition(), GetOriginalDefinitionFromPrototype(), GetPrototypePair() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): FakeRelayServices.cs, FakeRelayServices.cs, Start(), Stop(), Update(), SendStateToClient(), Perpetuum.Tests.Fakes.Sessions, ConfigOnlyAllowAdmins() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, OnIsQueuedChanged(), ApplySnapshot(), CreateNew(), RobotTemplateRow(), RefreshOriginalFromCurrent(), RobotTemplateSnapshot (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.20
Nodes (10): NewItemDialog.xaml.cs, PickPrototypeCategory_Click(), PickCalibrationCategory_Click(), InitializeComponent(), NewItemDialog(), OnPreviewKeyDown(), Perpetuum.AdminTool.Views, PickAttributeMain_Click() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, CreateFromRecord(), CreateFromProgressUpdate(), ToString(), GetRunningMissionsSql(), Perpetuum.Services.MissionEngine.Missions, Init(), LoadZoneTargets() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, RemoveFlock(), ToString(), ResetDynamicDespawnTimer(), OnUpdate(), foreach(), OnFlockAllMembersDead(), OnFlockAdded() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, OnSummonSuccess(), Perpetuum.Zones.Eggs, foreach(), if(), AreaBomb, AcceptVisitor() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, for(), foreach(), Point(), if(), Position(), ToPosition(), Vector2() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, RemoveModPropertyRow(), LoadFromClone(), AddModPropertyRow(), Initialize(), foreach(), AddAggModRow() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, Factory(), FileLogger(), catch(), if(), while(), Perpetuum.Log.Loggers (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, UnpackItems, using(), HandleRequest(), Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, ZoneSectorList(), ZoneSector, ToDictionary(), foreach(), if(), LoadAll() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, EnqueueTerraformingOperation(), AffectedTile(), DequeueTerraformingOperations(), SendAffectedPositions(), if(), while(), TerraformHandler() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, walletFactory(), SubtractFromWallet(), CharacterWalletHelper(), AddToWallet(), if(), Perpetuum.Accounting.Characters (+2 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, BuildMaterialLists(), ActivityTypeOption(), ObjectiveFilterOption(), ScoringModeOption(), OnPropertyChanged(), if(), IsCategoryMatch() (+2 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, SetBalance(), PerpetuumException(), OnCommited(), GetBalance(), OnBalanceUpdating(), if() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, GetOrLoadRobotForCharacter(), IsSelected(), GetRobot(), if(), Perpetuum.Robots, LoadRobotOrThrow() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, ExecuteNonQuery(), CommandText(), DbConnectionFactory(), return(), SetParameters(), Timeout(), Perpetuum.Data (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.20
Nodes (10): Layer.cs, CopyFromStreamToArea(), CopyAreaToByteArray(), SetArea(), GetValue(), GetArea(), fixed(), if() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, GetDamageBuilder(), foreach(), AddProperty(), AcceptVisitor(), OnError(), UnitVisibility(), OnAction() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, return(), Profiler, Perpetuum, action(), if(), for() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, GetCommon(), Get(), GetAllByDockingBase(), GetAllByCharacter(), Delete(), GetAll(), Update() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, Dispose(), Perpetuum.Tests.Fakes.Data, Open(), FakeDbConnection(), Close(), ChangeDatabase() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, SendAllPresetsToCharacter(), Sender(), if(), GetFittingPresetRepository(), HandleRequest(), CorporationFittingPresetRepository() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, Perpetuum.Modules.EffectModules, ShieldGeneratorModule(), SetupEffect(), if(), AddProperty(), AcceptVisitor() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, Query(), TransactionScope(), using(), CreateTransactionAsync(), CreateTransaction(), action() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, CanApplyEffect(), if(), OnError(), AddProperty() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, ToDictionary(), ToString(), ZoneConfigurationReader(), IZoneConfigurationReader, Perpetuum.Zones, GetAll() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Update(), Perpetuum, IReadOnlyRepository, Get(), GetAll(), Insert() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, ConfigOnlyAllowAdmins(), Build(), Perpetuum.Services.Relay, if(), RelayInfoBuilder(), RelayInfo (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, while(), ToLong(), ToIntArray(), if(), ToInt(), Perpetuum.AdminTool.Templates (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, TryDecrypt(), GetCharacterFromEncryptedTicket(), CreateAndEncryptFor(), Encrypt(), Perpetuum.Zones, if() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, IsHostileCorporation(), OnUpdate(), WarmUpCoreState(), IsHostile(), PBSTurret(), Enter(), EnergyStateFactory() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Delete(), Update(), GetAll(), if(), foreach(), Insert() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, RefreshBeam(), if(), DoGetRelicListDictionary(), foreach(), AddRelicToZone(), UpdateRelics(), using() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, Perpetuum.AdminTool.NewRobot, foreach(), LoadFromClone(), Initialize(), ExtensionPickItem(), HasDuplicates() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, IZone, SetGang(), RemoveUnit(), Perpetuum.Zones, GetUnit(), Enter() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonTier, SeasonPackageItem, SeasonLeaderboardReward, Season, SeasonCharacterPoints, SeasonActivityRate (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnSaveToDb(), OnPropertyChanged(), if(), foreach(), OnEnlistTransaction(), Entity(), OnCompletedTransaction() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, NewBuilder(), Perpetuum.Zones.Beams, if(), Start(), Dispose(), BeamExpiredCallback() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, ResetFinishedMissionsOnServer(), if(), FinishedMissionsClearCache(), GetSuccessfullyFinishedMissions(), GetFinishedPeriodicMissions(), GetFinishedAndLastMissions() (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, Perpetuum.AdminTool.Views, OnCategoryTreeSelectedItemChanged(), OnApplyCategoryClick(), OnShowAllCategoriesClick(), OnNewEntityClick(), OnReloadClick(), EntitiesView() (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, in(), Insert(), TeleportDescriptionRepository(), Perpetuum.Zones.Teleporting, UpdateActive(), if() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, ZoneExtensions, DrawEnvironmentByUnit(), DrawBlockingByDefinition(), DrawEnvironmentForDecor(), Perpetuum.Zones, DrawEnvironmentByDefinitionAndPosition(), CleanEnvironmentByUnit() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, StopAndDispose(), Stop(), ProcessQueue(), Create(), foreach(), Perpetuum.Players, IsUpdateValid() (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, while(), Perpetuum.AdminTool.Common, RefreshAllAsync(), RefreshTemplatesAsync(), RefreshEntitiesAsync(), foreach() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, GetFriends(), GetFriendSocialState(), Perpetuum.Services.Social, ICharacterSocial, ToDictionary(), RemoveFriend() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, if(), CreateFrom(), FittingPreset(), ToGenxyString(), Perpetuum.Robots.Fitting, ToDictionary() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, foreach(), PBSMakeConnection, if(), HandleRequest() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, Clear(), ToGenxyString(), Perpetuum.EntityFramework, return(), EntityDynamicProperties, Remove(), Set() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, HasFlags(), Perpetuum.Zones.Terrains, TerrainControlInfo, SetFlags(), return(), ClearAllConcrete() (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, Perpetuum, DirectionToVector(), DistanceFromLineSegment(), DistanceFalloff(), DirectionTo(), Vector2(), ReverseTensionedEaseInEaseOut() (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, ToString(), PBSStandingController(), if(), AddStandingInfoToDictonary(), IHaveStandingLimit, IStandingController (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, ToCharacters(), MessageBuilder(), SetupMessageSender(), if(), SetCommand(), SetData(), ToCorporation() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, Update(), SetEvent(), GetTimeRemained(), Start(), Perpetuum.Services.EventServices, Stop(), EndEvent() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.22
Nodes (9): Creature.cs, SelectOptimalLockTargetFor(), OnUnitVisibilityUpdated(), OnUnitEffectChanged(), OnUnitLockStateChanged(), Perpetuum.Zones.NpcSystem, UpdateUnitVisibility(), UpdatePlayerVisibility() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectInfo(), foreach(), GetEffectDefaultModifiers(), EffectHelper(), GetEffectDefaultModifiersDictionary(), Perpetuum.Zones.Effects (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, while(), AsyncProcess(), Stop(), if(), catch(), Update() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, IsPassed(), if(), IntervalTimer(), action(), Update(), Reset() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, IdleAI(), Enter(), ToAggressorAI(), Update(), ToHomeAI(), if() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, GetTeleport(), CreateTeleportStrategy(), VisitMobileWorldTeleport(), GetTeleportDescription(), using(), Perpetuum.RequestHandlers.Zone, HandleRequest() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, if(), BuildInsert(), ComputeBulkChanges(), BuildDelete(), foreach(), RawSqlChange() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, HandleMessage(), ChatEcho(), DirectMessenger(), NpcChatEcho(), using(), if() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, UpdateAllProperties(), if(), GetProperties(), CreateEffect(), EccmModule(), Perpetuum.Modules.EffectModules (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, CreateItem(), using(), GetTargetContainer(), HandleRequest(), if(), Perpetuum.RequestHandlers (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, PlayerDeathLogger(), Perpetuum.Players, GetHistory(), NpcDeathLogEvent, if(), WriteLogEventToDb() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, if(), HandleRequest(), foreach(), using(), switch(), Perpetuum.RequestHandlers.Markets (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, OnRemoved(), AuraEffect, EffectTargetSelector(), GetTargets(), foreach(), ToString(), Perpetuum.Zones.Effects (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, UnBanAll(), UnBan(), IsBanned(), Ban(), IChannelBanRepository, GetBannedCharacters() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, Perpetuum.Groups.Corporations.Applications, DeleteAll(), foreach(), GetApplicationsByCharacter(), GetCorporationApplications(), GetApplications() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, if(), CoveringAI(), foreach(), BuildPath(), while(), WriteLog(), UpdateMovement() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneArmorMax(), AcceptVisitor(), Initialize(), ModifyDroneDamage(), ModifyDroneMiningAmount(), ModifyDroneRemoteRepairAmount(), Perpetuum.Items.Ammos (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.22
Nodes (9): Mission.cs, ArgumentOutOfRangeException(), switch(), GetSlimInfo(), LoadIssuer(), GenerateMissionFromRecord(), Mission(), InitIssuer() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, Equals(), EffectToken(), if(), ToString(), Perpetuum.Zones.Effects, NewToken() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, Perpetuum.RequestHandlers.Zone, return(), ZoneSmooth, CalculateBufferOffset(), foreach(), if() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, if(), Build(), FormatConfigValue(), foreach(), AppendEntityInsert(), RawSqlChange() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, OnRowChanged(), AddStat(), Discard(), EntityDetailViewModel(), EnqueueDelete(), Save(), RemoveSelectedStat() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, HandleRequest(), CheckExtensionLevelAndThrowIfFailed(), if(), Perpetuum.RequestHandlers.Sparks, PerpetuumException(), using() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, catch(), foreach(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, using() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, SimulateFitting(), AddProperty(), CpuProperty(), foreach(), DecayChanceProperty(), CalculateValue(), if() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, FillBufferWithCurrentAltitude(), if(), AcceptVisitor(), DoTerraform(), ProcessAreaHelper(), Prepare(), VisitTerraformingOperation() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, GetTrade(), Perpetuum.Services.Trading, TradeService, lock(), if(), ClearTrade() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, SaveToDb(), if(), Perpetuum.Zones.Intrusion, IntrusionSiteInfo(), Get(), SetOwner() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, foreach(), BuildInsert(), BuildDelete(), ComputeBulkChanges(), Perpetuum.AdminTool.Editing, RawSqlChange() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, Stop(), MarketAutoOrdersManager, RecalculatePricesAndRenewOrdersAsync(), ConsolidateStatisticsAsync(), Start(), Perpetuum.Services.MarketEngine, ConsolidateStatistics() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, RefreshOriginalFromCurrent(), SeasonSnapshot, if(), Perpetuum.AdminTool.Seasons, SeasonRow(), ApplySnapshot() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, ResearchKit(), GetResearchLevel(), IsMatchingWithItem(), Perpetuum.Services.ProductionEngine.ResearchKits, GetResearchLevelByDefinition(), if() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, Initialize(), foreach(), HasDuplicateFields(), AddRow(), Perpetuum.AdminTool.NewItem, RemoveRow() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, foreach(), EnqueueAccount(), catch(), Update(), RefreshQueue(), Start(), Stop() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, AuthOutcome, Authenticator(), AuthenticateAsync(), Perpetuum.AdminTool.Data, if(), catch() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, Use(), Perpetuum.Services.MissionEngine.MissionStructures, SimpleSwitch, CreateSuccessBeam(), CanUseAndCheckError(), AcceptVisitor() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, foreach(), for(), CreateFromRecord(), if(), RedeemableItemInfo(), RedeemDone(), Redeem() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, Perpetuum.AdminTool.Editing, RawSqlChange(), foreach(), BuildDelete(), ComputeBulkChanges(), BuildInsert() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, if(), AutoMarketConfigViewModel(), foreach(), catch(), QueueSave(), Perpetuum.AdminTool.ViewModels (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, SeasonsView(), Perpetuum.AdminTool.Views, if(), OnLoaded(), InitializeComponent(), OnReloadClick() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, ToString(), if(), GenerateArtifactInfo(), Perpetuum.Zones.Artifacts, NonPersistentArtifactInfo(), DynamicArtifactInfo() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, foreach(), Perpetuum.Services.MissionEngine.Missions, ToString(), IsExistingIndex(), LoadIssuer(), CheckConsistency(), AcceptVisitor() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, SaveBitmapHelper(), Perpetuum.Zones, if(), SaveBitmap(), CreateBitmap(), CreatePassableBitmap() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, SetDespawnTime(), Perpetuum.Zones.FieldEffectGenerators, OnUpdate(), GetTargetUnits(), ApplyEffect(), foreach(), CheckDeploymentAndThrow() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, IZoneEnterQueueService, SendReplyCommand(), RemovePlayer(), LoadPlayerAndSendReply(), Perpetuum.Zones, GetQueueInfoDictionary() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.22
Nodes (9): Lock.cs, Perpetuum.Zones.Locking.Locks, AcceptVisitor(), Lock(), LockEventHandler(), Cancel(), switch(), Update() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, Perpetuum.Services.ProductionEngine, WriteSessionToSql(), GetQueryDictionary(), ReprocessSession(), Factory(), AddMember() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, Update(), Start(), Stop(), Perpetuum.Services.Relics, IRelicManager, GetRelicListDictionary() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, SetActivePresence(), IsActivePresence(), SapAttackerPresence(), Perpetuum.Zones.NpcSystem.SapAttackers, ReferenceEquals(), DeactivatePresence() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, if(), OnActivityTypeChanged(), Perpetuum.AdminTool.Seasons, OnUnitScaleChanged(), OnPropertyChanged(), OnPointsPerUnitChanged() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSResearchLabEnablerNode, PBSPrototyperEnablerNode, PBSReprocessEnablerNode, PBSRefineryEnablerNode, PBSMillEnablerNode, PBSRepairEnablerNode, PBSCalibrationProgramForgeEnablerNode (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, SetStanding(), OnStandingUpdated(), StandingsHolder(), StandingHandler(), SendStandingDataChangedToHosts(), foreach(), GetOrAddStandingHolder() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, OnCompleted(), NotImplementedException(), HandleMessage(), IEventProcessor, Perpetuum.Services.EventServices.EventProcessors, OnError() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, Update(), ToHunterRetreatAI(), HunterPatrolAI(), if(), ToHunterApproachAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, Perpetuum.Zones.PBS.CoreTransmitters, GetDebugInfo(), if(), PBSActiveObjectAction(), PBSCoreTransmitter(), AcceptVisitor() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsRandomMissionAvailable(), IsMissionRunningWithThisCategoryAndLevel(), IsCollectorAvailable(), Perpetuum.Services.MissionEngine, IsMissionRunningWithThisCategory(), IsConfigMissionAvailable(), CheckTutorialMissions() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, SendCommandWithTransportAssignmentsAndContainer(), PrepareDeliverOneAssignment(), if(), AdministerDelivery(), foreach(), catch(), using() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.22
Nodes (9): LandMine.cs, Perpetuum.Zones.LandMines, IsInRangeOf3D(), LandMine, GetNoticedUnits(), OnUpdate(), OnUnitsFound(), UpdateUnitVisibility() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, WarmUpEnergyState(), foreach(), RefreshAll(), PBSHighwayNode(), if(), Enter(), EnergyStateFactory() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, if(), GetOrThrow(), AcceptVisitor(), CreateWithRandomEID(), PublicContainer, return() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetAllMajorExtensions(), GetAllCorporationExtensions(), foreach(), GetExtensions(), GetRobotComponentExtensionBonus(), GetAllSparkExtensions(), Perpetuum.Services.ExtensionService (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.22
Nodes (9): ContentInvariantTests.cs, The_shape_these_invariants_use_really_does_detect_a_dangling_reference(), ContentInvariantTests, if(), FROM(), Every_documented_content_invariant_holds(), foreach(), Perpetuum.Tests.Integration.Content (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, if(), BuildPacket(), foreach(), Perpetuum.Zones.Scanning.Scanners, RandomizeDirection(), Visit() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, RefreshNow(), CanRefreshNow(), LoadAsync(), catch(), OnIsRefreshingChanged(), Perpetuum.AdminTool.ViewModels (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, Perpetuum.Items.Templates, foreach(), CreateRobotTemplateRelationFromRecord(), GetAll(), Init(), Get() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, BuildInsert(), BuildDelete(), if(), foreach(), Perpetuum.AdminTool.Editing, RawSqlChange() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, ToDictionary(), ToString(), Perpetuum.GenXY, FromDictionary(), GetHashCode(), FromObject(), IsEmpty() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, NotImplementedException(), CachedCharacterProfileRepository(), Get(), GetAll(), GetAllByAccount(), Perpetuum.Accounting.Characters (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, Perpetuum.Bootstrapper.Modules, if(), ArgumentOutOfRangeException(), Load(), foreach(), TerrainsModule (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, CheckItemEnablerExtensions(), Perpetuum.Items, ItemEnablerExtensionChecker(), if(), Visit(), CheckExtensions() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, Perpetuum.Services.ProductionEngine, IsSkipped(), EffectiveAmount(), switch(), ProductionLiveComponent, ProductionComponent() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, foreach(), EnsureLock(), BuildPath(), RunSupportModules(), SupportAI(), UpdateMovement(), if() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, BuildScanOneTileResultPacket(), OnMineralScanned(), Visit(), using(), Perpetuum.Zones.Scanning.Scanners, if() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, AcceptVisitor(), RemoteArmorRepairModule(), OnError(), if(), Perpetuum.Modules, OnAction() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, foreach(), ContainerFinder(), ContainerMover, if(), Perpetuum.RequestHandlers, using() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, UpdateProperty(), switch(), ApplyEffectModifiers(), CalculateValue(), GetDamageBuilder(), CheckAccuracy(), AcceptVisitor() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, ChannelRepository(), Channel(), Perpetuum.Services.Channels, Insert(), Update(), GetAll() (+1 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetCharacter(), Perpetuum.Common.Loggers.Transaction, Build(), SetInvolvedCharacter(), TransactionLogEventBuilder, SetTransactionType(), SetCreditChange() (+1 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, SeasonsViewModel(), ShowSeasons(), Perpetuum.AdminTool.ViewModels, OnShowPackagesChanged(), BackToList(), OnIsInDetailChanged(), if() (+1 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, SetValue(), NullProperty(), OnPropertyChanging(), OnPropertyChanged(), OnAfterPropertyChanging(), if(), Update() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, GetAllianceEidByRace(), GetIndustrialCorpByAlliance(), GetAllDefaultCorporationEid(), GetAllianceEidByPostFix(), IsCorporationDefault(), SelectOpposingAlliance(), LoadAllianceInfo() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, ReferenceEquals(), ToString(), NpcReinforcementWave(), SetActivePresence(), Perpetuum.Zones.NpcSystem.Reinforcements, DeactivatePresence() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, CreateGarden(), SetConcreteCircle(), foreach(), SetTerrafomProtectionCircle(), Perpetuum.Zones.Terrains, ClearConcreteCircle(), action() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, Perpetuum.Zones.Artifacts.Scanners, ArtifactScanner(), CreateLoots(), foreach(), if(), SpawnNpcs() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, Perpetuum.Services.MissionEngine.MissionStructures, CreateSuccessBeam(), if(), MissionStructure(), CreateInteractionBeam(), IsBeamPublic() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, TryGetNode(), foreach(), GenerateNewNode(), if(), RunAction(), GetNodesByArea(), AddNode() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, IRelicLoot, GetRelicLoots(), RelicLootReader, Perpetuum.Services.Relics, HasValidLoots(), GenerateLoot(), foreach() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel(), foreach(), Perpetuum.AdminTool.ViewModels, catch(), OnIsLoadingChanged(), RefreshAsync() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, if(), GetLogEventRecords(), Perpetuum.Services.TechTree, values(), WriteLog(), CreateLogEventFromRecord() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, Perpetuum.Zones.Scanning.Results, Create(), MineralScanResultItem(), if(), ToScanResult(), return() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, SetBalance(), GetBalance(), OnBalanceUpdating(), Perpetuum.Accounting.Characters, OnCommited(), CharacterWallet() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, if(), HandleCombatEvent(), CombatSummary(), Factory(), switch(), ToDictionary() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, UpdateLeader(), Perpetuum.Groups.Gangs, UpdateMemberRole(), IGangRepository, GetGangIDByMember(), DeleteMember() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, foreach(), EntriesToDictionary(), CreateItemShopEntryFromRecord(), Buy(), Perpetuum.Services.ItemShop, ItemShopEntry(), GetEntry() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, CheckDeploymentAndThrow(), ApplyEffect(), OnEnterZone(), OnUpdate(), SetDespawnTime(), Perpetuum.Zones.FieldEffectGenerators, GetTargetUnits() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.22
Nodes (9): Gate.cs, OpenOrClose(), Gate(), for(), if(), DeleteAndCleanUp(), HasAccess(), using() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, Ban(), GetBannedCharacters(), IsBanned(), UnBanAll(), Perpetuum.Services.Channels, UnBan() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, OnOkClick(), Perpetuum.AdminTool.Views, OnDoubleClick(), InitializeComponent(), if(), CategoryFlagsPickerWindow() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, RareMaterialHandler(), RareMaterialInfo(), if(), CreateFromDbDataRecord(), GenerateRareMaterials(), foreach() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, Perpetuum.Zones.ProximityProbes, DeleteRegisteredMembers(), GetRegisteredMembers(), ClearMembersFromSql(), PBSRegGetEidsByRegisteredCharacter(), foreach() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, SaveParticipantsToDb(), CreateReportData(), Perpetuum.Zones.CombatLogs, foreach(), Save(), if() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, SpawnAllMembers(), MembersCount(), Perpetuum.Zones.NpcSystem.Flocks, GetFlockOrThrow(), GetFlock(), foreach() (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, ToString(), if(), SetData(), PerpetuumException(), Perpetuum, foreach() (+1 more)

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, GetProductionCostByED(), GetProductionCostModByED(), IProductionCostReader, ProductionCost, ProductionCostReader(), Perpetuum.Services.ProductionEngine

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, PerpetuumException(), using(), if(), GangLeave(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 772 - "Entity (Community 772)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, if(), ChangeModule(), foreach(), EquipModule(), return(), InitModules(), IsRobotNotAllowed()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, SeasonWizardWindow(), Perpetuum.AdminTool.Views, OnFinishOrNextClick(), InitializeComponent(), Close(), if()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, AttackHostile(), Enter(), Exit(), SelectPrimaryTarget(), Perpetuum.Zones.NpcSystem.AI, Update(), ToActiveAI()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, Perpetuum.Zones.Intrusion, ResetDecayTimer(), OnUpdate(), DoDecay(), if(), OutpostDecay()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, LoadAllConfig(), foreach(), Insert(), Get(), Update(), PerpetuumException(), Perpetuum.Zones.NpcSystem.Flocks

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, if(), GangDelete(), HandleRequest()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, if(), GateSetName, HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, MarketTaxChangeLogger(), Perpetuum.Services.MarketEngine, Log(), GetHistory(), Format(), LogEventFormatter()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, Perpetuum.AdminTool.ViewModels, LoginAsync(), Cancel(), LoginViewModel(), OpenSettings(), switch()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitUnitLock(), VisitLock(), Perpetuum.Zones.Locking, LockVisitor, ILockVisitor, VisitTerrainLock()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, Perpetuum.RequestHandlers.FittingPreset, using(), HandleRequest(), FittingPresetApply(), foreach(), if()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithExplosionRadius(), WithDamage(), WithAttacker(), if(), WithOptimalRange(), WithSourcePosition(), WithFalloff()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, Factory(), DoTeleport(), DoTeleportAsync(), TeleportToAnotherZone(), Perpetuum.Zones.Teleporting.Strategies, if()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, if(), foreach(), ArgumentException(), Empty(), FromRows(), Perpetuum.Tests.Fakes.Data

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, Update(), WriteRobotPrices(), MarketRobotPriceWriter(), if(), foreach(), Perpetuum.Services.MarketEngine

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, ApplySnapshot(), CreateNew(), FlockRow(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Npc, FlockSnapshot

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, while(), Perpetuum.AdminTool.Economy, LoadPricesAsync(), EconomyInsuranceRepository(), LoadConfigAsync(), RecalculateAsync()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, if(), GangSetLeader(), HandleRequest(), using(), Perpetuum.RequestHandlers.Gangs, PerpetuumException()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Update(), Perpetuum.Zones.Terrains.Materials.Minerals, IMineralNodeRepository, Delete(), GetAll(), Insert()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, if(), foreach(), HandleRequest(), using(), RedeemableItemRedeem(), Perpetuum.RequestHandlers

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, Perpetuum.AdminTool.Entities, if(), Entry(), CategoryFlagsCatalog(), Describe(), foreach()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, Perpetuum.AdminTool.Npc, ApplySnapshot(), CreateNew(), RefreshOriginalFromCurrent(), PresenceRow(), PresenceSnapshot

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, PickRandomItem(), WeightInfo(), LotteryItem(), AcceptVisitor(), if(), Perpetuum.Items

### Community 621 - "Entity (Community 621)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, foreach(), OnTargetScanned(), if(), Perpetuum.Zones.Scanning.Modules, BuildScanResultPacket(), UnitScannerModule, ScanItems()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, Perpetuum.Services.Looting, ILootGenerator, Generate(), GetGenerators(), GetInfos(), ISplittableLootGenerator

### Community 616 - "Entity (Community 616)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, Perpetuum.Services.Social, GetFriends(), GetFriendSocialState(), foreach(), ToDictionary(), RemoveFriend(), SetFriendSocialState()

### Community 615 - "Entity (Community 615)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, SendInsuranceListToCharacter(), return(), IsInsured(), DeleteInsurance(), if(), InsuranceHelper(), DeleteAndInform()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.25
Nodes (8): Robot.cs, if(), GetRobotComponent(), foreach(), CheckEnergySystemAndThrowIfFailed(), StopAllModules(), ResetTimer(), InitComponents()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, ToString(), Update(), Reset(), Extend(), Perpetuum.Timers, TimeTracker()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, InitializeComponent(), AddSetMemberWindow(), if(), Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, TargetPainterModule(), SetupEffect(), Perpetuum.Modules.EffectModules, AddProperty(), AcceptVisitor(), if()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, Perpetuum.Timers, CreateWithRandom(), _action(), if(), Update(), TimerAction()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Start(), Perpetuum.Network, catch(), AcceptSocketCallback(), if(), ListenerHelper()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, ProcessFirstDamage(), foreach(), CalculateAbsorbedDamage(), Perpetuum.Zones.DamageProcessors, CalculateKersValue(), while(), TakeDamage()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, if(), InitializeComponent(), OnOkClick(), OnCancelClick(), Perpetuum.AdminTool.Views, RobotTemplateEditorWindow()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.25
Nodes (8): Effect.cs, OnTick(), AppendToStream(), EffectFactory(), ApplyTo(), EffectEventHandler(), Update(), Perpetuum.Zones.Effects

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToDictionary(), Perpetuum.Zones.Scanning.Results, MineralScanResult(), ToString(), ToItem(), ToPacket()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, SetFlags(), Perpetuum.Zones.Terrains, Equals(), BlockingInfo(), HasFlags(), return()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitGravelLayer(), VisitMineralLayer(), if(), GenerateMineralNode(), Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), GetArtifactLoots(), GetArtifactInfo(), CreateArtifactFromRecord(), if()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, GetUseResult(), CheckErrorAndOmitSwitchActive(), CreateInteractionBeam(), CanUseAndCheckError(), Use(), Perpetuum.Services.MissionEngine.MissionStructures, MissionSwitch()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, ToString(), UnitLock(), Perpetuum.Zones.Locking.Locks, Equals(), AcceptVisitor(), if()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, GetAll(), CreateMtProductFromRecord(), Get(), Perpetuum.Accounting, MtProductRepository, if()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, Perpetuum.Zones.Effects, OnTick(), OnRemoved(), if(), GetTargets(), GangEffect

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Factory(), AddKeys(), EnqueueProgressInfo(), DeliveryHelper(), if(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, NamedParameter(), Load(), EntitiesModule, foreach(), InitItems(), Perpetuum.Bootstrapper.Modules

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceConfigReader, GetAll(), CreatePresenceConfigurationFromRecord(), foreach(), CreateIZGroupFromRecord()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, while(), Perpetuum.Zones.Artifacts.Generators, GetNextArtifactType(), GenerateArtifacts(), FindArtifactPosition(), foreach(), HasArtifacts()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, OnAddClick(), OnReloadClick(), InitializeComponent(), OnSaveClick(), while(), RobotTemplateRelationsView(), Perpetuum.AdminTool.Views

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, typeof(), foreach(), GetCommands(), CommandsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, OnModuleUse(), ActiveHackingSAP(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), IncrementPlayerScore(), Perpetuum.Zones.Intrusion

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), AddAutoMarketItemWindow(), if(), InitializeComponent(), OnCancelClick()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, LoginQueueService(), DequeueAccountInfo(), if(), lock(), SignInInfo(), while(), SendQueueInfoToWaitingClients()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, OnCancelClick(), OnAddClick(), foreach(), AddPresenceRowWindow(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 681 - "Entity (Community 681)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, foreach(), GetTargetUnits(), OnApplyEffect(), CollectCoreConsumption(), Perpetuum.Zones.PBS.EffectNodes, PBSEffectEmitter, OnPropertyChanged()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, Perpetuum.AdminTool.Views, while(), OnReloadClick(), OnAddClick(), InitializeComponent(), NpcLootView(), OnSaveClick()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, LoadRuleByName(), foreach(), if(), LoadPlantRulesWithOverrides(), PlantRuleLoader(), Perpetuum.Zones.Terrains.Materials.Plants

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), if(), AddLanguageWindow(), OnAddClick()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TargetRandomTile(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TargetPoorestTile(), GetStrategy(), IndustrialTargetSelectionStrategy(), TryInvokeStrategy(), TargetRichestTile()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, GetAll(), CharacterProfileRepository, Get(), CreateCharacterProfileFromRecord(), Perpetuum.Accounting.Characters, GetAllByAccount()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, GetAll(), Add(), Delete(), Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, NpcSafeSpawnPointsRepository()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, ToString(), foreach(), if(), Command(), CheckArguments(), Perpetuum

### Community 693 - "Entity (Community 693)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithPropertyModifier(), WithOwner(), if(), Build(), foreach(), EffectBuilder(), WithDuration()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, Initialize(), AddTechTreeRow(), AddEnablerExtension(), AddResearchCost(), var(), Perpetuum.AdminTool.NewItem, LoadFromClone()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, WriteLogEventToDb(), Perpetuum.Groups.Corporations.Loggers, GetHistory(), CorporationLogger(), Factory(), SetMemberRole()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, Perpetuum.AdminTool.Npc, LoadAllAsync(), LoadZoneSpawnPicksAsync(), PresenceRepository(), while(), PresenceLoad

### Community 760 - "Entity (Community 760)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, while(), TryDequeue(), Perpetuum.Collections, if(), Enqueue(), PriorityQueue()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, MissionLogList, GetMissionLog(), if(), HandleRequest(), RecordToMissionHistory(), Perpetuum.RequestHandlers.Missions

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, ListContainer, HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers, using(), CheckFieldTerminalRange(), CheckContainerType()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, PerpetuumException(), HandleRequest(), MixValues(), Perpetuum.RequestHandlers.Zone, ZoneDrawRamp, RampSample, using()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, SensorDampenerEventArgs, KillingBlowEventArgs, DamageTakenEventArgs, DemobilizerEventArgs, CombatEventArgs, Perpetuum.Zones.DamageProcessors

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, if(), for(), GetAngle(), Perpetuum, IsInRange(), LineTo()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Remove(), Perpetuum, CachedReadOnlyRepository(), Get(), GetAll(), NotImplementedException()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, return(), IsNullOrEmpty(), action(), Perpetuum, for(), default(), while()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, return(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialExtensionBonus(), GetFacilityInfo(), GetAdditiveComponent(), foreach(), GetMaterialMultiplier()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, SetRelatedExtensions(), foreach(), DeleteRelatedExtensions(), Perpetuum.Services.Sparks, ToDictionary(), Spark

### Community 671 - "Entity (Community 671)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, while(), return(), MatchesAnyRoot(), GetTierLabel(), CategoryFlagsMask(), BuildFilteredList(), Perpetuum.AdminTool.Packages

### Community 619 - "Entity (Community 619)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, SetupEffect(), if(), AddProperty(), CreateAndConfigureRcu(), Perpetuum.Modules, IndustrialRemoteControllerModule()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, HandleRequest(), CheckTradersAndThrowIfFailed(), catch(), TradeSetOffer(), lock(), Perpetuum.RequestHandlers.Trades

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, SendRobotTemplateListWhenTransactionCompleted(), using(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), if(), RobotTemplateAdd()

### Community 618 - "Entity (Community 618)"
Cohesion: 0.46
Nodes (8): StaleOnlineFlagCensus.cs, StaleOnlineFlagCensus.cs, Stop(), Update(), StaleOnlineFlagCensus(), Perpetuum.Services.Sessions, Report(), Start()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayAsMineral(), PayAsArtifact(), Log(), if(), MissionTargetRewardCalculator(), PayReward(), PayQuantityAndReward()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.25
Nodes (8): ZoneExtensions.Beam.cs, CreateAlignedDebugBeam(), for(), CreateSingleBeamToPositions(), builderAction(), SendBeamsToPlayer(), foreach(), Perpetuum.Zones

### Community 650 - "Entity (Community 650)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, Remove(), Perpetuum.AdminTool.ViewModels, LoadAsync(), AutoMarketTradeListViewModel(), catch(), AddItem(), QueueSave()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, PerpetuumException(), if(), Perpetuum.RequestHandlers.Sparks, HandleRequest(), SparkTeleportSet(), using()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests, Min_returns_the_lower_of_the_two(), Clamp_int_bounds_the_value(), Max_returns_the_higher_of_the_two(), ToBool_is_true_only_above_zero(), Perpetuum.Tests.Unit

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, Convert(), AttributeFlagsDescriptionConverter, CategoryFlagsDescriptionConverter, if(), Perpetuum.AdminTool.Common, ConvertBack()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, HandleRequest(), catch(), CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades, TradeBegin(), if()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, Translate(), RefreshAsync(), catch(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), OnCategoryFilterChanged(), AutoMarketOrdersViewModel()

### Community 670 - "Entity (Community 670)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, OnAltitudeUpdated(), CalculateSlope(), OnAltitudeAreaUpdated(), if(), return(), SetValue(), Perpetuum.Zones.Terrains

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Update(), Stop(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceManager(), foreach(), Start()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, GetNextPresence(), GetActivePresence(), GetAllActivePresences(), Perpetuum.Zones.NpcSystem, INpcPresences, HasActivePresence()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, MobileTeleportZoneMapCache(), Perpetuum.Zones.Teleporting, GetDestinationZones(), GetAll(), foreach(), IMobileTeleportToZoneMap

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, IChannelRepository, GetAll(), Delete(), Update(), Insert(), Perpetuum.Services.Channels

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, MarketInsertAverageForCF(), foreach(), if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Markets

### Community 643 - "Entity (Community 643)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, while(), SetPrimaryUpdateDelay(), BuildPath(), SetLock(), if(), CombatDroneAI(), UpdatePrimaryTarget()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, GetMaximalQuantity(), AcceptVisitor(), AddItem(), CheckCapacityAndThrowIfFailed(), Perpetuum.Containers, PerpetuumException(), LimitedCapacityContainer

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, var(), TestAsync(), Save(), Perpetuum.AdminTool.ViewModels, BuildSnapshot(), ConnectionSettingsViewModel()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetExtensions(), GetEnablerExtensions(), GetCharacterDefaultExtensions(), Perpetuum.Services.ExtensionService, IExtensionReader, GetRobotComponentExtensionBonus()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.25
Nodes (8): Coin.cs, RemoveFromContainer(), Perpetuum.Services.ItemShop, AddInfoToDictionary(), if(), CreateASICoin(), CreateTMCoin(), PerpetuumException()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, foreach(), EnqueueMissionEventInfo(), EnqueueMissionEventInfoLocally(), CollectTargetsFromAllGangMembers(), SignalParticipationAsync(), MissionHandler(), if()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, SetCurrentWeather(), IWeatherService, GetCurrentWeather(), Perpetuum.Zones, Perpetuum.Services.Weather

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, if(), AcceptVisitor(), AddProperty(), TargetBlinderModule(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterRetreatAI(), ToHunterSelfDestructAI(), ToHunterApproachAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, HunterDroneAI(), ToHunterPatrolAI()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, MineralScanResultDelete, if(), HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), Perpetuum.Server, foreach(), catch(), DisplayException(), if()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, Perpetuum.Groups.Corporations, FlushCache(), LoadCorporateInfo(), Get(), GetAnyInfoDictionary(), ToDictionary(), RemoveFromCache()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, using(), SparkSetDefault(), if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Sparks

### Community 769 - "Entity (Community 769)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, OnPeriodOver(), AcceptVisitor(), catch(), CreateSuccessBeam(), CreateInteractionBeam(), using(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 768 - "Entity (Community 768)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, MissionSpotStat(), MissionSpot(), if(), GetTerminalPositionsFromZone(), GenerateMissionSpotsFromPositions(), GetRandomPointSpotsFromTargets(), foreach()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Perpetuum.Services.ExtensionService, Clear(), Get(), if(), CharacterExtensions(), Remove()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, Perpetuum.Units, UnitProperty(), foreach(), if(), CalculateValue(), IsRelated()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, Perpetuum.AdminTool.ViewModels, CanRefresh(), catch(), OnIsLoadingChanged(), foreach(), AutoMarketRawMaterialsViewModel(), RefreshAsync()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, ToString(), AppendToPacket(), LootItem(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, Perpetuum.RequestHandlers.Corporations, CreateCorporationHangarStorage(), HandleRequest(), if(), using(), PerpetuumException()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationVoteCast, HandleRequest(), if(), PerpetuumException()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType(), HandleRequest(), CheckFieldTerminalRange(), StackItems, using()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, using(), ItemShopBuy, if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, using(), foreach(), HandleRequest(), ExtensionRevert, if(), Perpetuum.RequestHandlers.Extensions

### Community 796 - "Entity (Community 796)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, AddItem(), AcceptVisitor(), ReloadItems(), Perpetuum.Robots, SendUpdateToOwnerAsync(), RelocateItem(), RobotInventory

### Community 793 - "Entity (Community 793)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, IsInRange(), if(), IsApproximatelyEqual(), Clamp(), return(), IsZero(), Mix()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, TeleportUse(), TeleportPlayerValidator(), if(), switch(), VisitTeleport(), VisitMobileTeleport(), ValidatePlayer()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs, if(), GangSetRole(), HandleRequest()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, Perpetuum.Modules, RemoteControlledDrillerModule(), OnAction(), if(), DoExtractMinerals(), AcceptVisitor()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, if(), AddProperty(), AcceptVisitor(), SetupEffect(), Perpetuum.Modules.EffectModules, MineDetectorModule()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, Visit(), Update(), Perpetuum.Zones.NpcSystem.AI, ModuleActivator(), if(), TryActiveModule()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, IncrementPlayerScore(), AppendTopScoresToPacket(), GetPlayersInSAPRange(), AppendPlayerTopScoresToPacket(), RemovePlayerInfo(), Perpetuum.Zones.Intrusion, OnUpdate()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception(), Perpetuum.Tests.Regression, Issue033EmptyFlockTests(), Invoke(), PresenceWithNoFlocks()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository, Delete(), Add(), GetAll(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Update()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, Visit(), using(), foreach(), CreateArtifactScanner(), BuildScanArtifactResultPacket(), Perpetuum.Zones.Scanning.Scanners

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, if(), HandleRequest(), AddSafeSpawnPoint(), SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, Sender()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, using(), ZonePutPlant, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), PerpetuumException()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, ZonePlaceWall, using(), if(), for(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation(), return(), Perpetuum.Zones.Terrains.Terraforming.Operations, if(), AcceptVisitor(), ProduceDirection()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestDescriptionToken(), OnDefinitionNameChanged(), OnCategoryFlagsChanged(), Perpetuum.AdminTool.NewItem, BasicPanelViewModel(), LoadFromClone(), SuggestName()

### Community 659 - "Entity (Community 659)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, var(), while(), Perpetuum.AdminTool.Export, ExportAsync(), PartRef(), ParsePartIds(), return()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TryAddLanguage(), TryAddKey(), Save(), Load(), Perpetuum.AdminTool.ViewModels, RemoveSelected(), TranslationsViewModel()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, LoadOrThrow(), foreach(), DeleteTree(), ForceUpdate(), DeleteTreeButNotRoot(), Perpetuum.EntityFramework

### Community 733 - "Entity (Community 733)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, using(), catch(), AddVolunteer(), ClearVolunteer(), GetVolunteer(), TakeOverCeoRole(), Perpetuum.Groups.Corporations

### Community 834 - "Entity (Community 834)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, Perpetuum.AdminTool.ViewModels, MatchesFilter(), foreach(), if(), AddSetThresholdViewModel(), OnFilterTextChanged()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, while(), Unequip(), Perpetuum.Modules.AdaptiveAlloy, switch(), SetupEffect(), RegisterDamage(), SetRenewRequired()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Update(), _presenceFactory(), OnPresenceExpired(), Factory(), LoadAll(), GetPresences(), Perpetuum.Zones.NpcSystem.Presences

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): SessionDiagnosticsTests.cs, SessionDiagnosticsTests.cs, A_census_reports_the_flags_that_have_nobody_connected_behind_them(), A_closing_session_is_reported_with_everything_needed_to_stitch_the_other_lines(), A_stale_login_that_still_holds_a_session_reports_how_long_it_has_been_silent(), SessionDiagnosticsTests, Perpetuum.Tests.Unit, A_stale_login_with_no_session_left_is_reported_as_a_flag_nobody_cleared()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, if(), IsValid(), Perpetuum.Zones.Teleporting, GetRandomTargetPosition(), ToDictionary(), TeleportDescription

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, ZoneUnitReader(), if(), GetAll(), CreateUnit(), catch(), Perpetuum.Zones.ZoneEntityRepositories

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), using(), ZoneDecorDelete, PerpetuumException()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, Perpetuum.Items.Templates, RobotTemplateReader, GetAll(), Get(), CreateRobotTemplateFromRecord(), if()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, SubAmount(), Perpetuum.Common, ICentralBank, CentralBank, AddAmount(), Update()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Perpetuum.Threading.Process, AnonymousProcess(), Create(), Stop(), Update(), Start()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, Perpetuum.AdminTool.Loot, RefreshOriginalFromCurrent(), NpcLootSnapshot, ApplySnapshot(), NpcLootRow(), CreateNew()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, in(), ContainerLogEntry, ClearLog(), and(), LogsToDictionary(), Perpetuum.Containers, SaveToDb()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, TotalIn(), CanRefresh(), RefreshAsync(), EconomyNicFlowViewModel(), Perpetuum.AdminTool.ViewModels, catch(), var()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.25
Nodes (8): Npc.cs, Npc(), IsHostile(), EnqueueKill(), if(), IsWalkable(), SearchForMissionOwnerAndSubmitKill(), SetEP()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, SetBalance(), OnCommited(), GetBalance(), CorporationWallet(), OnBalanceUpdating(), Perpetuum.Groups.Corporations

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, if(), HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers, ReturnCorporationOwnderItems()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, Perpetuum.RequestHandlers, using(), if(), HandleRequest(), foreach(), MineralScanResultMove

### Community 783 - "Entity (Community 783)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, ILayer, GetArea(), GetValue(), SetValue(), Perpetuum.Zones.Terrains, SetArea()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, if(), AcceptVisitor(), foreach(), BlurTerraformingOperation(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 789 - "Entity (Community 789)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, while(), ToDictionary(), Perpetuum.Zones.Terrains.Materials.Plants, if(), IsBlocking(), GetNextState(), PlantPhase

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, if(), Enter(), HunterSelfDestructAI(), Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, RepathToTarget()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, OnSessionAdded(), if(), Add(), GetByAccount(), GetByCharacter(), SessionManager(), Stop()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Rollback(), Prepare(), Commit(), Perpetuum.Data, GetValue(), Transactional, SetValue()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, ToString(), SetComponentsFromRunningTargets(), OnInsertToDb(), CollectComponentsFromIndustrialMissions(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, ToDictionary(), SetTargetDefinition()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, OnAddClick(), AddFlockRowWindow(), foreach(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, Visit(), UpdatePositionById(), PerpetuumException(), MissionLocation(), GetSolvableRandomMissionsAtLocation(), if(), GetRaceSpecificCoinDefinition()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, OnSpawned(), NPCBaseGrowthState(), if(), GrowSpawnState(), for(), GrowthState(), NPCBaseSpawnState()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, Perpetuum.Modules, AddProperty(), ModifyValueByReactorRadiation(), if(), EnergyDispersionEventArgs(), EnergyDispersionModule()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, GetNextSpawnTime(), OnMemberDead(), GetRespawnTime(), Update(), ToDictionary(), ToString()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Update(), Start(), RandomMovement(), if(), Perpetuum.Zones.Movements, SelectRandomDirection()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, ToDictionary(), GetServerPosition(), DecorDescription, FindQuaternionRotation(), GetHomogeneousPosition(), FindQuaternionRotationAndMirror(), Perpetuum.Zones.Decors

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, IPseudoThreatManager, AddOrRefreshExisting(), AwardPseudoThreats(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, Remove()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Update(), Perpetuum.Groups.Corporations, Insert(), CreateVolunteerCEOFromRecord(), Delete(), Get(), NotImplementedException()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, switch(), Perpetuum, IsAdminOrGm(), IsAnyPrivilegeSet(), IsAny(), return()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, if(), CalculateFinalResearchTimeSeconds(), EndResearch(), CalculateMaterialAndTimeEfficiency(), return(), PerpetuumException(), LoadItemAndResearchKit()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, Perpetuum.Services.Relics, if(), BuildAndAddToZone(), SAPRelic, SetOutpost(), PopRelic()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, PerpetuumException(), if(), HandleRequest(), CorporationRentHangar(), Perpetuum.RequestHandlers.Corporations, using()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, WithRole(), ToDictionary(), HasRole(), Perpetuum.Services.Channels, ChannelMember(), ToString()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, switch(), return(), NpcsModule, if(), Load(), Perpetuum.Bootstrapper.Modules

### Community 623 - "Entity (Community 623)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, foreach(), GenerateNoise(), if(), while(), RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, Stop(), SessionCountWriter(), Perpetuum.Services.Sessions, Start(), WriteSessionCountToDb(), Update()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, switch(), IsRelated(), CalculateValue(), if(), SpeedMaxProperty(), Perpetuum.Units.ItemProperties

### Community 794 - "Entity (Community 794)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, catch(), Start(), Stop(), foreach(), Perpetuum.Accounting, Update(), using()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, Stop(), RemoveProcess(), Start(), AddProcess(), Perpetuum.Threading.Process, UpdateLoop(), while()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, ToCharacters(), SendEndProgressBar(), Perpetuum.Players.ExtensionMethods, foreach(), SendStartProgressBar(), SendPacket()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, if(), AddProperty(), CreateAndConfigureRcu(), SetupEffect(), SupportRemoteControllerModule(), Perpetuum.Modules

### Community 617 - "Entity (Community 617)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, KioskSubmitItem, HandleRequest(), if(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 724 - "Entity (Community 724)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, OnQueueChanged(), LoadPlayerAndSendReply(), lock(), if(), ZoneEnterQueueService(), while(), SendReplyCommand()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, Perpetuum.Accounting.Characters, CleanUp(), if(), CharacterCleaner(), MissionForceAbort(), ProductionAbort()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, Update(), if(), ApplySetEffect(), foreach(), SetBonusEffectApplicator, Perpetuum.Robots.EquipmentSets

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, LogMessage(), Format(), ChatLoggerFactory(), ChatLogFormatter, ChatLogEvent(), Perpetuum.Common.Loggers

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, AddEffectModifier(), ApplyEffectModifiers(), CalculateValue(), Perpetuum.Modules.ModuleProperties, if(), OptimalRangeProperty()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, OnFilterTextChanged(), MatchesFilter(), if(), AddAutoMarketItemViewModel(), foreach(), Perpetuum.AdminTool.ViewModels

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, NpcReinforcements(), CreateOreNPCSpawn(), CreateFromRecord(), CreateNpcBossAddSpawn(), NpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator(), EquipmentSetBonusResult(), foreach(), Compute(), Perpetuum.Robots.EquipmentSets, if()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, TechTreeService(), GetUnlockedNodes(), GetInfo(), AddInfoToDictionary(), Perpetuum.Services.TechTree, NodeUnlocked()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, PresenceConfigurationReader, if(), GetAll(), Get(), CreatePresenceConfigurationFromRecord(), Perpetuum.Zones.NpcSystem.Presences

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, Perpetuum.Zones.Training, AcceptVisitor(), GetTrainingCorporation(), if(), return(), TrainingDockingBase()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, public(), DiscordPinStateRepository, Perpetuum.Services.EventServices, if(), Upsert(), return()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, TcpConnectionEventHandler(), Send(), Receive(), Perpetuum.Network, ITcpConnection, Disconnect()

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, foreach(), BitItem(), AttributeFlagsPickerViewModel(), ComposeValue(), if()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, if(), Perpetuum.Services.Daytime, GameTimeInfo(), FromCurrentTime(), FromTime(), GetDayState()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, Perpetuum.Containers, return(), if(), AcceptVisitor(), Create(), InfiniteBoxContainer

### Community 766 - "Entity (Community 766)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, while(), using(), MissionStartForRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, StartAsync(), AdminMissionStartByRequest(), StartMission()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, GetByName(), if(), AcceptVisitor(), SystemContainer(), Perpetuum.Containers.SystemContainers, return()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, Perpetuum.RequestHandlers, DockAll(), HandleRequest(), catch(), foreach(), using()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, Trashcan, Perpetuum.Containers.SystemContainers, MoveToTrash(), Get(), IsItemTrashed(), return()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, ActivityEvent(), MarketBuyItem(), using(), if()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), using()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationRow(), RobotTemplateRelationSnapshot, Perpetuum.AdminTool.Templates, CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, if(), DoHarvesting(), AcceptVisitor(), Perpetuum.Modules, RemoteControlledHarvesterModule(), OnAction()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, ProcessStuff(), ProcessEnquedAreas(), Init(), if(), foreach(), for(), PBSHighwayHandler()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, OnAddClick(), InitializeComponent(), if(), AddSetThresholdWindow(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 614 - "Entity (Community 614)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, Undock, Perpetuum.RequestHandlers, if(), CheckUndockConditionsAndThrowIfFailed(), HandleRequest(), PerpetuumException()

### Community 613 - "Entity (Community 613)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, using(), Perpetuum.RequestHandlers.TechTree, if(), HandleRequest(), foreach(), TechTreeDonate()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.25
Nodes (8): Turret.cs, Perpetuum.Zones.NpcSystem, OnUpdate(), OnUnitEffectChanged(), OnEnterZone(), AcceptVisitor(), AddLock(), OnUnitTileChanged()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, UnitVisibility(), ResetLineOfSight(), Perpetuum.Units, if(), ExpiringLosHolder(), GetLineOfSight()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Update(), TimeKeeper(), SetStart(), Reset(), Perpetuum.Timers, Start()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, TeleportWithinZone(), catch(), Factory(), DoTeleportAsync(), Perpetuum.Zones.Teleporting.Strategies, if()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, RoamingPresence(), Perpetuum.Zones.NpcSystem.Presences, OnSpawned(), Log(), IRoamingPresence, OnUpdate()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, if(), HandleRequest(), GangKick(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs

### Community 837 - "Entity (Community 837)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, Equals(), Perpetuum.Services.ExtensionService, if(), ExtensionBonus(), GetHashCode(), ToDictionary()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, RandomPassablePositionFinder(), while(), Find(), FindPositionWithinIsland(), if(), Perpetuum.Zones.Finders.PositionFinders

### Community 709 - "Entity (Community 709)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, switch(), SetTargetPosition_ConfigTarget(), CheckTargetConsistency(), ResetMyDictionary(), if(), PerpetuumException(), Log()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, PayOut(), InsurancePayOut(), InsuranceDescription, if(), ToString(), Perpetuum.Services.Insurance

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, Perpetuum.RequestHandlers.TechTree, foreach(), HandleRequest(), TechTreeResearch, using()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveTechTreeRow(), RemoveEnablerExtension(), RemoveResearchCost(), foreach(), HasDuplicatePointTypes(), if()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, for(), switch(), if(), ReadMissionInProgressByRecord(), foreach(), FindMyStructure()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, GetFinishedAndLastMissions(), if(), SelectAndStartConfigMission(), TriggeredMissionStart(), SelectAndStartRandomMission(), PerpetuumException()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, OnEnterZone(), IZoneEffectHandler, AddEffect(), RemoveEffect(), Perpetuum.Zones.Effects.ZoneEffects

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, if(), ZoneDrawBlockingByEid(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 983 - "Entity (Community 983)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, if(), ActivityTypeOption(), foreach(), ValidateStep1(), ScoringModeOption(), OnPropertyChanged()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, OnReloadClick(), InitializeComponent(), if(), PackagesView(), Perpetuum.AdminTool.Views

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, LevelTerraformingOperation(), AcceptVisitor(), if(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Missions, MissionReset()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.29
Nodes (7): Trade.cs, Perpetuum.Services.Trading, Factory(), GetItems(), SetOffer(), TransferItems(), SendFinishCommand()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, Perpetuum.Services.TechTree, TechTreeInfoService, GetPrices(), GetNodes(), GetGroupInfos()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, Perpetuum.Services.Channels.ChatCommands, TryParseAdminCommand(), CommandDelegate(), commandMethod(), IsAdminCommand(), IsAdmin()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, MarketFlush(), using(), Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, MissionFlush(), using(), HandleRequest(), Perpetuum.RequestHandlers.Missions, foreach()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, AddInvite(), RemoveInvite(), IGangInviteService, GetInvites(), Perpetuum.Groups.Gangs

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, ChannelCreateForTerminals(), Perpetuum.RequestHandlers.Channels, if(), HandleRequest(), foreach()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, ProcessNpcThreats(), Visit(), BodyPullThreatHelper(), if(), Perpetuum.Zones.NpcSystem.AI

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), using(), ZoneSetRuntimeZoneEntityName

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, PerpetuumException(), Perpetuum.RequestHandlers, ZoneGetZoneObjectDebugInfo(), HandleRequest(), if()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, InitializeComponent(), OnCancelClick(), OnAddClick(), Perpetuum.AdminTool.Views, AddNpcLootRowWindow()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, OnFirstLoaded(), Perpetuum.AdminTool.Views, if(), InitializeComponent(), AutoMarketView()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, NotifyListeners(), PublishMessage(), if(), catch(), EventListenerService(), lock()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, AddGenerator(), CompositeArtifactGenerator(), GenerateArtifacts(), foreach(), Perpetuum.Zones.Artifacts.Generators

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, WithStrategy(), CombatPrimaryLockSelectionStrategyBuilder(), Build(), CombatPrimaryLockSelectionStrategySelector()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, if(), fixed(), while(), Update(), Perpetuum.Threading

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Dispose(), if(), Perpetuum.Threading, AnonymousDisposable(), Create()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, if(), Perpetuum.Common.Loggers, PerpetuumException(), Log(), BuildCommand()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, ReadLayerAsByteArray(), Perpetuum.IO, CreatePath(), MoveLayerFile(), CreateLayerPath()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, if(), DoSpawning(), DoBeams(), CheckReinforcements(), ExpireWave(), OnSpawning()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, TryCreate(), RegisterCreator(), Perpetuum, Factory, if()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, AcceptVisitor(), ArmorHardenerModule, Perpetuum.Modules.EffectModules, if(), SetupEffect()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, PBSRenameNode, Perpetuum.RequestHandlers.Zone.PBS, using(), if(), HandleRequest()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, if(), action(), for(), using(), Perpetuum

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, HandleRequest(), ZoneDrawAllDecors, Perpetuum.RequestHandlers.Zone, foreach(), catch()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, OnApplyingEffect(), Perpetuum.Modules.EffectModules, AcceptVisitor(), OnError(), CanApplyEffect(), SetupEffect()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, HandleRequest(), AccountGet(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), if()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, if(), Perpetuum.RequestHandlers, switch(), HandleRequest(), BaseListFacilities()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.29
Nodes (7): Logger.cs, DebugInfo(), Exception(), Error(), DebugWarning(), Logger(), Perpetuum.Log

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), if(), using(), ProductionInsuranceBuy()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, using(), MissionDeliver(), if(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Intrusion, IntrusionSAPGetItemInfo

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateList(), SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateRequestHandler()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IIndustrialValueManager, Clear(), Contains(), Remove()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, if(), Perpetuum.Zones, DistanceConstants, GetEnumDictionary(), foreach()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, ReloadRegistration(), Perpetuum.Zones.PBS, CharactersRegisterHelper(), GetRegisteredCharacters(), GetMaxRegisteredCount()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, MissionTargetInProgress(), if(), AdvanceTarget_WithQuantity(), Advance_SimpleTarget(), WriteSuccessLog(), PerpetuumException()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, GetDebugInfo(), CoreFromEnergyWell(), FeedWithItems(), Perpetuum.Zones.PBS.Reactors, ToDictionary(), PBSActiveObjectAction()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, DrawEnvironmentWithMirrorAndTurns(), foreach(), using(), if(), CleanEnvironmentWithMirrorAndTurns(), CleanEnvironmentFromLayers()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, SettingsLoader(), Perpetuum.Common, if(), foreach(), LoadSettingsFromFile()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ProximityProbeRemove

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, GathererModule(), Perpetuum.Modules, OnGathererMaterial(), if(), CalculateEp()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, InitializeComponent(), OnBackClick(), while(), SeasonDetailView(), Perpetuum.AdminTool.Views

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Max(), Divide(), DivideTicks(), Average(), Perpetuum, Min()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, Perpetuum.Zones.Teleporting, VisitMobileStrongholdTeleport(), VisitMobileTeleport(), VisitTeleport(), VisitMobileWorldTeleport()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Stop(), IProcess, Perpetuum.Threading.Process, Start(), Update()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, Perpetuum.Services.Looting, GetIntrusionLootInfos(), GetNpcLootInfos(), ILootService, GetFlockLootInfos()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, Perpetuum.AdminTool.Common, if(), EnumIntConverter, ConvertBack(), Convert()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, foreach(), GetWorldTargets(), TeleportWorldTargetHelper(), Perpetuum.Zones.Teleporting, if()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, Visit(), ProfitingOwnerSelector, GetProfitingOwner(), Perpetuum.Services.MarketEngine, if()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, BeamBuilder(), WithTargetPosition(), WithDuration(), WithSourcePosition(), WithPosition(), if()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, AddProperty(), AcceptVisitor(), SetupEffect(), OnApplyingEffect(), CanApplyEffect(), Perpetuum.Modules.EffectModules

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, Perpetuum.AdminTool.Views, OnConfirmClick(), OnCancelClick(), InitializeComponent(), ConfirmSqlWindow()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, Perpetuum.Zones.NpcSystem.Reinforcements, GetActivePresence(), GetAllActivePresences(), if(), HasActivePresence(), ToString()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, UpdateHostile(), Update(), Exit(), ToRetreatCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToAggressorAI()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, AcceptVisitor(), Perpetuum.Modules, ArmorRepairModule(), ArmorRepairerBaseModule(), UpdateProperty(), AddProperty()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, The_connection_string_comes_from_perpetuum_ini(), The_database_accepts_a_connection(), Perpetuum.Tests.Integration.Infrastructure, EnvironmentDiscoveryTests, Writes_are_disabled_unless_explicitly_allowed()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, ActiveEnergyState(), foreach(), EnergyStateFactory(), if(), WarmUpEnergyState(), PBSArmorRepairerNode()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), FittingPresetSave()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, HandleRequest(), Perpetuum.RequestHandlers.Gangs, PerpetuumException(), if(), GangInvite()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, return(), GetDefinitionConfigDict(), GetDefinitionConfigUnits(), HandleRequest(), Perpetuum.RequestHandlers

### Community 945 - "Entity (Community 945)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, IncrementPlayerScore(), OnDamageTaken(), Perpetuum.Zones.Intrusion, IncrementNpcScore(), foreach(), OnTakeOver()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, CollectEnvironmentFromPosition(), IEnvironmentHandler, ListEnvironmentDescriptions(), Perpetuum.Zones.Environments, SampleEnvironment()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, Perpetuum.Modules, OnError(), ModifyValueByReactorRadiation(), OnAction(), AcceptVisitor(), AddProperty()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.29
Nodes (7): LandMine.cs, GetThis(), CheckDeploymentAndThrow(), OnDead(), UpdateVisibility(), if(), IsDetected()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, GetPresences(), AddPresence(), CreatePresence(), Perpetuum.Zones.NpcSystem.Presences, IPresenceManager

### Community 966 - "Entity (Community 966)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, WithIDGenerator(), Perpetuum.Zones.NpcSystem.Flocks, SetHomeRange(), Factory(), action(), FromDictionary()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, ExpiringPBSDockingBase(), BuildStatusMessage(), OnFirst(), SendMailStatusAsync(), if(), using()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, OnPresenceExpired(), if(), foreach(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnSpawned()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, CheckPlayersInRange(), if(), PassiveHackingSAP(), CheckInactivePlayers(), UpdatePlayerScores(), foreach()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Add(), Perpetuum.AdminTool.Editing, Clear(), ChangeQueue, AddNewEntityName()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, Perpetuum.AdminTool.Export, SaveAs(), CopyToClipboard(), ExportScriptViewModel(), if()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, SetLoots(), if(), incrementLifeSpan(), PopRelic(), SetAlive(), using()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, SetAlive(), Perpetuum.Services.Relics.Relics, ArenaRelic, if(), PopRelic()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, HandleRequest(), if(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, AccountOpenCreate()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, if(), HandleRequest(), BaseGetMyItems(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, CylinderIntersection(), for(), LineOfSight(), Perpetuum.Zones, GetAltitude(), LOSResult

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, Perpetuum.Zones.Effects, OnTick(), SetCorePerTick(), CoTEffect, if()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, PerpetuumException(), ZoneNpcFlockSet(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, for(), CreateFlockConfigurationBuilder(), DirectPresence(), _flockConfigurationBuilderFactory(), Perpetuum.Zones.NpcSystem.Presences, LoadFlocks()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, Perpetuum.RequestHandlers.Production, ProductionRemoveFacility(), using(), if(), HandleRequest()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, foreach(), Perpetuum.RequestHandlers.Zone, ZoneDrawBlockingByDefinition(), if(), HandleRequest()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, using(), PollAnswer, if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, EconomyNicFlowView(), InitializeComponent(), Perpetuum.AdminTool.Views, await(), OnFirstLoaded()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, foreach(), Refresh(), Perpetuum.AdminTool.ViewModels, SeasonStatisticsViewModel(), LoadAsync()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, Perpetuum.RequestHandlers, PerpetuumException(), LoadAccount(), SignInSteam(), if()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Initialize(), Perpetuum.Items, Activate(), ServerWideEpBooster, AddProperty()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), PerpetuumException(), ZoneItemShopList

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, Perpetuum.Accounting, GetAccessLevel(), IAccountRepository, Get(), GetBySteamId()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, where(), GetHighScores(), HighScoreService, Perpetuum.Services.HighScores, UpdateHighScore(), GetCharacterHighScores()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, return(), foreach(), if(), InsuranceBuy(), InsuraceFacility(), GetInsurancePrice()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, Update(), Subscribe(), OnSubscribe(), if(), Perpetuum.Services.Daytime, GetCurrentDayTime()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, SetFlag(), return(), Perpetuum.ExportedTypes, HasFlag(), EntityAttributeFlags()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentOpen, if(), HandleRequest(), foreach()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, GetTeleportDescriptions(), ToDictionary(), Perpetuum.Zones.Teleporting, if(), AcceptVisitor()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, foreach(), Perpetuum.Groups.Gangs, Stop(), OnGangDisbanded(), RemoveInvite(), GetInvites()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), GetArtifactLoots(), IArtifactReader, GetArtifactInfo()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Perpetuum.Groups.Gangs, if(), Update(), ForceRemove(), GangInviteInfo()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, Perpetuum.RequestHandlers.Production, if(), HandleRequest(), using(), ProductionLineSetRounds()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, UpdateAggro(), SpreadAggro(), NpcReinforcementSpawner(), if(), CleanupAllAttackers(), foreach()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, The_insurance_prices_columns_have_the_types_the_code_reads_them_as(), The_insurance_price_recalculation_procedure_exists(), Perpetuum.Tests.Integration.Data, The_insurance_prices_query_runs_and_returns_the_expected_columns(), InsuranceQueryTests

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Intrusion, IntrusionSetDefenseThreshold, using()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Of(), OfNullableLong(), Perpetuum.AdminTool.Editing, OfNullableInt(), Identifier()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, AcceptVisitor(), ModifyCycleTime(), Perpetuum.Zones.Scanning.Ammos, IntrusionScannerAmmo(), if()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, for(), ZoneRestoreOriginalGamma, Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, foreach(), PerpetuumException(), NotImplementedException(), if(), GangRepository(), InsertMember()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, InitializeMaterialLists(), OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons, OnTargetDefinitionIdChanged(), OnSelectedEquipmentSetChanged(), OnActivityTypeChanged()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, HandleRequest(), FieldTerminalInfo, if(), Perpetuum.RequestHandlers.Zone, PerpetuumException()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, ToDictionary(), Perpetuum.Services.ProductionEngine, Init(), for(), Factory(), WriteToSql()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, Perpetuum.Services.ProductionEngine.ResearchKits, IsMatchingWithItem(), RandomResearchKit(), GetCalibrationDefaults(), if()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcDeleteSafeSpawnPoint, HandleRequest(), SendSafeSpawnPoints()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), AddSafeSpawnPoint(), NpcPlaceSafeSpawnPoint

### Community 907 - "Entity (Community 907)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, catch(), RebuildPickItems(), RefreshFilter(), if(), OnPropertyChanged(), foreach()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, if(), AccountUnban(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), PerpetuumException()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, PerpetuumException(), Pack(), ItemPacker, Perpetuum.Items, if(), foreach()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, Perpetuum.EntityFramework, EntityDefaultOptions(), Position(), return(), ToGenxyString()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, Perpetuum.Reactive, _onCompleted(), _onNext(), AnonymousObserver(), _onError()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, if(), using(), HandleRequest(), RemoveAmmo(), Perpetuum.RequestHandlers

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, IsPassable(), IsBlocked(), if(), for(), ClearPlantBlocking(), DamageToPlantOnArea()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, if(), AppSettingsStore, Save(), Perpetuum.AdminTool.Settings, Load()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, GetHighScores(), IHighScoreService, GetCharacterHighScores(), Perpetuum.Services.HighScores, UpdateHighScore()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, Perpetuum.Zones, ZoneStorage, GetNameByZoneId(), return(), Get()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, GetSetIdsForDefinition(), GetThresholds(), Perpetuum.Robots.EquipmentSets, Init(), IEquipmentSetRepository

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Build(), WithStrategy(), IndustrialPrimaryLockSelectionStrategyBuilder()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, ToBytes(), Message(), Parse(), Perpetuum, ToString()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, Perpetuum.RequestHandlers.Characters, CharacterCheckNick(), HandleRequest(), catch(), if()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, Perpetuum.AdminTool.Packages, OnPropertyChanged(), OnSeasonCountChanged(), OnNameChanged(), OnItemCountChanged()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, Create(), IndustrialPrimaryLockSelectionStrategySelector(), IndustrialPrimaryLockSelectionStrategyBuilder(), TryUseStrategy()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Perpetuum.Data, Prepare(), _onCommit(), Rollback(), Commit(), InDoubt()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, HandleRequest(), CreateCharacterWizardData(), Perpetuum.RequestHandlers.Characters, LoadCwData(), CharacterWizardData()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, SetParameter(), if(), Execute(), ExecuteHelper(), DbQuery(), foreach()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetPlayer(), Perpetuum.Zones, GetPlayerOrThrow(), ToPlayerOrGetOwnerPlayer(), SendMessageToPlayers(), GetCharacters()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, TryUseStrategy(), Create(), CombatPrimaryLockSelectionStrategyBuilder(), CombatPrimaryLockSelectionStrategySelector()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, return(), GetHashCode(), FromDelta(), IsBetween(), Perpetuum, ToString()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, Perpetuum.Tests.Integration.Infrastructure, InvalidOperationException(), OpenConnection(), DatabaseFixture(), if()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.29
Nodes (7): StaleOnlineFlagCensusTests.cs, Perpetuum.Tests.Unit, A_flag_whose_account_has_no_session_is_counted_as_orphaned(), The_census_takes_a_reading_as_soon_as_it_starts(), Two_flags_on_one_account_with_no_session_are_both_counted(), The_census_reports_every_cycle_so_a_quiet_server_is_told_apart_from_a_dead_census(), Nothing_is_orphaned_while_every_flag_has_a_session_behind_it()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, BuildCommand(), Perpetuum.Groups.Corporations, values(), if(), CorporationTransactionLogger

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter, using(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, Enter(), Update(), ToGuardCombatDroneAI(), ToAttackCombatDroneAI(), ToRetreatCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, Perpetuum.RequestHandlers.AdminTools, AccountBan(), PerpetuumException(), HandleRequest(), if()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, AccountDelete(), if(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), PerpetuumException()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, ITradeService, AddTrade(), ClearTrade(), GetTrade(), Perpetuum.Services.Trading

### Community 953 - "Entity (Community 953)"
Cohesion: 0.29
Nodes (7): IState.cs, Perpetuum.StateMachines, _onUpdate(), _onEnter(), IState, Create(), _onExit()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, catch(), foreach(), ReloadAsync(), PresenceFlocksViewModel(), Perpetuum.AdminTool.ViewModels

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, if(), HandleRequest(), SparkTeleportDelete(), using(), Perpetuum.RequestHandlers.Sparks

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, Perpetuum.RequestHandlers.Production, if(), HandleRequest(), foreach(), ProductionInProgressCorporation()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, AddMany(), AddWithStack(), Perpetuum.Services.Looting, if(), foreach()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, ToDictionary(), CorporationDocumentConfig(), DeleteAllRegistered(), CorporationDocument(), foreach(), if()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), AttributeFlagsPickerWindow(), OnOkClick()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, LayerFileIO(), if(), while(), foreach(), CreateTerrainDataFilename(), for()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, if(), Perpetuum.RequestHandlers, PBSSetReimburseInfo, using(), HandleRequest()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, ToHomeAI(), FillModuleActivators(), Enter(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), Update()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Update(), ToHunterSelfDestructAI(), ToHunterPatrolAI(), ToHunterRetreatAI()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, values(), ZoneArtifactRepository(), Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact(), InsertArtifact()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, OnRemoved(), Perpetuum.Zones.Effects, OnTick(), if(), InvulnerableEffect

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Clear(), IThreatManager, Perpetuum.Zones.NpcSystem.ThreatManaging, Remove(), Contains()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, if(), IsArmed(), Detonate(), Arm(), Perpetuum.Zones.Effects

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, foreach(), SelectMany(), if(), ToDictionary(), Perpetuum.Zones.Teleporting

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, CorporationInviteReply(), if(), Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, GetAll(), Insert(), Perpetuum.Zones.Teleporting, UpdateActive(), ITeleportDescriptionRepository

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, SendSafeSpawnPoints(), using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcSetSafeSpawnPoint

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, if(), EconomyInsuranceView(), Perpetuum.AdminTool.Views, OnLoaded(), InitializeComponent()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Perpetuum.Items, Visit(), Repair(), ItemRepairer, foreach()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, HandleRequest(), ZoneForceDeconstruct, using(), if(), Perpetuum.RequestHandlers.Zone

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), AddTemplateRelationRowWindow(), InitializeComponent(), OnCancelClick()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, GetUnlockedNodes(), CachedTechTreeService(), AddInfoToDictionary(), Perpetuum.Services.TechTree, NodeUnlocked()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, SetSparkState(), SparkHelper(), UnlockSpark(), if(), CreateSparksListMessage(), CreateUnlockedSparkFromRecord()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, if(), using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarPayRent

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, HandleRequest(), using(), ZoneSetLayerWithBitMap(), Perpetuum.RequestHandlers.Zone, if()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetStandingLimit, HandleRequest(), if()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, SendDrawFunctionFinished(), PlaceOneType(), GenerateRandomPointsOnly(), foreach(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, LongIDGenerator(), CreateLongIDGenerator(), CreateIntIDGenerator(), IntIDGenerator(), Perpetuum.IDGenerators

### Community 991 - "Entity (Community 991)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, ModifyRespawnMultiplier(), if(), Log(), NormalFlock(), RespawnAllDeadNpcs(), CreateMemberInZone()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, GetKioskInfo(), if(), AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures, Kiosk()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Markets, MarketGetDefinitionAveragePrice(), if()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, OnAddClick(), InitializeComponent(), AddKeyWindow(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, foreach(), MarketGetInfo, Perpetuum.RequestHandlers.Markets, HandleRequest(), catch()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, TerrainDegradeOperation(), Perpetuum.Zones.Terrains.Terraforming, DoTerraform(), AcceptVisitor(), Prepare()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, CorporationDropRoles, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, if()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): HunterRemoteControllerModule.cs, HunterRemoteControllerModule.cs, AddProperty(), Perpetuum.Modules, CreateAndConfigureRcu(), HunterRemoteControllerModule(), SetupEffect()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.29
Nodes (7): Module.cs, OnUpdateProperty(), Module(), ApplyRobotPropertyModifiers(), AddProperty(), if(), foreach()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, OnAction(), NeuralyzerModule(), foreach(), if(), Perpetuum.Modules

### Community 840 - "Entity (Community 840)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetTerritoryVisibility, if()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, HandleRequest(), using(), CharacterDelete(), Perpetuum.RequestHandlers.Characters, if()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostResearchLab, OutpostMill, OutpostRepair, OutpostRefinery, OutpostPrototyper, Perpetuum.Services.ProductionEngine

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, Perpetuum.Modules.Weapons, FirearmWeaponModule(), GetDamageBuilder(), CheckAccuracy(), AddProperty()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, Perpetuum.Items, GetDefaultPrice(), LoadPrices(), GetAveragePrice(), Factory(), GetAverageWorldPriceByComponents()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, OnAction(), ConsumeAmmo(), CoreBoosterModule(), if(), Perpetuum.Modules

### Community 939 - "Entity (Community 939)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, RobotTemplateSlotViewModel(), while(), PopulateModulePicks(), OnModuleDefinitionChanged(), CategoryFlagsMask(), Perpetuum.AdminTool.ViewModels

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, Perpetuum.Services.TechTree, GetUnlockedNodes(), AddInfoToDictionary(), ITechTreeService, NodeUnlocked()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, AcceptVisitor(), ProximityProbe, OnUnitsFound(), UpdatePlayerVisibility(), Perpetuum.Zones.ProximityProbes, GetNoticedUnits()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, NpcBossInfoBuilder(), CreateBossInfoFromDB(), Perpetuum.Zones.NpcSystem, if(), GetBossInfoByFlockID()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, if(), AccountConfirmEmail(), HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetSourceZone(), SetTargetTeleport(), SetTargetZone(), SetType(), TeleportDescriptionBuilder(), SetSourceTeleport()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral(), Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), foreach()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, IsVisible(), Perpetuum.Services.MarketEngine, InsertAveragePrice(), CreateCollector(), GetBaseEid(), GetAveragePriceByMarket()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, ForceDockAdmin(), ForceDock, Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, Log(), ColoredConsoleLogger(), Perpetuum.Log.Loggers, lock(), switch()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, ArtifactLootItems(), if(), GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot, TrainingArtifactLootGenerator()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, MissionResolveInfo, if(), FromRecord(), InsertToDb(), Perpetuum.Services.MissionEngine.Missions

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, ShieldHardenerModule(), Perpetuum.Modules.EffectModules, UpdateAllProperties(), GetProperties(), CreateEffect()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Get(), CharacterFittingPresetRepository(), Perpetuum.Robots.Fitting, GetAll(), Insert()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, GetConstructionAmmoLootOnDead(), Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct(), GetByTargetDefinition(), ComputeAmountOnDead(), ComputeAmountOnDeconstruct()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, OnFilterChanged(), if(), MatchesFilter(), CategoryFlagsPickerViewModel(), Perpetuum.AdminTool.ViewModels

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, PerpetuumException(), Perpetuum.RequestHandlers, ItemShopList(), if(), HandleRequest()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, FindUnsupportedKeywords(), catch(), if(), Perpetuum.Data, foreach()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationHangarSetAccess, HandleRequest(), using()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, MissionStart(), if(), using(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, UpdateGlobalPurchaseCount(), if(), CheckStanding(), GetAll(), PerpetuumException(), ItemShop()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, Perpetuum.Services.Looting, GetInfos(), CompositeLootGenerator(), Generate(), foreach()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, Perpetuum.RequestHandlers.Extensions, if(), using(), HandleRequest(), ExtensionBuyEpBoost()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): StaleOnlineFlagsTests.cs, StaleOnlineFlagsTests.cs, Clearing_stale_flags_only_matches_rows_that_are_actually_set(), Clearing_stale_flags_says_nothing_when_none_were_set(), Clearing_stale_flags_reports_how_many_it_cleared(), Perpetuum.Tests.Unit, StaleOnlineFlagsTests()

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCreateClick(), NewEntityWindow(), InitializeComponent(), OnCancelClick()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, using(), Perpetuum.RequestHandlers.Production, ProductionLineStart(), HandleRequest(), if()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, using(), ProximityProbeRegisterSet(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, using(), NpcAddSafeSpawnPoint, HandleRequest(), AddSafeSpawnPoint(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 975 - "Entity (Community 975)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, cast(), Delete(), if(), GetAllByPresence(), GetAll(), FlockConfigurationRepository()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, foreach(), if(), GetInvite(), Perpetuum.Groups.Gangs, RemoveInvitesByGang()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Remove(), AddOrRefreshExisting(), Perpetuum.Zones.NpcSystem.ThreatManaging, AwardPseudoThreats(), if(), Update()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, Perpetuum.Zones, Update(), while(), EnqueueHarvestLog(), Factory(), HarvestLogEntry

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, ISparkTeleportRepository, GetAllByDockingBase(), GetAllByCharacter(), Perpetuum.Services.Sparks.Teleports, GetCommon()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, CreateBeam(), if(), catch(), LargeHarvesterModule(), DoHarvesting(), Perpetuum.Modules

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, CharacterRename(), if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Characters

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, NewTemplateWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick(), OnCreateClick()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, ChannelManager(), if(), LeaveChannel(), DiscordIntegrationMessage(), foreach(), UpdateChannel()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, while(), Perpetuum.Zones.Terrains.Materials.Minerals, CompareTo(), VisitOreLayer(), VisitGravelLayer(), VisitLiquidLayer()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, HandleRequest(), foreach(), if(), Perpetuum.RequestHandlers.Characters, CharacterGetProfiles()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, using(), FittingPresetDelete, Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), HandleRequest()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, foreach(), RandomFlockSelector(), Perpetuum.Zones.NpcSystem.Presences, if(), SelectRandomFlockByPresence()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, CreateDeployableItem(), FieldContainerCapsule(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, AcceptVisitor(), if(), TerrainLock(), Perpetuum.Zones.Locking.Locks, Equals()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, if(), using(), SocialBlockFriend, Perpetuum.RequestHandlers.Socials, HandleRequest()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, foreach(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneCleanBlockingByDefinition()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange(), CheckActiveModules(), CheckContainerType(), CheckCombatState(), CheckPvpState()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, Perpetuum.Collections, CopyTo(), ContainsKey(), Clear(), Contains(), TryGetValue()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, AddProperty(), AcceptVisitor(), Perpetuum.Modules, OnError(), OnAction(), ModifyValueByReactorRadiation()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, HandleRequest(), ZoneDecorSet, PerpetuumException(), if(), Perpetuum.RequestHandlers.Zone

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, if(), OnStateChanged(), HostStateService, Perpetuum.Host, catch()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, Delete(), DefaultZoneUnitRepository(), Insert(), Update()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), if(), DefaultZoneUnitReader(), foreach()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TakeTransportAssignment(), TransportAssignmentTake

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, Perpetuum.Accounting.Characters, if(), foreach(), GetCharacterIDs(), ToCharacter()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, TranslationRow, OnPropertyChanged(), if(), Perpetuum.AdminTool.Translations, HasValue()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, OnCloseClick(), OnReloadClick(), Perpetuum.AdminTool.Views, InitializeComponent(), PresenceFlocksWindow()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, HandleRequest(), catch(), foreach(), Perpetuum.RequestHandlers.Zone, ZoneDrawDecorEnvByDef

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, if(), Perpetuum.Services.RiftSystem, OnRiftRemovedFromZone(), RiftSpawnPositionFinder(), while(), Update()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, PwdBox_PasswordChanged(), Perpetuum.AdminTool.Views, LoginWindow(), InitializeComponent(), if()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, switch(), return(), Perpetuum.RequestHandlers, GetMyKillReports, HandleRequest()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, TimerList, Update(), foreach(), Add(), Perpetuum.Timers

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Update(), Delete(), Insert(), Perpetuum.Zones.ZoneEntityRepositories, IZoneUnitRepository

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): SessionDiagnostics.cs, SessionDiagnostics.cs, DescribeCensus(), Seconds(), DescribeStaleLogin(), Perpetuum.Services.Sessions, DescribeClosing()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, CalculateBufferOffset(), return(), ExecuteTerraforming(), FillBufferWithCurrentAltitude(), if(), DisplaySlopesFromBuffer()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateDelete(), using()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), KioskInfo, PerpetuumException()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Standings, ForceFactionStandings()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, if(), Activate(), Perpetuum.Items, PerpetuumException(), RespecToken

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, Check(), if(), Perpetuum, Argument(), PerpetuumException()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, StealthModule(), AddProperty(), CalculateCorePerTick(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Convert(), InsertToDb(), GetAllByCharacter(), Perpetuum.Groups.Corporations.Applications, Converter, DeleteFromDb()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, GoodiePack, ToDictionary(), if(), Perpetuum.Services.Relay, for()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, using(), switch(), TryGetRobotFromZone(), HandleRequest(), foreach(), Perpetuum.RequestHandlers

### Community 927 - "Entity (Community 927)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackersRepository, SapAttackers(), CreateSapAttackersSpawn(), CreateFromRecord(), Perpetuum.Zones.NpcSystem.SapAttackers

### Community 932 - "Entity (Community 932)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, GetAllPublicDockingBases(), UnitHelper(), DockingBaseHelper(), CreateUnit(), if(), return()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, Heuristic(), Calculate(), _calculator(), Perpetuum.PathFinders, HeuristicCalculator()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, PerpetuumException(), CorporationSearch

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, Perpetuum.Zones.NpcSystem, SetActivePresence(), IsActivePresence(), INpcPresence, DeactivatePresence()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, MiningLogEntry, Factory(), Update(), EnqueueMiningLog(), while(), Perpetuum.Zones

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, OnPropertyChanged(), catch(), LoadAsync(), NewSeason(), NavigateToSeason(), ShowPackagesPanel()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, SocialDeleteFriend, HandleRequest(), if(), Perpetuum.RequestHandlers.Socials, using()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, AddProperty(), GangModule(), SetupEffect(), Perpetuum.Modules

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, PerpetuumException(), Perpetuum.Items.Helpers, if(), LoadItemOrThrow(), LoadItem()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, ApplyMiningAmountModifier(), Perpetuum.Modules, TryGetMiningAmmoModifier(), AddProperty(), CalculateValue()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, ProductionResearch(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, ZoneSampleEnvironment, Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, IsGroundTypeFilled(), HandleRequest(), PickRandom(), ZoneFillGroundTypeRandom, Perpetuum.RequestHandlers.Zone

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, ZoneCopyGroundType(), Perpetuum.RequestHandlers, HandleRequest(), for()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, HandleRequest(), ZoneSampleDecorEnvironment, Perpetuum.RequestHandlers.Zone, using()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationMyStandings(), HandleRequest()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, InitializeComponent(), ExportScriptWindow(), Perpetuum.AdminTool.Views, OnCloseClick()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.33
Nodes (6): LoggersModule.cs, Perpetuum.Bootstrapper.Modules, LoggerCache(), Load(), ChannelLogger(), LoggersModule

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, IBlobHandler, ApplyBlobPenalty(), UpdateBlob(), Perpetuum.Zones.Blobs

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Artifact(), TrainingZoneArtifactReader, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, TransportAssignmentDeliver, Perpetuum.RequestHandlers.TransportAssignments, using(), HandleRequest()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, HandleRequest(), TransportAssignmentCancel, using(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, using(), TransportAssignmentSubmit, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, TransactionLogEventBuilder(), Builder(), TransactionLogEvent, Perpetuum.Common.Loggers.Transaction

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, foreach(), Perpetuum, IsNullOrEmpty(), if()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, Perpetuum.Containers, return(), GetContainersWithItems(), Container, GetOrThrow()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, Perpetuum.AdminTool.Templates, LoadAllAsync(), RobotTemplateRelationRepository(), while()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDrawDecorEnvironment

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, Perpetuum.RequestHandlers.Mails, if(), MailUsedFolders, HandleRequest()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, using(), MailDeleteFolder, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, Perpetuum.RequestHandlers.Mails, MailMoveToFolder, HandleRequest(), using()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, GangInfo()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, using(), IntrusionUpgradeFacility

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, HandleRequest(), using(), CorporationHangarSetName, Perpetuum.RequestHandlers.Corporations

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, CorporationHangarLogSet, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): PlantRuleTests.cs, PlantRuleTests.cs, PlantRule_Devrinol_ConcreteLayer_Has50kEffectiveHealth(), PlantRule_Health_ClampedToByteRange(), PlantRuleTests, Perpetuum.Tests.Unit

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, if(), HandleRequest(), Perpetuum.RequestHandlers, ZoneSOS()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, Perpetuum.RequestHandlers.Extensions, using(), ExtensionReset, HandleRequest()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), ZoneDecorLock

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, if(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetAvatar

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, if(), DirectionalScannerAmmo, AcceptVisitor()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, IArtifactLoot, Perpetuum.Zones.Artifacts, GetLootItemBuilder(), ArtifactLoot()

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, Perpetuum.Zones.Training, TrainingKillSwitch, if(), UseItem()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, Init(), AddToDictionary(), OnSave(), OnConnectionCreated(), Perpetuum.Zones.PBS.ProductionNodes

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, Shutdown(), Perpetuum.AdminTool, if(), OnStartup()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, CheckDockedState(), switch(), IContainerAccessChecker, Create(), Perpetuum.Containers

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, if(), Perpetuum.Bootstrapper.Modules, Load(), RelicsModule

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, using(), ChannelCreate()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Perpetuum.RequestHandlers, Ping, if(), HandleRequest()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, lock(), Log(), Clear(), Perpetuum.Tests.Fakes

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, RecordingLoggerTests(), Perpetuum.Tests.Unit, Info_is_recorded(), Exception_is_recorded_as_an_exception_event()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLootItems(), RelicLootGenerator(), RelicLoot(), GetLootItemBuilder(), if()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, GetValueByPlantType(), CalculateValue(), ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties, switch()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationForceInfo

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Perpetuum.Units, foreach(), Build(), UnitPropertiesUpdatePacketBuilder()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete(), Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Perpetuum.Zones.Scanning.Scanners, Factory(), OnMineralScanned(), Scanner()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, SaveToDb(), return(), foreach(), PBSEnergyWell(), if()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, if(), CharacterTransferCredit, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationCeoTakeOverStatus()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, HandleRequest(), foreach(), CorporationCreate(), Perpetuum.RequestHandlers.Corporations

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Enter(), ToEscortCombatDroneAI(), Update(), ToRetreatCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, AddProperty(), Perpetuum.Zones.RemoteControl, RemoteControlledUnit, Initialize()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, catch(), Perpetuum.Zones.Effects.ZoneEffects, CreateZoneEffectFromRecord(), GetStaticZoneEffects()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, GetStandingForDefaultAlliances(), SendStandingToDefaultAlliances(), GetStandingForDefaultCorporations(), GetStanding(), Perpetuum.Services.Standing

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, return(), Perpetuum.Data, while(), ToEnumerable()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, ZoneDrawBeam, Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, EnableSelfTeleport()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, Perpetuum.RequestHandlers, HandleRequest(), foreach(), EpForActivityDailyLog

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, return(), ToString(), GetBlockingHeight(), CheckConsistency(), PlantRule()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, GetByPresence(), Perpetuum.Zones.NpcSystem.Presences, Init(), RandomFlockReader

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.33
Nodes (6): Wallet.cs, OnCommited(), Perpetuum.Wallets, GetBalance(), ToString(), Wallet()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.33
Nodes (6): FakeAccountRepository.cs, FakeAccountRepository(), Insert(), Perpetuum.Tests.Fakes.Sessions, Update(), GetBySteamId()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.33
Nodes (6): Behavior.cs, Create(), AggressiveBehavior(), switch(), RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, Perpetuum.Tests.Infrastructure, lock(), Install(), if()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, Perpetuum.Zones.NpcSystem.AI, Exit(), ReturnToHomePosition(), ToAggressorAI(), Update()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToDictionary(), ToString(), Artifact(), Perpetuum.Zones.Artifacts

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, WriteLog(), if(), ContainerLogger(), AddLogEntry(), foreach()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, SlopeLayer(), CheckSlope(), for(), UpdateSlope(), UpdateSlopeByArea()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, using(), Init(), RecalculatePricesAndRenewOrders(), catch(), if()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Perpetuum.Units, ITaggable, GetTagger(), Tag()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, if(), Start(), Update(), AddInvite(), GangInviteService()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, OnPresenceExpired(), InterzoneRoamingPresence(), OnFlockRemoved(), InterzonePresence(), if()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, CanApplyEffect(), OnStateChanged(), AcceptVisitor(), OnAction(), Perpetuum.Modules.EffectModules

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, SentryTurretIdleAI(), if(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Generate(), NullLootGenerator, GetInfos(), Perpetuum.Services.Looting

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, PBSActiveObject(), Perpetuum.Zones.PBS, PBSActiveObjectAction(), OnUpdate(), LazyInitCycleTime()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, ToDictionary(), DefinitionConfig(), if(), Perpetuum.EntityFramework

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, Perpetuum.AdminTool.Loot, while(), NpcLootRepository(), LoadAllAsync()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Visit(), ItemUnpacker, Perpetuum.Items, Unpack()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, WeatherMonitor(), WeatherEventListener(), Perpetuum.Services.Weather, _onNext()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, PBSFacilityUpgradeNode(), if(), ActiveEnergyState(), EnergyStateFactory(), WarmUpenergyState()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, SpawnRift(), PvpRiftSpawnPositionFinder(), RiftManager(), FindSpawnPosition(), PveRiftSpawnPositionFinder()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, CreateFromRecord(), if(), NotImplementedException(), SparkTeleportRepository(), PerpetuumException()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, using(), OnAction(), Perpetuum.Modules.Terraforming, ConsumeAmmo(), CreateBeam()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, if(), RandomCalibrationProgram(), foreach(), SetComponents(), CollectComponentsFromMission()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Perpetuum.Units, Build(), WreckBeamBuilder(), GetWreckBeamType()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, switch(), Factory(), HandleCorporationCommand(), GetOrAddCorporation(), Perpetuum.Groups.Corporations

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, DamageProcessor(), lock(), ProcessDamage(), if(), OnRequipUnit()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Perpetuum.Robots.Fitting, Delete(), if(), Insert(), Update()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, Init(), CachedRobotTemplateReader(), Perpetuum.Items.Templates, GetAll()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, Perpetuum.RequestHandlers.Production, ProductionLineCalibrate(), HandleRequest(), using()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, ProductionInProgressHandler(), if(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, using(), Perpetuum.RequestHandlers.Production, ProductionRepair(), HandleRequest()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, CalibrationProgramCapsule(), CalibrationCapsuleRecord(), Activate(), Perpetuum.Items

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), RedeemableItemList()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, ScanItems(), HandleOffensivePVPCheck(), ItemScannerModule(), BuildScanResultPacket(), Perpetuum.Zones.Scanning.Modules

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, OnInsertToDb(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, CheckTargetForForgeAndThrowIfFailed(), GetDynamicTemplateDefinition(), IsDefinitionDynamic()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcMessage(), GetPlayerKiller(), GetMessage()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Perpetuum.Zones.Terrains, Generate(), IsPassable(), Build(), while()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, GetPlayer(), IZoneManager, TryGetPlayer(), Perpetuum.Zones, ZoneManager

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, ZoneExtensions, Perpetuum.Zones, foreach(), FindContainer(), FindContainerOrThrow()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, HandleRequest(), Perpetuum.RequestHandlers, AddNews, using()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, foreach(), PopulatePicks(), LoadFromGenxy(), if(), RebuildSlots()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, HandleRequest(), ChannelLeave(), Perpetuum.RequestHandlers.Channels, if()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, HandleRequest(), CharacterSetNote, if(), Perpetuum.RequestHandlers.Characters

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, using(), ProductionUnrepairItem, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, Perpetuum.RequestHandlers, using(), RequestInfiniteBox, HandleRequest()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, Perpetuum.RequestHandlers, HandleRequest(), RedeemableItemActivate(), using()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, TrashItems(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), TransferData()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, foreach(), for(), while(), Perpetuum.Collections.Spatial, Query()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, ProductionRefine(), Perpetuum.RequestHandlers.Production, using(), HandleRequest()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, using(), CorporationVoteStart, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, ConnectionSettings, Perpetuum.AdminTool.Settings, BuildConnectionString(), if()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, using(), MineralScanResultUploadFromItem, Perpetuum.RequestHandlers, HandleRequest()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, GetNodes(), GetGroupInfos(), CachedTechTreeInfoService(), Perpetuum.Services.TechTree

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, FiniteStateMachine, ChangeState(), Perpetuum.StateMachines, Update()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI, TurretAI(), Enter(), ToActiveAI()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, PriceCalculator(), Visit(), foreach(), if(), ItemPriceHelper()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, if(), SendReimburseInfo(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Missions, MissionAbort()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, ProductionCancel(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, using(), MarketTaxChange, Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, HandleRequest(), Perpetuum.RequestHandlers, MineralScanResultCreateItem, using()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, if(), ValidateMissionObjectLocations(), foreach()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetConnectionWeight

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), PBSSetBaseDeconstruct, HandleRequest()

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, if(), ArtifactScannerAmmo()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, Update(), Perpetuum.Zones.PBS, if(), PBSObjectSaver()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, DecreaseMedicineAmount(), if(), return(), WallHealerDeployer(), InitMedicine()

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, Perpetuum.RequestHandlers.Zone, ZoneMakeGotoXY(), foreach(), HandleRequest()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, Perpetuum.RequestHandlers.Zone, using(), ZoneNpcFlockDelete(), HandleRequest()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, ZoneItemShopBuy, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, TechTreeGetLogs, if()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, HandleRequest(), using(), ZoneUploadScanResult(), Perpetuum.RequestHandlers.Zone

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSNodeInfo, HandleRequest(), if()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Perpetuum.Zones.Movements, Start(), Update(), NullMovement

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, foreach(), GenerateTerritoryDictionary(), PBSGetTerritories

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, UpdateControlInfoWithinRange(), using(), if(), for(), ProcessCircleHardEdge()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Clear(), IBeamService, Add(), Perpetuum.Zones.Beams

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, CreateFromDictionary(), OnValidate(), OnBuild(), ToDictionary(), Perpetuum.Items.Templates

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, WithDefinition(), With(), Build(), SetID(), FlockConfigurationBuilder()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, Dispose(), PlayerMoveChecker(), if(), catch(), PlayerMoveCheckQueue()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, BuildCommand(), CharacterTransactionLogger, if()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, TryGetGameTimeMessage(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, GetEffect(), TryGetWeatherMessage()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateConfigMissionOptions(), GenerateRandomMissionOptions(), GetFinishedAndLastMissions(), GetOptionsByRequest()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, ConfigOnlyAllowAdmins(), IRelayStateService, Perpetuum.Services.Relay, SendStateToClient()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, using(), Perpetuum.RequestHandlers.Standings, HandleRequest(), ForceStanding()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, foreach(), StrongholdTeleportTargetHelper(), GetStrongholdTargets(), Perpetuum.Zones.Teleporting

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, TrainingRewardBuilder(), Perpetuum.Zones.Training.Reward, Build(), if()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingRewardRepository(), GetAllRewards(), TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, ProductionHistory, Perpetuum.RequestHandlers.Production, HandleRequest(), if()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, using(), Perpetuum.RequestHandlers.Production, ProductionReprocess(), HandleRequest()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, ProductionPrototypeStart(), HandleRequest(), using(), Perpetuum.RequestHandlers.Production

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionTargetProduction(), Visit_MissionStructureTarget(), Visit_MissionTarget(), Visit_RandomMissionTarget(), Visit_MissionTargetRunsOnZone()

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, AddEffectModifier(), IsRelated(), Perpetuum.Modules.ModuleProperties, CalculateValue(), foreach()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty(), Perpetuum.Zones.Locking.UnitProperties, if(), CalculateValue()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, GetEnumerator(), Contains(), Perpetuum.Collections, LazyLookup()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, CalculateGridSize(), Perpetuum.Collections.Spatial, Grid, Size()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, RobotSetup(), Perpetuum.Robots, foreach(), if()

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToSimpleDictionary(), ToDetailedDictionary(), MassMail, Perpetuum.Services.Mail

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, Kill(), IndustrialTurret(), if(), EjectCargo(), IsHostile()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, AcceptVisitor(), if(), Perpetuum.Zones.Scanning.Ammos, TileScannerAmmo()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, OnError(), Perpetuum.Modules, OnAction(), AcceptVisitor(), AddProperty()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, AlarmSwitch(), RegisteredPlayer(), if(), foreach(), OnPeriodOver()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, Perpetuum.Services.ProductionEngine, Init(), ProductionDecalibration(), ProductionComponent(), ItemResearchLevelFilter()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, Perpetuum.Services.TechTree, GetNodes(), GetGroupInfos(), ITechTreeInfoService

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, ApplyFieldEffect(), GetTargetsByPosition(), if(), AddProperty(), FieldReactorStabilizerEffectGenerator()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, LoadAutoMarketRowsAsync(), var(), while(), LoadCategoryRowsAsync(), Perpetuum.AdminTool.Economy

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, Create(), Modify(), ItemPropertyModifier(), switch(), if()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, Perpetuum.Zones.Teleporting.Strategies, ITeleportStrategyFactories, ITeleportStrategy, DoTeleport()

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, GangCreate(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, using()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, GetAggregateFields(), HandleRequest(), LoadAggregateInfos(), Perpetuum.RequestHandlers

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, Perpetuum.RequestHandlers.Intrusion, if(), GetIntrusionMySitesLog, HandleRequest()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, LimitedBoxContainer, AcceptVisitor(), if(), Perpetuum.Containers

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, LoadExtensionCategories(), ExtensionCategoryList()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, HandleRequest(), MissionAdminTake(), Perpetuum.RequestHandlers.Missions, using()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, if(), MissionGetOptions(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, Perpetuum.RequestHandlers.Mails, using(), MassMailSend, HandleRequest()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Format(), _formater(), Perpetuum.Log.Formatters, DelegateLogEventFormatter()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), UpdateNews

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, if(), using(), Init(), Dispose(), EPBonusEventService()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, CorporationSetColor, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationVoteDelete

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, using(), RobotTemplateBuild(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, Perpetuum.RequestHandlers, SelectActiveRobot(), using(), HandleRequest()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, foreach(), using(), Perpetuum.RequestHandlers, HandleRequest(), while()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, HandleRequest(), BaseGetInfo(), Perpetuum.RequestHandlers, if()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, Perpetuum.RequestHandlers.Characters, CharacterIsOnline(), if(), HandleRequest()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.PBS, PBSFeedableInfo

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, if(), Perpetuum.Deployers, PerpetuumException(), CreateDeployableItem(), CanDeploy()

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, return(), if(), foreach(), HasAccess(), CheckAllowedTypesForAddAndThrowIfFailed()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Perpetuum.EntityFramework, EntityFactory(), Create(), if()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, GetAllBySparkID(), foreach(), Perpetuum.Services.Sparks, SparkExtensionsReader

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, if(), UnlockedSpark(), ToDictionary(), Perpetuum.Services.Sparks

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, CorporationPayOut, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, using(), CorporationTransfer, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, YellowPagesSubmit(), Perpetuum.RequestHandlers.Corporations.YellowPages, if(), HandleRequest()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.33
Nodes (6): Observer.cs, Subscribe(), Perpetuum.Reactive, OnError(), Observer, Dispose()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, HandleRequest(), using(), RequestStarterRobot, Perpetuum.RequestHandlers

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, Perpetuum.RequestHandlers, HandleRequest(), SetRobotTint, using()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, Perpetuum.RequestHandlers.Trades, TradeRetractOffer(), lock(), HandleRequest()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, if(), GetLootItems(), foreach(), PrintDebug(), IsInAssignment()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Convert(), Perpetuum.Converters, _converter(), DelegateConverter()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Threat(), Perpetuum.Zones.NpcSystem.ThreatManaging, Multiply(), ToString()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), ZoneNpcFlockSetParameter

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, CorporationRename(), Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, using(), ExtensionFreeLockedEp(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, ProductionCPRGForge(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, GetBeamByDefinition(), GetBeamDelay(), Perpetuum.Zones.Beams, if()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceConfigurationReader, GetAll(), Get()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, ProductionLineDelete(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, Perpetuum.RequestHandlers.Zone, if(), GetRifts, HandleRequest()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, HandleRequest(), if(), ProductionInsuranceDelete(), Perpetuum.RequestHandlers.Production

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, ItemInfo(), ToItem(), Perpetuum.Zones.Terrains.Materials, MaterialInfo

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, if(), IsValidPosition(), Perpetuum.Zones.Terrains, for()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, Perpetuum.RequestHandlers.Characters, CharacterNickHistory, HandleRequest(), foreach()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, Perpetuum.RequestHandlers.Characters, if(), CharacterSearch, HandleRequest()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, Activate(), AcceptVisitor(), GetTeleportDescriptions(), ToDictionary(), Perpetuum.Zones.Teleporting

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, return(), Update(), if(), foreach()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, Perpetuum.RequestHandlers.Mails, using(), HandleRequest(), MassMailOpen

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, using(), Perpetuum.RequestHandlers.Markets, MarketInsertStats, HandleRequest()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, UseItemVisitor(), Visit(), Perpetuum.RequestHandlers.Zone, if()

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, Perpetuum.RequestHandlers.Zone, ZoneClearLayer, switch(), HandleRequest()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionEnabler(), foreach()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, CompareTo(), Perpetuum.Zones.NpcSystem.AI, Node(), GetHashCode()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, PerpetuumException(), if(), GenxyException(), switch(), CanUse()

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, HandleRequest(), Perpetuum.RequestHandlers, ChangeModule(), using()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, Perpetuum.RequestHandlers, using(), BaseSelect, HandleRequest()

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, ExtensionTest(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, using()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), FittingPresetList

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, TryGetPropertyModifier(), IPropertyModifierCollection, Perpetuum.Items, GetPropertyModifier()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, RefreshAsync(), Translate(), AutoMarketStatisticsViewModel(), Perpetuum.AdminTool.ViewModels, CanRefresh()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, using(), SignOut, Perpetuum.RequestHandlers, HandleRequest()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), ProximityProbeSetName()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, if(), EffectPacketBuilder(), Perpetuum.Zones.Effects, Build()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, GetRandomPos(), CheckResult(), Perpetuum.Zones.Finders.PositionFinders, FindClosestWalkable(), Find()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, foreach(), Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionAdminListAll()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, if(), MissionResolveTest()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, Update(), GiveExtensionPointsService, Perpetuum.Services.ExtensionService, DoGiveExtensionPointsToAccounts(), WasExtensionPointsCheckToday()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.33
Nodes (6): Zone.cs, UpdateUnits(), foreach(), MeasureUpdate(), UpdateSessions(), if()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, WriteLogToDb(), TryInvokeCommand(), AdminCommandRouter(), ParseAdminCommand(), if()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RobotTemplatesModule, CachedRobotTemplateReader()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, Perpetuum.RequestHandlers.Mails, using(), HandleRequest(), MailDelete

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, using(), Perpetuum.RequestHandlers.Mails, MassMailDelete, HandleRequest()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), using(), MailOpen

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, HandleRequest(), ProductionSpawnCPRG, Perpetuum.RequestHandlers.Production, using()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Perpetuum.Zones.Gates, GateDeployer(), Deploy(), CheckBlockingAndThrow()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector, SelectSpawnPosition(), Perpetuum.Units.DockingBases, Visit()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, RandomWalkableOnCircle(), CheckResult(), GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Get(), GetAll(), Perpetuum.Robots.Fitting, CorporationFittingPresetRepository()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, GetCredit(), SetCredit(), CharacterCreditService, Perpetuum.Accounting.Characters

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, toDictionary(), Perpetuum.Services.Mail, TrackedMail, if()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, IsAllNotIdle(), FindNextRoamingPosition(), RunTask(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, Update()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Ground(), Point(), Perpetuum, GetCenter(), GetRandomPosition()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, LoadAsync(), for(), IN(), Perpetuum.AdminTool.NewItem, LoadCloneExtendedAsync()

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, foreach(), TryAdd(), OnPropertyChanged(), catch(), if()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, Perpetuum.Services.Social, GetCharacterSocial(), if(), SocialService

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, Create(), DefaultSystemContainer, return(), Perpetuum.Containers.SystemContainers

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationBulletinModerate(), HandleRequest()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), if(), CharacterSettingsGet

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), ExtensionFreeAllLockedEpByCommand()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition, Perpetuum.RequestHandlers.Zone, HandleRequest(), foreach()

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, OnPBSStartFacility(), catch(), using(), Perpetuum.Services.ProductionEngine.Facilities, OnPBSStopFacility()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, CorporationHangarListAll(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), foreach()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, RealMaxSlotsPerCharacter(), Reprocessor(), ReprocessQuery(), if(), CollectReprocessSession()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), NpcListSafeSpawnPoint

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, HandleRequest(), MarketStateRequestHandler(), GetMarketState(), Perpetuum.RequestHandlers.Markets

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, NpcEgg, Initialize(), Perpetuum.Zones.NpcSystem, OnSummonSuccess()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, GetThis(), if(), GetVisibleUnits(), CreateInfoDictionaryForProximityProbe(), UpdateVisibility()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, GetValue(), GetAltitude(), return(), IAltitudeLayer, Perpetuum.Zones.Terrains

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, DiscordIntegrationHandler(), Perpetuum.Services.EventServices.EventProcessors, if(), HandleMessage()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToString(), ExtensionInfo(), ToDictionary(), Perpetuum.Services.ExtensionService

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, if(), OnDead(), AppendTopScoresToPacket(), GetWinnerCorporationEid(), DestructionSAP()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, Perpetuum.Zones.NpcSystem.Reinforcements, INpcReinforcementsRepository, CreateNpcBossAddSpawn(), CreateOreNPCSpawn()

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, DeliverMissionByRequest(), PerpetuumException(), DeliverSingleMission(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateDeliveryHelpers()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, GrowingNPCBasePresence(), InitStateMachine(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, WithinRangeOfNPCBase()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, CharacterList(), Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationVoteSetTopic, using()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactRepository, InsertArtifact(), DeleteArtifact()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, CreateTargetItem(), RemoveFromContainer(), ToDictionary(), CheckGlobalLimit(), Perpetuum.Services.ItemShop

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, if(), IsPassed(), Perpetuum.Timers, GlobalTimer()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, ToInactiveAI(), InactiveAI(), Enter(), Perpetuum.Zones.NpcSystem.AI

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Update(), ToHunterRetreatAI(), ToHunterPatrolAI()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, ToDictionary(), ToString(), Perpetuum.Zones.Intrusion, StabilityBonusThreshold()

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountCreate(), if()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, ZoneHealAllWalls, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, Perpetuum.RequestHandlers, PollGet, if(), HandleRequest()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadAggregateFieldsAsync(), LoadMembersAsync(), Perpetuum.AdminTool.EquipmentSets, LoadAllSetsAsync(), LoadThresholdsAsync()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, HandleRequest(), CorporationDocumentCreate, Perpetuum.RequestHandlers.Corporations, if()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationDocumentTransfer, HandleRequest()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, if(), HandleRequest(), CorporationGetDelegates, Perpetuum.RequestHandlers.Corporations

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Build(), ErrorPacketBuilder(), Perpetuum.Players, Packet()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, return(), TryGetValidPosition(), ValidateMessage(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, ExtensionHistory(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), GetExtensionHistory()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, using(), IntrusionSAPSubmitItem

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, using(), JumpAnywhere(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, using(), MissionSpotUpdate, HandleRequest()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Open(), LootInfo(), Gift(), Perpetuum.Items

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, VolunteerCEOProcessor(), Perpetuum.Groups.Corporations, foreach(), Update()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnUpdating(), OnAreaUpdated(), for(), Layer(), OnUpdated()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), GetNews

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), GetZoneConfigDictionary(), GetZoneInfo()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo, HandleRequest(), if(), Perpetuum.RequestHandlers.Intrusion

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, using(), GoodiePackRedeem(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, DecorHandler(), SetDecor(), catch(), return(), if()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, HandleRequest(), ZoneKillNPlants, Perpetuum.RequestHandlers.Zone, if()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetReinforceOffset, using()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, using(), TransportAssignmentRetrieve, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, if(), PBSConnection(), GetHashCode(), AddWeight(), WriteLog()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, if(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), AffectOutpostStability()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, Perpetuum.AdminTool.AutoMarket, OnCreateSellOrdersChanged(), OnCreateBuybackOrdersChanged(), OnAmountChanged()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ToDictionary(), Perpetuum.Accounting, Account, ForceConfirmEmail()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarFolderSectionCreate()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, LoadByPresenceAsync(), FlockLoad, FlockSummary, LoadAllAsync(), Perpetuum.AdminTool.Npc

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, AddSetMemberViewModel(), OnFilterTextChanged(), MatchesFilter(), Perpetuum.AdminTool.ViewModels, foreach()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationDeleteMyApplication

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, HandleRequest(), CorporationDocumentDelete, Perpetuum.RequestHandlers.Corporations, if()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI(), Enter(), Update(), ToGatheringIndustrialDroneAI()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, IArtifactRepository, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, ArtifactRefresher, Update(), Perpetuum.Services, DoRefresh()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, RecordActivity(), OnCharacterLogin(), ISeasonService, Perpetuum.Services.Seasons

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.33
Nodes (6): Channel.cs, GetMember(), if(), Channel(), SendToOne(), SendToAll()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, if(), foreach(), CanRefresh(), ApplyFilter(), OnOrderTypeFilterChanged()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, new(), using(), AutoMarketRepository(), if(), while()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, Perpetuum, DateTimeOffset(), HandleRemovedCacheItem(), foreach(), Clear()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, MineralLayerVisitor, Perpetuum.Zones.Terrains.Materials.Minerals, VisitGravelLayer(), LayerVisitor, VisitLiquidLayer()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, builder(), AnonymousBuilder(), Build(), Perpetuum.Builders

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, Perpetuum.RequestHandlers.Zone, ZoneClearWalls, HandleRequest(), if()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, HandleRequest(), Perpetuum.Host.Requests, RequestHandlerProfiler(), IRequestHandler

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, HandleRequest(), MarketCleanUp(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, INotifyLayerUpdated, Perpetuum.Zones.Terrains, LayerAreaUpdated(), LayerUpdated()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, ITerrain, Perpetuum.Zones.Terrains, GetMaterialLayer(), GetLayerByType()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, Update(), PseudoThreat(), RefreshThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarLogClear

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, if(), OneTileScannerAmmo

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, randomQuantity(), Perpetuum.Items, ToDictionary(), ToString(), GetHashCode()

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, DetectionModule(), SetupEffect(), Perpetuum.Modules.EffectModules, AddProperty()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Perpetuum.Threading.Process, if(), catch(), Start(), Stop()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, LogExceptions(), if(), catch(), Perpetuum

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, if(), StopProcess(), catch(), foreach(), ProcessManager()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.33
Nodes (6): StackTo.cs, foreach(), catch(), Perpetuum.RequestHandlers, StackTo, HandleRequest()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentGiveUp

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, FindNextRoamingPosition(), FindSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, IRoamingPathFinder

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, ToRetreatCombatDroneAI(), Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToEscortCombatDroneAI(), Enter()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Validate(), ToDictionary(), Create(), Build(), Perpetuum.Items.Templates

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, Perpetuum.Groups.Corporations, VolunteerCEO, ToString(), ToDictionary()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.33
Nodes (6): SessionID.cs, int(), ToString(), Perpetuum.Services.Sessions, if(), GetHashCode()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, HandleRequest(), CorporationDeleteApplication, if(), Perpetuum.RequestHandlers.Corporations

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, GetTeleportDescriptions(), Activate(), Perpetuum.Zones.Teleporting, AcceptVisitor(), ToDictionary()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, RobotEmpty

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, using(), HandleRequest(), EquipAmmo(), Perpetuum.RequestHandlers

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Update(), if(), Perpetuum.Services.Relay, ServerInfoService()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader, Init(), Perpetuum.Items, GetByDefinition()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, StandingList(), Perpetuum.RequestHandlers.Standings, if(), HandleRequest()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, Dock, Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetAllRaceExtensions(), GetCharacterDefaultExtensions(), GetEnablerExtensions(), ExtensionReader(), if()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, Perpetuum.Deployers, AreaBombDeployer(), CanDeploy(), if()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, FriendInfo(), ToDictionary(), ToString(), Perpetuum.Services.Social

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, DrillerModule(), CheckEnablerEffect(), DoExtractMinerals(), if(), foreach()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, Create(), AdminCommandData, CommandArgs(), Perpetuum.Services.Channels.ChatCommands

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), MissionStartFromZone()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, PBSSetEffect, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, using(), PBSBreakConnection, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), ZoneDisplayMissionRandomPoints(), foreach()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, Perpetuum.Log.Loggers, CompositeLogger(), foreach(), Log()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, SetCredit(), ICharacterCreditService, Perpetuum.Accounting.Characters, GetCredit()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, GiftOpen(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, if(), CorporationBulletinEntryDelete(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, SetKeepAlive(), catch(), Perpetuum.Network, fixed()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, CustomRiftConfig(), if(), Destination(), CustomRiftConfigReader(), GetById()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, WriteHexInteger(), WriteChar(), if(), GenxyWriter(), for()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionScaleComponentsAmount(), using()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, Perpetuum.Log.Loggers, Log(), _logger(), DelegateLogger()

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Get(), ICharacterExtensions, Perpetuum.Services.ExtensionService, Remove()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, MissionArtifactGenerator(), GenerateArtifacts(), if()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, LoadMaterials(), MaterialHelper(), Perpetuum.Zones.Terrains.Materials, GetMaterialInfo()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, return(), Perpetuum, GetHashCode(), ToString(), FromLength()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, ToString(), PresenceConfiguration(), DirectPresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, GetArtifacts(), AddReader(), CompositeArtifactReader(), Perpetuum.Zones.Artifacts.Repositories

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, MarketAveragePriceEntry(), if(), LoadAveragePrice(), Perpetuum.Services.MarketEngine

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, HandleRequest(), SendRobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateList()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, Perpetuum.RequestHandlers.Intrusion, using(), IntrusionSiteSetEffectBonus, HandleRequest()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, ToEnumerable(), return(), for(), if(), GetNames()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, AddProperty(), if(), ApplyFieldEffect(), GetTargetsByPosition(), FieldEccmEffectGenerator()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSFeedItemsHander

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, Perpetuum.Zones.Terrains, CopyAreaToByteArray(), IUpdateableLayer, CopyFromStreamToArea()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, Visit(), if(), OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, Perpetuum.RequestHandlers, SendReimburseInfo(), PBSGetReimburseInfo, HandleRequest()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, RemoveMissionStructure, using()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.MissionRequests, MissionSpotPlace

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, HandleRequest(), Perpetuum.RequestHandlers, ItemCountOnZone(), if()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange(), CheckCombatState(), CheckPvpState(), CheckContainerType()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, foreach(), AddPresence(), PresenceManager(), if(), CreatePresence()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Update(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI(), ToEscortIndustrialDroneAI()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, ToEscortIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update(), ToRetreatIndustrialDroneAI()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, Perpetuum.RequestHandlers, HandleRequest(), StackSelection, using()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, ConvertBack(), LongToForegroundConverter, Perpetuum.AdminTool.Common, Convert()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, Perpetuum.AdminTool.Common, ConvertBack(), InverseBoolConverter, Convert()

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, Perpetuum.Units.UnitProperties, CalculateValue(), CalculateArmorByPercentage(), OnPropertyChanging()

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Terrain, GetLayerByType(), Perpetuum.Zones.Terrains, GetMaterialLayer()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, IRandomFlockReader, GetByPresence()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, HandleRequest(), CorporationBulletinEntry(), Perpetuum.RequestHandlers.Corporations

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationApply()

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, if(), catch(), TryAdd(), OnPropertyChanged()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, PbsModule

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, MissionsModule

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, Perpetuum.Services.Daytime, IGameTimeService, GetCurrentDayTime()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, ProxyBuilder(), Build(), Perpetuum.Builders

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, Convert(), IConverter

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, IBuilder, Perpetuum.Builders, Build()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, MailNewCount, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, Perpetuum.RequestHandlers.Mails, MailSend, HandleRequest()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, ItemCount(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), ReloadStandingForCharacter()

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, Perpetuum.Units, UnitOptionalProperty(), PropertyOnPropertyChanged()

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, HandleRequest(), CharacterClearHomeBase, Perpetuum.RequestHandlers.Characters

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Build(), Create(), Perpetuum.Zones.Scanning.Results, foreach()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CreateNewCharacter(), _characterFactory()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, ArmorMaxProperty(), OnAfterPropertyChanging(), Perpetuum.Units.UnitProperties

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, ArtifactLootItems(), GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot, foreach()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Log(), ILogger, Perpetuum.Log

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), MissionArtifactReader()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, foreach(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), GetNonPersistentArtifactIds()

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, Perpetuum.Zones.Locking.Locks, TerrainLockParametersPacketBuilder(), Build()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, PerpetuumException(), if(), GetAll(), VolunteerCEORepository()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, ComputeDeleteChanges(), StringEqualsNullSafe(), ComputeChanges(), Perpetuum.AdminTool.Editing

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneServerMessage

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, AcceptVisitor(), Perpetuum.Modules.EffectModules, if(), SetupEffect()

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, using(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.TechTree

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, switch(), HandleRequest(), SocialFriendRequest, Perpetuum.RequestHandlers.Socials

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, AddProperty(), ExplosionRadiusProperty(), if(), MissileWeaponModule()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, GeoScannerAmmo(), AddProperty(), CalculateValue()

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, ChannelRemoveBan(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelSetTopic()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, SaveMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, _dispose(), AnonymousDisposable(), Perpetuum.Threading

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitUnitLock(), VisitLock(), Perpetuum.Zones.Locking, BuildPacket()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, ICombatLogSaver, Perpetuum.Zones.CombatLogs, Save()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), if()

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, if(), GetExpiredVolunteers(), SendVolunteerStatusToMembers(), VolunteerCEOService()

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, Perpetuum.Data, if(), catch(), OnCommited()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, ZoneGetPlantsMode, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, if(), foreach(), Perpetuum.Data

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, SetupEffect(), if(), OnApplyingEffect(), EffectModule()

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, if(), Clear(), Perpetuum.EntityFramework, OnPropertyChanging()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, HandleRequest(), ZoneGetBuildings, Perpetuum.RequestHandlers.Zone

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, Perpetuum.Items.Templates, OnBuild(), foreach(), if()

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, for(), return(), Perpetuum

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, PseudoThreatManager(), CleanExpiredThreats(), lock(), foreach()

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, FreshNewsCount, HandleRequest(), Perpetuum.RequestHandlers

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.40
Nodes (5): Creature.cs, SelectOptimalLockIndustrialTargetFor(), OnUnitTileChanged(), UpdateVisibility(), if()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, AttackHostile(), WriteLog(), ToInactiveAI(), Exit()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, Perpetuum.AdminTool.Views, OnAddItemClick(), AutoMarketTradeListView()

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentRent

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, Perpetuum.Zones.NpcSystem.Flocks, ISmartCreatureGroup, AddDebugInfoToDictionary()

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, Perpetuum.Services.Sessions, DeselectCharacter(), HasFreeSlot()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Perpetuum.Host.Requests, ZoneRequest(), Request

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, GetGangMembersByGangId(), Perpetuum.Zones, GetAlliedTurretsByPlayers(), foreach()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, Perpetuum.Services.Standing, StandingLogEntry, ToDictionary()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Stop(), Perpetuum.Host, Update(), if()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, IZoneUnitReader, GetAll(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, GetEnums, Perpetuum.RequestHandlers, HandleRequest()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, Perpetuum.Services.ProductionEngine, ItemResearchLevel, ToDictionary()

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), BaseGetOwnershipInfo

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionGetPauseTime, HandleRequest()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetStabilityBonusThresholds

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), IntrusionsModule

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, ISessionManager, Perpetuum.Services.Sessions, Get(), Contains()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, ToSql(), Perpetuum.AdminTool.Editing, RawSqlChange()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, AddRobotTemplateMergeAsync(), foreach(), if(), AddChassisBonusAsync()

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, MiningLogHandler(), if(), foreach(), WriteMiningLogToSql()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, GetEpForNpc(), if(), Perpetuum.Zones.NpcSystem

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, OreLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, GetPrimaryLockedTileOrThrow(), if(), TryGetPlayer(), GetPlayerByCharacterId()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, CharacterGetZoneInfo, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, foreach(), ContainsZone(), if(), GetZone()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetNote

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, SendOnlineStateToFriends(), Perpetuum.Services.Social, FilterWhoBlockedMe()

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach(), GetJoinChannelData()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, HandleRequest(), CharacterSettingsSet, Perpetuum.RequestHandlers.Characters

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, using(), Post(), Perpetuum.Network

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, CalculateValue(), RemoteCommandTranslatorRetreatProperty(), Perpetuum.Modules.ModuleProperties

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DisplaySpots(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawResultOnBitmap()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorHarvestingAmountProperty(), CalculateValue()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, ICoreRecharger, RechargeCore(), Perpetuum.Units

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, foreach(), GetEnumerator(), if(), NotOfTypeHolder()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, GetMessage(), Perpetuum.Services.EventServices.EventMessages, EventMessageSimple()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, HandleRequest(), MarketCreateGammaPlasmaOrders(), Perpetuum.RequestHandlers.Markets

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningAmmoModifier(), MiningCycleTimeModifierProperty(), MiningAmmo(), if()

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Perpetuum.Zones.Terrains, Update(), Stop(), Factory()

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, LiquidLayer(), AcceptVisitor()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, CorporationCharacterInvite(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, HandleRequest(), ChannelGetMutedCharacters, Perpetuum.RequestHandlers.Channels

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, HandleRequest(), CorporationHangarListOnBase, Perpetuum.RequestHandlers.Corporations

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, ChannelJoin(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, EconomyMoneySupplyViewModel(), RefreshAsync(), CanRefresh(), Perpetuum.AdminTool.ViewModels

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, Perpetuum.RequestHandlers.Gangs, using(), PerpetuumException(), HandleRequest()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, ToDictionary(), MarketTaxChangeLogEvent(), Perpetuum.Services.MarketEngine

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Dispose(), BufferedLogger(), Perpetuum.Log.Loggers, Log()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, Perpetuum.RequestHandlers.Production, GetResearchLevels(), HandleRequest()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, DeleteById(), Perpetuum.Robots.Fitting, IFittingPresetRepository

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, ProductionFacilityOnOff(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, AddIndustrialValue(), return(), CompareTo()

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, LongIDGenerator, Perpetuum.IDGenerators, GetNextID()

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarRentPrice

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, CorporationListApplications, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionStabilityLog()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, HandleRequest(), GetIntrusionLog(), Perpetuum.RequestHandlers.Intrusion

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockNew()

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneNpcFlockKill

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, Perpetuum.Units, if(), TagHelper

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, Perpetuum.RequestHandlers, LoadAccount(), SignInRequestHandler(), HandleRequest()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, FieldStealthEffectGeneratorDeployer(), CreateDeployableItem()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, Perpetuum.RequestHandlers.Zone, UseItem, HandleRequest()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, if(), DrawAllTargetsOnZone(), foreach(), DrawEntriesOnBitmap()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, HandleRequest(), TriggerMissionStructure, Perpetuum.RequestHandlers.Zone

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), AutoActivatedTypesModule

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, ZoneEnvironmentHandler(), if(), for(), CollectEnvironmentFromPosition()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, Perpetuum.Zones.Environments, ToDictionary(), EntityEnvironmentDescription

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, LoadEnvironmentSql(), Perpetuum.Zones.Environments, ConvertTilesToList(), EntityEnvironmentDescription()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, HandleRequest(), CorporationBulletinStart(), Perpetuum.RequestHandlers.Corporations

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelMyList()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, IsMember(), if(), Perpetuum.Groups.Gangs

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, HandleRequest(), CorporationDocumentConfig(), Perpetuum.RequestHandlers.Corporations

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), SystemInfo

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, GetCommandByText(), Perpetuum, Commands()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Perpetuum.Collections.Spatial, ToString(), Cell()

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, GetEnumerator(), LazyDictionary(), Remove(), Add()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, if(), OnRepair(), OnAction(), switch()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, IProductionDataAccess, GetDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, ChannelGlobalMute, HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterForceDisconnect()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, ISocialService, GetCharacterSocial(), Perpetuum.Services.Social

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, Perpetuum.Units.UnitProperties, DetectionStrengthProperty(), CalculateValue()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, AccountGetTransactionHistory(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, ChannelSetPassword(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, AccountList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, CharacterCorporationHistory, Perpetuum.RequestHandlers, HandleRequest()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, if(), DoSummon(), PBSEgg(), SetStartCore()

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, ZoneCreateIsland, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, OnIsLoadingChanged(), OnPropertyChanged(), foreach(), TotalOut()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateGarder, HandleRequest()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, Perpetuum.Items, CalculateValue(), InfoProperty()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, Perpetuum.Services.ExtensionService, ExtensionPoints, GetNominalExtensionPoints()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Start(), Perpetuum.Zones.Movements, Update(), foreach()

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelGetBannedMembers()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionFacilityDescription()

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, Perpetuum.RequestHandlers, TeleportList(), HandleRequest()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, CalculateValue(), Perpetuum.Zones.Locking.UnitProperties, MaxTargetingRangeProperty()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, if(), OnUpdating(), for(), Perpetuum.Zones.Terrains

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, StripPartRefKeys(), Perpetuum.AdminTool.NewRobot, Build(), RawSqlChange()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetAll()

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, Perpetuum.RequestHandlers.Extensions, ExtensionGetAvailablePoints(), HandleRequest()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, foreach(), catch(), OnIsLoadingChanged(), if()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, Perpetuum.RequestHandlers.Extensions, Extension(), using(), HandleRequest()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, GetCallStack(), if(), Perpetuum

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, ToDictionary(), SparkTeleport, Perpetuum.Services.Sparks.Teleports

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, Perpetuum.RequestHandlers.Mails, MailList, HandleRequest()

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Activate(), Perpetuum.Items, EPBoost

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, Perpetuum.RequestHandlers, HandleRequest(), ServerShutDownCancel()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, HandleRequest(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, using()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, Perpetuum.RequestHandlers.Zone, ZoneSwitchDegrade, HandleRequest()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, Perpetuum.RequestHandlers, LoadAccount(), SignIn()

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, Perpetuum.RequestHandlers.Markets, MarketItemList(), HandleRequest()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketSetState()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, ITrainingRewardRepository, Perpetuum.Zones.Training.Reward, GetAllRewards()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), CheckTradersAndThrowIfFailed()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, Perpetuum.RequestHandlers.Trades, TradeCancel(), HandleRequest()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, LoadPackageItemsAsync(), LoadAllPackagesAsync(), LoadSeasonUsageAsync(), Perpetuum.AdminTool.Packages

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, if(), Perpetuum.Modules, CreateAndConfigureRcu(), SetupEffect()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, Perpetuum.AdminTool.Packages, if(), OnSelectedPickItemChanged()

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, EffectInfo(), ToDictionary(), Perpetuum.Zones.Effects

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationData(), LoadFromClone(), Perpetuum.AdminTool.NewRobot

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, GetModifiers(), if(), Perpetuum.Modules, Init()

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, AddProperty(), AcceptVisitor(), Perpetuum.Modules, OnAction()

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, Perpetuum.AdminTool.NewItem, public(), CloneExtendedData

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, CorporationApplication(), GetAllByCorporation(), ConvertTo(), ToDictionary()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ToDictionary(), ProductionItemInfo(), Perpetuum.Services.ProductionEngine

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Perpetuum.Services.ProductionEngine, Factory(), if(), Collect()

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, CountPlants(), foreach()

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.40
Nodes (5): Behavior.cs, RemoteControlledDroneBehavior(), NeutralBehavior(), Behavior(), PassiveBehavior()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, Perpetuum.AdminTool.Editing, ToSql(), IPendingChange

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, ToString(), FlockConfiguration()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, Perpetuum.Log.Loggers, Log(), ConsoleLogger()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ProductionRefreshInfo, ToString(), Perpetuum.Services.ProductionEngine

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, Perpetuum.AdminTool.Data, catch(), return()

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, GenerateHeat(), using(), OnGathererMaterial(), foreach()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.40
Nodes (5): IntRange.cs, if(), GetHashCode(), return(), Perpetuum

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, NewsCategory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, CombatLogHelper(), Perpetuum.Zones.CombatLogs, GetUnitInfo()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, BuildCommand(), EpForActivityLogger, Perpetuum.Accounting

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, Perpetuum.RequestHandlers.Standings, GetStandingForDefaultAlliances(), HandleRequest()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ZoneRequestHandlersModule

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Perpetuum.Bootstrapper.Modules, Load(), SeasonModule

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, Perpetuum.RequestHandlers, MtProductPriceList(), HandleRequest()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, Perpetuum.Zones.PBS, OnAction(), ConsumeAmmo(), if()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, for(), OnProcessOutputPacketData(), OnProcessReceivedRawData(), Perpetuum.Network

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, ChannelKick(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelListAll()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, ProductionReprocessQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, RelayClose(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, Perpetuum.RequestHandlers.Production, ProductionResearchQuery(), HandleRequest()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, ProductionSpawnComponents(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, RelayOpen(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, PBSEventArgs(), NodeAttackedEventArgs(), Perpetuum.Zones.PBS

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, if(), NormalRoamingPathFinder(), Node(), return()

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, catch(), Node(), if(), FreeRoamingPathFinder()

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NotImplementedException(), NpcReinforcements(), for(), GetNextPresence()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder(), Build(), Perpetuum.Units

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, Perpetuum.RequestHandlers.TechTree, HandleRequest(), SendInfoToCorporation()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, TechTreeInfo()

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, Perpetuum.RequestHandlers.Standings, StandingHistory(), HandleRequest()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, Perpetuum.RequestHandlers.Mails, MassMailNewCount, HandleRequest()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.40
Nodes (5): Hostile.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, AddThreat(), CompareTo(), return()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Perpetuum.Log.Formatters, Format(), switch(), DefaultLogEventFormatter

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, Perpetuum, while(), if()

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionPublicLog

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, IFlockConfigurationRepository, Perpetuum.Zones.NpcSystem.Flocks, GetAllByPresence()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLineQuery(), HandleRequest()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, ProductionComponentsList(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationVoteList

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Update(), GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks, IsPresenceInSpawningState()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationRoleHistory()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, HandleRequest(), CorporationTransactionHistory, Perpetuum.RequestHandlers.Corporations

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationMemberRoleHistory(), HandleRequest()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, GetName(), ToMaterialType(), Perpetuum.Zones.Terrains.Materials

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, _onSubscribe(), AnonymousObservable(), Perpetuum.Reactive

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.40
Nodes (5): Observer.cs, Create(), OnCompleted(), OnNext(), OnDispose()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, Perpetuum, foreach(), if()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, Perpetuum.AdminTool.Editing, ChangeApplier(), ExecuteAsync()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, CorporationLogHistory, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, Perpetuum.RequestHandlers.Corporations, CorporationListMyApplications, HandleRequest()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, CalculateValue(), RemoteCommandTranslatorMiningAmountProperty(), Perpetuum.Modules.ModuleProperties

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, Perpetuum.Services.HighScores, ToDictionary(), HighScore()

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, DeclareIdVar(), Perpetuum.AdminTool.Export, IfNotExistsInsert()

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogList

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Beam.cs, if(), CreateBeams(), CreateDebugBeam(), CreateBeam()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, Perpetuum.Host.Requests, IZoneRequest, IRequest

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, InformAffectedCharacters(), if(), GiveExtensionPointsToAccounts(), foreach()

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, ServerInfoSet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, Perpetuum.RequestHandlers.AdminTools, CharactersOnline(), HandleRequest()

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, ServerInfoGet(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, foreach(), GetDecalibration(), if(), ProductionDataAccess()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, CategoryFlagsNode, Perpetuum.AdminTool.Entities, ParentOf(), ContainsOrEquals()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, ProductionDecalibration(), DistortionMultiplier(), Perpetuum.Services.ProductionEngine

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.40
Nodes (5): FakeSessionManager.cs, Perpetuum.Tests.Fakes.Sessions, Contains(), Add(), Get()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, ItemDeployerHelper(), Perpetuum.Deployers, GetDeployerItemDefinition()

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, CreateMessageToClient()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, SocialGetMyList

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, EpForActivityLogEvent(), Perpetuum.Accounting, ToDictionary()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, ILogEventFormatter, Perpetuum.Log, Format()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, foreach(), GetCalibrationDefault(), GetResearchLevel(), if()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, while(), if(), Perpetuum.AdminTool.Entities, BuildRoots()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, ExtensionLearntList, Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionPrerequireList()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, Perpetuum.Zones.ProximityProbes, ProximityProbeDeployer(), CreateDeployableItem()

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, foreach(), WriteHarvestLogToSql(), HarvestLogHandler(), if()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, if(), CombatDrone(), IsHostile(), IsCommandBotPrimaryLock()

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, DoStrictDefinitionFlocks(), CreateAndAddFlock(), if(), DoSelectNpcsFromPool()

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, switch(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), foreach()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.PBS, PBSDeployer()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, Perpetuum.Zones.PBS, IPBSEventHandler, HandlePBSEvent()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, ToDictionary(), SafeSpawnPoint, Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, ProductionRefineQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Perpetuum.Robots.EquipmentSets, GetThresholds(), Init(), GetSetIdsForDefinition()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, IEquipmentSetBonusCalculator, Compute()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, Perpetuum.RequestHandlers.Production, ProductionRepairQuery(), HandleRequest()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionGetPointParameters()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterForceDeselect()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneSelfDestruct()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneDebugLOS

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException(), using()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCleanObstacleBlocking

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, TransportAssignmentLog, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, if(), GetWithItems(), ContainerHelper(), GetFromStructure()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, ZoneSetPlantsMode, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterGetMyProfile

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, ISparkExtensionsReader, Perpetuum.Services.Sparks, GetAllBySparkID()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinDetails()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, CorporationCancelLeave(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationInfoFlushCache

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationNameHistory

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, NewItemRepository(), if(), while(), using()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, Create()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, QuadTreeItem(), Perpetuum.Collections.Spatial, Remove()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionCPRGInfo()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, AnonymousEnlistmentNotification(), Create(), _onCompleted(), _onRollback()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, MissionGetSupply, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, if(), for(), DrawRamp(), foreach()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, GetDistances, HandleRequest()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, HandleRequest(), Perpetuum.RequestHandlers, GetCommands

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, CorporationInfo, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, using(), Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest()

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, WriteRobotPrices(), Perpetuum.Services.MarketEngine, IMarketRobotPriceWriter

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, ChannelBan(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, ProductionForceEnd(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Upsert(), IDiscordPinStateRepository, Perpetuum.Services.EventServices

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), AutoMarketRawMaterialsView()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, ItemTradeInfoBuilder, ToDictionary(), Perpetuum.Services.Trading, GetTradeInfo()

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, HandleRequest(), Perpetuum.RequestHandlers, GetMyHighScores()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, IRiftManager, Perpetuum.Services.RiftSystem, Update()

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, HandleRequest(), MassMailList, Perpetuum.RequestHandlers.Mails

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, Perpetuum.Services.MissionEngine.MissionTargets, MissionEventInfo(), IsDefinitionMatching()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, Perpetuum.RequestHandlers, AllianceGetMyInfo, HandleRequest()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, HandleRequest(), ProductionPrototypeQuery(), Perpetuum.RequestHandlers.Production

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, NullArtifactGenerator, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, GetAccountsWithCharacters(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), ChangeSessionPassword()

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, Generate(), IMineralNodeGenerator

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, HandleRequest(), DecorCategoryList, Perpetuum.RequestHandlers

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesDelete()

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, ProductionServerInfo(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionLineList()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, HandleRequest(), CorporationDocumentList, Perpetuum.RequestHandlers.Corporations

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, HandleRequest(), CharacterRemoveFromCache, Perpetuum.RequestHandlers.Characters

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Reset(), Perpetuum.Timers, Update(), if()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, CharacterListNpcDeath, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, Perpetuum.RequestHandlers.Characters, CharacterSetBlockTrades, HandleRequest()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, GameTimeObserver(), Perpetuum.Services.Daytime, OnNext()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, RequestHandlersModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, Perpetuum.Groups.Corporations, ToDictionary(), CorporationAlias()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, ContainerAccessChecker(), CheckAccess(), Visit(), if()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneEnvironmentDescriptionList

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, ToBytes(), IMessage

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, Perpetuum.Selectors, ModuloBasedSelector(), GetNext()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, HandleRequest(), Perpetuum.RequestHandlers, GetHighScores()

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, HandleRequest(), MissionReloadCache(), Perpetuum.RequestHandlers.Missions

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, CharacterSetCredit, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.40
Nodes (5): Chat.cs, if(), HandleRequest(), Perpetuum.RequestHandlers, catch()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, CharacterTransactionHistory, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, CharacterSetMoodMessage, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, InitSelector(), SentryTurretCombatAI(), Perpetuum.Zones.NpcSystem.AI

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, ICorePumpHandler, TransferToConnections(), Perpetuum.Zones.PBS, AddToDictionary()

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, CreateDeployableItem(), FieldReactorStabilizerEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, PunchBag, ToDictionary(), Perpetuum.Zones.PunchBags

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, UseItem(), IUsableItem, Perpetuum.Zones

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, Perpetuum.Zones.Intrusion, ToString(), SAPInfo()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SendProgressToPlayer(), if(), SiegeItem(), SpecimenProcessingSAP()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, AlarmStart, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, HandleRequest(), MarketGlobalAveragePrices(), Perpetuum.RequestHandlers.Markets

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, using(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Markets

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetMyItems()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, Perpetuum.IDGenerators, GetNextID(), IntIDGenerator()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorArmorMaxProperty()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, CalculateValue(), Perpetuum.Items.Ammos, AmmoProperty()

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, if(), GetSuppliedItem(), foreach(), ItemSupply()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, Perpetuum.Services.TechTree, ToDictionary(), Points()

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, PBSGetLog, Perpetuum.RequestHandlers, HandleRequest()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, SendMail(), SendWelcomeMail(), MailEventReport(), if()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, IDynamicProperty, Clear(), Perpetuum.EntityFramework

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, EffectsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, GetByLevel(), return(), BuildConstructionAmmoLoot(), if()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Perpetuum.Bootstrapper.Modules, MtProductsModule, Load()

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, ChannelTypesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.40
Nodes (5): Effect.cs, OnRemoved(), if(), foreach(), Effect()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, TeleportToZoneObject, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, HandleRequest(), ZoneSetPlantSpeed, Perpetuum.RequestHandlers.Zone

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, ZoneSetQueueLength, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), SparkList()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionFacilityInfo()

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, The_recalculation_runs_inside_a_transaction(), The_cache_reload_runs_outside_any_transaction(), Both_statements_run_and_in_order(), Perpetuum.Tests.Regression

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, ProximityProbeList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, TransportAssignmentListContent, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, HandleRequest(), IntrusionSetPauseTime, Perpetuum.RequestHandlers.Intrusion

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, HandleRequest(), using(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEffects()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, Perpetuum.Selectors, ISelector, GetNext()

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, DeleteMineralNode(), Execute()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Perpetuum.Zones.Artifacts.Scanners, Scan(), IArtifactScanner

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, AccountEpForActivityHistory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, if(), RequiresGameRootFactAttribute(), Perpetuum.Tests.Integration.Infrastructure

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, GetProbability(), if(), OnTargetScanned(), OnAction()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnBuild(), OnValidate(), ItemTemplate(), if()

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, FeedWithItems(), PBSMiningTower, Perpetuum.Zones.PBS.EffectNodes

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.40
Nodes (5): Turret.cs, Turret(), IsHostile(), if(), LockHostile()

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Perpetuum.Robots, Robot, Build(), GetOrThrow()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, CreateUpdatePacket(), getWeatherState(), Perpetuum.Services.Weather, Update()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, Roll(), PinToString(), Perpetuum.Services.Looting

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, YellowPagesGet(), Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest()

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, HandleRequest(), CorporationDocumentRegisterSet, Perpetuum.RequestHandlers.Corporations

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentMonitor

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, ZoneEntityChangeState, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, ZoneDecorAdd(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Activate(), Perpetuum.Items, Paint()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketTaxLogList

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, HandleRequest(), MissionListAgents(), Perpetuum.RequestHandlers.Missions

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, MissionData(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, HandleRequest(), ServerShutDownState(), Perpetuum.RequestHandlers

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, IsEnoughCapacity(), if(), ToDictionary(), GetCapacityInfo()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, Perpetuum.RequestHandlers, HandleRequest(), SetMaxUserCount()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, GetAllByAccount(), Perpetuum.Accounting.Characters, ICharacterProfileRepository

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, Perpetuum, ICustomDictionary, GetDictionary(), catch()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, ChannelSetMemberRole(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelList()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, Perpetuum.RequestHandlers.Characters, CharacterCorrectNick(), HandleRequest()

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, ChannelTalk(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, MineralExtractor(), MineralDistance(), for(), if()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): StaleOnlineFlags.cs, StaleOnlineFlags.cs, if(), Perpetuum.Services.Sessions, ClearForAccount()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, GetAll(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, IInterzonePresenceConfigurationReader

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, OnAction(), SiegeHackModule(), Perpetuum.Modules

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, Perpetuum.IDGenerators, GetNextID(), IIDGenerator

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Check(), IArgument, Perpetuum

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, TransportAssignmentRunning, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Perpetuum.Log.Loggers, NullLogger, Log()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetCharacter(), Perpetuum.Accounting.Characters, SetInvolvedCharacter()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, Remove(), Perpetuum, return(), ToInsertString()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, foreach(), using(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, ILoggerCache, Perpetuum, LoggerCache()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, IFinder, Find(), Perpetuum

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, ToDictionary(), Perpetuum.Groups.Corporations, CorporationMember

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, Perpetuum.RequestHandlers.Zone, ZoneGetQueueInfo, HandleRequest()

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionGetInsurance

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, DeleteById(), CreateRobotFittingPresetFromRecord(), Get(), GetAll()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, return(), EconomyRepository(), if(), using()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, CorporationHangarClose(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, ToString(), IndustrialValue(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, HandleRequest(), TransportAssignmentList, Perpetuum.RequestHandlers.TransportAssignments

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentContainerInfo

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, HandleRequest(), ServerMessage, Perpetuum.RequestHandlers

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, HandleRequest(), ServerShutDown(), Perpetuum.RequestHandlers

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, SetPauseInFacility(), if(), foreach(), NotifyClient()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, ToString(), Perpetuum.Services.EventServices.EventMessages, SpawnPortalMessage()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.40
Nodes (5): ConnectionActivity.cs, Touch(), IsSilentForLongerThan(), Perpetuum.Network, ConnectionActivity()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, if(), Perpetuum.Modules, CreateAndConfigureRcu(), SetupEffect()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, Perpetuum.Zones.Blobs.BlobEmitters, OnUpdate(), BlobEmitterUnit

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, HandleRequest(), ZoneListPresences, Perpetuum.RequestHandlers.Zone

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, Perpetuum, if(), return()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService, Update(), Perpetuum.Services.ExtensionService

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, SendUpdateToOwner(), CheckParentRobot(), if(), CheckParentRobotAndThrowIfFailed()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, if(), RobotTemplateRelationData(), Perpetuum.AdminTool.NewRobot, LoadChassisBonusesAsync()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorDamageProperty()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorRemoteRepairAmountProperty()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, Perpetuum.RequestHandlers, EPBonusEvent(), HandleRequest()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Diagonal(), Contains(), ToArea(), Position()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Visit(), Perpetuum.EntityFramework, IEntityVisitor

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, Perpetuum.Services.TechTree, TechTreeGroupInfo, ToDictionary()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, HandleRequest(), MarketGetState(), Perpetuum.RequestHandlers.Markets

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, Perpetuum.Services.ProductionEngine, NextRoundProduction(), DoNextRound()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.40
Nodes (5): Mill.cs, foreach(), if(), return(), EndMassProduction()

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, Perpetuum.RequestHandlers.Production, ProductionCPRGForgeQuery(), HandleRequest()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, HandleRequest(), CorporationBulletinList(), Perpetuum.RequestHandlers.Corporations

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, HandleRequest(), CorporationAcceptApplication, Perpetuum.RequestHandlers.Corporations

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinDelete(), HandleRequest()

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, HighScore(), if(), SendHighScoreToPlayer(), CreateHighScoreFromRecord()

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers(), Perpetuum.Items, GetPropertyModifiers()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, CombineHashCodes(), return(), Perpetuum

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetReputation()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationGetMyInfo, HandleRequest()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, Perpetuum.Accounting, BuildCommand(), AccountTransactionLogger

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, OnBuild(), Perpetuum.Items.Templates, OnValidate(), Create()

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, ToDictionary(), AccountTransactionLogEvent(), Perpetuum.Accounting

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, Dispose(), PerpetuumStaticsFixture(), Perpetuum.Tests.Infrastructure

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, ConvertTo(), Perpetuum.Converters, IConvertible

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketListFacilities()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, Perpetuum.RequestHandlers.Markets, MarketGetAveragePrices, HandleRequest()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetCorporation(), SetInvolvedCorporation(), SetItem(), SetContainer()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, if(), StartRetreatPath(), FleeAI(), foreach()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, GoodiePackList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, Perpetuum.RequestHandlers, MineralScanResultList, HandleRequest()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, ProductionSetInsurance, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, Perpetuum.Services.Sparks, ToDictionary(), SparkExtension

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.40
Nodes (5): IState.cs, Enter(), AnonymousState(), Exit(), Update()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, MissionListRunning(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, return(), Perpetuum, if()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, Perpetuum.Services.Insurance, ToDictionary(), InsurancePrice

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), SparkTeleportList()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Perpetuum.RequestHandlers, Quit, HandleRequest()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Perpetuum.Items.Extensions, Combine(), PropertyModifierCollection()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, AllianceDescription, Perpetuum.Groups.Alliances, ToDictionary()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, using(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Extensions

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, Perpetuum.Data, IDataRecordStepper, DataRecordStepper()

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, if(), SetStatus(), foreach(), catch()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, CalculateValue(), Perpetuum.Zones.Locking.UnitProperties, LockingTimeProperty()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, AccountCreditHandler(), ProcessCreditQueue(), ProcessCreditPayments(), if()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceList

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, IArtifactLootGenerator, GenerateLoot()

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AllianceRoleHistory

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), IArtifactGenerator

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, Execute(), ILayerAction

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, Perpetuum.RequestHandlers, AllianceGetDefaults(), HandleRequest()

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, HandleRequest(), ZoneMoveUnit(), Perpetuum.RequestHandlers.Zone

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, Perpetuum.RequestHandlers.Production, ProductionInsuranceQuery(), HandleRequest()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldEccmEffectGeneratorDeployer()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, HandleRequest(), ZonePBSTest, Perpetuum.RequestHandlers.Zone

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, ConfigOnlyAllowAdmins(), SendStateToClient(), Perpetuum.Services.Relay, if()

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, BindingProxy, Perpetuum.AdminTool.Common, CreateInstanceCore()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, IRobotTemplateRepository, Perpetuum.Items.Templates, DeleteByID()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetHomeBase

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, UpdatePoints(), GetAvailablePoints(), AddAvailablePointsToDictionary(), Perpetuum.Services.TechTree

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, Perpetuum.Zones.NpcSystem.Presences, IRandomFlockSelector, SelectRandomFlockByPresence()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.40
Nodes (5): Trade.cs, TransferCredit(), Trade(), if(), foreach()

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, DeliverMissionByTargetList(), LookUpContainerForMissionDeliverItems(), foreach(), if()

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, catch(), for(), TestOne(), Perpetuum.Services.MissionEngine

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, Set(), return(), if(), SetWithAbsoluteExpiration()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity, EntityAttributeFlags(), Perpetuum.AdminTool.Templates

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, Perpetuum.Services.Relay, ILoginQueueService, EnqueueAccount()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, Perpetuum.Services.Sparks, Get(), CreateSparkFromRecord(), foreach()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, GetLineOfSight(), Perpetuum.Units, IUnitVisibility

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, HandleRequest_old(), using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, foreach(), SendPackets(), Perpetuum.Zones

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, Perpetuum.RequestHandlers.Characters, CharacterDeselect(), HandleRequest()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.40
Nodes (5): FakeAccountRepository.cs, GetAll(), Delete(), Get(), GetAccessLevel()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, HandleRequest(), ZoneUpdateStructure, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, CharacterProfile, Perpetuum.Accounting.Characters, ToDictionary()

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, Perpetuum.RequestHandlers, HandleRequest(), foreach(), if()

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneRemoveObject()

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Perpetuum.Zones.Beams, Build(), BeamPacketBuilder()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, WeightedCollection, Perpetuum.Collections, Add(), GetRandom()

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, IPlantHarvester, HarvestPlant()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, SetPrimaryDwellTime(), Update(), InitSelector(), Perpetuum.Zones.NpcSystem.AI

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), Update()

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, AttackCombatDroneAI(), if(), ReturnToHomePosition(), WriteLog()

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, Perpetuum.Zones.NpcSystem.SapAttackers, CreateSapAttackersSpawn(), ISapAttackersRepository

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, IZoneEffectRepository, Perpetuum.Zones.Effects.ZoneEffects, GetZoneEffects()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, Perpetuum.Zones.Effects, OnRemoved(), SelfDestructCountdownEffect

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, GetTargets(), NoxEffect, Perpetuum.Zones.Effects

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, if(), foreach(), ProductionDescription()

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, Perpetuum.Services.Seasons, ActivityEvent()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, IBlobEmitter

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, if(), CharacterCreate(), PerpetuumException()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, Equals(), TechTreeNode(), if()

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, StrongholdRiftManager(), SpawnAll(), SpawnRift()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.50
Nodes (4): NewRobotDialog.xaml.cs, if(), PickAttributeLeg_Click(), PickAttributeInventory_Click()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMarketHealthView()

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView(), Perpetuum.AdminTool.Views

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, if(), RebuildAmmoPicks(), foreach()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, GetHashCode(), Equals(), Perpetuum.Comparers

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMoneySupplyView()

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, if(), OnPropertyChanged(), catch()

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.50
Nodes (4): NewItemDialog.xaml.cs, PickCalibrationAttribute_Click(), PickPrototypeAttribute_Click(), if()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, TryGetPropertyModifier(), GetPropertyModifier(), Perpetuum.Items

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, RobotTemplate(), if(), foreach()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, BuildInsert(), if(), RawSqlChange()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, Perpetuum.Accounting, MtProduct

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, Perpetuum.AdminTool.Economy, LabelMeta()

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyWealthRow

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, Perpetuum.Zones.RemoteControl, AcceptVisitor(), if()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, SetupEffect(), if(), ApplyEffectToTargets()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, IPresenceConfiguration, Perpetuum.Zones.NpcSystem.Presences

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCreateTeleportColumn

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, Perpetuum.Services.Sparks, ISparkRepository

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, OnIndustrialValueUpdated(), if(), IndustrialTarget()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetHomePosition(), GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, Perpetuum.Units, ReadOnlyOptionalProperty()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.50
Nodes (4): SessionID.cs, Equals(), New(), SessionID()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, CorporationSetInfo, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketGatherRow

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetOnline

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, Perpetuum.Services.HighScores, UpdateHighScoreAsync()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, WriteLog(), HomingAI(), if()

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, CheckDeploymentAndThrow(), if(), MobileStrongholdTeleport()

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, if(), GetRobotInfo(), PerpetuumException()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SetAmmo(), if(), SendAmmoUpdatePacketToPlayer()

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, Perpetuum.AdminTool.NewRobot, OnNameChanged()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, PointTypePickItem(), Perpetuum.AdminTool.NewItem

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, while(), FlockRepository(), LoadPresencePicksAsync()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, Perpetuum.AdminTool.NewItem, TechTreeGroupPickItem()

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, catch(), foreach(), OnIsLoadingChanged()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, if(), RefreshDerivedAsync(), foreach()

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, if(), EnvironmentalEffectHandler(), OnStateChange()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, if(), foreach(), PackageItemPickItem()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, while(), for(), if()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, Perpetuum.Tests.Integration.Infrastructure, DatabaseCollection

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, OnPropertyChanged(), if(), RefreshAvailableMaterials()

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, while(), LoadAllAsync(), Perpetuum.AdminTool.Templates

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, AddFlockRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, Add(), if(), QuadTree()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, AppSettings, Perpetuum.AdminTool.Settings

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, while(), Clear(), if()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), using()

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, ICharacterTransactionLogger, Perpetuum.Accounting.Characters

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, TrainingZone(), Perpetuum.Zones

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, CollectProductionComponents(), Visit(), ProductionComponentCollector()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, HandleRequest(), GetItemSummary, Perpetuum.RequestHandlers

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, IntervalLayerSaver(), if(), SaveLayer()

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, ExtensionRemoveLevel(), if(), foreach()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, IMtProductRepository, Perpetuum.Accounting

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection, Perpetuum.Tests.Infrastructure

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, RobotComponentTemplate(), foreach(), if()

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, Create(), RobotInventoryTemplate(), OnValidate()

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, GetMostHatedHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, CalibrationDefault(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, if(), SparkRepository(), GetAll()

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, Perpetuum.Tests.Integration.Infrastructure, catch(), TryLoad()

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnRemoveStatClick(), OnPickAttributeClick(), if()

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneFixPBS

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, ExtensionPickItem(), Perpetuum.AdminTool.NewItem

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, if(), PerpetuumException(), RobotTemplateUpdate()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, Perpetuum.Collections, WeightedEntry()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, if(), foreach(), RebuildAvailableFields()

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, if(), SendStandingToDefaultCorps(), GetStandingServerEntityToPlayerHierarchy()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, OnUnitVisibilityUpdated(), if(), UpdateUnitVisibility()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, Perpetuum.Zones.PunchBags, PunchBagDeployer()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, Perpetuum.Zones.Artifacts.Scanners, if(), CreateArtifactScanner()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, Perpetuum.Zones, PvpZone()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, Perpetuum.Zones.Effects.ZoneEffects, if(), GetHashCode()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, Perpetuum.Zones.Artifacts.Scanners, ArtifactScanResult

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, if(), CorePumpHandler(), foreach()

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, CorporationHandler(), if(), ArgumentOutOfRangeException()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, GenxyString(), Equals(), if()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, EntitiesSnapshot, Perpetuum.AdminTool.Entities

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetMemberRow

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, if(), InterlockedAddWithOverflowCheck(), ItemPropertyModifier()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, DirectMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, ShiftedConsumerTimer(), action(), IsPassed()

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.50
Nodes (4): GZip.cs, fixed(), Perpetuum, Decompress()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, Perpetuum.AdminTool.EquipmentSets, AggregateFieldPickItem

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, CorporationDescription, Perpetuum.Groups.Corporations, ToDictionary()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, RobotChassis(), Perpetuum.Robots

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, Perpetuum.Modules, AcceptVisitor(), OnAction()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, return(), HybridRobotBuilder(), if()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, WeatherInfo(), if(), ToString()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ModuleProperty(), if(), ApplyEffectModifiers()

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, AddItemTradeInfo(), TradeItem(), Visit()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, WriteToStream(), TryGetOptionalPropertiesForLooting(), Perpetuum.Units

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, if(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, IsPresenceInSpawningState(), GetSpawnPosition()

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledDroneBehavior()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, NeutralBehavior()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, RandomSpawningExpiringPresence(), ResetDynamicDespawnTimer(), InitStateMachine()

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, if(), ToAggressorAI(), StationaryIdleAI()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, StationaryCombatAI(), if(), FindHostiles()

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Perpetuum.Zones.Movements, Update(), Start()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IRandomStaticPresence

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, if(), foreach(), MissionFilter()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, RoamingState(), if(), foreach()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, Flush(), OnFlushing(), if()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, Perpetuum.Zones.Locking, VisitUnitLock(), VisitTerrainLock()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, Perpetuum.AdminTool.AutoMarket, LabelMeta()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, catch(), if(), UpdateStatus()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, ConfirmRetreat(), if(), AddProperty()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem, Perpetuum.AdminTool.AutoMarket

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, RandomMissionItem, Perpetuum.Services.MissionEngine

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, Perpetuum.Items.Templates, IRobotTemplateRelation

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, PBSReactor(), if(), AddReactorInfo()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, ZoneEnterInfo(), Perpetuum.Zones

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, Perpetuum.Zones.Finders, IPositionFinder

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): Lock.cs, OnChanged(), if(), Equals()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, ActiveAI(), foreach(), if()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, WebberModule(), OnError(), if()

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, Perpetuum.RequestHandlers.Markets, foreach(), HandleRequest()

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, Perpetuum.AdminTool.Economy, EconomyMarketData

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.Economy

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, Perpetuum.AdminTool.Economy, EconomySnapshotRow

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, EconomyPriceIndexRow, Perpetuum.AdminTool.Economy

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, CharacterSocial(), if(), LoadFromDb()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, if(), foreach(), PassableMapBuilder()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, ReprocessSessionMember(), if(), foreach()

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, Perpetuum.AdminTool.Economy, EconomyNicFlowRow

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, foreach(), if(), TranslationStore()

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, if(), CreateDeployableItem(), Perpetuum.Zones.Teleporting

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, Visit(), AddScannedItem(), UnitScanner()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, IEntityServices, IEntityFactory, Perpetuum.EntityFramework

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, OnCompleted(), EnlistVolatile(), action()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, SetMemberPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, OnPropertyChanged(), QueueSave(), if()

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, Perpetuum.AdminTool.Entities, StatRow()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Perpetuum.EntityFramework, Fix(), RandomIDGenerator

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, GameTimeMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, if(), HarvestingAmountModifierProperty(), AddEffectModifier()

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, DiscordPinnableMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, PBSGetNetwork, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, ReloadAsync(), if(), catch()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, NpcReinforcementsMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, if(), GuardIndustrialDroneAI(), ToGatheringIndustrialDroneAI()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, SeasonRepository(), SendMessageToAll(), if()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, Perpetuum.Services.Channels, SendWelcomeMessageExitTutorial(), SendNewPlayerTutorialMessage()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, SapStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, MarketInfoService(), Perpetuum.Services.MarketEngine

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, GetChannelMemberRoleByCorporationRole(), CreateAndJoinChannel(), Perpetuum.Services.Channels

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, TechTreeUnlock(), if(), PerpetuumException()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, using(), CreateMessageToClient(), PerpetuumException()

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, if(), WallBuilderModule(), ForceGrowWall()

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, foreach(), Build(), Perpetuum.Groups.Gangs

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, Perpetuum.AdminTool.Common, PresencePickItem

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderRow

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, Perpetuum.AdminTool.Economy, EconomyListingAgeBuckets

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, Perpetuum.AdminTool.Common, TemplatePickItem

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, EconomyVelocityRow, Perpetuum.AdminTool.Economy

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Perpetuum.Items, AddError(), Dispose()

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, Perpetuum.AdminTool.Economy, EconomySinkRow

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, if(), while(), foreach()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, Perpetuum.AdminTool.Economy, InsurancePriceRow

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, if(), ItemShopEntry(), PerpetuumException()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, if(), foreach(), return()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, GetOrAdd(), OnUpdated(), if()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, GetLastOnline(), Perpetuum.Host

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, if(), AddProperty(), SensorDampenerModule()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, Perpetuum.Accounting, IAccountWallet

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): ConnectionActivity.cs, while(), SilentFor(), if()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, if(), GetAffectedTargetsRecursively(), ScorcherModule()

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), NpcStateAnnouncer(), if()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, WeatherEventMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, SteamListAccounts(), if(), CreateNewSteamAccount()

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Markets

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, CharacterSelect(), PerpetuumException(), if()

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, YellowPagesSearch, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, if(), ContainerFinder(), Visit()

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, Perpetuum.Zones, AddDynamicPresenceToPosition()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, if(), SendPacketToGang(), GetGangMembers()

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, StrongHoldZone(), Perpetuum.Zones

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, NPCCheckCondition

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, for(), RandomWalkableAroundPositionFinder(), if()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, INotifyPresenceExpired, Perpetuum.Zones.NpcSystem.Presences

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, if(), ToHumanTimeString(), Multiply()

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, catch(), foreach(), if()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitOreLayer(), VisitLayer(), VisitMineralLayer()

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, GetPresenceOrThrow(), Perpetuum.Zones.NpcSystem.Presences

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IsInRange(), OnSpawned()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, RandomWalkMineralNodeGenerator(), NullGenerator

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, RobotHead(), Perpetuum.Robots

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.50
Nodes (4): Chat.cs, GetChatLogger(), Chat(), _chatLoggerFactory()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketOrdersView()

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, SendDayTimeNotification(), GameTimeService(), RefreshCurrentDayTime()

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, if(), SetGroundTypeWithCircle(), for()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, foreach(), Perpetuum.Robots, Build()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, BarrierInfo(), TerraformableAltitude(), CalculateBarrier()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, if(), Equals(), ItemInfo()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, NpcStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, DynamicCalibrationTemplate()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Update(), SupportModuleActivator(), Perpetuum.Zones.NpcSystem.AI

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, OnEffectRemoved(), GetTargetsByPosition(), if()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CanDeploy(), Perpetuum.Zones.LandMines, CreateDeployableItem()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, IRobotTemplateReader, Perpetuum.Items.Templates

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapAttackersSpawnMessage()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, HunterApproachAI(), if(), RepathToTarget()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, MiningIndustrialTurretAI()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, Perpetuum.Accounting, GetByAccountTransactionType(), GetProductInfos()

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, GlobalConfiguration, Perpetuum

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, NewRobotRepository(), ChassisBonusRow(), while()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageUsageRow(), PackageRepository(), while()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, CorporationData(), if(), Select()

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, NewItemLookups, Perpetuum.AdminTool.NewItem

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, MissionContainer(), Perpetuum.Services.Looting

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, Perpetuum.Log, ILogEvent

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, BaseReown(), ReownDefaultStructure(), if()

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, LootGeneratorItemInfo(), Perpetuum.Services.Looting

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, RiftsModule

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, Perpetuum.Services.ExtensionService, if(), foreach()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, MissionStructureNameGenerator, Generate(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, Perpetuum.Bootstrapper, RobotTemplateServices

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, Perpetuum.Wallets, IWallet

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, Equals(), if(), TimeRange()

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, MobileWorldTeleport(), if(), CheckDeploymentAndThrow()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, switch(), if(), ZoneMissionInProgress()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.50
Nodes (4): Transactional.cs, if(), Enlist(), InDoubt()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, Equals(), if(), DateTimeRange()

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow(), Perpetuum.AdminTool.Seasons

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.50
Nodes (4): IntRange.cs, ToString(), Equals(), IntRange()

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, Perpetuum.AdminTool.Seasons, MaterialPickItem()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, Perpetuum.Units, INotifyOptionalPropertyChanged

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveLog(), SaveToDb()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, AbortMissionByRequest()

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, Perpetuum.Zones.Terrains.Materials, IMaterialLayer

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, return(), ItemHelper(), CreateItem()

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, PerpetuumException(), if(), ExtensionResetCharacter()

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfiguration

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, EconomySinkData, Perpetuum.AdminTool.Economy

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, while(), Find()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddTemplateRelationRowViewModel()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketRawMaterialRow

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateUniversalCoin(), Coin(), CreateICSCoin()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, TimedProcess(), Update(), ProcessDecorator()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, ItemDeployer(), Deploy(), LogTransaction()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, if(), for(), foreach()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, Perpetuum.Robots.EquipmentSets, SetBonusThreshold()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, if(), SensorJammerModule(), SensorJammerEventArgs()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Perpetuum.Players, Update(), while()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, ExpiringLosHolder(), Perpetuum.Units

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Kernel, Perpetuum.Services.TechTree

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.AutoMarket

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, RelayStateService(), CreateStateMessageBuilder(), SendStateToAll()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketNicFlowRow

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Equals(), RemoteChannelEventHandler(), Perpetuum.Zones.RemoteControl

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, AccountWalletFactory(), Perpetuum.Accounting

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, AggregateFieldInfo, Perpetuum.AdminTool.Entities

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, EntityPickItem, Perpetuum.AdminTool.Common

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, Perpetuum.AdminTool.Economy, EconomyMoneySupplyData

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyCorporationWealthRow

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, PassiveBehavior()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.50
Nodes (4): Hostile.cs, OnThreatUpdated(), if(), Hostile()

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, GetByName(), Perpetuum.Items.Templates

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, if(), Perpetuum.RequestHandlers, catch()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, OnApplyingEffect(), AddProperty(), SensorBoosterModule()

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, if(), Perpetuum

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): ContentInvariantTests.cs, COUNT(), EXISTS(), new()

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): FakeSessionManager.cs, IsOnline(), GetByAccount(), GetByCharacter()

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): Logger.cs, Log(), Info(), Warning()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, SetupEffect(), if(), Perpetuum.Modules.EffectModules

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, SetupEffect(), ExcavatorModule(), Perpetuum.Modules.EffectModules

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, CreateAccountFromRecord(), Get(), if()

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, if(), TargetMostHated(), TrySetPrimaryLock()

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, ConstructionModule(), CreateBeam(), DoConstruct()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, using(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, PBSCheckDeployment, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, IBlobableUnit, Perpetuum.Zones.Blobs

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, Perpetuum.Zones.PBS.ControlTower, PBSControlTower

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, DynamicProperty(), OnPropertyChanged(), ToString()

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, Perpetuum.Items.Templates, IRobotTemplateServices

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, Perpetuum.Items, SparkTeleportDevice

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, if(), CellCoord(), Equals()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, ModuleTemplate(), Create(), if()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, if(), CustomDictionary(), foreach()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, Perpetuum, CorporationConfiguration

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.50
Nodes (4): Wallet.cs, if(), SetBalance(), OnBalanceUpdating()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, Perpetuum.Groups.Corporations, IVolunteerCEORepository

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Perpetuum.Threading, Dispose()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Build(), foreach(), Perpetuum.AdminTool.Editing

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, if(), ArtifactSpawnRate(), PersistentArtifactGenerator()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceFactory()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, WriteLog(), RetreatIndustrialDroneAI(), if()

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, EscortCombatDroneAI(), WriteLog(), if()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, for(), MineralScanResultBuilder(), if()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, if(), EscortIndustrialDroneAI(), WriteLog()

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, RandomFlockInfo, Perpetuum.Zones.NpcSystem.Presences

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, ConvertFromString(), if(), WriteEnvironmentToSql()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, RetreatCombatDroneAI(), WriteLog(), if()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, if(), DynamicCalibrationProgram(), ToDictionary()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByAccount(), IsOnline(), GetByCharacter()

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, AppendTo(), LockPacketBuilder(), VisitTerrainLock()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, ToAttackCombatDroneAI(), GuardCombatDroneAI(), if()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, IsInLineOfSight(), OnDebugLOS(), if()

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, CorporationLogEvent, Perpetuum.Groups.Corporations.Loggers

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, if(), CheckForBrokenLinks(), RandomMission()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, Perpetuum.Units, NullCoreRecharger, CoreRecharger

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, if(), foreach(), AppendPartStats()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, Perpetuum.Bootstrapper, EntityAggregateServices

### Community 2564 - "Entity (Community 2564)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, TechTreeGroup.cs, Perpetuum.ExportedTypes

### Community 2553 - "Entity (Community 2553)"
Cohesion: 1.00
Nodes (3): IndustrialPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, SeasonServiceLocator.cs, Perpetuum.Services.Seasons

### Community 2556 - "Entity (Community 2556)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine.TransportAssignments, TransportAssignmentEvent.cs, TransportAssignmentEvent.cs

### Community 2563 - "Entity (Community 2563)"
Cohesion: 1.00
Nodes (3): EffectType.cs, EffectType.cs, Perpetuum.ExportedTypes

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, CoreAcceptHandler.cs, CoreAcceptHandler.cs

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs, PBSConnectionType.cs

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, SortChildren(), foreach()

### Community 2562 - "Entity (Community 2562)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, Perpetuum.ExportedTypes, EffectCategory.cs

### Community 2560 - "Entity (Community 2560)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, OneLocationTest(), if()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, if(), PBSProductionFacilityNodeHelper()

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.CombatLogs, CombatEventHandler.cs, CombatEventHandler.cs

### Community 2561 - "Entity (Community 2561)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, AggregateField.cs, Perpetuum.ExportedTypes

### Community 2552 - "Entity (Community 2552)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, if(), MarketPriceCollector()

### Community 2548 - "Entity (Community 2548)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, if(), MarketCancelItem()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, Perpetuum.Units, UnitDataType.cs

### Community 2551 - "Entity (Community 2551)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2549 - "Entity (Community 2549)"
Cohesion: 0.67
Nodes (3): LoggersModule.cs, if(), return()

### Community 2482 - "Entity (Community 2482)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, ResearchCostRow.cs, ResearchCostRow.cs

### Community 2475 - "Entity (Community 2475)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, PBSEnergyState.cs, Perpetuum.Zones.PBS

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, HunterRetreatAI(), if()

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, AccessRoles.cs, Perpetuum

### Community 2480 - "Entity (Community 2480)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2476 - "Entity (Community 2476)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, AccessLevel.cs, Perpetuum

### Community 2473 - "Entity (Community 2473)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 1.00
Nodes (3): BeamType.cs, Perpetuum.ExportedTypes, BeamType.cs

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, Perpetuum.Zones, ZoneCommand.cs

### Community 2470 - "Entity (Community 2470)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneType.cs, ZoneType.cs

### Community 2468 - "Entity (Community 2468)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, Perpetuum.ExportedTypes, CategoryFlags.cs

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, foreach(), if()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, GetFacilityType(), PBSResearchKitForgeEnablerNode

### Community 2701 - "Entity (Community 2701)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, EpForActivityType.cs, Perpetuum

### Community 2705 - "Entity (Community 2705)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageType.cs, ServerMessageType.cs

### Community 2702 - "Entity (Community 2702)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, StabilityBonusType.cs, Perpetuum.Zones.Intrusion

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, Perpetuum, ErrorCodes.cs

### Community 2703 - "Entity (Community 2703)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs, PropertyModifierRow.cs

### Community 2698 - "Entity (Community 2698)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2700 - "Entity (Community 2700)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, Perpetuum.AdminTool.NewItem, NewComponentRow.cs

### Community 2704 - "Entity (Community 2704)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations

### Community 2697 - "Entity (Community 2697)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, ZonePositionFinder(), Perpetuum.Zones.Finders

### Community 2696 - "Entity (Community 2696)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, if(), TrySetPrimaryLock()

### Community 2695 - "Entity (Community 2695)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, MovePlayer(), if()

### Community 2693 - "Entity (Community 2693)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, ClosestWalkablePositionFinder(), if()

### Community 2602 - "Entity (Community 2602)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, SaveZoneLayers(), ZoneSaveLayer()

### Community 2593 - "Entity (Community 2593)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2590 - "Entity (Community 2590)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, using(), if()

### Community 2592 - "Entity (Community 2592)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, EnergyVampireModule(), if()

### Community 2597 - "Entity (Community 2597)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, CycleTimeProperty(), if()

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, Perpetuum.Common, GenxyVersion.cs

### Community 2583 - "Entity (Community 2583)"
Cohesion: 1.00
Nodes (3): Perpetuum, MessageConstants.cs, MessageConstants.cs

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs

### Community 2599 - "Entity (Community 2599)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, if(), OnPropertyChanged()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 0.67
Nodes (3): Program.cs, Perpetuum.ServerService2, Program

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewRobot, NewBonusRow.cs, NewBonusRow.cs

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, Perpetuum.AdminTool.NewItem, NewStatRow.cs

### Community 2598 - "Entity (Community 2598)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, AddEffectModifier(), MiningAmountModifierProperty()

### Community 2586 - "Entity (Community 2586)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Log

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, if(), foreach()

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host, HostState.cs, HostState.cs

### Community 2591 - "Entity (Community 2591)"
Cohesion: 1.00
Nodes (3): Perpetuum, Keywords.cs, Keywords.cs

### Community 2601 - "Entity (Community 2601)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, GetAllProducts(), MtProductHelper()

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Insurance, InsuranceType.cs, InsuranceType.cs

### Community 2588 - "Entity (Community 2588)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, Position(), if()

### Community 2650 - "Entity (Community 2650)"
Cohesion: 1.00
Nodes (3): AccountState.cs, Perpetuum.Accounting, AccountState.cs

### Community 2654 - "Entity (Community 2654)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, if(), RemoteChannel()

### Community 2660 - "Entity (Community 2660)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, SetStanding(), if()

### Community 2662 - "Entity (Community 2662)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, Visit(), PackItem()

### Community 2655 - "Entity (Community 2655)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, if(), SparkChange()

### Community 2647 - "Entity (Community 2647)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, if(), TeleportGetChannelList()

### Community 2658 - "Entity (Community 2658)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, ChannelType.cs, Perpetuum.Services.Channels

### Community 2659 - "Entity (Community 2659)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, NameOf(), Perpetuum.AdminTool.Translations

### Community 2665 - "Entity (Community 2665)"
Cohesion: 1.00
Nodes (3): SocialState.cs, SocialState.cs, Perpetuum.Services.Social

### Community 2663 - "Entity (Community 2663)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2646 - "Entity (Community 2646)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, NpcState.cs, NpcState.cs

### Community 2649 - "Entity (Community 2649)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, Perpetuum.Accounting, AccountTransactionType.cs

### Community 2653 - "Entity (Community 2653)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, if(), SparkUnlock()

### Community 2666 - "Entity (Community 2666)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, TerraformDirection.cs, Perpetuum.Zones.Locking.Locks

### Community 2657 - "Entity (Community 2657)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2645 - "File (Community 2645)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2651 - "Entity (Community 2651)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2652 - "Entity (Community 2652)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs

### Community 2668 - "Entity (Community 2668)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, if(), ZoneSetBaseDetails()

### Community 2667 - "Entity (Community 2667)"
Cohesion: 1.00
Nodes (3): GridDistricts.cs, Perpetuum.Collections.Spatial, GridDistricts.cs

### Community 2648 - "Entity (Community 2648)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, OnPropertyChanged(), if()

### Community 2656 - "Entity (Community 2656)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs, ThreatType.cs

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, CorporationRole.cs, Perpetuum.Groups.Corporations

### Community 2661 - "Entity (Community 2661)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, AltitudeLayer(), GetAltitudeAsDouble()

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2456 - "Entity (Community 2456)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, ChannelNotify.cs, Perpetuum.Services.Channels

### Community 2467 - "Entity (Community 2467)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, Perpetuum.ExportedTypes, DefinitionNames.cs

### Community 2464 - "Entity (Community 2464)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, Perpetuum.Zones.PBS, PBSLogType.cs

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper

### Community 2465 - "Entity (Community 2465)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, OnRemoveClick(), if()

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, foreach(), Perpetuum

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, ExtensionBuyForPoints(), if()

### Community 2454 - "Entity (Community 2454)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainCondition.cs, TerrainCondition.cs

### Community 2455 - "Entity (Community 2455)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, SendMessage(), using()

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, if(), FalloffProperty()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, foreach(), if()

### Community 2457 - "Entity (Community 2457)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, TechTreePointsHandler(), if()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainControlFlags.cs, TerrainControlFlags.cs

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): EnablerExtensionRow.cs, Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2536 - "Entity (Community 2536)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, if(), GangInviteReply()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs, ReinforcementType.cs

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, if(), return()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, if(), CorporationRemoveMember()

### Community 2533 - "Entity (Community 2533)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, RebuildColumns(), if()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, Perpetuum.Zones.Scanning, MaterialProbeType.cs

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, MarketAvailableItems(), if()

### Community 2532 - "Entity (Community 2532)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, Equals(), ZoneEffect()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2530 - "Entity (Community 2530)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, GroundType.cs, GroundType.cs

### Community 2540 - "Entity (Community 2540)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, PBSEventType.cs, Perpetuum.Zones.PBS

### Community 2543 - "Entity (Community 2543)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UpdatePacketControl.cs, UpdatePacketControl.cs

### Community 2542 - "Entity (Community 2542)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, PreMadeMailNames.cs, PreMadeMailNames.cs

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Stubs.cs, Perpetuum

### Community 2609 - "Entity (Community 2609)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): SapState.cs, Perpetuum.Services.EventServices.EventMessages, SapState.cs

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, Perpetuum.AdminTool.NewItem, BasicPanelMode.cs

### Community 2605 - "Entity (Community 2605)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, PortalSpawner(), if()

### Community 2623 - "Entity (Community 2623)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, if(), return()

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, AddProperty(), DreadnoughtModule()

### Community 2622 - "Entity (Community 2622)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, Perpetuum.Groups.Corporations, CorporationDocumentType.cs

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, PinSlot.cs, PinSlot.cs

### Community 2621 - "Entity (Community 2621)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, foreach(), if()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Alliances, AllianceRole.cs, AllianceRole.cs

### Community 2617 - "Entity (Community 2617)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, GetFacilityPoint(), OutpostReprocessor()

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, if(), RechargeCore()

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailFolder.cs, MailFolder.cs

### Community 2603 - "Entity (Community 2603)"
Cohesion: 1.00
Nodes (3): BeamState.cs, Perpetuum.Zones.Beams, BeamState.cs

### Community 2607 - "Entity (Community 2607)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, Perpetuum.Units, CombatLogType.cs

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailType.cs, MailType.cs

### Community 2614 - "Entity (Community 2614)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices, EventType.cs, EventType.cs

### Community 2618 - "Entity (Community 2618)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, if(), SetIntrusionSiteMessage()

### Community 2611 - "Entity (Community 2611)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, Create(), CreateWithRandomEID()

### Community 2613 - "Entity (Community 2613)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, if(), MarketCreateSellOrder()

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, if(), using()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 1.00
Nodes (3): LayerType.cs, Perpetuum.Zones.Terrains, LayerType.cs

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, if(), Get()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, ArtifactType.cs, ArtifactType.cs

### Community 2430 - "Entity (Community 2430)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AggregateFormula.cs, AggregateFormula.cs

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, Perpetuum.Zones.Terrains, BlockingFlags.cs

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2434 - "Entity (Community 2434)"
Cohesion: 1.00
Nodes (3): TurretType.cs, Perpetuum.Zones.RemoteControl, TurretType.cs

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.67
Nodes (3): GZip.cs, using(), Compress()

### Community 2451 - "Entity (Community 2451)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, Perpetuum.Services.Channels, ChannelMemberRole.cs

### Community 2446 - "Entity (Community 2446)"
Cohesion: 1.00
Nodes (3): PlantScannerMode.cs, PlantScannerMode.cs, Perpetuum.Zones.Terrains.Materials.Plants

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, SetMemberRole(), JoinChannel()

### Community 2445 - "Entity (Community 2445)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, Perpetuum.GenXY, GenxyToken.cs

### Community 2449 - "Entity (Community 2449)"
Cohesion: 1.00
Nodes (3): PlantType.cs, PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants

### Community 2440 - "Entity (Community 2440)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2443 - "Entity (Community 2443)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, SeasonScoringMode.cs, Perpetuum.Services.Seasons

### Community 2444 - "Entity (Community 2444)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonActivityType.cs, SeasonActivityType.cs

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, if(), foreach()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs

### Community 2448 - "Entity (Community 2448)"
Cohesion: 1.00
Nodes (3): EconomyPriceIndexBasketItem.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs

### Community 2439 - "Entity (Community 2439)"
Cohesion: 1.00
Nodes (3): EquipmentSetRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs

### Community 2441 - "Entity (Community 2441)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, ObservableExtensions.cs, Perpetuum.Reactive

### Community 2569 - "Entity (Community 2569)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TierType.cs, TierType.cs

### Community 2571 - "Entity (Community 2571)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, foreach(), if()

### Community 2577 - "Entity (Community 2577)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, AccountExtensionPenaltyType.cs, Perpetuum.Accounting

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, if(), NormalizeDirection()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, Perpetuum.Converters, ConverterExtensions.cs

### Community 2572 - "Entity (Community 2572)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, Perpetuum.Groups.Corporations, PresetCorporationRoles.cs

### Community 2575 - "Entity (Community 2575)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2570 - "Entity (Community 2570)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs

### Community 2576 - "Entity (Community 2576)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2568 - "Entity (Community 2568)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2582 - "Entity (Community 2582)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, Perpetuum, CopyToPointer()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, Perpetuum.ExportedTypes, TechTreePointType.cs

### Community 2567 - "Entity (Community 2567)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, BuildFileName(), if()

### Community 2573 - "Entity (Community 2573)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, if(), SelfDestructModule()

### Community 2578 - "Entity (Community 2578)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, foreach(), ModulePropertyModifiersReader()

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers

### Community 2574 - "Entity (Community 2574)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, if(), NonPersistentArtifactGenerator()

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects

### Community 2500 - "Entity (Community 2500)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, if(), StaticExpiringFlock()

### Community 2513 - "Entity (Community 2513)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationProgramBase.cs

### Community 2503 - "Entity (Community 2503)"
Cohesion: 1.00
Nodes (3): Relic.cs, Perpetuum.Services.Relics.Relics, Relic.cs

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, ChannelCommand.cs, Perpetuum.Services.Channels

### Community 2501 - "Entity (Community 2501)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2509 - "Entity (Community 2509)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): Perpetuum.Robots, RobotComponentType.cs, RobotComponentType.cs

### Community 2505 - "Entity (Community 2505)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, AppendRobotProperties(), RobotInfoPacketBuilder()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2511 - "Entity (Community 2511)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, UpdateHostStateToDb(), HostOnlineStateWriter()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 1.00
Nodes (3): ITerraformHandler.cs, ITerraformHandler.cs, Perpetuum.Zones.Terrains.Terraforming

### Community 2504 - "Entity (Community 2504)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, IntrusionEvents.cs, IntrusionEvents.cs

### Community 2502 - "Entity (Community 2502)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, if(), StaticSpawnState()

### Community 2512 - "Entity (Community 2512)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, foreach(), if()

### Community 2510 - "Entity (Community 2510)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitUpdateTypes.cs, UnitUpdateTypes.cs

### Community 2630 - "Entity (Community 2630)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AddProperty(), AssaultRemoteControllerModule()

### Community 2641 - "Entity (Community 2641)"
Cohesion: 1.00
Nodes (3): Perpetuum.Containers, ContainerAccess.cs, ContainerAccess.cs

### Community 2628 - "Entity (Community 2628)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, EnergyTransfererModule(), if()

### Community 2624 - "Entity (Community 2624)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): EntityDbState.cs, Perpetuum.EntityFramework, EntityDbState.cs

### Community 2643 - "Entity (Community 2643)"
Cohesion: 1.00
Nodes (3): TransactionType.cs, Perpetuum.Common.Loggers.Transaction, TransactionType.cs

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, if(), PlayerMovement()

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, ProductionEnums.cs, Perpetuum.Services.ProductionEngine

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): TradeState.cs, TradeState.cs, Perpetuum.Services.Trading

### Community 2639 - "Entity (Community 2639)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (3): PathFinderNodeType.cs, PathFinderNodeType.cs, Perpetuum.PathFinders

### Community 2635 - "Entity (Community 2635)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, ConnectColumns(), TeleportConnectColumns()

### Community 2644 - "Entity (Community 2644)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, if(), OnPropertyChanged()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, TacticalRemoteControllerModule(), AddProperty()

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, UnitStateFlags.cs, Perpetuum.Units

### Community 2627 - "Entity (Community 2627)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Settings, ApplyMode.cs, ApplyMode.cs

### Community 2626 - "Entity (Community 2626)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, BuildDeleteLeaderboardReward(), RawSqlChange()

### Community 2632 - "Entity (Community 2632)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2637 - "Entity (Community 2637)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum, Perpetuum.cs

### Community 2485 - "Entity (Community 2485)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2497 - "Entity (Community 2497)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, if(), MarketCreateBuyOrder()

### Community 2484 - "Entity (Community 2484)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, ExtensionGive(), if()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, Faction.cs, Faction.cs

### Community 2486 - "Entity (Community 2486)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, if(), MiningProbeRangeProperty()

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs, TechTreePlacementRow.cs

### Community 2498 - "Entity (Community 2498)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, if(), foreach()

### Community 2491 - "Entity (Community 2491)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules.Weapons, DamageType.cs, DamageType.cs

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting

### Community 2492 - "Entity (Community 2492)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, CharacterSocialExtensions.cs, CharacterSocialExtensions.cs

### Community 2493 - "Entity (Community 2493)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2489 - "Entity (Community 2489)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, foreach(), if()

### Community 2495 - "Entity (Community 2495)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules, SlotFlags.cs, SlotFlags.cs

### Community 2490 - "Entity (Community 2490)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host.Requests, RequestHandlerFactory.cs, RequestHandlerFactory.cs

### Community 2488 - "Entity (Community 2488)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, Perpetuum.ExportedTypes, AttributeFlags.cs

### Community 2692 - "Entity (Community 2692)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, CreateExceptionString(), if()

### Community 2675 - "Entity (Community 2675)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, if(), CheckRoamingConditions()

### Community 2671 - "Entity (Community 2671)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2688 - "Entity (Community 2688)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Gangs, GangRole.cs, GangRole.cs

### Community 2691 - "Entity (Community 2691)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2674 - "Entity (Community 2674)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, Create(), MineralNodeGeneratorFactory()

### Community 2672 - "Entity (Community 2672)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, CharacterConstants.cs, Perpetuum.Accounting.Characters

### Community 2683 - "Entity (Community 2683)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, RelayState.cs, RelayState.cs

### Community 2684 - "Entity (Community 2684)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, if(), foreach()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, Perpetuum.Zones, ZoneEnterType.cs

### Community 2676 - "Entity (Community 2676)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageRecipient.cs, ServerMessageRecipient.cs

### Community 2680 - "Entity (Community 2680)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, if(), MarketRemoveItems()

### Community 2670 - "Entity (Community 2670)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, InvokeRefresh(), Issue039InsuranceTransactionTests()

### Community 2678 - "Entity (Community 2678)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, if(), GangUpdatePacketBuilder()

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2679 - "Entity (Community 2679)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, if(), MarketItemsInRange()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2686 - "Entity (Community 2686)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, if(), CorporationLeave()

### Community 2687 - "Entity (Community 2687)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 2673 - "Entity (Community 2673)"
Cohesion: 0.67
Nodes (3): StaleOnlineFlagCensusTests.cs, StaleOnlineFlagCensusTests(), StaleOnlineFlagCensus()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2669 - "Entity (Community 2669)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockState.cs, LockState.cs

### Community 2690 - "Entity (Community 2690)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, PathMovement(), if()

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine, MissionEnums.cs, MissionEnums.cs

### Community 2524 - "Entity (Community 2524)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, AccountUpdate(), if()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, WaypointMovement(), if()

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, NpcSpecialType.cs, Perpetuum.Zones.NpcSystem

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PresetChannelRoles.cs, PresetChannelRoles.cs

### Community 2519 - "Entity (Community 2519)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, Perpetuum.ExportedTypes, ExtensionNames.cs

### Community 2518 - "Entity (Community 2518)"
Cohesion: 1.00
Nodes (3): NewEntityViewModel.cs, NewEntityViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs, Perpetuum.Services.Channels

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, LootContainerType.cs, Perpetuum.Services.Looting

### Community 2520 - "Entity (Community 2520)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, if(), foreach()

### Community 2516 - "Entity (Community 2516)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, if(), AggressorAI()

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcTemplateType.cs, NpcTemplateType.cs

### Community 2528 - "Entity (Community 2528)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, Perpetuum.Zones.Terrains.Materials, MaterialType.cs

### Community 2525 - "Entity (Community 2525)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, if(), BaseSetDockingRights()

### Community 2715 - "Entity (Community 2715)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2718 - "Entity (Community 2718)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2708 - "Entity (Community 2708)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2712 - "Entity (Community 2712)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2707 - "Entity (Community 2707)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2710 - "Entity (Community 2710)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2714 - "Entity (Community 2714)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2716 - "Entity (Community 2716)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2719 - "Entity (Community 2719)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2720 - "Entity (Community 2720)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2711 - "Entity (Community 2711)"
Cohesion: 1.00
Nodes (2): StreamExtensions.cs, if()

### Community 2717 - "Entity (Community 2717)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2721 - "Entity (Community 2721)"
Cohesion: 1.00
Nodes (2): Perpetuum.Services.TechTree, LogType.cs

### Community 2722 - "Entity (Community 2722)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2713 - "Entity (Community 2713)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2706 - "Entity (Community 2706)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2709 - "Entity (Community 2709)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

