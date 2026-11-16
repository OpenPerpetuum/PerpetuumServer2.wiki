# Graph Report - src  (2026-11-16)

## Summary
- 20785 nodes · 35110 edges · 2742 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `RemoveModule` - 3 edges
2. `EquipmentSetRepository` - 3 edges
3. `UnpackItems` - 3 edges
4. `SetItemName` - 3 edges
5. `ListContainer` - 3 edges
6. `UnstackAmount` - 3 edges
7. `RelocateItems` - 3 edges
8. `ILootItemRepository` - 3 edges
9. `IWeatherService` - 3 edges
10. `LootItemRepository` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (75): AdminCommandHandlers.cs, SetRoamingMode(), SetMaxSessions(), UnlockAllEP(), Unknown(), ZoneRandomFillGroundType(), ZoneLockLayers(), ZonePlaceWall() (+67 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, OnUpdated(), OnUpdate(), CoreProperty(), CalculateValue(), CanBeKilled(), ApplyPvPEffect() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, SpawnRewardItems(), SetRewardDivider(), Perpetuum.Services.MissionEngine.Missions, OnMissionStarting(), PayOutMission(), InsertMissionLog(), Init() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, AddToWallet(), AddExtensionPointsBoostAndLog(), Perpetuum.Accounting.Characters, IsRobotSelectedForOtherCharacter(), IsSystemCharacter(), foreach(), Exists() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, ApplyInvulnerableEffect(), AcceptVisitor(), Player(), OnUpdateToDb(), Perpetuum.Players, OnUnitBroadcastPacket(), OnRemovedFromZone() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, DrillMineralRandomTarget(), DealWithCPRGGenerators(), GetLevelMultiplier(), HarvestPlantRandomTarget(), TryScaleByTypeOrCopyPrimaryQuantity(), TryGetResearchableItemFromResearchTarget() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, SetName(), SetColor(), SetMemberRole(), AddMember(), IsMember(), IsNameOrNickTaken() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, Increase(), if(), foreach(), Create(), CheckPinCode() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, GetArtifactType(), foreach(), ScanContainerEventInfo(), ReachPositionEventInfo(), ReachPositionZoneTarget(), PopNpcZoneTarget() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, ReadPositionArray(), ReadPosition(), while(), Position(), Perpetuum.GenXY, Point() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, if(), GetWallet(), GetPenaltyPointsSum(), GetLockedEpByCharacters(), AccountManager(), GetBoostedExtensionPoints() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, TerrainUpdateNotifier(), foreach(), for(), HandlePutLoot(), HandlePing(), Stop(), Start() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, FindArtifactMissionTarget(), FetchItemRandomTarget(), HarvestPlantMissionTarget(), GenerateMissionTargetFromConfigRecord(), switch(), SummonNpcEggMissionTarget() (+37 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, DropLootToZoneFromBase(), DeletePBSDockingBase(), CreatePBSDockingBase(), CollectFacilityNodeLevelFromInComingConnections(), GetPBSObjectDefinitionFromCapsule(), GetPBSLog(), SendBaseDestroyed() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, SearchForPossibleSpots(), SearchForMinimalAmountOfStructures(), TryGetResearchableItemFromResearchTarget(), TryScaleByTypeOrCopyPrimaryQuantity(), LookupPrimaryDefinitionOrSetFromPools(), LookUpPrimaryDefinitionOrSelectPlantMineralDefinition(), LookUpPrimaryDefinitionOrSelectRandomCalibrationProgram() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, ScheduleCollectRend(), return(), default(), CorporationManager(), IsJoinAllowed(), IsInJoinOrLeave() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): Outpost.cs, GetIntrusionEffectLog(), GetInfoDictionary(), GetFacilityPointsSpent(), GetIntrusionCorporationLog(), ClearSiteMessage(), AppendSiteInfoToPacket(), ApplyEffect() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, PBSResearchKitForgeFacility(), PBSReprocessorFacility(), PBSRepairFacility(), StartCPRGForge(), ReturnReservedItems(), GetSlotExtensionBonus() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, Reprocess(), return(), ResearchItem(), FacilityOnOff(), EnqueueProductionMissionTarget(), EnqueueNextRoundProduction(), QueryCPRGForge() (+36 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, AdvanceTarget_MineralDrilled(), AdvanceTarget_LootItem(), AdvanceTarget_MassProduce(), return(), ReadSuccessInfo(), PrepareInfoDictionary(), Perpetuum.Services.MissionEngine.MissionTargets (+35 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, DoEnter(), Enter(), DoReinforceEndCheck(), CalculateReinforceEnd(), AddToDictionary(), catch() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, GetGeoscanDocumentByMineral(), GetIssuerById(), GetExtensionSelectorByCategory(), IsTargetSelectionValid(), ListMissionTypes(), GetTargetByStructureUnit(), GetStartItems() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_find_artifact(), Visit_MissionTarget_fetch_item(), Visit_MissionTarget_drill_mineral(), Visit_MissionTarget_dock_in(), Visit_MissionTarget_use_switch(), Visit_MissionTarget_use_itemsupply(), Visit_MissionTarget_teleport() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, GetAverageHistory(), FulfillSellOrderInstantly(), FulfillBuyOrderInstantly(), foreach(), GetWeekStart(), GetVendorEid(), GetTax() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, switch(), SetDeconstructionRight(), SetOnlineStatus(), OnUpdateToDb(), OnRemovedFromZone(), OnUpdate() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, OnError(), OnStateChanged(), Perpetuum.Modules, HandleException(), Finish(), ForceIdleState() (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.05
Nodes (37): Position.cs, GetWorldPosition(), IsEqual2D(), GetTwentyFourNeighbours(), IsTileChange(), IsValid(), IsNeighbouring2DInt(), RotateCCWWithTurns() (+29 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, OnMissionFailure(), MissionInProgress(), InitSearchOrigin(), InitStaticInfos(), AddStaticInfoDictionary(), AddParticipantsToInfo(), CleanUpAllTargets() (+28 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): Robot.cs, OnLockError(), OnEnterZone(), OnDeleteFromDb(), VisitRobotComponents(), UseItem(), VisitModules(), ToDictionary() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, SendMessage(), SelectCharacter(), Send(), ISession, HandleRsaPacket(), if() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, GetInt64(), GetInt16(), GetInt32(), Read(), Perpetuum.Tests.Fakes.Data, NextResult() (+25 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, Visit(), SendEventToNetwork(), SetWeight(), ToDictionary(), Perpetuum.Zones.PBS.Connections, PBSConnectionHandler() (+25 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (32): SeasonRepository.cs, TryMarkSeasonAnnouncementSent(), GetSetMemberDefinitions(), GetObjectives(), GetPackageItems(), GetParticipantRankings(), AddObjective(), AddTier() (+24 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, RefreshCache(), SeasonService(), SelectDailyPool(), BuildSeasonAnnouncementParts(), AnnounceDailyPool(), AnnounceLeaderboard() (+24 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, ToDictionary(), Scale(), ResolveLocation(), SetPositionComponents(), while(), GenerateMyDictionary(), FilterWork() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, action(), CreateStructuresMap(), CreatePlayersMap(), CreateSlopeBitmap(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawMissionTargetsOnGraphics(), HandleRequest() (+24 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, Rift(), RemoveFromZone(), RiftActivator, SetTarget(), SetConfig(), SetDespawnTime() (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, VALUES(), ToDictionary(), SetRunningProductionId(), ToString(), LoadById(), IsAtZero(), ListCalibratedLines() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, SetGroup(), Position(), ProcessIndustrialTarget(), OnTileChanged(), OnPropertyChanged(), OnRemovedFromZone(), OnDamageTaken() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): Mill.cs, GetAdditiveComponentForTime(), GetFacilityInfo(), GetLinesList(), CalculateProductionPrice(), CalculateFinalProductionTimeSeconds(), CalculateFinalTimeMultiplier(), CreateWithRandomEID() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, IsOnGammaZone(), IsInDockingRange(), IsInRangeOf3D(), IsDockingAllowed(), GetPublicCorporationHangarStorage(), GetPublicContainerWithItems() (+23 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): Outpost.cs, SetDockingControlDetails(), RefreshEffectBonus(), SendSiteInfoToOnlineCharacters(), InsertIntrusionLog(), InsertDockingRightsLog(), InsertIntrusionEffectLog(), InitStabilityListener() (+22 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, ReadLong(), ReadInt(), ReadGuid(), AppendObject(), AppendDouble(), AppendBool(), AppendArea() (+22 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, AddChild(), GetFacilityPoint(), GetFacilityInfo(), EndProduction(), GetFacilityBonus(), SetConnected(), ToString() (+21 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, WarmupEnergyState(), ToDictionary(), SendMessageToProductionEngineOnConnection(), SetProductionFacilityNodeHelper(), RefreshInfo(), PBSProductionFacilityNode() (+21 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, GetLock(), CancelLock(), foreach(), AddLock(), IsInLockingRange(), if() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, DrillMineralMissionTarget(), DockInMissionTarget(), AcceptVisitor(), ScanMineralMissionTarget(), ScanContainerMissionTarget(), ResearchMissionTarget() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, GetAdvertisedTransportAssignments(), DockingBaseKilled(), DeliverTransportAssignmentAsync(), Get(), GetCountInfo(), GetAssignmentCount(), GetAverageTimeInPast20Days() (+20 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, GetByMarketEids(), GetByMarket(), GetByDefinition(), GetAllByDefinition(), Get(), GetAll() (+20 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, if(), HandleMoveForward(), HandleClosingSocket(), HandleLogout(), SendPacket(), SendCancelLogoutPacket(), SendBeam() (+19 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, OnEnterZone(), OnDeviceCreated(), OnDead(), CheckDeploymentAndThrow(), GetDespawnHelper(), GetAllPossibleMembersToInfom(), AcceptVisitor() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, Transfer(), SetVoteTopic(), StartVote(), Leave(), IsMember(), GetVotes(), Get() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, MissionTargetAdvancedSingle(), MissionTargetAdvanced(), MissionTargetAdvancedAsync(), SendRunningMissionListAsync(), ProcessTargetAdvancementLocked(), ProcessOneAdvancedTarget() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, SendNodeDead(), Perpetuum.Zones.PBS, return(), IPBSObject, IPBSFeedable, IPBSCorePump (+19 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertLongArray(), ConvertIntList(), ConvertGenxyString(), ConvertPoint(), ConvertPosition(), ConvertPositionArray(), Deserialize() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.08
Nodes (26): Container.cs, UnstackItem(), ToDictionary(), TraverseForStructureRootEid(), TrashItems(), Perpetuum.Containers, IsLogSkipped(), OnSaveToDb() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.08
Nodes (26): Character.cs, GetExtensionBonusWithPrerequiredExtensions(), GetCurrentDockingBase(), GetExtensionBonus(), GetCurrentZone(), Equals(), GetCacheKey(), Get() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, ReturnReservedItems(), StartPrototype(), return(), CancelProduction(), CalculatePrototypeTimeSeconds(), CalculatePrototypePrice() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): Zone.cs, SetGang(), Start(), RemoveUnit(), Zone(), ToString(), Update(), Enter() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, GetChannelByName(), GetAllChannels(), GetBannedCharacters(), DiscordPinnableMessage(), DeleteChannel(), DiscordPayload, Perpetuum.Services.Channels (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, RemoveViewer(), UnRegisterCharacterFromDocument(), GetDocumentConfig(), GenerateResultFromDocuments(), GetAmountByType(), foreach() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, IBulletinHandler, GetEntryOwner(), GetNewBulletinEntries(), GetBulletinList(), SendBulletinUpdate(), return() (+18 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): SAP.cs, GetPlayerTopScores(), GetPlayerInfo(), GetPlayersWithScore(), GetPlayerScore(), SAP(), Perpetuum.Zones.Intrusion, RemoveFromZone() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, RemoveTierRow(), SeasonWizardViewModel(), RemoveLeaderboardRow(), RemoveObjectiveRow(), Next(), BuildSeasonScript(), Back() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, SetDefinitionAsCPRGFromPool(), ScalePrimaryQuantityByType(), ScaleNpcAmount(), ScalePlantFruitAmount(), ScaleQuantityWithMissionLevel(), SetSecondaryDefinitionFromMissionItemsPool(), SetDefinitionAsNpcFromPool() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (25): Entity.cs, SetMaxHealth(), Perpetuum.EntityFramework, RebuildTree(), RemoveChild(), Save(), ClearChildren(), AddChild() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, InsertProductionInProgess(), GetRunningProductionsByFacilityAndCharacter(), GetResultingAmount(), HasAccess(), return(), Perpetuum.Services.ProductionEngine, LoadReservedItems() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, NpcBossInfo(), HandleBossOutpostDeath(), HandleBossOutpostAggro(), if(), OnSafeDespawn(), OnDeAggro() (+17 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, DecreaseBonus(), Factory(), CollectRunningGangMissions(), MissionInProgressCollector(), GetRunningMissionsInfo(), MissionBonus(), Initialize() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, RemoveTier(), RemoveLeaderboardReward(), QueueSaveTier(), RemoveObjective(), SeasonDetailViewModel(), SaveGeneral(), CanExport() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, Perpetuum.Zones.PBS, OnUpdate(), OnRemovedFromZone(), OnUpdateToDb(), TakeOver(), SetOnlineStatus() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, ThrowIfError_passes_NoError_through_and_throws_on_anything_else(), ThrowIfEqual_throws_on_equality_and_returns_the_value_otherwise(), ThrowIfEqual_invokes_the_exception_action_before_throwing(), ThrowIfError_invokes_the_exception_action_before_throwing(), ThrowIfType_rejects_the_named_type_and_passes_anything_else(), ThrowIfNull_throws_on_null_and_returns_the_value_otherwise() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, IPlantHandler, GetNextArea(), if(), GetNewArea(), ScanZone(), PopulateZone() (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, FindNewAttackPosition(), FindNewAttackPositionAsync(), Enter(), foreach(), UpdateIndustrialTarget(), UpdatePrimaryTarget() (+16 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, DrawResultOnBitmap(), CheckConditionsAroundPosition(), CleanUpOneSpot(), DrawEllipseOnPoint(), AccuracyInfo, switch() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, VoteEntry, VoteHandler, Vote(), UpdateTopic(), values(), ToDictionary() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, if(), FindSpawnPosition(), foreach(), GetAllMembers(), Exit(), SpawnState() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, MissionUpdateOnTileChange(), MissionNew(), ResetMissionHandler(), Perpetuum.Services.MissionEngine, AnyTargetForEventInfo(), GetKioskMissionInfo(), Factory() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, WeaponModule(), VisitUnitLock(), DealDamageToPosition(), AcceptVisitor(), CheckAccuracy(), AddProperty() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, foreach(), FindNewAttackPosition(), FillModuleActivators(), FindNewAttackPositionAsync(), SelectPrimaryTarget(), Perpetuum.Zones.NpcSystem.AI, ReturnToHomePosition() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, Announcement(), UnBan(), SetPassword(), SetTopic(), Talk(), KickOrBan() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, Initialize(), IsValidModuleSlot(), GetSlotFlagMask(), IsUsedSlot(), RobotComponent(), MakeSlotFree(), IsValidSlotTo() (+15 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, if(), MineralNode(), MineralNodeEventHandler(), InitValus(), SetValue(), OnUpdated() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.18
Nodes (22): FileSystem.cs, FileSystem.cs, WriteAllLines(), WriteAllBytesAndMD5(), WriteAllBytes(), AppendAllLines(), FileSystem(), CreatePath() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, Initialize(), GetLock(), GetBeamType(), InitAmmo(), ForceUpdate(), AcceptVisitor(), ToDictionary() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, RealMaxSlotsPerCharacter(), MoveItemsToStorage(), Perpetuum.Services.ProductionEngine.Facilities, OnDeleteFromDb(), StartResearch(), ResearchQuery(), ResearchLab (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, LoadInsurancePrices(), InsuranceList(), IsItemInsuredByCharacter(), IsPrivateInsured(), GetInsurance(), GetInsurancePrice(), GetInsuranceState() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, TileUpdateInfo(), switch(), TerrainUpdateMonitor(), TerrainUpdateInfo(), UnsubscribeLayerUpdatedEvents(), OnTileUpdated() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, ProductionProcessor(), RemoveFacilityFromCache(), RemoveFromRunningProductions(), ForceEndProduction(), GetFacility(), foreach(), if() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): Player.cs, UpdateVisibility(), switch(), UpdateCombat(), SetCombatState(), if(), DockToBase(), DieAndDropLoot() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, GetAllDefaultMarketsEids(), foreach(), catch(), GetPriceCollectorByMarket(), GetAveragePriceByMarket(), GetAllVisibleMarketsFor() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, catch(), AcceptVisitor(), AddLogEntry(), AddItem(), using(), CorporateHangar, CollectHangarRent() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, IsMyTarget(), GetDebugInfo(), foreach(), GetTargetUnits(), return(), Perpetuum.Zones.PBS.EffectNodes, PBSEffectNode() (+14 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, while(), Perpetuum.AdminTool.Export, return(), var(), AddEquipmentSetThresholdsAsync(), AddEquipmentSetMembersAsync() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, GetEpForActivityHistory(), FreeLockedEp(), GetEPData(), GetActiveCharactersCount(), ExtensionSubscriptionStart(), AddExtensionPointsSpent() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, areaAction(), action(), CountPlantsInArea(), ForEachAll(), DamageToPlant(), ForEachAreaInclusive(), GetPlantPositionsInArea() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): Item.cs, while(), UnstackAll(), StackToOrThrow(), return(), ToDictionary(), Perpetuum.Items, Item (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget(), Perpetuum.Services.MissionEngine.MissionTargets, Init(), PerpetuumException(), Visit_RandomMissionTarget(), Visit_MissionTarget_RND_use_switch(), Visit_MissionTarget_RND_use_itemsupply() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, MainViewModel(), InitializeLookupsAsync(), foreach(), Logout(), SeasonRepository(), PackageRepository(), OpenSettings() (+13 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, InitArtifactInfos(), if(), InitMissionConstants(), InitGeoscanDocuments(), CollectRandomMissionsByLocation(), ChechBranchingMissionTargets(), CollectConfigMissionByLocation() (+13 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, SpreadAssistThreatToNpcs(), Perpetuum.Units, KillAll(), SendPacketToWitnessPlayers(), GetBlockingRadiusOrDefault(), AddDirectThreat(), AddEffectsDebugInfo() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, RemoveFromZone(), _pbsUnit_Dead(), PBSObjectHelper(), Perpetuum.Zones.PBS, using(), DropLootToZoneFromBase(), DropLootToZone() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, AddNewMissionInProgress(), AddMissionInProgress(), foreach(), catch(), CacheRunningMissions(), CheckBonusExpire(), using() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, ActiveRawCoreState(), ActiveCoreUserNodeState(), Init(), IEnergyState, ICoreUseHandler, IEnergyStateFactory, VisitEnergyState() (+13 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, UpdateToDb(), PerpetuumException(), return(), Perpetuum.Services.MissionEngine.TransportAssignments, RetrieveToBasePublicContainer(), ToPrivateDictionary(), TakeCollateral() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, catch(), ArgumentOutOfRangeException(), FindMissionOwnerByGuid(), ForEachTargetDoSomethingByType(), FindIndustrialMissionGuidWithConditions(), GenerateMissionAtLocationReport(), RenumberDisplayOrders() (+12 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, UpdateHostile(), ToGuardCombatDroneAI(), ToRetreatCombatDroneAI(), Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, IsAttackable(), GetPrimaryUnitLock() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.10
Nodes (20): Channel.cs, Perpetuum.Services.Channels, RemoveMember(), foreach(), IsOnline(), switch(), SetMember(), SetTopic() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, LockHostile(), GetCoreMinimumFromModules(), HandlePBSEvent(), GetDebugInfo(), OnRemovedFromZone(), OnDead(), ModifyConstructionLevel() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, InitLockHander(), GetPrimaryLock(), GetLocks(), GetSecondaryLocks(), GetLockByUnit(), GetLock() (+12 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, HandleDockingBaseDead(), GetCapsuleDefinitionByPBSObjectDefinition(), InsertPBSLog(), if(), CheckZoneForDeployment(), CheckRangeToOtherBases(), for() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.11
Nodes (19): Mission.cs, AcceptVisitor(), RandomMission(), MatchStandingToLevel(), Init(), GetTypeRelatedExtensionBonus(), Perpetuum.Services.MissionEngine.Missions, GetPossibleSuccessorMissionIds() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, UseRemoteChannel(), while(), OnRemoteChannelDeactivated(), HasFreeBandwidthFor(), GetRemoteChannelByEid(), if() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, ToString(), CompareGang(), CanInvite(), CanSetRole(), CanKick(), GetOnlineMembers() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, switch(), UpdateProperty(), using(), AcceptVisitor(), AddProperty(), CalculateEp() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, GetPlantInfo(), GetBlockInfo(), GetNewPlantRule(), foreach(), Clone(), action(), CheckKillDistance() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, SteamEncryptedAppTicket_GetTicketAppID(), SteamEncryptedAppTicket_BUserIsVacBanned(), SteamEncryptedAppTicket_BUserOwnsAppInTicket(), SteamEncryptedAppTicket_BIsTicketForApp(), SteamManager(), UnixTimeStampToDateTime() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, SendClientMessageOnComplete(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers, OnCompleted(), GetPlayer(), CheckPvpState() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, Repair(), Pack(), PackMany(), Perpetuum.Items, if(), GetOwnerAsCharacter() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, OnConnectionCreated(), GetDebugInfo(), IsGoodHighwayTarget(), GetOutgoingLiveSegments(), OnUpdate(), OnDead(), OnEnterZone() (+11 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, SendPacketToLooters(), PutLoots(), SendLootListToLooters(), PinCodePacketBuilder(), foreach() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, SendByCorporationRole(), Perpetuum, MessageSender(), ProcessMessageQueue(), SendToClient(), SendToAll() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, InsertGammaPlasmaOrders(), Init(), if(), GetMaxReactorPlasmaPrice(), CheckBuyOrderCounts(), CashInMarketFee() (+11 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.11
Nodes (18): Npc.cs, using(), Tag(), UpdateUnitVisibility(), UpdateVisibility(), GetTagger(), IsHostileFor(), HandleNpcDead() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, GetKey(), FromRecrod(), GetBonusTimeMultiplier(), GetBonusTimeSeconds(), SaveToDb(), Perpetuum.Services.MissionEngine.MissionBonusObjects (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithPoints(), StabilityAffectBuilder(), WithOverrideRelations(), StabilityAffectingEvent, WithOutpost(), Build() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, IsPlantOnMaximumState(), GetHealthRatio(), HealPlant(), if(), IsHealthOnMaximum(), return() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, LoadCloneAsync(), nameof(), OnCloneChassisChanged(), NewRobotDialogViewModel(), OnCloneLegChanged(), OnCloneSourceChanged(), Perpetuum.AdminTool.ViewModels (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, IsUpdatable(), GetStateMessage(), if(), HandleMessage(), GetOutpostName(), BuildTopicFromState() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, Update(), ResetSpawnTimer(), ToString(), SpawnRandom(), AddConfigs(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.11
Nodes (18): NewRobotDialog.xaml.cs, Close(), InitializeComponent(), NewRobotDialog(), PickCategoryMain_Click(), PickPrototypeCategory_Click(), PickPrototypeAttribute_Click(), PickCategoryLeg_Click() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, GetPrimaryTerrainLock(), Exit(), foreach(), FillModuleActivators(), Update(), ToEscortIndustrialDroneAI() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, RemoveNode(), Update(), OnNodeExpired(), MineralLayer(), MineralNode(), OnNodeDecrease() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, DeleteAll(), Delete(), Get(), ILootItemRepository, IsEmpty() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.22
Nodes (18): IFileSystem.cs, IFileSystem.cs, WriteAllLines(), WriteAllBytesAndMD5(), WriteAllBytes(), ReadAllBytes(), ReadAllText(), ReadAllLines() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, Perpetuum, Min(), Max(), Normalize(), LimitWithFalloff(), CosineInterpolate(), RotateLeft() (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, AddToDictionary(), CanHandleMissionEvent(), AttachToNpc(), AddDirectPresenceToPosition(), Perpetuum.Services.MissionEngine.MissionTargets, IZoneMissionTarget, OnPresenceExpired() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, HasEffectOrPending(), Cancel(), Create(), CancellableDespawnHelper(), DespawnStrategy(), Update() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, AddTechTreeNodePricesAsync(), AddPrototypesAsync(), AddTechTreeAsync(), AddItemResearchLevelsAsync(), AddEnablerExtensionsAsync(), AddBeamAssignmentAsync() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, Build(), WithOk(), WithException(), ToOnlineCharacters(), WithEmpty(), ToClient(), Perpetuum (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, using(), UpdatePlayerState(), transaction(), if(), ApplyDespawn(), DoDespawnAction() (+10 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, LogOpen(), HandleSparkTeleportDevice(), if(), LogActivation(), UseLotteryItem(), using() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, AcceptVisitor(), OnUpdate(), if(), OnActiveCycle(), GetKickStartCoreRatio(), WriteLog(), ToActiveState() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, ToHomeAI(), SelectSupportTarget(), ToAggressorAI(), SnapshotFriendlyPositions(), for(), Exit(), FindSupportPosition() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, Backtrace(), AStarFinder(), AStarLimited(), ToString(), Perpetuum.PathFinders, OnPathFinderDebug() (+9 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, UseRemoteChannel(), SyncRemoteChannels(), Perpetuum.Modules, RemoteControllerModule(), SetupEffect(), CreateAndConfigureRcu() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, CalculateFinalReward(), CalculateAllRewards(), CalculateEstimation(), SelectRewards(), MissionRewardItemSelector(), MissionStandingChangeCalculator() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, GetRepairRatio(), GetFacilityInfo(), GetMaterialExtensionBonus(), GetRepairPrice(), return(), Repair (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, ExportEntityAsync(), ApplySelectedCategoryToCurrentRow(), EntitiesViewModel(), CanExport(), OnSelectedCategoryNodeChanged(), MatchesFilter(), OnIsLoadingChanged() (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, FindResearchKitDefinitionByLevel(), CheckReprocessCondition(), DeleteComponentFromSql(), DeleteAllComponentsFromSql(), SearchForAvailableComponents(), ProductionLogList(), Perpetuum.Services.ProductionEngine (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.12
Nodes (17): Market.cs, ForceInsertAveragePrice(), AddCentralBank(), FiniteVendorBuyOrderTakesTheItem(), BuyOrderFulfilledToCharacter(), RecordWeeklyRawMatPurchase(), MarketTaxHelper(), Market() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (17): Container.cs, RemoveItem(), ReloadItems(), RelocateItems(), RelocateItem(), AddItem(), GetItem(), foreach() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, ContractAnnotationAttribute(), AspMvcAreaAttribute(), BaseTypeRequiredAttribute(), AspMvcControllerAttribute(), StringFormatMethodAttribute(), PathReferenceAttribute() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, Update(), Get(), CreateLootItemFromRecord(), Delete(), DeleteAll() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, Update(), LoadTree(), LoadRawTree(), Perpetuum.EntityFramework, GetChildrenCount(), GetChildByDefinition() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, VisitBlurTerraformingOperation(), VisitLevelTerraformingOperation(), while(), VisitSingleTileTerraformingOperation(), tileAction(), ProduceDirection(), TerraformingOperation() (+9 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, UpdateOwnerToSql(), UpdateValidUntil(), WriteBody(), Delete(), CreateNewToSql(), GetRegisteredDictionary(), OnCreate() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, NatureCube(), if(), KillOnDistance(), GrowPlants(), ValidatePlants(), SpawnPlants(), SetPlantInfo() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, LootItem(), if(), Create(), Build(), SetRepackaged() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, IsHostile(), if(), foreach(), IndustrialDrone(), Save(), OnBeforeRemovedFromZone() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, GetTargetUnits(), CollectCoreConsumption(), Exit(), EmitState(), Enter(), PBSEffectSupplier (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, foreach(), CleanValidSessions(), Equals(), DoUpdate(), Update(), RemoveExpiredOrphansFromZone() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, OnUpdate(), OnFlockAllMembersDead(), OnFlockAdded(), OnFlockRemoved(), OnPresenceExpired(), if() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, IsAffectsAverage(), GetMarket(), if(), GetValidModifyInfo(), Cancel(), ToString() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_fetch_item(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionStructureTarget(), Visit_MissionTarget_RND_drill_mineral(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget_RND_lock_unit() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, SetSelectableSpotAmount(), Save(), Perpetuum.Services.MissionEngine, SetFindRadius(), FromRecord(), CountSelectableByType(), CountSelectableSpots() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): CustomDictionaryTests.cs, CustomDictionaryTests.cs, DuplicateLanguageIdsDisableLoadRegardlessOfOrder(), CustomDictionary(), DuplicateKeysKeepFirstValueAndAllowLoadingToContinue(), CustomDictionaryTests, BaseFiltersFallbackAndLocalOverridesWin(), BadLocalAndUnrelatedJsonDoNotPreventOtherLanguagesLoading() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, ZoneRelicManager(), MakeRelic(), foreach(), if(), GetNextRelicType(), Stop() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, AbortMissionByRequest(), SendRunningMissionListAsync(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, SendRunningMissionList(), RunningMissionList(), MissionStartFromFieldTerminal() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, CreateBeam(), CheckEnablerEffect(), catch(), Perpetuum.Modules, OnGathererMaterial(), LargeDrillerModule() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, GetAssignmentInfo(), AddItem(), ClearAssignmentId(), CheckSubmitConditionsAndThrowIfFailed(), IsDeleteAllowed(), GetItems(), Perpetuum.Containers (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, ExpireWave(), CheckState(), ComputeFieldPercentConsumed(), CleanupAllAttackers(), GetHomePos(), FindSpawnPosition() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, UpdateProperty(), OnGathererMaterial(), switch(), Perpetuum.Modules, GenerateHeat(), CreateBeam(), Extract() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.12
Nodes (16): Flock.cs, GetHomePosition(), for(), GetBehavior(), foreach(), RemoveAllMembersFromZone(), GetSpawnPosition(), OnMemberDead() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, NextString(), NextFloat(), NextLong(), NextInt(), Perpetuum, return() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, LootGeneratorItemInfo(), LoadIntrusionLootInfos(), LoadFlockLootInfosFromDb(), LoadNpcLootInfosFromDb(), IntrusionLootInfo(), GetNpcLootInfos() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, CreateAltitudeBitmap(), CreateAndSave(), CreateMissionMapByLevels(), CreatePlantMap(), DrawPassableInGreen(), CreateTeleportDecorMaps(), DrawNpcFlocksOnGraphic() (+8 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, GetCostFromSparkTeleports(), GetCostFromDescriptions(), GetCommon(), GetAllSparkTeleports(), SparkTeleportHelper(), Perpetuum.Services.Sparks.Teleports (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, ConnectionStringSupportTests, Every_rejected_keyword_is_reported_in_one_pass(), Keywords_that_still_carry_meaning_are_reported_too(), Keyword_matching_ignores_case(), Absent_or_blank_input_reports_nothing(), A_reported_keyword_can_be_found_in_the_original_string() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, OnUpdate(), if(), MobileTeleport(), OnEnterZone(), ToDictionary(), SetDespawnTime() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, RollNextSpawnTime(), MakeRelic(), IsValidPos(), Perpetuum.Services.Relics, GetRelicListDictionary(), ForceSpawnRelicAt(), GetNextRelicType() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, for(), GetNextWeather(), GetRandomWeather(), GetCurrentWeather(), WeatherInfo(), WeatherService() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, EntityRepository(), foreach(), if(), LoadFieldsAsync(), Load(), LoadAsync() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, ResetSparks(), GetUnlockedSparkData(), IsSparkUnlocked(), Perpetuum.Services.Sparks, PerpetuumException(), GetSpark(), ConvertCharacterWizardSparkIdToSpark() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteLong(), WriteEscapedString(), WriteFloatBytes(), WriteInteger(), WriteString(), WriteToken(), WriteULong() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, RecalculateNowAsync(), QueueSave(), Perpetuum.AdminTool.ViewModels, OnIsRecalculatingChanged(), OnIsLoadingChanged(), ReloadAsync() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, CheckReinforcements(), CheckMessage(), CheckState(), CleanupAllAttackers(), GetHomePos(), FindSpawnPosition() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, OnAction(), OnError(), if(), ConsumeAmmo(), BlobEmissionRadiusProperty(), AddProperty() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, foreach(), if(), for(), LoadFlocks(), SpawnRandomFlock(), Update() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, Discard(), ExportTemplateAsync(), MatchesFilter(), OnFilterTextChanged(), RemoveRow(), OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, RemoveSpecialCharacters(), return(), RemoveComment(), Perpetuum, IsEmail(), IsNickAllowedForPlayers() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.13
Nodes (15): Gate.cs, PerpetuumException(), OnEnterZone(), OnRemovedFromZone(), Perpetuum.Zones.Gates, Save(), UseItem(), ToDictionary() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, AppendTarget(), AppendByte(), AppendInt(), AppendLong(), Packet(), if() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildInsert(), BuildDeactivate(), BuildDeleteObjective(), BuildDeleteTier(), BuildUpdateObjective(), BuildUpdateLeaderboardReward(), BuildUpdate() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, while(), SetMany(), ToString(), SetAll(), Perpetuum.Zones.Terrains, Set() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, Perpetuum.Zones.FieldEffectGenerators, SetDespawnTime(), CheckDeploymentAndThrow(), FieldStealthEffectGenerator(), foreach(), ApplyFieldEffect() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, Perpetuum.Services.MissionEngine, RunTestParallel(), while(), LoadTerminalPositions(), if(), Init() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, switch(), UpdateState(), Strip(), foreach(), BuildTopicFromState(), for(), BuildChatAnnouncement() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, Get(), Exists(), foreach(), EntityDefaultReader(), LoadAll(), GetByEid() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, while(), ZoneTerraformTest, using(), AreaTestProgramCodeSourceMethod(), GetSlopeFromBuffer(), CheckOneTileBySlope(), CalculateSlopeByAltitude() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, RemoveEffectsByCategory(), RemoveEffectsByType(), GetEffectByToken(), ContainsOrPending(), EffectPropertyUpdateHelper, CanApplyEffect(), ProcessNewEffects() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, OnValidateClick(), OnSaveClick(), OnStructuredEditClick(), OnReloadClick(), OnNewClick(), OnDeleteClick() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, EnableModifiers(), WithRadiusModifier(), WithDurationModifier(), WithRadius(), WithPropertyModifiers(), WithToken(), SetType() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, UpdatePlayerVisibility(), ToDebugDictionary(), Perpetuum.Services.Relics, OnRemovedFromZone(), isLifeSpanExpired(), OnUpdate(), IsAlive() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadActiveLast7DaysAsync(), LoadTiersAsync(), LoadObjectivesAsync(), LoadTierDistributionAsync(), LoadParticipantCountAsync(), LoadTop10LeaderboardAsync(), Perpetuum.AdminTool.Seasons (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, catch(), OnSelectedRowChanged(), MatchesFilter(), OnRowPropertyChanged(), OnFilterTextChanged(), ResolveEntityName(), ReloadAsync() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, Stop(), while(), Update(), return(), ProductionManager(), RefreshPBSFacility() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, RemoveUnit(), IZoneUnitService, Perpetuum.Zones.ZoneEntityRepositories, RemoveDefaultUnit(), GetAll(), AddDefaultUnit() (+7 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, CanApplyEffect(), AddEffect(), OnZoneEffectAdded(), InitCollection(), if(), OnEnterZone() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, WeaponAmmo, GetExplosionRadius(), AddProperty(), CalculateCleanDamages(), GetCleanDamages(), UpdateCleanDamages() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, SuggestNextDefinition(), SaveAll(), TryAddNew(), RemoveSelected(), OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels, ReloadAsync() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, using(), if(), SeasonRepository(), for(), TierDistributionRow(), VALUES(), while() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, GetOrThrow(), DefaultAlliance, GetByCorporation(), Create(), GetCharacterMembers(), PrivateAlliance (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, Factory(), Build(), UseTimeout(), SetListable(), SetLandingSpot(), SetTargetRange(), SetSourceRange() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, OnPresenceExpired(), OnWaveSpawn(), InitStateMachine(), foreach(), GrowingPresence() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, WriteCommandsToFile(), TerrainFactory(), TryInitUpnp(), using(), WaitForStop(), GetContainer(), switch() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, GetDockingBase(), AddMember(), AddNewCharacter(), GetBySchool(), DefaultCorporation(), return() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, GetPublicContainer(), if(), OnRemovedFromZone(), GetFieldTerminalInfo(), Perpetuum.Units.FieldTerminals, FieldTerminal() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): AStarFinderReusable.cs, AStarFinderReusable.cs, ToString(), Node(), InvalidOperationException(), TestPath(), Perpetuum.PathFinders, if() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, LoadUnit(), GetPublicCorporationHangarStorage(), GetPublicContainer(), GetTrainingDockingBase(), GetStationService(), GetProductionFacilities(), GetMarket() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, TrySerialize(), ReadModules(), RobotTemplateEditorViewModel(), ToInt(), SerializeSlots(), Perpetuum.AdminTool.ViewModels, while() (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, RemoveThreshold(), RemoveMember(), ReloadAsync(), RenameSet(), Perpetuum.AdminTool.ViewModels, EquipmentSetsViewModel(), OnThresholdPropertyChanged() (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, EnergyStateFactory(), ActiveWork(), ApplyCurrentEffect(), ActiveEnergyState(), Enter(), if(), Init() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.14
Nodes (14): Area.cs, GetOffset(), ContainsInInnerCircle(), ForEachXY(), FromRectangle(), GetHashCode(), ToString(), IntersectsWith() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, FindNewCoverPositionAsync(), Enter(), Exit(), FindCoverPosition(), ToAggressorAI(), IsValidCoverPosition(), Point() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, UpdateDecorSql(), SpreadDecorDelete(), SpreadDecorChanges(), Perpetuum.Zones.Decors, SetDecor(), SampleDecorEnvironment() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, GravelConfiguration(), Delete(), for(), GetAll(), foreach(), AcceptVisitor() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, TranslationsView(), while(), OnSaveClick(), OnLanguagesChanged(), OnDataContextChanged(), OnReloadClick(), OnRemoveSelectedClick() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, var(), SeasonRedeliverLeaderboard(), SeasonStatus(), SeasonInfo(), SeasonForceEnd(), SeasonDeactivate(), SeasonAddObjective() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.14
Nodes (14): Egg.cs, RemoveFromZone(), Egg(), Perpetuum.Zones.Eggs, EndProgressBar(), OnUpdate(), SendBeamToPlayer(), UseItem() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, Delete(), ChannelMemberRepository, ChannelMember(), Perpetuum.Services.Channels, Update(), GetAllByCharacter() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, TerraformMultiModule(), SimpleTileTerraformingOperation(), OnAction(), LevelTerraformingOperation(), Perpetuum.Modules.Terraforming, PerpetuumException() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, Perpetuum.Zones.NpcSystem.Presences, if(), GetSummonerPlayer(), OnUpdate(), Init(), for() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, EscalatingPresenceFlockSelector(), EscalatingFlocksReader, IEscalatingFlocksReader, GetByPresence(), foreach(), GetMaxLevelForPresence() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, GetByEid(), CalculateVolume(), Get(), Exists(), EntityDefault(), ToString() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, LoadRedeemableItemById(), GetNonRedeemedCampaignIds(), GetMyRedeemableItems(), GetGoodiePacks(), ListGoodiePacks(), GetAll(), SetRedeemed() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, OnSelectedRowChanged(), MatchesFilter(), OnFilterTextChanged(), OnRowPropertyChanged(), catch(), RobotTemplateRelationsViewModel(), ReloadAsync() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, HasPosition(), GetPosition(), GetRate(), GetAll(), GetRelicInfo(), RelicSpawnInfoRepository() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, Generate(), CreateMineralNode(), FindStartPosition(), MineralNodeGeneratorBase(), IsInRangeOfBaseOrTeleports(), KeepOutDist(), IsValid() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, values(), MineralScanResultRepository(), MoveToFolderById(), Perpetuum.Zones.Scanning.Results, InsertOrThrow(), GetAll() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, Perpetuum.Services.Standing, StandingRepository, StandingInfo(), InsertStandingLog(), GetStandingForCharacter(), foreach() (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, GetStandingsList(), AddMany(), GetStandingLogs(), GetReputationFor(), CreateStandingsHolder(), ToDictionary(), ReloadStandingForCharacter() (+6 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, CreateGang(), ChangeLeader(), DisbandGang(), OnGangMemberRemoved(), Finish(), GangManager() (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, Timeout_is_propagated_to_the_command(), Perpetuum.Tests.Unit, ExecuteSingleRow_returns_the_first_row_and_null_when_there_are_none(), The_command_type_is_inferred_from_whether_the_text_contains_a_space(), The_default_timeout_is_thirty_seconds(), Parameters_are_passed_through_by_name() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, return(), RegisterDebugHandler(), Perpetuum.PathFinders, PathFinderNodePassableHandler(), ToString(), PathFinderDebugHandler() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, Perpetuum.Services.Relics, GetPosition(), ToDictionary(), SetPosition(), RelicInfo(), GetByIDFromDB() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.14
Nodes (14): SessionManager.cs, OnSessionRsaKeyReceived(), OnSessionDisconnected(), OnConnectionAccepted(), Get(), catch(), using(), Start() (+6 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, LoadCorporationInfo(), Perpetuum.Groups.Corporations, GetAllianceName(), GetByAlliance(), GetAllianceEidByCorporationEid(), IsAllianceDefault(), LoadAll() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, AddBodyPullThreat(), LookingForHostiles(), RecalculateMaxCombatRange(), CallingForHelp(), foreach(), if(), SmartCreature() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, InRange(), GetFieldTerminal(), HandleRequest(), CheckPvpState(), CheckFieldTerminalRange(), if() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, RefreshNowAsync(), LoadOrdersAsync(), LoadTradeListAsync(), Perpetuum.AdminTool.AutoMarket, LoadPricingTraceAsync(), LoadGatherBreakdownAsync(), LoadDerivedMaterialsAsync() (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Observable, Create(), foreach(), if(), Subscribe(), OnSubscribe() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, while(), UpdateOrDeleteItem(), UpdateProgess(), SubmitItem(), PlayerItemProgress, Perpetuum.Zones.Intrusion, GetItemInfo() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, Update(), Perpetuum.EntityFramework, LoadTree(), GetChildrenCount(), GetChildByDefinition(), CreateEntityFromRecord(), GetFirstLevelChildrenByOwner() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, SwitchZoneDegrade(), HandleLocalRequest(), if(), SendMessageToAll(), LockOrUnlockZoneLayers(), CheckZoneId(), catch() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, GetHomePos(), CleanupAllAttackers(), FindSpawnPosition(), foreach(), CheckMessage(), CheckState(), HandleMessage() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): FakeSession.cs, FakeSession.cs, CreateLocalRequest(), SendMessage(), ForceQuit(), Perpetuum.Tests.Fakes.Sessions, SelectCharacter(), HandleLocalRequest() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, RemoveAllOverheatEffects(), switch(), ProcessOverheat(), Perpetuum.Robots, lock(), Increase() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, Prepare(), Perpetuum.Tests.Fakes.Data, IndexOf(), RemoveAt(), ExecuteReader(), CreateParameter() (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, OnAction(), switch(), Perpetuum.Zones.Scanning.Modules, UpdateProperty(), if(), ConsumeAmmo() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, Perpetuum.Host, CreateShutdownTask(), CancelShutdown(), if(), HostShutDownManager(), SendToAll() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, Perpetuum.AdminTool.ViewModels, LoadCloneAsync(), InitializeAsync(), nameof(), NewItemDialogViewModel(), OnCloneSourceChanged(), SaveAsync() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, lock(), ActiveLayer(), if(), catch(), while(), RunAction() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, GetPrototypeDefinition(), CreateRefineResult(), Factory(), SearchForAvailableComponents(), Perpetuum.Services.ProductionEngine, ScaleComponents(), ProcessComponentRequirement() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, SetTargetFromConfig(), LookUpTargetFromConfig(), IsBetterThanOther(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb(), CheckTargetForForgeAndThrowIfFailed() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, Perpetuum.Zones.Terrains, GetVisibleArea(), if(), foreach(), ForceUpdateGrids(), UpdateHolderCell() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, ReloadAsync(), RemoveSelected(), PresencesViewModel(), SaveAll(), ResolveSpawnName(), MatchesFilter(), OnSelectedRowChanged() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, GetPosition(), GetRelicInfo(), ToDebugDictionary(), SetLoots(), RemoveFromZone(), IsAlive() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.29
Nodes (13): ConnectionActivityTests.cs, ConnectionActivityTests.cs, Concurrent_receives_do_not_lose_the_longest_gap(), A_connection_that_never_received_anything_reports_no_longest_gap(), A_new_connection_has_not_been_silent(), The_longest_gap_survives_shorter_gaps_that_follow_it(), The_gap_still_in_progress_does_not_count_towards_the_longest(), Perpetuum.Tests.Unit (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, OnDisconnected(), Dispose(), CreatePacket(), IsConnected(), fixed(), StartSending(), ReceiveCallback() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, if(), ListFolder(), catch(), DeleteMail(), foreach(), WriteToOutbox() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, DoAoeDamage(), DoAoeDamageAsync(), FindPassablePointInRadius(), CheckLinearPath(), ToWorldPosition(), ILayerFileIO, Perpetuum.Zones (+5 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, OnIsLoadingChanged(), foreach(), Perpetuum.AdminTool.ViewModels, QueueSaveBasketItem(), if(), EconomyMarketHealthViewModel() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, InsertDecorSql(), DeleteDecorSql(), Initialize(), foreach(), DrawDecorEnvironment(), UpdateDecorSql(), SampleDecorEnvironment() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, ArgumentOutOfRangeException(), foreach(), DisplayMissionSpotsProcess(), CollectMissionSpots(), Factory(), DoBeams() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, Perpetuum.Services.MissionEngine.AdministratorObjects, Reset(), RemoveMissionInProgress(), MissionInProgressCollector, AnyMissionOfCategotryAndLevelRunning(), IsMissionCurrentlyRunning() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.15
Nodes (13): CombatDrone.cs, IsHostilePlayer(), AddThreat(), IsHostileFor(), IsDetected(), HasCommandBotPrimaryLock(), UpdateUnitVisibility(), OnUnitLockStateChanged() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, GetPassablePositionFromDb(), FixZ(), CreateArea(), GetPosition(), GetZ(), SaveLayers() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, GetCategoryFlagsTree(), CategoryFlagsExtensions(), foreach(), GetCategoryFlagsMask(), return(), IsCategoryExists() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, RemoveItem(), SaveNewPackage(), Perpetuum.AdminTool.ViewModels, LoadSelectedDetailAsync(), OnSelectedPackageChanged(), OnFilterTextChanged(), NewPackage() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, while(), LoadVelocityAsync(), var(), return(), Perpetuum.AdminTool.Economy, LoadBasketAsync() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, Perpetuum.Groups.Alliances, IsAnyRole(), return(), switch(), GetAllRoles(), GetAllianceInfo() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, if(), OnApplyingEffect(), foreach(), OnAction(), ItemPropertyModifier(), RemoteCommandTranslatorModule() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.29
Nodes (13): CustomDictionary.cs, CustomDictionary.cs, while(), ReadDictionary(), Perpetuum, ReadNextToken(), InvalidDataException(), ICustomDictionary (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.15
Nodes (13): Position.cs, GetUlongHashCode(), for(), Equals(), GetRandomPositionInRange2D(), DirectionTo(), TotalDistance2D(), Point() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, CreateRewardItems(), DoTeleport(), CharacterWizardInfo(), Factory(), switch(), if() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, CompressNodeValues(), DecompressNodeValues(), using(), NullMineralNodeRepository, Insert(), foreach() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): Guard.cs, Guard.cs, Equals(), ThrowIfFalse(), Perpetuum, if(), return(), ThrowIfError() (+5 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.15
Nodes (13): Area.cs, Clamp(), Area(), SqrDistance(), Union(), Slice(), Intersect(), for() (+5 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, HandleRequest(), AddItemInfo(), Build(), GetEntityDefaults(), catch(), InfoBuilder() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, Perpetuum.EntityFramework, IEntityDefaultReader, TryGet(), GetByName(), Get(), GetAll() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, using(), UnstackAmount, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, ToString(), TrySpawnRift(), Perpetuum.Services.RiftSystem, GetPosition(), IN(), IsExcluded(), ICustomRiftConfigReader (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, Factory(), using(), Point(), switch(), Update(), Perpetuum.Zones.Terrains.Terraforming, VisitSingleTileTerraformingOperation() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, if(), HandleRequest(), ChangeAmmo(), using(), Perpetuum.RequestHandlers (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, BuildDeleteMember(), BuildUpsertThreshold(), BuildInsertMember(), BuildInsertSet(), BuildRenameSet(), BuildDeleteThreshold() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, TypedParameter(), Stop(), return(), ReleaseAllUpnp(), InitContainer(), InitGame(), Map() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, foreach(), Delete(), ResumeProduction(), switch(), ToDictionary(), ProductionInProgressRepository(), GetAll() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, return(), Refinery, GetAdditiveComponent(), Refine(), GetMaterialMultiplier(), Perpetuum.Services.ProductionEngine.Facilities (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, AddItem(), AcceptVisitor(), ReloadItems(), CreateCorporateHangarFolder(), if(), Perpetuum.Groups.Corporations (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, SendDeviceDead(), SetDespawnTime(), OnUnitsFound(), GetRegisteredCharacters(), if(), IsAllProbesVisible(), OnDeviceDead() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, AcceptVisitor(), GetLevelIncrease(), OnUpdate(), OnEnterZone(), IsContributing(), GetDebugInfo(), ToDictionary() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, SetDockingBaseVisibleOnMap(), Perpetuum.Zones.PBS, SetNetworkVisibleOnTerritoryMap(), OnSave(), Init(), DockingBaseMapVisibility() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, RemoveEffect(), if(), Perpetuum.Modules.EffectModules, OnApplyingEffect(), CanApplyEffect(), SetupEffect() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, Perpetuum.AdminTool.Economy, while(), LoadTop10CorpAsync(), LoadSnapshotsAsync(), LoadAsync(), LoadTop10Async() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, catch(), Stop(), Init(), Perpetuum.Services.Economy, Start(), if() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, RelocateItems, using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithState(), WithSlot(), Perpetuum.Zones.Beams, WithSource(), WithBulletTime(), Build(), Beam() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, if(), GetNextPresence(), GetActivePresence(), HasActivePresence(), GetAllActivePresences(), for() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, while(), Update(), DirectClear(), if(), Pop(), Perpetuum.StateMachines (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, AcceptVisitor(), ModifyFalloff(), GetParentRobot(), if(), ModifyCycleTime(), GetParentModule() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToClient(), SendToOnlineCharacters(), SendToCharacters(), SendToAll(), IMessageSender, Perpetuum (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, return(), ToString(), ReadAll(), foreach(), IMineralConfiguration, IMineralConfigurationReader (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, Init(), GetConfigMissionsByCategoryAndLevel(), FromRecord(), if(), foreach(), ToDictionary() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, SendBeam(), Perpetuum.Zones, NullZoneSession, ResetLogoutTimer(), EnqueueLayerUpdates(), SendTerrainData() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, LoadAllValidators(), if(), foreach(), ITargetSelectionValidator, IsTargetSelectionValid(), ValidateSelectedPoints() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, PresencesView(), Perpetuum.AdminTool.Views, while(), OnAddClick(), InitializeComponent(), OnReloadClick() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, OffsetInDirection(), GetNonDiagonalNeighbours(), GetNearestPoint(), IsInRange(), FloodFill(), DirectionTo(), ToVector2() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.17
Nodes (12): SentryTurret.cs, UpdateVisibility(), UpdateUnitVisibility(), Perpetuum.Zones.RemoteControl, OnUnitLockStateChanged(), Kill(), IsHostilePlayer(), OnAggression() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, ToDebugString(), Remove(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, if(), Contains(), Clear() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, DrawEllipseOnPoint(), ArgumentOutOfRangeException(), while(), switch(), DrawOneCategory(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, FromRecord() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, Perpetuum.Items.Templates, if(), GetStarterMaster(), GetRelatedTemplate(), GetRandomDummyDecoyOthers(), GetRandomByMissionLevelAndRaceID() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.17
Nodes (12): Damage.cs, IDamageBuilder, DamageBuilder, DamageInfo(), foreach(), Damage(), CalculateDamages(), Build() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, Initialize(), IsMedicineLeft(), GetWallHealerRadius(), HealWallsInRadius(), Kill(), CreateDeployableItem(), Perpetuum.Zones.PlantTools (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, GetValue(), GetStepper(), Perpetuum.Data, RecordsToDictionary(), IsDBNull(), default(), Contains() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, HandleRequest(), CheckCombatState(), CheckContainerType(), CheckFieldTerminalRange(), CheckPvpState(), UnequipAmmo (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, PostCurrentServerInfoToWebService(), Perpetuum.Services.Relay, if(), IServerInfoManager, GetServerInfo(), ServerInfoManager() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, FindNextRoamingPosition(), GetHashCode(), FindSpawnPosition(), Distance(), for(), CalculateCost(), ToString() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, MissionStandingRequirement(), FromRecord(), MissionProgressUpdate, MissionIssuer(), MissionStandingChange(), MissionReward() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, SetRole(), RemoveMember(), Perpetuum.Groups.Gangs, IGangManager, DisbandGang(), GetGang() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): Presence.cs, Perpetuum.Zones.NpcSystem.Presences, OnFlockNpcCreated(), LoadFlocks(), FlockFactory(), CreateFlock(), ClearFlocks(), AddDebugInfoToDictionary() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, AddToDictionary(), UpdateIfRelated(), ToPropertyModifier(), ToString(), ToDebugString(), foreach(), ItemProperty() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, ResetLogoutTimer(), SendBeam(), EnqueueLayerUpdates(), Perpetuum.Zones, IZoneSession, SendPacket() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, QueueItem, RemovePlayer(), Update(), catch(), EnqueuePlayer(), ProcessQueueAsync(), foreach() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage(), ToDictionary(), AddItem(), GetCorporationHangarRentInfo(), if(), CorporationHangarRentInfo (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, Corporation, GetProximityProbeEids(), GetLandMineEids(), Get(), GetMaximumProbeAmount(), GetOrThrow() (+4 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, DeleteFromDb(), DebugDictionary(), Perpetuum.Zones.PBS.Connections, Equals(), GetAsUnit(), InsertToDb(), GetDisplayType() (+4 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, catch(), Start(), Refresh(), RefreshAsync(), Perpetuum.Services.Insurance, InsurancePriceRefreshService (+4 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, GetCells(), GetCell(), GetCellCoordIndex(), foreach(), for(), if() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, OnRemovedFromZone(), Initialize(), GetConstructionRadius(), OnEnterZone(), OnDead(), catch(), using() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, GetBuildingsDictionaryForCharacter(), IsAnyConstructibleWithinRadius2D(), GetUnitOrThrow(), GetUnits(), GetUnitsWithinRange2D(), GetTeleportColumns(), Perpetuum.Zones (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, Extension(), GetExtensionByID(), GetExtensionIDsByName(), GetExtensionPrerequireTree(), GetExtensionName(), GetExtensionIDByName(), GetExtensionsByAggregateField() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, AppendToPacket(), SetFlag(), OnArmorChanged(), Perpetuum.Units, return(), HasFlag() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, foreach(), Perpetuum.Units, GetVisibleUnits(), IsVisible(), IsDetected(), IsInRangeOf3D(), UpdateVisibility() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, DeleteFolder(), Perpetuum.Services.Mail, ListUsedFolders(), OpenMail(), NewMailCount(), MoveToFolder(), using() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, Connect(), ClientConnection(), SendHandshakeAsync(), Send(), EnqueueCompletionSource(), if() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, FindSpawnPosition(), CheckTimer(), RunTask(), IsValidSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, NextWaveReady(), IsLocalRadiusClearForBase() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, CanUseAndCheckError(), AcceptVisitor(), OnUpdate(), CreateSuccessBeam(), CreateInteractionBeam(), GetUseResult(), IsInAlarmSwitchRange() (+4 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, if(), GetMemberRole(), CanTransfer(), CanPayOut(), PerpetuumException(), LogTransaction(), return() (+3 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.35
Nodes (11): FileSystemExtensions.cs, FileSystemExtensions.cs, if(), CreatePath(), CreateLayerPath(), ReadLayerAsByteArray(), Perpetuum.IO, while() (+3 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, SetStanding(), GetStandingLogs(), IStandingHandler, GetStandingsList(), Perpetuum.Services.Standing, ReloadStandingForCharacter() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, Perpetuum.Zones.PlantTools, Deploy(), catch(), GetTargetPlantType(), CountNonDiagonalPlants(), foreach(), return() (+3 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, Insert(), Delete(), GetGangIDByMember(), GetAll(), DeleteMember(), Get(), UpdateLeader() (+3 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, return(), if(), HarvestPlant(), PerpetuumException(), PlantHarvester(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, SampleEnvironment(), FromDictionary(), ListEnvironmentDescriptions(), Position(), Perpetuum.Zones.Environments, CollectEnvironmentData(), ToPosition() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, HunterDrone(), GetVisibleUnits(), UpdateUnitVisibility(), IsQualifyingTarget(), IsInRangeOf3D(), Perpetuum.Zones.RemoteControl (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, while(), StartServer(), Perpetuum.ServerService2, PerpetuumServerService2(), ServerStart(), if() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.35
Nodes (11): RoamingState.cs, RoamingState.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, foreach(), if(), IsAllNotIdle(), FindNextRoamingPosition(), switch() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests, while(), RoutineNames(), Every_documented_stored_procedure_exists(), ProcedureNameFromDocumentedFileName(), for() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetWithinOptimal(), TryInvokeStrategy(), TargetRandom(), CombatTargetSelectionStrategy(), TargetMostHatedOrClosest(), primaryLockSelectionStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, OnCancelClick(), ConnectionSettingsWindow(), InitializeComponent(), if(), catch(), PwdBox_PasswordChanged() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.18
Nodes (11): CombatAI.cs, SetLockForHostile(), CombatAI(), ProcessHostiles(), if(), BuildPath(), UpdateHostiles(), while() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), Perpetuum.Log, GetLogEventRecords(), LogEventBase(), CorporationTechTreeLogger() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.18
Nodes (11): SAP.cs, OnTakeOver(), SAPPlayerInfo(), using(), SendSAPPlayerInfoPacketToPlayer(), OnRemove(), ExtendTimerOnce(), if() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, Update(), while(), ToDictionary(), CalculateHashCode(), Insert(), if() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, ActiveModule(), SendModuleErrorToPlayer(), SendModuleStateToPlayer(), ModifyValueByOptimalRange(), if(), AddProperty(), CreateBeam() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, switch(), WriteReportByType(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach(), ArgumentOutOfRangeException(), DrawWorstSpotsMap() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.18
Nodes (11): Presence.cs, AddFlock(), CreateAndAddFlocks(), CreateAndAddFlock(), foreach(), Presence(), Log(), OnFlockAdded() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, if(), foreach(), GetInfos(), GetGenerators(), Generate(), Perpetuum.Services.Looting (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, DeleteFromDb(), ContainerLocator, ToString(), FromRecord(), Perpetuum.Services.MissionEngine.MissionStructures, Insert(), Init() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, OnAddStatClick(), OnSaveClick(), OnPickCategoryClick(), OnDeleteEntityClick(), OnDiscardClick(), FindParentEntitiesVm(), EntityDetailView() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, OnError(), OnAction(), SetupEffect(), Perpetuum.Modules, if(), AcceptVisitor() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, Perpetuum.Zones.PBS.ArmorRepairers, GetDebugInfo(), OnEnterZone(), OnUpdate(), GetChargeAmount(), PostCoreSubtract(), ToDictionary() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, GetEnumerator(), foreach(), GetAll(), CharacterExtensionCollection(), SelectById(), Perpetuum.Services.ExtensionService (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, switch(), foreach(), ConvertLong(), SerializeObject(), if(), ConvertInt(), ConvertEnumerableStringObject() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, ToDictionary(), OnHandleMissionEvent(), ProgressCounter(), ToString(), ZoneMissionTarget(), HandleMissionEvent(), AttachToUnit() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, Perpetuum.Items.Templates, ModulesFromDictionary(), OnValidate(), OnBuild(), ItemsFromDictionary(), ItemScoreSum(), ToDictionary() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, GetForZone(), CreateZoneRiftConfigFromRecord(), ZoneRiftConfig(), GetMaxRifts(), GetZoneConfig(), Perpetuum.Services.RiftSystem (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, AcceptVisitor(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), if(), OnRemovedFromZone(), OnEnterZone() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, OptionalPropertyCollection, Perpetuum.Units, GetUpdatedProperties(), if(), OptionalPropertyChangeEventHandler(), GetEnumerator() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, if(), GatheringIndustrialDroneAI(), UpdateIndustrialTarget(), ToAggressorAI(), Update(), ReturnToHomePosition() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, GetHashCode(), Area(), FromXY(), ComputeDistrict(), while(), IsNeighbouring(), ToArea() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): StaleLoginReportingTests.cs, StaleLoginReportingTests.cs, A_stale_login_still_holding_its_session_is_reported_with_its_silence(), LoadAccount(), A_stale_login_with_no_session_behind_it_is_reported_as_a_flag_left_set(), An_ordinary_login_reports_no_ghost_at_all(), StaleLoginReportingTests(), TestSignInHandler() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, FindSpawnPosition(), CompareTo(), FindNextRoamingPosition(), TryGetMinSlope(), ToString(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, TryGetMaxHomeRange() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.18
Nodes (11): Module.cs, UpdateProperty(), BuildModuleInfoPacket(), AcceptVisitor(), Unequip(), ParentIsPlayer(), ToDictionary(), SimulateRobotPropertyModifiers() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, Add(), ToString(), ToDictionary(), ResetToDefaultValue(), ArgumentOutOfRangeException(), Perpetuum.Items, NormalizeExtensionBonus() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, HasDuplicateIngredients(), AddComponent(), foreach(), LoadFromClone(), UpdateCategory(), Perpetuum.AdminTool.NewItem (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Perpetuum.Zones.Beams, foreach(), if(), OnSubscribe(), Clear(), Add() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, IsAnyRole(), Perpetuum.Groups.Corporations, SetRole(), HasRole(), GetRelatedRemoveAccess(), CleanUpHangarAccess(), ClearRole() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, foreach(), CreateSystemStorage(), CheckFacilitySlots(), GetStorage(), InitConnected(), GetPricePerSecond(), if() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, RelicZoneConfigRepository(), RelicZoneConfigReader(), GetZoneRelicConfiguration(), RelicZoneConfig(), Perpetuum.Services.Relics, GetZoneConfig() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, BuildInsertEntityWithStats(), AddIfChanged(), Perpetuum.AdminTool.Editing, ComputeChanges(), if(), foreach() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, Update(), CalculateValue(), Perpetuum.Zones.Blobs, if(), BlobHandler(), ApplyBlobPenalty() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, FromDbDataRecord(), Extension(), Equals(), ToString(), if(), ToDictionary() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, Perpetuum.AdminTool.Views, while(), OnSaveClick(), OnReloadClick(), FlocksView(), OnAddClick() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, foreach(), RawSqlChange(), Perpetuum.AdminTool.Packages, BuildUpdatePackage(), BuildInsertPackageItem(), BuildDeletePackage() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, LoadNicOutLast30Async(), while(), Perpetuum.AdminTool.Economy, LoadRawmatLast30Async(), LoadAsync(), EconomySinkRepository() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, OnTargetScanned(), ContainerScanner(), if(), foreach(), ContainerScannerModule, ScanItems() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, AddProcess(), foreach(), AnonymousProcess(), Perpetuum.Threading.Process, Start(), CompositeProcess() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, while(), ToCompositeProcess(), ToAsync(), Perpetuum.Threading.Process, AsTimed(), AsyncProcess() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.18
Nodes (11): Egg.cs, Summoner(), Update(), WaitForSummonersState(), if(), BeginSummonState(), foreach(), Exit() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, MemberJoin(), TopicChanged(), Perpetuum.Services.Channels, MemberLeft(), if(), IChannelLogger (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, GetMySitesLog(), using(), Perpetuum.Zones.Intrusion, IntrusionHelper, foreach(), catch() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, ToDictionary(), Perpetuum.EntityFramework, TierInfo(), return(), if(), Equals() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, Delete(), InsertStandingLog(), InsertOrUpdate(), GetStandingForCharacter(), GetStandingLogs(), GetAll() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Start(), Stop(), RemoveFirstProcess(), if(), IProcessManager, Perpetuum.Threading.Process (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, BoundingArea(), Factory(), Update(), SubmitMore(), IsPointWithinRange(), HighwaySegmentInfo, Perpetuum.Zones.PBS (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, GetBySteamId(), GetAccessLevel(), GetAll(), AccountRepository, Delete(), PerpetuumException(), Update() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, foreach(), ContainsEffect(), ContainsToken(), EffectHandler(), Update(), Remove(), RemoveEffects() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, if(), Expired(), CombatLogger(), Factory(), catch(), Save() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, FindRelicPosition(), RefreshBeam(), MakeRelic(), Perpetuum.Services.Relics, OutpostRelicManager(), if() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, ShouldStopFleeing(), FillModuleActivators(), Enter(), Perpetuum.Zones.NpcSystem.AI, ComputeRetreatDistance(), ComputeRetreatDestination(), Update() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, ThreatManager, if(), Perpetuum.Zones.NpcSystem.ThreatManaging, Remove(), GetOrAddHostile(), Clear() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Update(), Insert(), Perpetuum.Services.Channels, IsMember(), IChannelMemberRepository, Delete() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, lock(), foreach(), Install(), if(), RowsAffectedFor(), WhenNonQuery() (+3 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, GetItems(), for(), TryAdd(), if(), QuadTreeNode(), Perpetuum.Collections.Spatial (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, RelayInfoBuilder(), ToDictionary(), RelayInfo, if(), ConfigOnlyAllowAdmins(), Build() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, SendVolunteerStatusToMembers(), GetExpiredVolunteers(), GetVolunteer(), IVolunteerCEOService, Perpetuum.Groups.Corporations, ClearVolunteer() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, EquipmentSetsView(), OnReloadClick(), InitializeComponent(), OnAddMemberClick(), OnAddThresholdClick(), if() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, TryDecrypt(), using(), ZoneTicket(), Perpetuum.Zones, Encrypt(), CreateAndEncryptFor() (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, using(), CreateTransactionAsync(), TransactionScope(), Perpetuum.Data, Query(), DbQueryFactory() (+2 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, using(), MarketCleanUpService(), CleanUp(), catch(), if(), foreach() (+2 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, ToLong(), while(), RobotTemplateEditorRepository(), ToIntArray(), ToInt(), Perpetuum.AdminTool.Templates (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Get(), DeleteByID(), Delete(), GetAll(), Update() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, ReadBytes(), if(), BinaryStream(), AppendByteArray(), AppendLong(), AppendGuid(), AppendByte() (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, IsSelected(), GetOrLoadRobotForCharacter(), if(), GetRobot(), Perpetuum.Robots, RobotHelper() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, GetDefaultValue(), AggregateFieldExtensions(), IsPublic(), Perpetuum, if(), switch() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, IZone, Perpetuum.Zones, RemoveUnit(), SetGang(), GetUnit(), GetPlayer() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Delete(), Get(), GetAll(), Insert(), Update(), Perpetuum (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.20
Nodes (10): Flock.cs, Log(), Flock(), AddMember(), if(), CreateMemberInZone(), OnNpcCreated(), OnAllMembersDead() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.20
Nodes (10): NewItemDialog.xaml.cs, PickPrototypeCategory_Click(), Close(), PickCategoryMain_Click(), NewItemDialog(), PickCalibrationCategory_Click(), OnPreviewKeyDown(), PickAttributeMain_Click() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, HandleRequest(), SetItemName, using(), CheckContainerType(), Perpetuum.RequestHandlers (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, using(), switch(), PerpetuumException(), if(), CreateMessageToClient(), Perpetuum.RequestHandlers.Socials (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, PickClosestMissionLocation(), if(), MissionTargetSuccessInfoGenerator(), GenerateFakeInfoWithSearchOriginAndRandom(), GenerateFakeInfoForFetch(), GenerateFakeInfoForArtifact(), GenerateFakeInfoByChoosenPosition() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Update(), GetAllByCharacter(), GetCommon(), GetAllByDockingBase(), Insert(), Perpetuum.Services.Sparks.Teleports, Delete() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), if(), foreach(), StrongholdPlayerStateManager(), ZonesModule (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, ExpireWave(), CheckReinforcements(), CheckMessage(), CheckState(), GetActiveReinforcments(), OnSpawning(), GetNextWave() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, for(), Clear(), ZoneCreateTerraformLimit, SetRadiusOnTeleports(), foreach(), HandleRequest() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RobotTemplateSnapshot, RobotTemplateRow(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Templates, ApplySnapshot(), OnPropertyChanged() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetProductionPriceModifier(), IsItemResearchable(), GetPrototypePair(), GetOriginalDefinitionFromPrototype(), GetResultingDefinitionFromCalibrationDefinition(), GetProductionDuration(), GetItemReserchLevelByCalibrationProgram() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnEnlistTransaction(), BaseInfoToDictionary(), if(), Entity(), foreach(), OnCompletedTransaction(), OnRollbackTransaction() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.20
Nodes (10): RemoteControlledCreature.cs, SetCommandRobot(), Perpetuum.Zones.RemoteControl, RemoveFromZone(), Scoop(), SetBandwidthUsage(), RemoteChannelDeactivated(), OnUpdate() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, TransportAssignment(), PaybackCollateral(), PaybackHalfCollateral(), ReturnToLocalPublicContainer(), if(), PaybackReward(), DeleteFromDb() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, PBSTurret(), IsHostile(), OnUpdate(), if(), Enter(), IsHostileCorporation(), WarmUpCoreState() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, Perpetuum.RequestHandlers, ToDictionary(), ZoneSectorList(), ZoneSector, LoadAll(), if() (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, Timeout(), using(), Perpetuum.Data, SetParameters(), return(), DbConnectionFactory(), ExecuteNonQuery() (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.20
Nodes (10): Layer.cs, Perpetuum.Zones.Terrains, fixed(), if(), GetValue(), CopyFromStreamToArea(), GetArea(), SetValue() (+2 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetTimeExtensionBonus(), catch(), GetSlotExtensionBonus(), GetInsuranceDays(), GetFacilityInfo(), GetFeeExtensionBonus(), Perpetuum.Services.ProductionEngine.Facilities (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, OnLoadFromDb(), OnInsertToDb(), ExtractWithinRange(), GetDebugInfo(), PBSActiveObjectAction(), Perpetuum.Zones.PBS.EnergyWell, SetOnlineStatus() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, ResetDynamicDespawnTimer(), OnSpawned(), RemoveFlock(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, OnUpdate(), OnFlockAllMembersDead(), ToString() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, NewBuilder(), BeamBuilder(), if(), Dispose(), BeamExpiredCallback(), Beam() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, RefreshOriginalFromCurrent(), OnIsQueuedChanged(), EntityDefaultSnapshot, Perpetuum.AdminTool.Entities, OnPropertyChanged(), EntityDefaultRow() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Encrypt(), Crypt(), Decrypt(), Perpetuum, lock(), Rc4InitializeByte() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, UnitVisibility(), OnError(), foreach(), GetDamageBuilder(), ModifyValueByReactorRadiation(), AddProperty(), OnAction() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, Perpetuum.Services.MissionEngine.Missions, CreateFromRecord(), LoadZoneTargets(), Init(), GetRunningMissionsSql(), foreach(), ToString() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, IsActive(), SetRounds(), return(), ProductionLine(), LoadByProductionId(), GetDecalibratedEfficiencies(), CalculateDecalibrationPenalty() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): ServerWideEpBonusStateTests.cs, ServerWideEpBonusStateTests.cs, Perpetuum.Tests.Unit, for(), ServerWideEpBonusStateTests, Expired_state_is_not_reactivated_or_extended(), Five_plus_five_activations_stack_to_plus_twenty_five_for_one_hundred_twenty_hours(), Activation_adds_duration_to_remaining_time() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, UnusedLanguages(), Save(), RemoveRow(), Perpetuum.AdminTool.Translations, TryAddKey(), TryAddLanguage(), Load() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, CreditActivator(), Activate(), SparkActivator(), if(), Ice(), PerpetuumException() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, ProcessAffectedPositions(), AffectedTile(), foreach(), if(), DequeueTerraformingOperations(), EnqueueTerraformingOperation(), while() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.20
Nodes (10): Item.cs, UpdateAllProperties(), foreach(), StackTo(), GetBasePropertyModifier(), if(), Unstack(), AddPropertiesToDictionary() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, MissionBonusCollector, RemoveBonus(), ToDictionary(), GetBonusWithConditions(), Perpetuum.Services.MissionEngine.MissionBonusObjects, ActiveBonuses() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, GetSuccessfullyFinishedMissions(), AddToFinishedMissions(), GetFinishedPeriodicMissions(), GetFinishedAndLastMissions(), FinishedMissionsClearCache(), Perpetuum.Services.MissionEngine.MissionProcessorObjects (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, GetRandomModifier(), BuildIntrusionPacket(), CalculateTime(), BuildReinforcePacket(), foreach(), Visit() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, using(), UnpackItems, HandleRequest(), Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, action(), ExecutionTimeOf(), CreateUpdateProfiler(), return(), Profiler, Perpetuum (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, AcceptVisitor(), Perpetuum.Zones.Eggs, foreach(), OnSummonSuccess(), if(), Initialize() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, if(), GetPlantInfoForClient(), GetWinnerPlantTypeBasedOnFertility(), GetSpreadingBasedWinnerPlantType(), GetPlantRule(), foreach() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, while(), TcpConnection(), Receive(), OnReceived(), OnHandleSocketException(), catch(), if() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, CamouflageBonus(), BuildPropertiesDictionary(), InitProperties(), UpdateRelatedProperties(), Perpetuum.Robots, GetPropertyModifier(), CheckPowerGridForModule() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, Perpetuum.Zones, DrawEnvironmentForDecor(), ZoneExtensions, DrawEnvironmentByUnit(), BlockingInfo(), DrawEnvironmentByDefinitionAndPosition(), CleanEnvironmentByUnit() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, InitAmmo(), CheckLoadableAmmo(), AddChild(), ClearChildren(), ConsumeAmmo(), GetAmmo(), VisitAmmo() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, while(), ToDictionary(), Perpetuum.Services.TechTree, Traverse(), GetHashCode(), ToString(), GetEnablerExtension() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, AddConfigRow(), if(), RemoveConfigRow(), LoadFromClone(), Perpetuum.AdminTool.NewItem, Initialize() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, MainWindow(), catch(), Close(), InitializeComponent(), OnOpenSettingsClick(), Perpetuum.AdminTool.Views (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, Perpetuum.Zones.RemoteControl, OnBeforeRemovedFromZone(), IsHostileFor(), OnUpdate(), catch(), foreach(), SetTurretType() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, Season, Perpetuum.Services.Seasons, SeasonLeaderboardReward, SeasonObjective, SeasonTier, SeasonCharacterPoints (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, SendAllPresetsToCharacter(), GetFittingPresetRepository(), Perpetuum.RequestHandlers.FittingPreset, if(), HandleRequest(), CorporationFittingPresetRepository() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, UpdateActive(), Insert(), Perpetuum.Zones.Teleporting, in(), if(), TeleportDescriptionRepository() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), if(), Insert(), Delete(), foreach() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, for(), ToPosition(), if(), Point(), Position(), GetNeighbours(), SqrDistance() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, TransferCredit(), GetWallet(), if(), SubtractFromWallet(), CharacterWalletHelper(), Perpetuum.Accounting.Characters (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, ReadLock(), TimeoutException(), WriteLock(), Write(), Read(), if() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, if(), MarketModifyOrder(), using(), Perpetuum.RequestHandlers.Markets, HandleRequest(), catch() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, while(), OnShowAllCategoriesClick(), Perpetuum.AdminTool.Views, OnReloadClick(), EntitiesView(), InitializeComponent(), OnCategoryTreeSelectedItemChanged() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, RefreshBeam(), if(), foreach(), AddRelicToZone(), DoGetRelicListDictionary(), using(), while() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, if(), catch(), HandleRequest(), CheckTradersAndThrowIfFailed(), TradeAccept(), Perpetuum.RequestHandlers.Trades (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, SetCorporationEid(), SetupEffect(), Perpetuum.Zones.Effects, OnTick(), CorporationEffect, OnRemoved() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, RemoveRow(), Initialize(), Perpetuum.AdminTool.NewRobot, LoadFromClone(), foreach(), HasDuplicates() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, InsertArtifact(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, GetArtifactLoots(), GetArtifactInfo(), DeleteArtifactsByMissionGuid() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, catch(), BuildMaterialLists(), ActivityTypeOption(), ObjectiveFilterOption(), ScoringModeOption(), IsCategoryMatch(), OnPropertyChanged() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, while(), AttachListener(), Stop(), foreach(), OnMessageReceived(), Log(), Start() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, IZoneConfigurationReader, ZoneConfigurationReader(), ToDictionary(), ToString(), Perpetuum.Zones, foreach() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, Stop(), StopAndDispose(), ProcessQueue(), EnqueueMove(), IsUpdateValid(), Perpetuum.Players, Create() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, PlantSeedDeployer(), PlaceConcreteOrThrow(), PutPlantOrThrow(), IsWallConditionsMatch(), IsPositionValidForPlantingOrThrow(), for(), if() (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, OnEnterZone(), Kill(), JoinChannel(), Perpetuum.Zones.PBS.DockingBases, SetDeconstructionRight(), OnUpdate(), AuthorizedCorpOfficers() (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Perpetuum.AdminTool.Entities, Set(), if(), Describe(), foreach(), Bit() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): FakeRelayServices.cs, FakeRelayServices.cs, Update(), Stop(), Start(), ConfigOnlyAllowAdmins(), Perpetuum.Tests.Fakes.Sessions, EnqueueAccount() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, CreateCommand(), ChangeDatabase(), Close(), BeginTransaction(), Open(), FakeDbConnection() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SendNodeUpdate(), SetToDeconstruct(), SendAttackAlert(), SetOnlineStatus(), OnOnlineStatusChanged(), if(), OnConstructionLevelChanged() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, OnBalanceUpdating(), AccountWallet(), OnCommited(), if(), GetBalance(), PerpetuumException() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, if(), Factory(), FileLogger(), Flush(), catch(), foreach() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, Perpetuum.Modules.EffectModules, AcceptVisitor(), if(), AddProperty(), ShieldGeneratorModule(), UpdateProperty() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, PackItems(), HandleRequest(), using(), CheckContainerType(), CheckFieldTerminalRange() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, AddProperty(), SetupEffect(), CanApplyEffect(), if(), OnApplyingEffect(), OnError() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, AddAggModRow(), RemoveModPropertyRow(), Initialize(), RemoveAggModRow(), Perpetuum.AdminTool.NewItem, LoadFromClone() (+2 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, UnBan(), ChannelBanRepository, Perpetuum.Services.Channels, Ban(), GetBannedCharacters(), IsBanned() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, Factory(), GetQueryDictionary(), Perpetuum.Services.ProductionEngine, foreach(), AddMember(), WriteSessionToSql() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, ForceSpawnRelicAt(), GetRelicListDictionary(), IRelicManager, Start(), Perpetuum.Services.Relics, Stop() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, AcceptVisitor(), ToString(), IsExistingIndex(), CoinQuantity(), Perpetuum.Services.MissionEngine.Missions, LoadIssuer(), foreach() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, ToString(), Perpetuum.Zones.Effects, OnTick(), EffectTargetSelector(), AuraEffect, foreach(), GetTargets() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, AcceptVisitor(), PBSCoreTransmitter(), ToDictionary(), Perpetuum.Zones.PBS.CoreTransmitters, PBSActiveObjectAction(), if() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, RefreshEntitiesAsync(), RefreshTemplatesAsync(), while(), Perpetuum.AdminTool.Common, foreach(), LookupCache (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, ToAggressorAI(), Enter(), Perpetuum.Zones.NpcSystem.AI, if(), IdleAI(), ToHomeAI() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, Get(), GetAllByAccount(), NotImplementedException(), CachedCharacterProfileRepository(), GetAll(), Remove() (+1 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, ApplySnapshot(), Perpetuum.AdminTool.Seasons, if(), RefreshOriginalFromCurrent(), SeasonRow(), SeasonSnapshot (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Editing, foreach(), if(), BuildDelete(), ComputeBulkChanges() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, Perpetuum.AdminTool.ViewModels, ShowSeasons(), SeasonsViewModel(), if(), BackToList(), foreach(), OnShowPackagesChanged() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, FromDictionary(), FromObject(), Perpetuum.GenXY, ToDictionary(), ToString(), IsEmpty(), string() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, Perpetuum.Services.MissionEngine, IsRandomMissionAvailable(), IsMissionRunningWithThisCategoryAndLevel(), IsMissionRunningWithThisCategory(), CheckTutorialMissions(), IsConfigMissionAvailable(), GetConfigMissionsByCategoryAndLevel() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, DirectionTo(), DirectionToVector(), Perpetuum, ReverseTensionedEaseInEaseOut(), TensionedEaseInEaseOut(), Vector2(), DistanceFromLineSegment() (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, UnBanAll(), UnBan(), IsBanned(), IChannelBanRepository, Ban(), GetBannedCharacters() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, SetBalance(), switch(), GetBalance(), OnCommited(), Perpetuum.Accounting.Characters, OnBalanceUpdating() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.22
Nodes (9): Gate.cs, OpenOrClose(), HasAccess(), UseGateWithCharacter(), if(), using(), for(), DeleteAndCleanUp() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, DecayChanceProperty(), AddProperty(), CpuProperty(), CalculateValue(), PowerGridProperty(), SimulateFitting(), if() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, Perpetuum.Zones.FieldEffectGenerators, foreach(), OnEnterZone(), OnUpdate(), GetTargetUnits(), CheckDeploymentAndThrow(), ApplyEffect() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.22
Nodes (9): Creature.cs, Perpetuum.Zones.NpcSystem, SelectOptimalLockTargetFor(), switch(), UpdatePlayerVisibility(), UpdateUnitVisibility(), OnUnitLockStateChanged(), OnUnitEffectChanged() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, OnOkClick(), Perpetuum.AdminTool.Views, OnDoubleClick(), InitializeComponent(), if(), CategoryFlagsPickerWindow() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, using(), Visit(), Perpetuum.Zones.Scanning.Scanners, BuildScanOneTileResultPacket(), OnMineralScanned(), if() (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.22
Nodes (9): ContentInvariantTests.cs, Every_documented_content_invariant_holds(), ContentInvariantTests, FROM(), if(), Perpetuum.Tests.Integration.Content, Invariant(), The_shape_these_invariants_use_really_does_detect_a_dangling_reference() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, Factory(), CombatSummary(), Perpetuum.Zones.CombatLogs, ToDictionary(), switch(), if() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, ReferenceEquals(), SetActivePresence(), ToString(), NpcReinforcementWave(), Perpetuum.Zones.NpcSystem.Reinforcements, DeactivatePresence() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, Equals(), ClearAllConcrete(), Perpetuum.Zones.Terrains, HasFlags(), SetFlags(), return() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, VisitTerraformingOperation(), return(), AcceptVisitor(), DoTerraform(), FillBufferWithCurrentAltitude(), if(), ProcessAreaHelper() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, PBSStandingController(), AddStandingInfoToDictonary(), IHaveStandingLimit, IStandingController, if(), ToString() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, TerrainsModule, if(), foreach(), Load(), Perpetuum.Bootstrapper.Modules, switch() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, ToHunterApproachAI(), Update(), ToHunterRetreatAI(), if(), Enter(), HunterPatrolAI() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, GetEffectiveRateLabel(), OnPropertyChanged(), OnActivityTypeChanged(), Perpetuum.AdminTool.Seasons, OnPointsPerUnitChanged(), OnUnitScaleChanged() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, if(), Enter(), RefreshAll(), foreach(), WarmUpEnergyState(), PBSHighwayNode(), EnergyStateFactory() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, CanRefresh(), foreach(), OnIsLoadingChanged(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), EconomySinkEffectivenessViewModel() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, Perpetuum.Zones.Intrusion, SaveToDb(), ToDictionary(), SetOwner(), IntrusionSiteInfo(), Get() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, ToString(), Perpetuum.Zones.Effects, EffectToken(), NewToken(), Equals(), GetHashCode() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetCreditChange(), Perpetuum.Common.Loggers.Transaction, SetCreditBalance(), SetCharacter(), Build(), SetTransactionType(), TransactionLogEventBuilder (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, ComputeBulkChanges(), foreach(), if(), BuildInsert(), Perpetuum.AdminTool.Editing, RawSqlChange() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.22
Nodes (9): Lock.cs, Start(), LockEventHandler(), Cancel(), Lock(), AcceptVisitor(), Perpetuum.Zones.Locking.Locks, Update() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, RemoveSelectedStat(), EntityDetailViewModel(), Discard(), Perpetuum.AdminTool.ViewModels, OnRowChanged(), EnqueueDelete(), Save() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetAllSchoolExtensions(), foreach(), GetAllMajorExtensions(), GetAllSparkExtensions(), GetAllCorporationExtensions(), Perpetuum.Services.ExtensionService, GetRobotComponentExtensionBonus() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, HandleRequest(), CreateItemRequestHandler(), CreateItem(), GetTargetContainer(), using(), Perpetuum.RequestHandlers (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, Update(), OnPropertyChanging(), NullProperty(), OnAfterPropertyChanging(), OnPropertyChanged(), CalculateValue(), if() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest(), if(), SparkTeleportUse(), CheckExtensionLevelAndThrowIfFailed() (+1 more)

### Community 616 - "Entity (Community 616)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, OnRepair(), AcceptVisitor(), OnAction(), OnError(), if(), Perpetuum.Modules (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, IsActivePresence(), DeactivatePresence(), ReferenceEquals(), Perpetuum.Zones.NpcSystem.SapAttackers, SetActivePresence(), ToString() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, Perpetuum.Items.Ammos, ModifyDroneRemoteRepairAmount(), ModifyDroneHarvestingAmount(), ModifyDroneArmorMax(), AcceptVisitor(), Initialize(), ModifyDroneDamage() (+1 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, ProductionLiveComponent, ToDictionary(), IsSkipped(), switch(), ProductionComponent(), Perpetuum.Services.ProductionEngine (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, SimpleSwitch, AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures, CreateSuccessBeam(), if(), CanUseAndCheckError() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, Perpetuum.Services.Trading, AddTrade(), if(), GetTrade(), ClearTrade(), lock() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, MineralScanResultItem(), ToScanResult(), ToDictionary(), return(), Perpetuum.Zones.Scanning.Results, if() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.22
Nodes (9): LandMine.cs, AcceptVisitor(), GetNoticedUnits(), UpdateUnitVisibility(), LandMine, OnUpdate(), OnUnitsFound(), Perpetuum.Zones.LandMines (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, Write(), WriteLogEventToDb(), PlayerDeathLogger(), Perpetuum.Players, if(), NpcDeathLogEvent (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Update(), RefreshQueue(), Perpetuum.Services.Relay, Start(), foreach(), EnqueueAccount(), Stop() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, Perpetuum.Services.Social, RemoveFriend(), SetFriendSocialState(), ToDictionary(), GetFriends(), ICharacterSocial (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, BuildDelete(), RawSqlChange(), ComputeBulkChanges(), foreach(), Perpetuum.AdminTool.Editing, BuildInsert() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, RemovePlayer(), SendReplyCommand(), Perpetuum.Zones, GetQueueInfoDictionary(), EnqueuePlayer(), LoadPlayerAndSendReply() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, Perpetuum.Modules.Weapons, UpdateProperty(), switch(), CheckAccuracy(), AcceptVisitor(), CalculateValue(), ApplyEffectModifiers() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, CreateItemShopEntryFromRecord(), Buy(), IsInOperationRange(), foreach(), Perpetuum.Services.ItemShop, GetEntry(), ItemShopEntry() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, Build(), AppendEntityInsert(), Perpetuum.AdminTool.NewItem, if(), RawSqlChange(), foreach() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, PublicContainer, return(), if(), AcceptVisitor(), GetOrThrow(), CreateWithRandomEID() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, OnCompleted(), OnNext(), OnError(), Perpetuum.Services.EventServices.EventProcessors, IEventProcessor, HandleMessage() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSMillEnablerNode, PBSCalibrationProgramForgeEnablerNode, PBSResearchLabEnablerNode, PBSReprocessEnablerNode, Perpetuum.Zones.PBS.ProductionNodes, PBSRepairEnablerNode, PBSPrototyperEnablerNode (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, while(), UpdateMovement(), SupportAI(), RunSupportModules(), foreach(), BuildPath(), if() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, SaveBitmap(), SaveBitmapHelper(), if(), CreatePassableBitmap(), Bitmap(), CreateBitmap() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, ChannelRepository(), Channel(), Update(), GetAll(), Perpetuum.Services.Channels, Insert() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, Perpetuum.Zones.Terrains.Materials, RareMaterialHandler(), RareMaterialInfo(), GenerateRareMaterials(), CreateFromDbDataRecord(), foreach() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectInfo(), GetEffectInfosDictionary(), Perpetuum.Zones.Effects, GetEffectDefaultModifiersDictionary(), EffectHelper(), GetEffectDefaultModifiers() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, ToGenxyString(), Perpetuum.Robots.Fitting, if(), ModuleInfo(), CreateFrom(), FittingPreset() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, TransportAssignment(), if(), catch(), SendCommandWithTransportAssignmentsAndContainer(), PrepareDeliverOneAssignment(), foreach(), AdministerDelivery() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, Perpetuum.Zones.ProximityProbes, ClearMembersFromSql(), foreach(), DeleteRegisteredMembers(), PBSRegGetEidsByRegisteredCharacter(), GetRegisteredMembers() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, foreach(), Get(), Init(), GetAll(), Perpetuum.Items.Templates, RobotTemplateRelations() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, SpawnAllMembers(), GetFlock(), foreach(), GetFlockOrThrow(), MembersCount(), Perpetuum.Zones.NpcSystem.Flocks (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Perpetuum.Zones.Scanning.Scanners, RandomizeDirection(), Visit(), if(), foreach(), BuildPacket() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, CalculateBufferOffset(), Perpetuum.RequestHandlers.Zone, if(), ZoneSmooth, HandleRequest(), return() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, GetTeleportDescription(), CreateTeleportStrategy(), GetTeleport(), using(), Perpetuum.RequestHandlers.Zone, VisitMobileStrongholdTeleport(), VisitMobileWorldTeleport() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, ToString(), NonPersistentArtifactInfo(), ArtifactInfo(), DynamicArtifactInfo(), if(), GenerateArtifactInfo() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, ApplyEffect(), OnEnterZone(), GetTargetUnits(), SetDespawnTime(), OnUpdate(), Perpetuum.Zones.FieldEffectGenerators, CheckDeploymentAndThrow() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, ConsolidateStatistics(), RecalculatePricesAndRenewOrdersAsync(), Start(), Stop(), Perpetuum.Services.MarketEngine, MarketAutoOrdersManager, Update() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, Perpetuum.Groups.Gangs, UpdateMemberRole(), InsertMember(), UpdateLeader(), GetGangIDByMember(), DeleteMember() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, MessageBuilder(), ToCharacters(), ToCorporation(), SetCommand(), SetupMessageSender(), SetData(), WithError() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, using(), ContainerMover, foreach(), if(), Perpetuum.RequestHandlers, HandleRequest() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, RedeemableItemInfo(), foreach(), for(), if(), Redeem(), GoodiePackHandler(), CreateFromRecord() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, using(), PBSMakeConnection, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), foreach(), catch() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, LoadAsync(), catch(), AutoMarketConfigViewModel(), if(), foreach(), QueueSave() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, if(), GetAllDefaultCorporationEid(), GetAllianceEidByPostFix(), GetAllianceEidByRace(), GetIndustrialCorpByAlliance(), SelectOpposingAlliance(), LoadAllianceInfo() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, LoadAsync(), catch(), CanRefreshNow(), AutoMarketViewModel(), Perpetuum.AdminTool.ViewModels, OnIsRefreshingChanged() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, Update(), Stop(), while(), catch(), AsyncProcess(), if() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, ToGenxyString(), Remove(), EntityDynamicProperties, Perpetuum.EntityFramework, return(), Set(), Clear() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, TryGetNode(), WriteLog(), if(), AddNode(), GetNodesByArea(), GenerateNewNode(), foreach() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, WriteLog(), while(), if(), CoveringAI(), BuildPath(), foreach(), UpdateMovement() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, if(), GetProperties(), EccmModule(), CreateEffect(), Perpetuum.Modules.EffectModules, UpdateAllProperties() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, AuthOutcome, catch(), Perpetuum.AdminTool.Data, if(), Authenticator(), AuthenticateAsync() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, MissionStructure(), CreateSuccessBeam(), AcceptVisitor(), IsBeamPublic(), if(), CreateInteractionBeam() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketAddCategory(), if(), foreach(), using() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.22
Nodes (9): Mission.cs, switch(), if(), InitIssuer(), Mission(), GetSlimInfo(), LoadIssuer(), ArgumentOutOfRangeException() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, HasValidLoots(), foreach(), CreateRelicLootFromRecord(), GetRelicLoots(), GenerateLoot(), RelicLootReader, Perpetuum.Services.Relics (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, HandleMessage(), DirectMessenger(), ChatEcho(), using(), Perpetuum.Services.EventServices, if() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, CreateLogEventFromRecord(), Perpetuum.Services.TechTree, values(), if(), WriteLog(), GetAll() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, GetOrAddStandingHolder(), foreach(), SendStandingDataChangedToHosts(), StandingsHolder(), SetStanding(), StandingHandler(), OnStandingUpdated() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, Visit(), CheckItemEnablerExtensions(), if(), CheckExtensions(), ItemEnablerExtensionChecker(), Perpetuum.Items (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, if(), BuildInsert(), ComputeBulkChanges(), BuildDelete(), foreach(), Perpetuum.AdminTool.Editing (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, GetResearchLevel(), GetCalibrationDefaults(), if(), IsMatchingWithItem(), ResearchKit(), Perpetuum.Services.ProductionEngine.ResearchKits (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, RemoveRow(), foreach(), Initialize(), HasDuplicateFields(), Perpetuum.AdminTool.NewItem, LoadFromClone() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, InitializeComponent(), RequestBack(), SeasonsView(), OnReloadClick(), OnLoaded(), Perpetuum.AdminTool.Views (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, Reset(), Perpetuum.Timers, IsPassed(), Update(), if(), action() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, SpawnNpcs(), foreach(), Scan(), if(), Perpetuum.Zones.Artifacts.Scanners, CreateLoots() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, SaveParticipantsToDb(), if(), CreateReportData(), Save(), Perpetuum.Zones.CombatLogs, foreach() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, using(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), catch() (+1 more)

### Community 617 - "Entity (Community 617)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, SetData(), foreach(), if(), Perpetuum, PerpetuumException(), Create() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, foreach(), action(), ClearConcreteCircle(), ClearPlantsCircle(), CreateGarden(), SetTerrafomProtectionCircle(), SetConcreteCircle() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, Perpetuum.Groups.Corporations.Applications, ToDictionary(), GetCorporationApplications(), GetApplications(), foreach(), DeleteAll() (+1 more)

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, Perpetuum, CheckArguments(), if(), Command(), foreach(), ToString()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, TeleportToAnotherZone(), if(), DoTeleport(), DoTeleportAsync(), Factory(), Perpetuum.Zones.Teleporting.Strategies

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), if(), catch(), foreach(), DisplayException(), Perpetuum.Server

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, using(), Perpetuum.RequestHandlers.Gangs, HandleRequest(), if(), GangSetRole(), PerpetuumException()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Perpetuum.Services.ExtensionService, Clear(), if(), Get(), CharacterExtensions(), Remove()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, if(), AttributeFlagsPickerViewModel(), foreach(), ComposeValue(), BitItem(), Perpetuum.AdminTool.ViewModels

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, Perpetuum.Zones.Locking.Locks, AcceptVisitor(), Equals(), if(), UnitLock(), ToString()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, Perpetuum.AdminTool.ViewModels, CanRefresh(), foreach(), AutoMarketRawMaterialsViewModel(), catch(), OnIsLoadingChanged(), RefreshAsync()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, Perpetuum.Groups.Corporations, ClearVolunteer(), GetVolunteer(), catch(), AddVolunteer(), using(), TakeOverCeoRole()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitUnitLock(), VisitLock(), ILockVisitor, LockVisitor, Perpetuum.Zones.Locking, VisitTerrainLock()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, CreateVolunteerCEOFromRecord(), Delete(), Get(), NotImplementedException(), Insert(), Update(), Perpetuum.Groups.Corporations

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, ToString(), PayOut(), if(), InsuranceDescription, InsurancePayOut(), Perpetuum.Services.Insurance

### Community 650 - "Entity (Community 650)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, IsInsured(), if(), DeleteAndInform(), DeleteInsurance(), InsuranceHelper(), SendInsuranceListToCharacter(), return()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, OnPeriodOver(), AcceptVisitor(), catch(), CreateSuccessBeam(), CreateInteractionBeam(), using(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, WeightInfo(), Perpetuum.Items, LotteryItem(), AcceptVisitor(), if(), PickRandomItem()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, Perpetuum.RequestHandlers.Zone, KioskSubmitItem, if(), HandleRequest(), using(), PerpetuumException()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, Perpetuum.EntityFramework, DeleteTreeButNotRoot(), foreach(), ForceUpdate(), LoadOrThrow(), DeleteTree()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, Perpetuum.Groups.Corporations, OnCommited(), OnBalanceUpdating(), GetBalance(), CorporationWallet(), SetBalance()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, ToCharacters(), SendStartProgressBar(), Perpetuum.Players.ExtensionMethods, SendPacket(), foreach(), SendEndProgressBar()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ISafeSpawnPointsRepository, GetAll(), Delete(), Add()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, using(), PerpetuumException(), if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDecorDelete

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Perpetuum, CachedReadOnlyRepository(), NotImplementedException(), GetAll(), Get(), Remove()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule(), OnAction(), AcceptVisitor(), if(), DoExtractMinerals(), Perpetuum.Modules

### Community 622 - "Entity (Community 622)"
Cohesion: 0.25
Nodes (8): ZoneExtensions.Beam.cs, builderAction(), for(), CreateSingleBeamToPositions(), foreach(), CreateAlignedDebugBeam(), Perpetuum.Zones, SendBeamsToPlayer()

### Community 618 - "Entity (Community 618)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, using(), HandleRequest(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, ZonePutPlant

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, Perpetuum.AdminTool.Views, if(), OnAddClick(), InitializeComponent(), OnCancelClick(), AddAutoMarketItemWindow()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, return(), Perpetuum.Zones.Terrains, OnAltitudeUpdated(), if(), CalculateSlope(), OnAltitudeAreaUpdated(), SetValue()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, TargetBlinderModule(), SetupEffect(), Perpetuum.Modules.EffectModules, AddProperty(), AcceptVisitor(), if()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, Perpetuum.RequestHandlers, catch(), foreach(), DockAll(), HandleRequest(), using()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, Receive(), Disconnect(), ITcpConnection, Perpetuum.Network, TcpConnectionEventHandler(), Send()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, using(), PerpetuumException(), if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteCast

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): SessionDiagnosticsTests.cs, SessionDiagnosticsTests.cs, A_stale_login_with_no_session_left_is_reported_as_a_flag_nobody_cleared(), A_stale_login_that_still_holds_a_session_reports_how_long_it_has_been_silent(), A_closing_session_is_reported_with_everything_needed_to_stitch_the_other_lines(), A_census_reports_the_flags_that_have_nobody_connected_behind_them(), SessionDiagnosticsTests, Perpetuum.Tests.Unit

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, Perpetuum.RequestHandlers.Zone, if(), for(), HandleRequest(), ZonePlaceWall, using()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, GetAll(), if(), Get(), CreatePresenceConfigurationFromRecord(), PresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences

### Community 632 - "Entity (Community 632)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, VisitTeleport(), ValidatePlayer(), if(), TeleportUse(), switch(), TeleportPlayerValidator(), VisitMobileTeleport()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, Perpetuum.Services.MarketEngine, foreach(), if(), MarketRobotPriceWriter(), WriteRobotPrices(), Update()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, Update(), ToString(), ToDictionary(), OnMemberDead(), Perpetuum.Zones.NpcSystem.Flocks, GetRespawnTime(), GetNextSpawnTime()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, Perpetuum.RequestHandlers.Sparks, foreach(), if(), HandleRequest(), using(), SparkSetDefault()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, SetCurrentWeather(), IWeatherService, GetCurrentWeather(), Perpetuum.Services.Weather, Perpetuum.Zones

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, TestAsync(), ConnectionSettingsViewModel(), Save(), Perpetuum.AdminTool.ViewModels, BuildSnapshot(), var()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, RefreshOriginalFromCurrent(), PresenceRow(), CreateNew(), Perpetuum.AdminTool.Npc, ApplySnapshot(), PresenceSnapshot

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, NpcReinforcements(), CreateFromRecord(), CreateOreNPCSpawn(), CreateNpcBossAddSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcementsRepository

### Community 841 - "Entity (Community 841)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, if(), OnRemoved(), OnTick(), GetTargets(), Perpetuum.Zones.Effects, GangEffect

### Community 840 - "Entity (Community 840)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, ToString(), ToDictionary(), Perpetuum.Services.Channels, ChannelMember(), WithRole(), HasRole()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, CreateInteractionBeam(), GetUseResult(), CanUseAndCheckError(), CheckErrorAndOmitSwitchActive(), MissionSwitch(), Use(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule(), Perpetuum.Modules, if(), DoHarvesting(), AcceptVisitor(), OnAction()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, if(), Perpetuum.Collections, Enqueue(), PriorityQueue(), while(), TryDequeue()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, Perpetuum.Accounting, if(), Get(), GetAll(), CreateMtProductFromRecord(), MtProductRepository

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, CheckUndockConditionsAndThrowIfFailed(), Undock, PerpetuumException()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, while(), PresenceRepository(), LoadZoneSpawnPicksAsync(), Perpetuum.AdminTool.Npc, PresenceLoad, LoadAllAsync()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, if(), Convert(), ConvertBack(), CategoryFlagsDescriptionConverter, AttributeFlagsDescriptionConverter, Perpetuum.AdminTool.Common

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, OnFilterTextChanged(), AddSetThresholdViewModel(), if(), MatchesFilter(), foreach(), Perpetuum.AdminTool.ViewModels

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), catch(), CheckTradersAndThrowIfFailed(), if(), TradeBegin()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Start(), Stop(), foreach(), Update(), Perpetuum.Accounting, catch(), using()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, while(), CombatDroneAI(), UpdatePrimaryTarget(), if(), BuildPath(), SetLock(), SetPrimaryUpdateDelay()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithOptimalRange(), if(), WithFalloff(), WithDamage(), WithAttacker(), WithExplosionRadius(), WithSourcePosition()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, RedeemableItemRedeem(), foreach(), HandleRequest(), Perpetuum.RequestHandlers, if(), using()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, ZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories, catch(), CreateUnit(), if(), GetAll()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, PerpetuumException(), HandleRequest(), CreateCorporationHangarStorage(), Perpetuum.RequestHandlers.Corporations, if(), using()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, Translate(), catch(), OnCategoryFilterChanged(), OnIsLoadingChanged(), AutoMarketOrdersViewModel(), Perpetuum.AdminTool.ViewModels, RefreshAsync()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, FlockSnapshot, CreateNew(), FlockRow(), ApplySnapshot(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Npc

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, TechTreeDonate(), foreach(), Perpetuum.RequestHandlers.TechTree, HandleRequest(), if(), using()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, using(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Sparks, if(), SparkTeleportSet()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, CharacterProfileRepository, GetAllByAccount(), Get(), GetAll(), CreateCharacterProfileFromRecord(), Perpetuum.Accounting.Characters

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, Perpetuum.Accounting.Characters, CharacterCleaner(), CleanUp(), MissionForceAbort(), if(), ProductionAbort()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, ISplittableLootGenerator, GetInfos(), Generate(), GetGenerators(), ILootGenerator, Perpetuum.Services.Looting

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, Perpetuum.Bootstrapper.Modules, foreach(), CommandsModule, Load(), GetCommands(), typeof()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, NamedParameter(), EntitiesModule, foreach(), InitItems(), Load(), Perpetuum.Bootstrapper.Modules

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, BlockingInfo(), Equals(), return(), Perpetuum.Zones.Terrains, HasFlags(), SetFlags()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, RemoveFromCache(), Get(), Perpetuum.Groups.Corporations, LoadCorporateInfo(), GetAnyInfoDictionary(), FlushCache(), ToDictionary()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, foreach(), Perpetuum.Zones.Terrains.Terraforming.Operations, if(), ProduceDirection(), BlurTerraformingOperation(), AcceptVisitor()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, OnUpdate(), GetPlayersInSAPRange(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), IncrementPlayerScore(), Perpetuum.Zones.Intrusion, RemovePlayerInfo()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, while(), PlantPhase, IsBlocking(), GetNextState(), Perpetuum.Zones.Terrains.Materials.Plants, if(), ToDictionary()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, RobotTemplateAdd(), HandleRequest(), if(), Perpetuum.RequestHandlers.RobotTemplates, using(), SendRobotTemplateListWhenTransactionCompleted()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, Perpetuum.Common.Loggers, ChatLogFormatter, LogMessage(), Format(), ChatLoggerFactory(), ChatLogEvent()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), Invoke(), Issue033EmptyFlockTests(), Perpetuum.Tests.Regression, PresenceWithNoFlocks(), TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), GateSetName, if(), using(), PerpetuumException()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, Perpetuum.Zones.DamageProcessors, CombatEventArgs, DemobilizerEventArgs, KillingBlowEventArgs, DamageTakenEventArgs, SensorDampenerEventArgs

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, OpenSettings(), Cancel(), LoginViewModel(), LoginAsync(), switch(), Perpetuum.AdminTool.ViewModels

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, NpcLootSnapshot, NpcLootRow(), CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Loot, RefreshOriginalFromCurrent()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, while(), var(), Perpetuum.AdminTool.Export, return(), ParsePartIds(), ExportAsync(), PartRef()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, Perpetuum.Zones.Scanning.Scanners, foreach(), BuildScanArtifactResultPacket(), CreateArtifactScanner(), Visit(), using()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, GetHashCode(), if(), ExtensionBonus(), Perpetuum.Services.ExtensionService, Equals(), ToDictionary()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests, Perpetuum.Tests.Unit, Max_returns_the_higher_of_the_two(), Min_returns_the_lower_of_the_two(), Clamp_int_bounds_the_value(), ToBool_is_true_only_above_zero()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, TeleportDescription, Perpetuum.Zones.Teleporting, if(), GetRandomTargetPosition(), IsValid(), ToDictionary()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, Close(), OnFinishOrNextClick(), if(), InitializeComponent(), Perpetuum.AdminTool.Views, SeasonWizardWindow()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), foreach(), if(), ReturnCorporationOwnderItems()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, IsRelated(), CalculateValue(), foreach(), if(), Perpetuum.Units, UnitProperty()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, switch(), Perpetuum.Units.ItemProperties, CalculateValue(), if(), IsRelated(), SpeedMaxProperty()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, MissionSpot(), GetTerminalPositionsFromZone(), GenerateMissionSpotsFromPositions(), foreach(), GetRandomPointSpotsFromTargets(), if(), MissionSpotStat()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.25
Nodes (8): Coin.cs, RemoveFromContainer(), Perpetuum.Services.ItemShop, AddInfoToDictionary(), if(), CreateASICoin(), CreateTMCoin(), PerpetuumException()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, ToDictionary(), foreach(), RemoveFriend(), Perpetuum.Services.Social, SetFriendSocialState(), GetFriends(), GetFriendSocialState()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, return(), Perpetuum.Bootstrapper.Modules, if(), NpcsModule, Load(), switch()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, GangSetLeader(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, if(), using()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, UpdatePositionById(), GetRaceSpecificCoinDefinition(), PerpetuumException(), MissionLocation(), GetSolvableRandomMissionsAtLocation(), if(), Visit()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVolunteerForCeo(), if()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, RandomPassablePositionFinder(), Perpetuum.Zones.Finders.PositionFinders, if(), FindPositionWithinIsland(), Find(), while()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, Update(), PerpetuumException(), Get(), Perpetuum.Zones.NpcSystem.Flocks, Insert(), foreach(), LoadAllConfig()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, EquipmentSetBonusResult(), Compute(), if(), EquipmentSetBonusCalculator(), foreach(), Perpetuum.Robots.EquipmentSets

### Community 817 - "Entity (Community 817)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, PerpetuumException(), LimitedCapacityContainer, AcceptVisitor(), GetMaximalQuantity(), AddItem(), CheckCapacityAndThrowIfFailed(), Perpetuum.Containers

### Community 827 - "Entity (Community 827)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, Perpetuum.Containers, and(), ContainerLogEntry, in(), ClearLog(), LogsToDictionary(), SaveToDb()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, ListContainer, HandleRequest(), using(), CheckContainerType(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, SetRelatedExtensions(), foreach(), Perpetuum.Services.Sparks, DeleteRelatedExtensions(), ToDictionary(), Spark

### Community 828 - "Entity (Community 828)"
Cohesion: 0.25
Nodes (8): Robot.cs, StopAllModules(), InitComponents(), foreach(), if(), GetRobotComponent(), CheckEnergySystemAndThrowIfFailed(), ResetTimer()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, OutpostDecay(), DoDecay(), OnUpdate(), if(), ResetDecayTimer(), Perpetuum.Zones.Intrusion

### Community 831 - "Entity (Community 831)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, Perpetuum, IsInRange(), for(), if(), GetAngle(), LineTo()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, SetBonusEffectApplicator, Perpetuum.Robots.EquipmentSets, ApplySetEffect(), foreach(), if(), Update()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, INpcPresences, HasActivePresence(), GetActivePresence(), GetNextPresence(), GetAllActivePresences(), Perpetuum.Zones.NpcSystem

### Community 801 - "Entity (Community 801)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, QueueSave(), AddItem(), catch(), AutoMarketTradeListViewModel(), LoadAsync(), Perpetuum.AdminTool.ViewModels, Remove()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, Update(), Enter(), SelectPrimaryTarget(), ToActiveAI(), AttackHostile(), Perpetuum.Zones.NpcSystem.AI, Exit()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, ReloadItems(), RelocateItem(), AddItem(), AcceptVisitor(), Perpetuum.Robots, SendUpdateToOwnerAsync(), RobotInventory

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, Update(), if(), Perpetuum.Timers, CreateWithRandom(), _action(), TimerAction()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, if(), GetArtifactLoots(), GetArtifactInfo(), GetArtifacts(), CreateArtifactFromRecord()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), ItemShopBuy, PerpetuumException(), using()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayReward(), PayAsMineral(), Log(), if(), PayAsArtifact(), MissionTargetRewardCalculator(), PayQuantityAndReward()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, EquipModule(), IsRobotNotAllowed(), ChangeModule(), InitModules(), foreach(), if(), return()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, PerpetuumException(), Perpetuum.RequestHandlers.Gangs, GangLeave(), HandleRequest(), if(), using()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, RepathToTarget(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, if(), Enter(), HunterSelfDestructAI(), Update()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, MarketInsertAverageForCF(), foreach(), if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Markets

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, SetOutpost(), SAPRelic, if(), Perpetuum.Services.Relics, BuildAndAddToZone(), PopRelic()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, foreach(), if(), GenerateNoise(), RandomWalkMineralNodeGenerator(), while()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitMineralLayer(), VisitGravelLayer(), GenerateMineralNode(), if(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, ResetMyDictionary(), Log(), PerpetuumException(), if(), CheckTargetConsistency(), switch(), SetTargetPosition_ConfigTarget()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, while(), SendQueueInfoToWaitingClients(), lock(), DequeueAccountInfo(), LoginQueueService(), if(), SignInInfo()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, foreach(), GetMaterialMultiplier(), GetAdditiveComponent(), GetFacilityInfo(), GetMaterialExtensionBonus(), return(), Perpetuum.Services.ProductionEngine.Facilities

### Community 744 - "Entity (Community 744)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Update(), _presenceFactory(), Perpetuum.Zones.NpcSystem.Presences, LoadAll(), OnPresenceExpired(), GetPresences(), Factory()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, AddOrRefreshExisting(), AwardPseudoThreats(), IPseudoThreatManager, Update(), Remove()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceConfigReader, GetAll(), foreach(), CreateIZGroupFromRecord(), CreatePresenceConfigurationFromRecord()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, Perpetuum.Containers, AcceptVisitor(), if(), Create(), InfiniteBoxContainer, return()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Start(), Perpetuum.Network, AcceptSocketCallback(), catch(), if(), ListenerHelper()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Start(), AnonymousProcess(), Perpetuum.Threading.Process, Create(), Update(), Stop()

### Community 833 - "Entity (Community 833)"
Cohesion: 0.25
Nodes (8): Effect.cs, AppendToStream(), ApplyTo(), EffectFactory(), EffectEventHandler(), Perpetuum.Zones.Effects, OnTick(), Update()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.25
Nodes (8): Npc.cs, Npc(), EnqueueKill(), IsWalkable(), if(), IsHostile(), SetEP(), SearchForMissionOwnerAndSubmitKill()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUpdate(), AddLock(), OnEnterZone(), OnUnitTileChanged(), OnUnitEffectChanged(), AcceptVisitor(), Perpetuum.Zones.NpcSystem

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, TryActiveModule(), if(), ModuleActivator(), Perpetuum.Zones.NpcSystem.AI, Update(), Visit()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, Perpetuum.Containers.SystemContainers, IsItemTrashed(), Get(), MoveToTrash(), Trashcan, return()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, LoadPricesAsync(), EconomyInsuranceRepository(), Perpetuum.AdminTool.Economy, RecalculateAsync(), LoadConfigAsync(), while()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.25
Nodes (8): Transactional.cs, SetValue(), Commit(), Prepare(), Rollback(), GetValue(), Perpetuum.Data, Transactional

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, Perpetuum.Zones.Terrains.Materials.Plants, LoadRuleByName(), if(), foreach(), LoadPlantRulesWithOverrides(), PlantRuleLoader()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, return(), Perpetuum.Services.EventServices, if(), DiscordPinStateRepository, public(), Upsert()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, RoamingPresence(), Perpetuum.Zones.NpcSystem.Presences, OnUpdate(), OnSpawned(), Log(), IRoamingPresence

### Community 838 - "Entity (Community 838)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, Update(), CentralBank, AddAmount(), ICentralBank, Perpetuum.Common, SubAmount()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, Perpetuum.Zones.Decors, FindQuaternionRotationAndMirror(), GetServerPosition(), GetHomogeneousPosition(), FindQuaternionRotation(), DecorDescription, ToDictionary()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, NPCBaseGrowthState(), if(), GrowSpawnState(), for(), GrowthState(), NPCBaseSpawnState(), OnSpawned()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, OnCancelClick(), AddSetMemberWindow(), InitializeComponent(), OnAddClick(), if(), Perpetuum.AdminTool.Views

### Community 813 - "Entity (Community 813)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, return(), Clamp(), IsApproximatelyEqual(), if(), IsInRange(), IsZero(), Mix()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, Perpetuum.Containers.SystemContainers, AcceptVisitor(), GetByName(), if(), SystemContainer(), return()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToItem(), ToDictionary(), MineralScanResult(), Perpetuum.Zones.Scanning.Results, ToString(), ToPacket()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, UnitScannerModule, if(), foreach(), BuildScanResultPacket(), OnTargetScanned(), Perpetuum.Zones.Scanning.Modules, ScanItems()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationSnapshot, RefreshOriginalFromCurrent(), CreateNew(), Perpetuum.AdminTool.Templates, ApplySnapshot(), RobotTemplateRelationRow()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.25
Nodes (8): EPBonusEventService.cs, Update(), GetBonus(), Start(), Perpetuum.Services.EventServices, Activate(), GetTimeRemained(), CalculateNextState()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, GangDelete(), if(), Perpetuum.RequestHandlers.Gangs, PerpetuumException(), HandleRequest(), using()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, return(), if(), Perpetuum.Zones.Training, AcceptVisitor(), GetTrainingCorporation(), TrainingDockingBase()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, SetTargetDefinition(), OnInsertToDb(), CollectComponentsFromIndustrialMissions(), SetComponentsFromRunningTargets(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, ToString(), ToDictionary()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, WriteSessionCountToDb(), Perpetuum.Services.Sessions, Update(), Stop(), SessionCountWriter(), Start()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, TimeTracker(), Perpetuum.Timers, Extend(), Reset(), Update(), ToString()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, StartAsync(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, MissionStartForRequest(), AdminMissionStartByRequest(), StartMission(), using(), while()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, SetupEffect(), AcceptVisitor(), if(), AddProperty(), Perpetuum.Modules.EffectModules, TargetPainterModule()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, LoadFromClone(), AddResearchCost(), AddTechTreeRow(), Initialize(), AddEnablerExtension(), var(), Perpetuum.AdminTool.NewItem

### Community 799 - "Entity (Community 799)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithDuration(), Build(), foreach(), EffectBuilder(), if(), WithOwner(), WithPropertyModifier()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, while(), HasArtifacts(), FindArtifactPosition(), foreach(), GenerateArtifacts(), GetNextArtifactType(), Perpetuum.Zones.Artifacts.Generators

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), AddEffectModifier(), ApplyEffectModifiers(), if(), OptimalRangeProperty()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, if(), DeliveryHelper(), AddKeys(), EnqueueProgressInfo(), Factory(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 763 - "Entity (Community 763)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, PBSHighwayHandler(), for(), if(), Init(), foreach(), ProcessStuff(), ProcessEnquedAreas()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): IServerWideEpBonusRepository.cs, IServerWideEpBonusRepository.cs, IServerWideEpBonusRepository, Get(), GetForUpdate(), ClearExpired(), Save(), Perpetuum.Services.EventServices

### Community 779 - "Entity (Community 779)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, SendReplyCommand(), if(), lock(), OnQueueChanged(), LoadPlayerAndSendReply(), ZoneEnterQueueService(), while()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, MineDetectorModule(), if(), AddProperty(), AcceptVisitor(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, if(), AcceptVisitor(), return()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Perpetuum.Zones.Terrains.Materials.Minerals, Delete(), Insert(), IMineralNodeRepository, GetAll(), Update()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, return(), CategoryFlagsMask(), Perpetuum.AdminTool.Packages, MatchesAnyRoot(), GetTierLabel(), BuildFilteredList(), while()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, Entry(), foreach(), Describe(), if(), Perpetuum.AdminTool.Entities, CategoryFlagsCatalog()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.46
Nodes (8): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, if(), SentryTurretCombatAI(), Update(), TryPriorityStrategy(), Perpetuum.Zones.NpcSystem.AI, InitSelector()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, Perpetuum.Services.TechTree, GetInfo(), GetUnlockedNodes(), NodeUnlocked(), TechTreeService(), AddInfoToDictionary()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, CalculateMaterialAndTimeEfficiency(), LoadItemAndResearchKit(), CalculateFinalResearchTimeSeconds(), if(), EndResearch(), return(), PerpetuumException()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, using(), Perpetuum.RequestHandlers.Gangs, GangKick(), if(), HandleRequest(), PerpetuumException()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, UnitVisibility(), ResetLineOfSight(), if(), ExpiringLosHolder(), GetLineOfSight(), Perpetuum.Units

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, if(), OnOkClick(), InitializeComponent(), OnCancelClick(), RobotTemplateEditorWindow(), Perpetuum.AdminTool.Views

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Update(), Perpetuum.Zones.Movements, if(), RandomMovement(), SelectRandomDirection(), Start()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, OnCancelClick(), AddLanguageWindow(), OnAddClick(), if(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, OnFilterTextChanged(), AddAutoMarketItemViewModel(), MatchesFilter(), if(), foreach(), Perpetuum.AdminTool.ViewModels

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Update(), Start(), foreach(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceManager(), Stop()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, Perpetuum.Services.ProductionEngine, GetProductionCostByED(), IProductionCostReader, GetProductionCostModByED(), ProductionCost, ProductionCostReader()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): StaleOnlineFlagCensus.cs, StaleOnlineFlagCensus.cs, Update(), Start(), Perpetuum.Services.Sessions, Report(), StaleOnlineFlagCensus(), Stop()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, if(), CreateRobotTemplateFromRecord(), GetAll(), Get(), RobotTemplateReader, Perpetuum.Items.Templates

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, if(), Factory(), DoTeleportAsync(), catch(), TeleportWithinZone(), Perpetuum.Zones.Teleporting.Strategies

### Community 836 - "Entity (Community 836)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, OnModuleUse(), AppendPlayerTopScoresToPacket(), IncrementPlayerScore(), AppendTopScoresToPacket(), ActiveHackingSAP(), Perpetuum.Zones.Intrusion

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Start(), Reset(), Perpetuum.Timers, SetStart(), Update(), TimeKeeper()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, foreach(), AddFlockRowWindow(), InitializeComponent(), OnAddClick(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 822 - "Entity (Community 822)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, while(), Stop(), RemoveProcess(), AddProcess(), Start(), Perpetuum.Threading.Process, UpdateLoop()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository(), Add(), GetAll(), Delete(), Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Perpetuum.Services.MarketEngine, LogEventFormatter(), Log(), GetHistory(), Format(), MarketTaxChangeLogger()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.25
Nodes (8): PathFindService.cs, Start(), EnqueuePathFinding(), Perpetuum.Services.PathFind, for(), ProcessPathFindingQueue(), Update(), Stop()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, RecordToMissionHistory(), Perpetuum.RequestHandlers.Missions, MissionLogList, if(), HandleRequest(), GetMissionLog()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Insert(), Delete(), IChannelRepository, GetAll(), Update(), Perpetuum.Services.Channels

### Community 743 - "Entity (Community 743)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, OnSessionAdded(), Add(), GetByCharacter(), GetByAccount(), if(), Stop(), SessionManager()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnReloadClick(), OnAddClick(), OnSaveClick(), while(), RobotTemplateRelationsView()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, Perpetuum.Tests.Fakes.Data, ArgumentException(), if(), foreach(), FromRows(), Empty()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, Perpetuum.AdminTool.Views, foreach(), OnCancelClick(), OnAddClick(), InitializeComponent(), AddPresenceRowWindow()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, Perpetuum.Zones.DamageProcessors, CalculateAbsorbedDamage(), CalculateKersValue(), foreach(), while(), TakeDamage(), ProcessFirstDamage()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, if(), foreach(), HandleRequest(), FittingPresetApply(), using(), Perpetuum.RequestHandlers.FittingPreset

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, HandleRequest(), if(), MarketBuyItem(), ActivityEvent(), using(), Perpetuum.RequestHandlers.Markets

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, Sender(), if(), AddSafeSpawnPoint(), HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, GetAll(), foreach(), GetDestinationZones(), IMobileTeleportToZoneMap, Perpetuum.Zones.Teleporting, MobileTeleportZoneMapCache()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, Perpetuum.RequestHandlers.Zone.Containers, HandleRequest(), CheckFieldTerminalRange(), CheckContainerType(), using(), StackItems

### Community 659 - "Entity (Community 659)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TranslationsViewModel(), Load(), Perpetuum.AdminTool.ViewModels, Save(), RemoveSelected(), TryAddLanguage(), TryAddKey()

### Community 658 - "Entity (Community 658)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, while(), OnAddClick(), OnSaveClick(), OnReloadClick(), NpcLootView(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, EnergyDispersionModule(), Perpetuum.Modules, if(), AddProperty(), EnergyDispersionEventArgs(), ModifyValueByReactorRadiation()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, Perpetuum.Zones.Terrains, ILayer, GetArea(), GetValue(), SetValue(), SetArea()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, Perpetuum.RequestHandlers, MineralScanResultMove, foreach(), HandleRequest(), if(), using()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestDescriptionToken(), Perpetuum.AdminTool.NewItem, OnDefinitionNameChanged(), OnCategoryFlagsChanged(), LoadFromClone(), BasicPanelViewModel(), SuggestName()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, Factory(), Perpetuum.Groups.Corporations.Loggers, GetHistory(), WriteLogEventToDb(), SetMemberRole(), CorporationLogger()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, OnAddClick(), AddSetThresholdWindow(), InitializeComponent(), if(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 627 - "Entity (Community 627)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, if(), FromCurrentTime(), GameTimeInfo(), FromTime(), GetDayState(), Perpetuum.Services.Daytime

### Community 637 - "Entity (Community 637)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, using(), PerpetuumException(), RampSample, HandleRequest(), MixValues(), Perpetuum.RequestHandlers.Zone, ZoneDrawRamp

### Community 631 - "Entity (Community 631)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, SignalParticipationAsync(), if(), CollectTargetsFromAllGangMembers(), foreach(), EnqueueMissionEventInfo(), EnqueueMissionEventInfoLocally(), MissionHandler()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, ToString(), LootItem(), AppendToPacket(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 699 - "Entity (Community 699)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, return(), IsAdminOrGm(), IsAnyPrivilegeSet(), Perpetuum, IsAny(), switch()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, var(), CanRefresh(), Perpetuum.AdminTool.ViewModels, TotalIn(), EconomyNicFlowViewModel(), catch(), RefreshAsync()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, CorporationRentHangar(), PerpetuumException(), if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetRobotComponentExtensionBonus(), GetCharacterDefaultExtensions(), GetEnablerExtensions(), GetExtensions(), IExtensionReader, Perpetuum.Services.ExtensionService

### Community 703 - "Entity (Community 703)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, return(), default(), Perpetuum, IsNullOrEmpty(), for(), action(), while()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, Perpetuum.Zones.PBS.EffectNodes, PBSEffectEmitter, foreach(), OnPropertyChanged(), OnApplyEffect(), GetTargetUnits(), CollectCoreConsumption()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, HandleRequest(), lock(), catch(), CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades, TradeSetOffer()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, using(), if(), foreach(), HandleRequest(), ExtensionRevert, Perpetuum.RequestHandlers.Extensions

### Community 700 - "Entity (Community 700)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TargetRandomTile(), GetStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialTargetSelectionStrategy(), TargetPoorestTile(), TryInvokeStrategy(), TargetRichestTile()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, Unequip(), RegisterDamage(), SetRenewRequired(), SetupEffect(), Perpetuum.Modules.AdaptiveAlloy, switch(), while()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, using(), MineralScanResultDelete, HandleRequest(), foreach(), if(), Perpetuum.RequestHandlers

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterPatrolAI(), HunterDroneAI(), ToHunterApproachAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterSelfDestructAI(), ToHunterRetreatAI()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDrawDecorEnvByDef, catch(), foreach()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, EconomyInsuranceView(), if(), OnLoaded(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, Perpetuum.Zones.Teleporting, AcceptVisitor(), GetTeleportDescriptions(), if(), ToDictionary()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, IsVisible(), Perpetuum.Services.MarketEngine, InsertAveragePrice(), GetBaseEid(), GetAveragePriceByMarket(), CreateCollector()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, PBSRenameNode, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using(), if()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), NpcDeleteSafeSpawnPoint

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ValidateStep1(), ScoringModeOption(), OnPropertyChanged(), if(), foreach(), ActivityTypeOption()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, if(), using(), ProductionLineStart(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, Perpetuum.Modules, if(), OnGathererMaterial(), CalculateEp(), GathererModule()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategyBuilder(), CombatPrimaryLockSelectionStrategySelector(), Build()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, The_connection_string_comes_from_perpetuum_ini(), Writes_are_disabled_unless_explicitly_allowed(), The_database_accepts_a_connection(), Perpetuum.Tests.Integration.Infrastructure, EnvironmentDiscoveryTests

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, Perpetuum.RequestHandlers, AccountConfirmEmail(), if(), HandleRequest(), PerpetuumException()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, if(), Perpetuum.RequestHandlers.Zone, FieldTerminalInfo, PerpetuumException(), HandleRequest()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, using(), ExtensionBuyEpBoost(), Perpetuum.RequestHandlers.Extensions, if(), HandleRequest()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, Perpetuum.RequestHandlers.Characters, foreach(), CharacterGetProfiles(), HandleRequest(), if()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, LineOfSight(), for(), CylinderIntersection(), GetAltitude(), Perpetuum.Zones, LOSResult

### Community 894 - "Entity (Community 894)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, Perpetuum.Items, GetDefaultPrice(), LoadPrices(), GetAveragePrice(), Factory(), GetAverageWorldPriceByComponents()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateList(), SendRobotTemplateListWhenTransactionCompleted(), HandleRequest()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, using(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), RobotTemplateDelete()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), CombatPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Create(), CombatPrimaryLockSelectionStrategyBuilder()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): SessionDiagnostics.cs, SessionDiagnostics.cs, DescribeStaleLogin(), DescribeCensus(), Seconds(), Perpetuum.Services.Sessions, DescribeClosing()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, PerpetuumException(), BaseGetMyItems()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Build(), IndustrialPrimaryLockSelectionStrategySelector(), IndustrialPrimaryLockSelectionStrategyBuilder()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, IsAdmin(), commandMethod(), CommandDelegate(), TryParseAdminCommand(), Perpetuum.Services.Channels.ChatCommands, IsAdminCommand()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, HandleRequest(), if(), AccountBan(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 956 - "Entity (Community 956)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Commit(), _onCommit(), Rollback(), Perpetuum.Data, Prepare(), InDoubt()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, _calculator(), Perpetuum.PathFinders, Heuristic(), HeuristicCalculator(), Calculate()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountUnban(), if()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, while(), if(), LayerFileIO(), for(), CreateTerrainDataFilename(), foreach()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, HandleRequest(), PBSSetTerritoryVisibility, if(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.52
Nodes (7): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, lock(), ColoredConsoleLogger(), Perpetuum.Log.Loggers, Log(), switch()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, HandleRequest(), ProximityProbeRegisterSet(), using(), if(), Perpetuum.RequestHandlers

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, Perpetuum.RequestHandlers.Corporations, foreach(), HandleRequest(), using(), CorporationSetMembersNeutral()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Missions, MissionFlush()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, OnApplyingEffect(), CanApplyEffect(), OnError(), Perpetuum.Modules.EffectModules, SetupEffect(), AcceptVisitor()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, AnonymousDisposable(), Dispose(), Create(), Perpetuum.Threading, if()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, if(), using(), Perpetuum.RequestHandlers.Production, ProductionRemoveFacility(), HandleRequest()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, HandleRequest(), using(), ZoneForceDeconstruct, Perpetuum.RequestHandlers.Zone, if()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, MatchesFilter(), OnFilterChanged(), if(), CategoryFlagsPickerViewModel()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, Perpetuum.AdminTool.Views, ConfirmSqlWindow(), OnConfirmClick(), OnCancelClick(), InitializeComponent()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, if(), UpdateGlobalPurchaseCount(), PerpetuumException(), ItemShop(), CheckStanding(), GetAll()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using(), ZoneSetLayerWithBitMap(), if()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, if(), HandleRequest(), ZoneDrawBlockingByDefinition(), Perpetuum.RequestHandlers.Zone, foreach()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, CheckAccuracy(), AddProperty(), GetDamageBuilder(), Perpetuum.Modules.Weapons, FirearmWeaponModule()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.29
Nodes (7): Logger.cs, Exception(), Error(), Logger(), Perpetuum.Log, DebugWarning(), DebugInfo()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, NavigateToSeason(), catch(), LoadAsync(), OnPropertyChanged(), NewSeason(), ShowPackagesPanel()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, OnAddClick(), InitializeComponent(), Perpetuum.AdminTool.Views, AddKeyWindow(), OnCancelClick()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, Init(), WriteToSql(), for(), Factory(), ToDictionary(), Perpetuum.Services.ProductionEngine

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, return(), Position(), Perpetuum.EntityFramework, ToGenxyString(), EntityDefaultOptions()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, Perpetuum.Items, Pack(), PerpetuumException(), if(), foreach(), ItemPacker

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, LoadCwData(), CharacterWizardData(), HandleRequest(), CreateCharacterWizardData(), Perpetuum.RequestHandlers.Characters

### Community 947 - "Entity (Community 947)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, GetCurrentDayTime(), OnSubscribe(), Perpetuum.Services.Daytime, Update(), Subscribe(), if()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), PerpetuumException(), if(), ZoneNpcFlockSet()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetPlayer(), GetCharacters(), Perpetuum.Zones, SendMessageToPlayers(), GetPlayerOrThrow(), ToPlayerOrGetOwnerPlayer()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, using(), Perpetuum.RequestHandlers.Missions, MissionDeliver(), if(), HandleRequest()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, OnAddClick(), AddNpcLootRowWindow(), OnCancelClick()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, Update(), ToGuardCombatDroneAI(), ToAttackCombatDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), ZoneDecorSet

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, RandomFlockSelector(), SelectRandomFlockByPresence(), Perpetuum.Zones.NpcSystem.Presences, foreach(), if()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, EventListenerService(), catch(), PublishMessage(), NotifyListeners(), lock(), if()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, if(), foreach(), ZoneCleanBlockingByDefinition(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, TerrainLock(), if(), Perpetuum.Zones.Locking.Locks, Equals(), AcceptVisitor()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackers(), SapAttackersRepository, CreateSapAttackersSpawn(), CreateFromRecord(), Perpetuum.Zones.NpcSystem.SapAttackers

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, Perpetuum.AdminTool.Views, PackagesView(), if(), OnReloadClick(), InitializeComponent()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, WriteSuccessLog(), PerpetuumException(), if(), AdvanceTarget_WithQuantity(), Advance_SimpleTarget(), MissionTargetInProgress()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, switch(), FindMyStructure(), for(), foreach(), if(), ReadMissionInProgressByRecord()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Add(), AddNewEntityName(), Clear(), Perpetuum.AdminTool.Editing, ChangeQueue

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, MissionResolveInfo, FromRecord(), InsertToDb(), if(), Perpetuum.Services.MissionEngine.Missions

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSetReinforceCounter, if(), using()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), if(), PerpetuumException(), MarketGetDefinitionAveragePrice()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, RegisterCreator(), Perpetuum, if(), Factory, TryCreate()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, GetProfitingOwner(), Visit(), ProfitingOwnerSelector, Perpetuum.Services.MarketEngine, if()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, ToDictionary(), GoodiePack, for(), if(), Perpetuum.Services.Relay

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma, if(), for(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 961 - "Entity (Community 961)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, Execute(), DbQuery(), if(), foreach(), SetParameter(), ExecuteHelper()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, if(), foreach(), InsuraceFacility(), InsuranceBuy(), GetInsurancePrice(), return()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, GetNoticedUnits(), Perpetuum.Zones.ProximityProbes, ProximityProbe, OnUnitsFound(), UpdatePlayerVisibility(), AcceptVisitor()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, ComputeAmountOnDead(), GetByTargetDefinition(), ComputeAmountOnDeconstruct(), Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct(), GetConstructionAmmoLootOnDead()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, AddProperty(), Activate(), ServerWideEpBooster, Perpetuum.Items, Initialize()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, ShieldHardenerModule(), Perpetuum.Modules.EffectModules, GetProperties(), UpdateAllProperties(), CreateEffect()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, InvulnerableEffect, if(), OnTick(), Perpetuum.Zones.Effects, OnRemoved()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, Perpetuum.RequestHandlers, ItemShopList(), HandleRequest(), PerpetuumException(), if()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, ToString(), GetAllActivePresences(), HasActivePresence(), GetActivePresence(), Perpetuum.Zones.NpcSystem.Reinforcements, if()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, Perpetuum.Modules.EffectModules, AcceptVisitor(), ArmorHardenerModule, if(), SetupEffect()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, using(), RemoveAmmo(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, if(), Perpetuum.RequestHandlers.Socials, SocialBlockFriend, HandleRequest(), using()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, Perpetuum.Zones.Environments, CollectEnvironmentFromPosition(), ListEnvironmentDescriptions(), IEnvironmentHandler, SampleEnvironment()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, using(), if(), foreach(), CleanEnvironmentWithMirrorAndTurns(), CleanEnvironmentFromLayers(), DrawEnvironmentWithMirrorAndTurns()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, OnPropertyChanged(), foreach(), catch(), RefreshFilter(), if(), RebuildPickItems()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileStrongholdTeleport(), VisitTeleport(), VisitMobileTeleport(), VisitMobileWorldTeleport(), Perpetuum.Zones.Teleporting

### Community 878 - "Entity (Community 878)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Update(), AddOrRefreshExisting(), Perpetuum.Zones.NpcSystem.ThreatManaging, if(), AwardPseudoThreats(), Remove()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, using(), Perpetuum.RequestHandlers.Production, HandleRequest(), if(), ProductionLineSetRounds()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, PerpetuumException(), GangInvite(), if(), Perpetuum.RequestHandlers.Gangs, HandleRequest()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, using(), SendAllPresetsToCharacter(), HandleRequest(), FittingPresetSave(), Perpetuum.RequestHandlers.FittingPreset

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, Create(), TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder(), IndustrialPrimaryLockSelectionStrategySelector()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, ArmorRepairModule(), Perpetuum.Modules, ArmorRepairerBaseModule(), UpdateProperty(), AddProperty(), AcceptVisitor()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, IsArmed(), Arm(), if(), Detonate(), Perpetuum.Zones.Effects

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.29
Nodes (7): IState.cs, Perpetuum.StateMachines, IState, _onEnter(), Create(), _onExit(), _onUpdate()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, SparkHelper(), UnlockSpark(), if(), CreateUnlockedSparkFromRecord(), CreateSparksListMessage(), SetSparkState()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, GetAll(), Perpetuum.Robots.Fitting, Insert(), Get(), CharacterFittingPresetRepository()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), using(), CorporationDropRoles

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, UnitHelper(), return(), DockingBaseHelper(), GetAllPublicDockingBases(), CreateUnit(), if()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, PerpetuumException(), if(), Perpetuum.RequestHandlers, LoadAccount(), SignInSteam()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, if(), Perpetuum.RequestHandlers.Characters, CharacterCheckNick(), catch(), HandleRequest()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, GetTrade(), ClearTrade(), AddTrade(), ITradeService, Perpetuum.Services.Trading

### Community 898 - "Entity (Community 898)"
Cohesion: 0.29
Nodes (7): Trade.cs, SendFinishCommand(), SetOffer(), TransferItems(), GetItems(), Factory(), Perpetuum.Services.Trading

### Community 916 - "Entity (Community 916)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, Perpetuum.Zones.Intrusion, OnTakeOver(), OnDamageTaken(), foreach(), IncrementNpcScore(), IncrementPlayerScore()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, AddSafeSpawnPoint(), HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using(), NpcAddSafeSpawnPoint

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures, if(), GetKioskInfo(), Kiosk()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, GetHighScores(), UpdateHighScore(), GetCharacterHighScores(), Perpetuum.Services.HighScores, IHighScoreService

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, GetIntrusionLootInfos(), GetFlockLootInfos(), Perpetuum.Services.Looting, ILootService, GetNpcLootInfos()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, InsertMember(), NotImplementedException(), if(), PerpetuumException(), foreach(), GangRepository()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, IArtifactReader, GetArtifactInfo(), GetArtifacts(), GetArtifactLoots(), Perpetuum.Zones.Artifacts.Repositories

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, HasFlag(), Perpetuum.ExportedTypes, EntityAttributeFlags(), return(), SetFlag()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), PBSSetStandingLimit, if(), HandleRequest()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, The_insurance_prices_query_runs_and_returns_the_expected_columns(), The_insurance_price_recalculation_procedure_exists(), InsuranceQueryTests, The_insurance_prices_columns_have_the_types_the_code_reads_them_as(), Perpetuum.Tests.Integration.Data

### Community 931 - "Entity (Community 931)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, where(), UpdateHighScore(), HighScoreService, Perpetuum.Services.HighScores, GetCharacterHighScores(), GetHighScores()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.29
Nodes (7): StaleOnlineFlagCensusTests.cs, The_census_reports_every_cycle_so_a_quiet_server_is_told_apart_from_a_dead_census(), A_flag_whose_account_has_no_session_is_counted_as_orphaned(), Perpetuum.Tests.Unit, Nothing_is_orphaned_while_every_flag_has_a_session_behind_it(), The_census_takes_a_reading_as_soon_as_it_starts(), Two_flags_on_one_account_with_no_session_are_both_counted()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, LeaveChannel(), if(), foreach(), UpdateChannel(), ChannelManager(), DiscordIntegrationMessage()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, NpcReinforcementSpawner(), CleanupAllAttackers(), foreach(), if(), UpdateAggro(), SpreadAggro()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, Perpetuum.Groups.Gangs, AddInvite(), GetInvites(), IGangInviteService, RemoveInvite()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, Factory(), EnqueueHarvestLog(), Perpetuum.Zones, while(), Update(), HarvestLogEntry

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, ExpireWave(), DoSpawning(), if(), DoBeams(), OnSpawning(), CheckReinforcements()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, IIndustrialValueManager, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Contains(), Clear(), Remove()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, Perpetuum.Zones.NpcSystem.Presences, LoadFlocks(), for(), DirectPresence(), _flockConfigurationBuilderFactory(), CreateFlockConfigurationBuilder()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, for(), ClearPlantBlocking(), DamageToPlantOnArea(), IsBlocked(), IsPassable(), if()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, Perpetuum.Services.TechTree, GetPrices(), TechTreeInfoService, GetGroupInfos(), GetNodes()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, GetAll(), Insert(), Perpetuum.Zones.Teleporting, UpdateActive(), ITeleportDescriptionRepository

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationInviteReply(), if()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, GetUnlockedNodes(), NodeUnlocked(), AddInfoToDictionary(), CachedTechTreeService(), Perpetuum.Services.TechTree

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, Update(), MiningLogEntry, Factory(), EnqueueMiningLog(), Perpetuum.Zones, while()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountGet(), if()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, CopyTo(), Clear(), ContainsKey(), Contains(), TryGetValue(), Perpetuum.Collections

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, TechTreeResearch, HandleRequest(), Perpetuum.RequestHandlers.TechTree, foreach(), using()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, HandleRequest(), AccountDelete(), Perpetuum.RequestHandlers.AdminTools, if(), PerpetuumException()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, Perpetuum.Services.RiftSystem, if(), RiftSpawnPositionFinder(), while(), OnRiftRemovedFromZone(), Update()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, Prepare(), TerrainDegradeOperation(), Perpetuum.Zones.Terrains.Terraforming, DoTerraform(), AcceptVisitor()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, OnEnterZone(), IZoneEffectHandler, RemoveEffect(), Perpetuum.Zones.Effects.ZoneEffects, AddEffect()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, Perpetuum, Parse(), Message(), ToString(), ToBytes()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, FlockConfigurationRepository(), cast(), GetAllByPresence(), GetAll(), Delete(), if()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, ReloadAsync(), foreach(), PresenceFlocksViewModel(), catch(), Perpetuum.AdminTool.ViewModels

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, DistanceConstants, Perpetuum.Zones, GetEnumDictionary(), if(), foreach()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, using(), HandleRequest(), CharacterDelete(), Perpetuum.RequestHandlers.Characters, if()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, SetAlive(), SetLoots(), using(), incrementLifeSpan(), if(), PopRelic()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, PBSArmorRepairerNode(), foreach(), if(), ActiveEnergyState(), EnergyStateFactory(), WarmUpEnergyState()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, FeedWithItems(), Perpetuum.Zones.PBS.Reactors, PBSActiveObjectAction(), GetDebugInfo(), ToDictionary(), CoreFromEnergyWell()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, Perpetuum.Services.TechTree, GetUnlockedNodes(), AddInfoToDictionary(), ITechTreeService, NodeUnlocked()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceManager, GetPresences(), AddPresence(), CreatePresence()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, if(), ZoneSetRuntimeZoneEntityName

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), PerpetuumException(), ZoneGetZoneObjectDebugInfo()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, while(), Perpetuum.Threading, if(), fixed(), Update()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, using(), Perpetuum.RequestHandlers.Corporations, if(), CorporationHangarSetAccess, HandleRequest()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, RemoveInvite(), Stop(), OnGangDisbanded(), GetInvites(), foreach(), Perpetuum.Groups.Gangs

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, Perpetuum.Groups.Gangs, if(), RemoveInvitesByGang(), GetInvite(), foreach()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, PwdBox_PasswordChanged(), if(), Perpetuum.AdminTool.Views, InitializeComponent(), LoginWindow()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, if(), IntrusionSAPGetItemInfo, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), NewEntityWindow(), InitializeComponent(), OnCreateClick()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, catch(), HandleRequest(), ZoneDrawAllDecors, foreach(), Perpetuum.RequestHandlers.Zone

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, SocialDeleteFriend, using(), HandleRequest(), Perpetuum.RequestHandlers.Socials, if()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), HandleRequest(), NpcSetSafeSpawnPoint, using()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, SetActivePresence(), Perpetuum.Zones.NpcSystem, INpcPresence, DeactivatePresence(), IsActivePresence()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, ArtifactLootItems(), if(), TrainingArtifactLootGenerator(), Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, Perpetuum.Modules, if(), OnAction(), CoreBoosterModule(), ConsumeAmmo()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, BeamBuilder(), WithTargetPosition(), WithPosition(), WithSourcePosition(), if(), WithDuration()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Delete(), Insert(), IZoneUnitRepository, Update(), Perpetuum.Zones.ZoneEntityRepositories

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, Perpetuum.RequestHandlers.Markets, catch(), MarketGetInfo, foreach(), HandleRequest()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, MissionReset(), if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Missions

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, Perpetuum.RequestHandlers.Missions, using(), MissionStart(), if(), HandleRequest()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, ProximityProbeRemove, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), using()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, using(), foreach(), ForceFactionStandings(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, InsertArtifact(), values(), ZoneArtifactRepository(), DeleteArtifact(), Perpetuum.Zones.Artifacts.Repositories

### Community 919 - "Entity (Community 919)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, ToHunterPatrolAI(), Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterSelfDestructAI(), ToHunterRetreatAI(), Enter()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), if(), using(), ProductionInsuranceBuy()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, BuildCommand(), Log(), Perpetuum.Common.Loggers, if(), PerpetuumException()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, OnError(), AcceptVisitor(), AddProperty(), ModifyValueByReactorRadiation(), OnAction(), Perpetuum.Modules

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, AddMany(), if(), Perpetuum.Services.Looting, AddWithStack(), foreach()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), PerpetuumException()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, Perpetuum.Host, if(), catch(), HostStateService, OnStateChanged()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, OnCancelClick(), NewTemplateWindow(), Perpetuum.AdminTool.Views, InitializeComponent(), OnCreateClick()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, BaseListFacilities(), if(), HandleRequest(), Perpetuum.RequestHandlers, switch()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository(), Update(), Delete(), Insert(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, Perpetuum.RequestHandlers.Markets, foreach(), using(), MarketFlush(), HandleRequest()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, using(), FittingPresetDelete, HandleRequest()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, NormalFlock(), ModifyRespawnMultiplier(), CreateMemberInZone(), if(), Log(), RespawnAllDeadNpcs()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.29
Nodes (7): Zone.cs, UpdateUnits(), UpdateSessions(), foreach(), if(), UpdatePlayerPresence(), MeasureUpdate()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostPrototyper, OutpostMill, OutpostRepair, OutpostResearchLab, Perpetuum.Services.ProductionEngine, OutpostRefinery

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, if(), ArenaRelic, PopRelic(), SetAlive(), Perpetuum.Services.Relics.Relics

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): StaleOnlineFlagsTests.cs, StaleOnlineFlagsTests.cs, Perpetuum.Tests.Unit, Clearing_stale_flags_only_matches_rows_that_are_actually_set(), StaleOnlineFlagsTests(), Clearing_stale_flags_says_nothing_when_none_were_set(), Clearing_stale_flags_reports_how_many_it_cleared()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, AddSafeSpawnPoint(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), NpcPlaceSafeSpawnPoint, using()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly(), foreach(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, PlaceOneType(), SendDrawFunctionFinished()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, PerpetuumException(), Argument(), Perpetuum, if(), Check()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper(), if(), foreach(), GetWorldTargets(), Perpetuum.Zones.Teleporting

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, Perpetuum.Data, FindUnsupportedKeywords(), catch(), foreach(), if()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, Perpetuum.Zones.NpcSystem, CreateBossInfoFromDB(), if(), NpcBossInfoBuilder(), GetBossInfoByFlockID()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, Perpetuum.AdminTool.ViewModels, foreach(), LoadAsync(), SeasonStatisticsViewModel(), Refresh()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, BuildStatusMessage(), ExpiringPBSDockingBase(), if(), SendMailStatusAsync(), OnFirst(), using()

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, PollAnswer, using(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 858 - "Entity (Community 858)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, CategoryFlagsMask(), OnModuleDefinitionChanged(), while(), PopulateModulePicks(), RobotTemplateSlotViewModel(), Perpetuum.AdminTool.ViewModels

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Save(), Load(), Perpetuum.AdminTool.Settings, AppSettingsStore, if()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetType(), TeleportDescriptionBuilder(), SetTargetZone(), SetTargetTeleport(), SetSourceZone(), SetSourceTeleport()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, WithIDGenerator(), SetHomeRange(), Perpetuum.Zones.NpcSystem.Flocks, FromDictionary(), Factory(), action()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, UpdateHostile(), Exit(), Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI(), ToAggressorAI()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, DeleteAllRegistered(), CorporationDocument(), CorporationDocumentConfig(), ToDictionary(), foreach(), if()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, SettingsLoader(), Perpetuum.Common, if(), LoadSettingsFromFile(), foreach()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, foreach(), ItemRepairer, Visit(), Perpetuum.Items, Repair()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, HandleRequest(), ForceDockAdmin(), ForceDock, using(), Perpetuum.RequestHandlers

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, GetDefinitionConfigDict(), HandleRequest(), Perpetuum.RequestHandlers, return(), GetDefinitionConfigUnits()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, GetMyKillReports, Perpetuum.RequestHandlers, HandleRequest(), switch(), return()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, CorporationHangarPayRent, Perpetuum.RequestHandlers.Corporations, using(), if(), HandleRequest()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, foreach(), NeuralyzerModule(), if(), Perpetuum.Modules, OnAction()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, InitializeComponent(), SeasonDetailView(), Perpetuum.AdminTool.Views, OnBackClick(), while()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, AcceptVisitor(), Perpetuum.Zones.Terrains.Terraforming.Operations, LevelTerraformingOperation(), if(), ProduceDirection()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, HasValue(), TranslationRow, Perpetuum.AdminTool.Translations, OnPropertyChanged(), if()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, if(), Perpetuum.RequestHandlers.Channels, ChannelCreateForTerminals(), HandleRequest(), foreach()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow(), OnReloadClick(), Perpetuum.AdminTool.Views, InitializeComponent(), OnCloseClick()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent(), AddTemplateRelationRowWindow(), OnAddClick()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, GetCommon(), ISparkTeleportRepository, Perpetuum.Services.Sparks.Teleports, GetAllByDockingBase(), GetAllByCharacter()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, Perpetuum.Modules.EffectModules, OnApplyingEffect(), SetupEffect(), CanApplyEffect(), AcceptVisitor(), AddProperty()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, CheckInactivePlayers(), UpdatePlayerScores(), foreach(), CheckPlayersInRange(), if(), PassiveHackingSAP()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Perpetuum, Divide(), DivideTicks(), Max(), Min(), Average()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.29
Nodes (7): LandMine.cs, OnDead(), IsDetected(), GetThis(), if(), CheckDeploymentAndThrow(), UpdateVisibility()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, PerpetuumException(), GetFinishedAndLastMissions(), if(), TriggeredMissionStart(), SelectAndStartConfigMission(), SelectAndStartRandomMission()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, GetCharacterIDs(), foreach(), ToCharacter(), Perpetuum.Accounting.Characters, if()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, if(), Perpetuum.Groups.Gangs, GangInviteInfo(), ForceRemove(), Update()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), PerpetuumException(), KioskInfo

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, AutoMarketView(), if(), Perpetuum.AdminTool.Views, OnFirstLoaded(), InitializeComponent()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, _onNext(), _onError(), AnonymousObserver(), Perpetuum.Reactive, _onCompleted()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, Perpetuum.Services.Looting, GetInfos(), foreach(), Generate(), CompositeLootGenerator()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, CreateDeployableItem(), FieldContainerCapsule(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 892 - "Entity (Community 892)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, if(), Activate(), PerpetuumException(), RespecToken, Perpetuum.Items

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, PerpetuumException(), if(), AccountOpenCreate(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.29
Nodes (7): Module.cs, OnUpdateProperty(), Module(), ApplyRobotPropertyModifiers(), AddProperty(), if(), foreach()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, using(), Perpetuum.RequestHandlers, PBSSetReimburseInfo, if(), HandleRequest()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, VisitLiquidLayer(), VisitGravelLayer(), CompareTo(), Perpetuum.Zones.Terrains.Materials.Minerals, while(), VisitOreLayer()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, OnFirstLoaded(), EconomyNicFlowView(), await(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, DisplaySlopesFromBuffer(), ExecuteTerraforming(), return(), FillBufferWithCurrentAltitude(), CalculateBufferOffset(), if()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, IProcess, Update(), Perpetuum.Threading.Process, Start(), Stop()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, CreateIntIDGenerator(), Perpetuum.IDGenerators, CreateLongIDGenerator(), LongIDGenerator(), IntIDGenerator()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, if(), OnTick(), CoTEffect, Perpetuum.Zones.Effects, SetCorePerTick()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, InitializeMaterialLists(), OnActivityTypeChanged(), Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnTargetDefinitionIdChanged(), OnSelectedEquipmentSetChanged()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, OnUpdate(), if(), OnPresenceExpired(), foreach(), OnSpawned(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, HandleRequest(), CorporationSearch, PerpetuumException(), Perpetuum.RequestHandlers.Corporations, if()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, ConvertBack(), EnumIntConverter, Perpetuum.AdminTool.Common, if(), Convert()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, GetThresholds(), Perpetuum.Robots.EquipmentSets, GetSetIdsForDefinition(), IEquipmentSetRepository, Init()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, foreach(), if(), CorporationDocumentOpen, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, CharactersRegisterHelper(), Perpetuum.Zones.PBS, GetMaxRegisteredCount(), ReloadRegistration(), GetRegisteredCharacters()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, SelectMany(), Perpetuum.Zones.Teleporting, if(), foreach(), ToDictionary()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), CheckContainerType(), CheckFieldTerminalRange(), CheckActiveModules(), CheckCombatState()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, Perpetuum.RequestHandlers.Production, if(), HandleRequest(), ProductionInProgressCorporation(), foreach()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Contains(), IThreatManager, Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, Clear()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, CopyToClipboard(), SaveAs(), Perpetuum.AdminTool.Export, if(), ExportScriptViewModel()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, ProcessNpcThreats(), if(), Perpetuum.Zones.NpcSystem.AI, BodyPullThreatHelper(), Visit()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, HasDuplicatePointTypes(), foreach(), RemoveTechTreeRow(), RemoveResearchCost(), if(), RemoveEnablerExtension()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, OpenConnection(), if(), DatabaseFixture(), InvalidOperationException(), Perpetuum.Tests.Integration.Infrastructure

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, Perpetuum.Groups.Corporations, values(), if(), CorporationTransactionLogger, BuildCommand()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Perpetuum.Groups.Corporations.Applications, InsertToDb(), DeleteFromDb(), GetAllByCharacter(), Convert(), Converter

### Community 906 - "Entity (Community 906)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, CreateBeam(), catch(), DoHarvesting(), Perpetuum.Modules, LargeHarvesterModule(), if()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, OnOkClick(), AttributeFlagsPickerWindow(), Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, OfNullableLong(), Of(), OfNullableInt(), Perpetuum.AdminTool.Editing, Identifier()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, using(), switch(), Perpetuum.RequestHandlers, HandleRequest(), TryGetRobotFromZone(), foreach()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, GetAll(), foreach(), if(), Perpetuum.Zones.ZoneEntityRepositories, DefaultZoneUnitReader()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, AddProperty(), CalculateCorePerTick(), StealthModule()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, Perpetuum.AdminTool.Packages, OnSeasonCountChanged(), OnNameChanged(), OnItemCountChanged(), OnPropertyChanged()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, IntrusionScannerAmmo(), AcceptVisitor(), if(), ModifyCycleTime(), Perpetuum.Zones.Scanning.Ammos

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, if(), using(), Perpetuum, action(), for()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, if(), using(), Perpetuum.RequestHandlers.Intrusion, IntrusionSetDefenseThreshold, HandleRequest()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, CompositeArtifactGenerator(), AddGenerator(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), foreach()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, Add(), TimerList, Update(), foreach(), Perpetuum.Timers

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, return(), Get(), GetNameByZoneId(), Perpetuum.Zones, ZoneStorage

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, using(), HandleRequest(), TakeTransportAssignment(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentTake

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, Get(), Perpetuum.Accounting, GetBySteamId(), IAccountRepository, GetAccessLevel()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, if(), IsMatchingWithItem(), Perpetuum.Services.ProductionEngine.ResearchKits, RandomResearchKit(), GetCalibrationDefaults()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, ModifyValueByReactorRadiation(), AcceptVisitor(), Perpetuum.Modules, OnError(), OnAction(), AddProperty()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), PerpetuumException(), ZoneItemShopList

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, using(), SparkTeleportDelete(), if(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterRename(), if(), PerpetuumException()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, FromDelta(), Perpetuum, return(), ToString(), GetHashCode(), IsBetween()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, SendSafeSpawnPoints(), HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcListSafeSpawnPoint

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.33
Nodes (6): HomingAI.cs, Enter(), ToHomeAI(), Update(), FillModuleActivators(), Perpetuum.Zones.NpcSystem.AI

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, MissionStartFromZone(), using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, ProductionLineDelete(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.33
Nodes (6): Layer.cs, for(), OnAreaUpdated(), OnUpdated(), OnUpdating(), Layer()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, OnMineralScanned(), if(), Perpetuum.Zones.Scanning.Scanners, Visit()

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, INotifyLayerUpdated, LayerUpdated(), Perpetuum.Zones.Terrains, LayerAreaUpdated()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, MailUsedFolders, HandleRequest(), if(), Perpetuum.RequestHandlers.Mails

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, var(), LoadCategoryRowsAsync(), Perpetuum.AdminTool.Economy, LoadAutoMarketRowsAsync(), while()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, MailMoveToFolder, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, Perpetuum.RequestHandlers.Characters, if(), CharacterSearch, HandleRequest()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDeleteMyApplication

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, TurretAI(), ToActiveAI(), Update(), Enter(), Perpetuum.Zones.NpcSystem.AI

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, ToString(), Threat(), Perpetuum.Zones.NpcSystem.ThreatManaging, Multiply()

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, Perpetuum.Zones, TryGetPlayer(), GetPlayer(), ZoneManager, IZoneManager

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, UnlockedSpark(), Perpetuum.Services.Sparks, ToDictionary(), if()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Perpetuum.Units, GetWreckBeamType(), WreckBeamBuilder(), Build()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, GetStanding(), SendStandingToDefaultAlliances(), GetStandingForDefaultCorporations(), Perpetuum.Services.Standing, GetStandingForDefaultAlliances()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, if(), MissionArtifactGenerator(), GenerateArtifacts()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, Perpetuum.Zones.Artifacts, IArtifactLoot, ArtifactLoot(), GetLootItemBuilder()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, AddReader(), Perpetuum.Zones.Artifacts.Repositories, CompositeArtifactReader(), GetArtifacts()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlope(), CheckSlope(), SlopeLayer(), for(), UpdateSlopeByArea()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), GiftOpen()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.33
Nodes (6): LoggersModule.cs, Perpetuum.Bootstrapper.Modules, ChannelLogger(), LoggerCache(), LoggersModule, Load()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, Update(), RefreshThreat(), PseudoThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, AutoMarketRepository(), new(), if(), while(), using()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, IBlobHandler, UpdateBlob(), Perpetuum.Zones.Blobs, ApplyBlobPenalty()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, catch(), SetDecor(), return(), if(), DecorHandler()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, ProductionResearch(), HandleRequest(), using(), Perpetuum.RequestHandlers.Production

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, GetByPresence(), Init(), RandomFlockReader, Perpetuum.Zones.NpcSystem.Presences

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, HandleRequest(), ExtensionHistory(), GetExtensionHistory(), Perpetuum.RequestHandlers.Extensions

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, AcceptVisitor(), OneTileScannerAmmo, if(), Perpetuum.Zones.Scanning.Ammos

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, GetEffect(), TryGetWeatherMessage(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), TryGetGameTimeMessage()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, GlobalTimer(), Perpetuum.Timers, if(), IsPassed()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, foreach(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterNickHistory

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, Perpetuum.Services.EventServices.EventProcessors, if(), HandleMessage(), AffectOutpostStability()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionResolveTest(), if()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, if(), OnPeriodOver(), RegisteredPlayer(), foreach(), AlarmSwitch()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): ServerWideEpBonusState.cs, ServerWideEpBonusState.cs, ServerWideEpBonusState(), GetRemaining(), IsActive(), Perpetuum.Services.EventServices

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, CorporationRename(), Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, CorporationTransfer, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinModerate(), if()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Generate(), NullLootGenerator, Perpetuum.Services.Looting, GetInfos()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailDelete, using()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, Perpetuum.RequestHandlers.Corporations, CorporationSetColor, HandleRequest(), using()

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, Perpetuum.AdminTool.Common, LongToForegroundConverter, ConvertBack(), Convert()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, using(), UpdateControlInfoWithinRange(), if(), for(), ProcessCircleHardEdge()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions, ExtensionFreeLockedEp()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, using(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), MissionSpotPlace

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, GetNews, HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, foreach(), HandleRequest(), CorporationHangarListAll(), Perpetuum.RequestHandlers.Corporations

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, catch(), TryAdd(), OnPropertyChanged(), if(), foreach()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, TryInvokeCommand(), WriteLogToDb(), if(), AdminCommandRouter(), ParseAdminCommand()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, RestoreFromDatabase(), EPBonusEventService(), PublishCommittedState(), lock(), if()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, HandleRequest(), ExtensionCategoryList(), LoadExtensionCategories(), Perpetuum.RequestHandlers.Extensions

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, HandleRequest(), ExtensionTest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, Perpetuum.RequestHandlers, ItemCountOnZone(), HandleRequest(), if()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, MissionGetOptions(), Perpetuum.RequestHandlers.Missions, HandleRequest(), if()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, using(), HandleRequest(), MarketTaxChange, Perpetuum.RequestHandlers.Markets

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, SendStateToClient(), IRelayStateService, ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, OnConnectionCreated(), AddToDictionary(), Init(), Perpetuum.Zones.PBS.ProductionNodes, OnSave()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, if(), RobotSetup(), Perpetuum.Robots, foreach()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, WarmUpenergyState(), PBSFacilityUpgradeNode(), if(), ActiveEnergyState(), EnergyStateFactory()

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, if(), HandleRequest(), StandingList(), Perpetuum.RequestHandlers.Standings

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, using(), TransportAssignmentCancel, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, if(), Destination(), CustomRiftConfig(), CustomRiftConfigReader(), GetById()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, RiftManager(), PveRiftSpawnPositionFinder(), FindSpawnPosition(), PvpRiftSpawnPositionFinder(), SpawnRift()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, Visit(), Perpetuum.RequestHandlers.Zone, UseItemVisitor(), if()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), using(), ForceStanding()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, CreateFromRecord(), if(), SparkTeleportRepository(), PerpetuumException(), NotImplementedException()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, using(), Perpetuum.RequestHandlers, SelectActiveRobot(), HandleRequest()

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.33
Nodes (6): Observer.cs, OnError(), Observer, Subscribe(), Dispose(), Perpetuum.Reactive

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, ProductionUnrepairItem, HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, GetCharacterSocial(), if(), Perpetuum.Services.Social, SocialService

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, using(), HandleRequest(), ProductionRefine(), Perpetuum.RequestHandlers.Production

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, if(), Perpetuum.Zones.Scanning.Ammos, AcceptVisitor(), TileScannerAmmo()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers, EpForActivityDailyLog

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, Perpetuum.AdminTool.Common, ConvertBack(), InverseBoolConverter, Convert()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Perpetuum, Ground(), Point(), GetCenter(), GetRandomPosition()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, catch(), Stop(), Start(), Perpetuum.Threading.Process, if()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, Update(), Perpetuum.StateMachines, ChangeState(), FiniteStateMachine

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, EffectPacketBuilder(), Perpetuum.Zones.Effects, Build(), if()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Update(), ToEscortCombatDroneAI(), ToRetreatCombatDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, Perpetuum.Zones.NpcSystem.AI, Exit(), Update(), ToAggressorAI(), ReturnToHomePosition()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, Dock, Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, AcceptVisitor(), Perpetuum.Modules.EffectModules, OnStateChanged(), CanApplyEffect(), OnAction()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, PBSFeedItemsHander, HandleRequest()

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, Perpetuum.Services.TechTree, ITechTreeInfoService, GetGroupInfos(), GetNodes()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, GetNodes(), GetGroupInfos(), CachedTechTreeInfoService(), Perpetuum.Services.TechTree

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, catch(), using(), RecalculatePricesAndRenewOrders(), Init(), if()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, InsertArtifact(), DeleteArtifact(), IArtifactRepository, Perpetuum.Zones.Artifacts.Repositories

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, LoadAllAsync(), while(), RobotTemplateRelationRepository(), Perpetuum.AdminTool.Templates

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, using(), RobotEmpty, Perpetuum.RequestHandlers, HandleRequest()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, ProductionSpawnCPRG, using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, using(), RequestStarterRobot, HandleRequest(), Perpetuum.RequestHandlers

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, MailOpen, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, HandleRequest(), using(), StackSelection, Perpetuum.RequestHandlers

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, return(), Perpetuum.Data, while(), ToEnumerable()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, Perpetuum.Tests.Fakes, Log(), Clear(), lock()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, lock(), Perpetuum.Tests.Infrastructure, Install(), if()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, Perpetuum.Tests.Unit, Info_is_recorded(), RecordingLoggerTests(), Exception_is_recorded_as_an_exception_event()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, HandleRequest(), RedeemableItemList(), using(), Perpetuum.RequestHandlers

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, WriteHexInteger(), if(), WriteChar(), GenxyWriter(), for()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, ZoneSOS(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, Factory(), GetOrAddCorporation(), switch(), Perpetuum.Groups.Corporations, HandleCorporationCommand()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, AddLogEntry(), if(), WriteLog(), foreach(), ContainerLogger()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, HandleRequest(), using(), ZoneNpcFlockDelete(), Perpetuum.RequestHandlers.Zone

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetCharacterDefaultExtensions(), if(), GetEnablerExtensions(), GetAllRaceExtensions(), ExtensionReader()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, IN(), for(), Perpetuum.AdminTool.NewItem, LoadCloneExtendedAsync(), LoadAsync()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToString(), Perpetuum.Services.ExtensionService, ExtensionInfo(), ToDictionary()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, if(), GetWinnerCorporationEid(), AppendTopScoresToPacket(), DestructionSAP(), OnDead()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, if(), switch(), PerpetuumException(), GenxyException(), CanUse()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GetOptionsByRequest(), GenerateConfigMissionOptions(), GenerateRandomMissionOptions(), GetFinishedAndLastMissions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, CharacterCreditService, Perpetuum.Accounting.Characters, SetCredit(), GetCredit()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations(), if(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, BuildCommand(), Perpetuum.Accounting.Characters, CharacterTransactionLogger, if()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, OnCharacterLogin(), ISeasonService, Perpetuum.Services.Seasons, RecordActivity()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, Perpetuum.RequestHandlers.Zone, ZoneClearLayer, switch(), HandleRequest()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, if(), HandleRequest(), ZoneClearWalls, Perpetuum.RequestHandlers.Zone

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, GetStrongholdTargets(), foreach(), Perpetuum.Zones.Teleporting, StrongholdTeleportTargetHelper()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Factory(), OnMineralScanned(), Scanner(), Perpetuum.Zones.Scanning.Scanners

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, HandleRequest(), ProductionCPRGForge(), Perpetuum.RequestHandlers.Production, using()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, Perpetuum.RequestHandlers, if(), BaseGetInfo(), HandleRequest()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationHangarFolderSectionCreate(), HandleRequest()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionReset, using()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralLayerVisitor, VisitLiquidLayer(), LayerVisitor, VisitGravelLayer()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions, ExtensionFreeAllLockedEpByCommand()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, IsValidPosition(), for(), if(), Perpetuum.Zones.Terrains

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, CorporationPayOut, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, EjectCargo(), if(), IsHostile(), IndustrialTurret(), Kill()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcMessage(), GetPlayerKiller(), GetMessage()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, DiscordIntegrationHandler(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), if()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, LoadAllAsync(), NpcLootRepository(), while(), Perpetuum.AdminTool.Loot

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, CreateTargetItem(), ToDictionary(), RemoveFromContainer(), CheckGlobalLimit(), Perpetuum.Services.ItemShop

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Generate(), IsPassable(), while(), Perpetuum.Zones.Terrains, Build()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, Update(), if(), Perpetuum.Zones.PBS, PBSObjectSaver()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, DecreaseMedicineAmount(), return(), InitMedicine(), WallHealerDeployer(), if()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, HandleRequest(), PBSGetReimburseInfo, Perpetuum.RequestHandlers, SendReimburseInfo()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, RefreshAsync(), Perpetuum.AdminTool.ViewModels, AutoMarketStatisticsViewModel(), CanRefresh(), Translate()

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, if(), EntityFactory(), Create(), Perpetuum.EntityFramework

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, HandleRequest(), using(), PBSBreakConnection, Perpetuum.RequestHandlers.Zone.PBS

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, HandleRequest(), ProductionHistory, Perpetuum.RequestHandlers.Production, if()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, BaseSelect, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, using(), CorporationForceInfo, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, ITeleportStrategyFactories, Perpetuum.Zones.Teleporting.Strategies, ITeleportStrategy, DoTeleport()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, Perpetuum.Units.DockingBases, SelectSpawnPosition(), Visit(), UndockSpawnPositionSelector

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, return(), Perpetuum, ToString(), FromLength(), GetHashCode()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, FlockLoad, LoadAllAsync(), Perpetuum.AdminTool.Npc, FlockSummary, LoadByPresenceAsync()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, foreach(), PopulatePicks(), RebuildSlots(), LoadFromGenxy(), if()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationVoteStart

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, HandleRequest(), ZoneDisplayMissionRandomPoints(), Perpetuum.RequestHandlers.Zone.MissionRequests, foreach()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, using(), MissionSpotUpdate, HandleRequest()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, CorporationDeleteApplication, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, ZoneHealAllWalls, Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneKillNPlants

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, if(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockSetParameter, HandleRequest()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, HandleRequest(), CorporationBulletinEntryDelete(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, RequestHandlerProfiler(), Perpetuum.Host.Requests, IRequestHandler, HandleRequest()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, TransferData(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, UpdateNews, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, RemoteControlledUnit, Initialize(), AddProperty(), Perpetuum.Zones.RemoteControl

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Get(), Perpetuum.Zones.NpcSystem.Presences, IPresenceConfigurationReader, GetAll()

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, LogExceptions(), catch(), if(), Perpetuum

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), GetZoneInfo(), GetZoneConfigDictionary()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone.PBS, PBSGetTerritories, GenerateTerritoryDictionary()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, ErrorPacketBuilder(), Build(), Perpetuum.Players, Packet()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, Build(), With(), FlockConfigurationBuilder(), WithDefinition(), SetID()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, WithinRangeOfNPCBase(), InitStateMachine(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, GrowingNPCBasePresence()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, if(), GangInviteService(), Start(), Update(), AddInvite()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, foreach(), AddPresence(), if(), CreatePresence(), PresenceManager()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, Perpetuum.Services.Channels.ChatCommands, AdminCommandData, Create(), CommandArgs()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, Perpetuum.RequestHandlers.Missions, using(), HandleRequest(), MissionAdminTake()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, using(), Perpetuum.Modules.Terraforming, ConsumeAmmo(), OnAction(), CreateBeam()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, using(), MissionAbort()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, RemoveMissionStructure

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, GetAllBySparkID(), Perpetuum.Services.Sparks, SparkExtensionsReader, foreach()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, PollGet, if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, if(), ProductionInProgressHandler(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, if(), Perpetuum.RequestHandlers.Corporations, CorporationCeoTakeOverStatus(), HandleRequest()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, HandleRequest(), using(), SignOut, Perpetuum.RequestHandlers

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, Perpetuum.RequestHandlers.Production, using(), ProductionGetCPRGFromLine(), HandleRequest()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionCancel(), using()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, CheckDockedState(), switch(), IContainerAccessChecker, Perpetuum.Containers, Create()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, foreach(), Perpetuum.Units, UnitPropertiesUpdatePacketBuilder(), Build()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, foreach(), Perpetuum.Modules.ModuleProperties, AddEffectModifier(), CalculateValue(), IsRelated()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Convert(), DelegateConverter(), _converter(), Perpetuum.Converters

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, IsInAssignment(), PrintDebug(), foreach(), if(), GetLootItems()

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, YellowPagesSubmit(), if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, TrainingRewardBuilder(), Perpetuum.Zones.Training.Reward, if(), Build()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, if(), CorporationDocumentDelete, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, Perpetuum.RequestHandlers, AddNews, using(), HandleRequest()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, Perpetuum.RequestHandlers.AdminTools, AccountCreate(), if(), HandleRequest()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, Enter(), Update(), ToHunterRetreatAI(), ToHunterPatrolAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, Perpetuum.Collections, Contains(), LazyLookup(), GetEnumerator()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, if(), ConnectionSettings, BuildConnectionString(), Perpetuum.AdminTool.Settings

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, RobotTemplatesModule, Perpetuum.Bootstrapper.Modules, CachedRobotTemplateReader(), Load()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, if(), RelicsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Perpetuum.Log.Formatters, Format(), _formater(), DelegateLogEventFormatter()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, Update(), DoRefresh(), ArtifactRefresher, Perpetuum.Services

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, DirectionalScannerAmmo, Perpetuum.Zones.Scanning.Ammos, if(), AcceptVisitor()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, GetValueByPlantType(), switch(), Perpetuum.Modules.ModuleProperties, CalculateValue(), ApplyEffectModifiers()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, HandleRequest(), CorporationDocumentUpdateBody, Perpetuum.RequestHandlers.Corporations, using()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, TechTreeGetLogs, Perpetuum.RequestHandlers.TechTree, if(), HandleRequest()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, IsGroundTypeFilled(), HandleRequest(), ZoneFillGroundTypeRandom, PickRandom(), Perpetuum.RequestHandlers.Zone

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneMakeGotoXY(), foreach()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, SetupEffect(), GangModule(), Perpetuum.Modules, AddProperty()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.33
Nodes (6): StackTo.cs, StackTo, HandleRequest(), catch(), Perpetuum.RequestHandlers, foreach()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, ChannelCreate(), Perpetuum.RequestHandlers.Channels, HandleRequest(), using()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, AddSetMemberViewModel(), MatchesFilter(), OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, foreach()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, GetContainersWithItems(), Container, return(), Perpetuum.Containers, GetOrThrow()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, Perpetuum.Common.Loggers.Transaction, TransactionLogEventBuilder(), TransactionLogEvent, Builder()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, Perpetuum.Zones.Intrusion, ToDictionary(), ToString(), StabilityBonusThreshold()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, ICharacterCreditService, GetCredit(), Perpetuum.Accounting.Characters, SetCredit()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentTransfer, HandleRequest()

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationGetDelegates

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, using(), ProximityProbeSetName(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, builder(), AnonymousBuilder(), Perpetuum.Builders, Build()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, CreateInfoDictionaryForProximityProbe(), GetThis(), if(), GetVisibleUnits(), UpdateVisibility()

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToDictionary(), ToString(), Artifact(), Perpetuum.Zones.Artifacts

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.33
Nodes (6): Wallet.cs, Wallet(), ToString(), Perpetuum.Wallets, GetBalance(), OnCommited()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionTargetRunsOnZone(), Visit_RandomMissionTarget(), Visit_MissionTarget(), Visit_MissionStructureTarget(), Visit_MissionTargetProduction()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, OnPBSStartFacility(), Perpetuum.Services.ProductionEngine.Facilities, using(), OnPBSStopFacility(), catch()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.33
Nodes (6): SessionID.cs, if(), GetHashCode(), ToString(), Perpetuum.Services.Sessions, int()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingRewardRepository(), TrainingReward(), GetAllRewards(), Perpetuum.Zones.Training.Reward

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, ProductionRepair(), Perpetuum.RequestHandlers.Production, using(), HandleRequest()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, if(), Perpetuum.Items.Helpers, PerpetuumException(), LoadItem(), LoadItemOrThrow()

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, ToDictionary(), GetHashCode(), Perpetuum.Items, ToString(), randomQuantity()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, Perpetuum.Items, TryGetPropertyModifier(), IPropertyModifierCollection, GetPropertyModifier()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, Perpetuum.RequestHandlers.Markets, MarketStateRequestHandler(), GetMarketState(), HandleRequest()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, HandleRequest(), Perpetuum.RequestHandlers, EnableSelfTeleport(), if()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, UseItem(), Perpetuum.Zones.Training, if(), TrainingKillSwitch

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, PlantRule(), return(), CheckConsistency(), GetBlockingHeight(), ToString()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, catch(), CreateZoneEffectFromRecord(), GetStaticZoneEffects(), Perpetuum.Zones.Effects.ZoneEffects

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, FieldReactorStabilizerEffectGenerator(), GetTargetsByPosition(), if(), AddProperty(), ApplyFieldEffect()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, HandleRequest(), using(), ZoneSampleDecorEnvironment, Perpetuum.RequestHandlers.Zone

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, Perpetuum.RequestHandlers.Zone, ZoneRemoveByDefinition, HandleRequest(), foreach()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, toDictionary(), TrackedMail, if(), Perpetuum.Services.Mail

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, ITaggable, GetTagger(), Tag(), Perpetuum.Units

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, OnError(), AddProperty(), AcceptVisitor(), OnAction(), Perpetuum.Modules

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, MarketAveragePriceEntry(), LoadAveragePrice(), Perpetuum.Services.MarketEngine, if()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, PBSActiveObjectAction(), Perpetuum.Zones.PBS, OnUpdate(), LazyInitCycleTime(), PBSActiveObject()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, HandleRequest(), using(), while(), Perpetuum.RequestHandlers, foreach()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Enter(), ToEscortIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update(), ToRetreatIndustrialDroneAI()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.PBS, PBSFeedableInfo

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, GetMaterialLayer(), Perpetuum.Zones.Terrains, ITerrain, GetLayerByType()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, MailDelete, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Artifact(), TrainingZoneArtifactReader, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, CharacterTransferCredit, if(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, foreach(), CorporationCreate(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, Perpetuum.RequestHandlers.Intrusion, if(), GetIntrusionSiteInfo, HandleRequest()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, Perpetuum.RequestHandlers.Mails, MailDeleteFolder, HandleRequest(), using()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, using(), GoodiePackRedeem(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarLogClear

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, HandleRequest(), MarketCleanUp(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, CompareTo(), Perpetuum.Zones.NpcSystem.AI, Node(), GetHashCode()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, Perpetuum.Zones.Beams, if(), GetBeamByDefinition(), GetBeamDelay()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, foreach(), if(), CollectComponentsFromMission(), SetComponents(), RandomCalibrationProgram()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository, Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), DeleteArtifact()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationMyStandings()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, Perpetuum.RequestHandlers.FittingPreset, FittingPresetList, HandleRequest(), SendAllPresetsToCharacter()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, ReprocessQuery(), RealMaxSlotsPerCharacter(), if(), Reprocessor(), CollectReprocessSession()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, foreach(), OnOrderTypeFilterChanged(), ApplyFilter(), CanRefresh(), if()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem, Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, HandleRequest(), IntrusionSiteSetEffectBonus, using(), Perpetuum.RequestHandlers.Intrusion

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, foreach(), if(), StopProcess(), catch(), ProcessManager()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, HandleRequest(), PBSSetReinforceOffset, using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Initialize(), NpcEgg, OnSummonSuccess(), Perpetuum.Zones.NpcSystem

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, ToString(), Perpetuum.Groups.Corporations, VolunteerCEO, ToDictionary()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, CharacterSettingsGet, Perpetuum.RequestHandlers.Characters, if(), HandleRequest()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.33
Nodes (6): Behavior.cs, RemoteControlledTurretBehavior(), Create(), Perpetuum.Zones.NpcSystem.AI.Behaviors, AggressiveBehavior(), switch()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, FriendInfo(), ToDictionary(), Perpetuum.Services.Social, ToString()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, foreach(), return(), HasAccess(), CheckAllowedTypesForAddAndThrowIfFailed(), if()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Perpetuum.Zones.Beams, Add(), IBeamService, Clear()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), ChangeModule()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, ToEscortIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI(), Update()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, GetTeleportDescriptions(), Perpetuum.Zones.Teleporting, Activate(), ToDictionary(), AcceptVisitor()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionScaleComponentsAmount()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), Ping

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), SendReimburseInfo()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, ToEscortCombatDroneAI(), ToRetreatCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), Update()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, PriceCalculator(), ItemPriceHelper(), foreach(), if(), Visit()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.33
Nodes (6): Channel.cs, SendToOne(), Channel(), SendToAll(), GetMember(), if()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, PresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences, ToString(), DirectPresenceConfiguration()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, OnBuild(), CreateFromDictionary(), OnValidate(), ToDictionary(), Perpetuum.Items.Templates

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, NullMovement, Start(), Update(), Perpetuum.Zones.Movements

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentDeliver, using(), HandleRequest()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, if(), HandleRequest(), GetRifts, Perpetuum.RequestHandlers.Zone

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.33
Nodes (6): ServerWideEpBonusRepository.cs, Save(), ServerWideEpBonusState(), Get(), GetForUpdate(), Perpetuum.Services.EventServices

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, ToDictionary(), AcceptVisitor(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), Activate()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ProductionComponent(), Perpetuum.Services.ProductionEngine, ProductionDecalibration(), ItemResearchLevelFilter(), Init()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Perpetuum.Services.ExtensionService, ICharacterExtensions, Get(), Remove()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, DateTimeOffset(), foreach(), HandleRemovedCacheItem(), Perpetuum, Clear()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, HandleRequest(), using(), ProductionLineCalibrate(), Perpetuum.RequestHandlers.Production

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, JumpAnywhere(), using()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, if(), MaxLockedTargetsProperty(), Perpetuum.Zones.Locking.UnitProperties, CalculateValue()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using(), PBSSetEffect

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogSet

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, Perpetuum.Zones.Terrains, CopyAreaToByteArray(), CopyFromStreamToArea(), IUpdateableLayer

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Gangs, GangInfo()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, Perpetuum, IsNullOrEmpty(), foreach(), if()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, Perpetuum.Log.Loggers, Log(), _logger(), DelegateLogger()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, ToAggressorAI(), if(), SentryTurretIdleAI(), Perpetuum.Zones.NpcSystem.AI

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, if(), Update(), foreach(), return(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, using(), HandleRequest(), GangCreate(), Perpetuum.RequestHandlers.Gangs

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, ZoneUploadScanResult(), using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, ZoneSampleEnvironment, Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Grid, Perpetuum.Collections.Spatial, Size(), CalculateGridSize()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, Perpetuum.Collections.Spatial, foreach(), Query(), for(), while()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, return(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), ValidateMessage(), TryGetValidPosition()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, foreach(), Perpetuum.Groups.Corporations, Update(), VolunteerCEOProcessor()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, using(), RequestInfiniteBox, Perpetuum.RequestHandlers, HandleRequest()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionMySitesLog, if()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, HandleRequest(), foreach(), MissionAdminListAll(), Perpetuum.RequestHandlers.Missions

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, WasExtensionPointsCheckToday(), Update(), DoGiveExtensionPointsToAccounts(), GiveExtensionPointsService, Perpetuum.Services.ExtensionService

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDecorLock, using()

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), MineralScanResultCreateItem

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, Perpetuum.RequestHandlers, SetRobotTint, using(), HandleRequest()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, for(), ZoneCopyGroundType(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, Perpetuum.RequestHandlers.Characters, if(), CharacterSetAvatar, HandleRequest()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, if(), OnStartup(), Perpetuum.AdminTool, Shutdown()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, FindSpawnPosition(), IRoamingPathFinder, Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindNextRoamingPosition()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Build(), ToDictionary(), Validate(), Create(), Perpetuum.Items.Templates

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentSubmit, HandleRequest(), using()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, Perpetuum.Items.Templates, Init(), CachedRobotTemplateReader(), GetAll()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, MassMailOpen, using(), HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, Activate(), CalibrationProgramCapsule(), Perpetuum.Items, CalibrationCapsuleRecord()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDrawDecorEnvironment, using()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, if(), Perpetuum.RequestHandlers.Characters, CharacterIsOnline(), HandleRequest()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, using(), ProductionReprocess(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, Perpetuum.RequestHandlers.Production, ProductionInsuranceDelete(), HandleRequest(), if()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.33
Nodes (6): PathFindService.cs, lock(), catch(), if(), PathFindService(), while()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, Perpetuum.Zones.Finders.PositionFinders, GetRandomPos(), CheckResult(), RandomWalkableOnCircle()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Perpetuum.Services.Relay, ServerInfoService(), Update(), if()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, CheckTargetForForgeAndThrowIfFailed(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, IsDefinitionDynamic(), OnInsertToDb(), GetDynamicTemplateDefinition()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, OnRequipUnit(), ProcessDamage(), if(), DamageProcessor(), lock()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, ZoneDrawBeam, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, CorporationDocumentCreate, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, ProductionPrototypeStart(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, ZoneItemShopBuy, Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, Perpetuum.Items, DefaultPropertyModifierReader, Init(), GetByDefinition()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Open(), LootInfo(), Perpetuum.Items, Gift()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, if(), ItemPropertyModifier(), Modify(), switch(), Create()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, GetAltitude(), IAltitudeLayer, GetValue(), Perpetuum.Zones.Terrains, return()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, WeatherEventListener(), Perpetuum.Services.Weather, _onNext(), WeatherMonitor()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, BuildScanResultPacket(), ItemScannerModule(), Perpetuum.Zones.Scanning.Modules, ScanItems(), HandleOffensivePVPCheck()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetConnectionWeight, HandleRequest()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckContainerType(), CheckFieldTerminalRange(), CheckPvpState(), Perpetuum.RequestHandlers.Zone.Containers, CheckCombatState()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, Perpetuum.RequestHandlers.Corporations, CorporationVoteSetTopic, HandleRequest(), using()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, TrashItems(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, HandleRequest(), EquipAmmo(), using(), Perpetuum.RequestHandlers

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ForceConfirmEmail(), Account, ToDictionary(), Perpetuum.Accounting

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, catch(), PlayerMoveChecker(), PlayerMoveCheckQueue(), if(), Dispose()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, DefaultSystemContainer, Perpetuum.Containers.SystemContainers, Create(), return()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, HandleRequest(), TradeRetractOffer(), Perpetuum.RequestHandlers.Trades, lock()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToGatheringIndustrialDroneAI(), Update(), ToRetreatIndustrialDroneAI()

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterList(), foreach()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, Perpetuum.Deployers, AreaBombDeployer(), if(), CanDeploy()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, CanDeploy(), if(), PerpetuumException(), Perpetuum.Deployers, CreateDeployableItem()

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, ToEnumerable(), return(), if(), GetNames(), for()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, ExportScriptWindow(), OnCloseClick(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, AcceptVisitor(), if(), ArtifactScannerAmmo(), Perpetuum.Zones.Scanning.Ammos

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, OnPresenceExpired(), OnFlockRemoved(), InterzoneRoamingPresence(), InterzonePresence(), if()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, MarketInsertStats, HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, CorporationVoteDelete, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, GetLootItemBuilder(), RelicLoot(), RelicLootGenerator(), if(), RelicLootItems()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, HandleRequest(), ChannelLeave(), Perpetuum.RequestHandlers.Channels, if()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, Perpetuum.Zones.NpcSystem.Reinforcements, CreateOreNPCSpawn(), CreateNpcBossAddSpawn(), INpcReinforcementsRepository

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, ItemUnpacker, Unpack(), Visit(), Perpetuum.Items

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateBuild(), HandleRequest(), using()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, AcceptVisitor(), if(), LimitedBoxContainer, Perpetuum.Containers

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, RobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateList(), HandleRequest()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.33
Nodes (6): FakeAccountRepository.cs, Perpetuum.Tests.Fakes.Sessions, Update(), GetBySteamId(), FakeAccountRepository(), Insert()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, DefinitionConfig(), Perpetuum.EntityFramework, ToDictionary(), if()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, Perpetuum.RequestHandlers.Intrusion, foreach(), IntrusionEnabler(), HandleRequest()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, CharacterSetNote, HandleRequest(), if(), Perpetuum.RequestHandlers.Characters

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using(), PBSSetBaseDeconstruct

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, DetectionModule(), AddProperty(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, PBSNodeInfo, Perpetuum.RequestHandlers.Zone.PBS, if(), HandleRequest()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): PlantRuleTests.cs, PlantRuleTests.cs, Perpetuum.Tests.Unit, PlantRule_Health_ClampedToByteRange(), PlantRuleTests, PlantRule_Devrinol_ConcreteLayer_Has50kEffectiveHealth()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), RedeemableItemActivate()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, Perpetuum.Zones.Terrains.Materials, ToItem(), ItemInfo(), MaterialInfo

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, Perpetuum.AdminTool.EquipmentSets, LoadMembersAsync(), LoadThresholdsAsync(), LoadAllSetsAsync(), LoadAggregateFieldsAsync()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, FindContainerOrThrow(), ZoneExtensions, Perpetuum.Zones, foreach(), FindContainer()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, using()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, GetRandomPos(), CheckResult(), Perpetuum.Zones.Finders.PositionFinders, FindClosestWalkable(), Find()

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToSimpleDictionary(), ToDetailedDictionary(), MassMail, Perpetuum.Services.Mail

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnCreateSellOrdersChanged(), OnCreateBuybackOrdersChanged(), OnAmountChanged(), Perpetuum.AdminTool.AutoMarket

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, AddProperty(), ApplyFieldEffect(), FieldEccmEffectGenerator(), if(), GetTargetsByPosition()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Deploy(), Perpetuum.Zones.Gates, GateDeployer(), CheckBlockingAndThrow()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, DrillerModule(), foreach(), CheckEnablerEffect(), DoExtractMinerals(), if()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, GenerateDeliveryHelpers(), DeliverMissionByRequest(), DeliverSingleMission(), PerpetuumException(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, if(), AddWeight(), GetHashCode(), WriteLog(), PBSConnection()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, if(), foreach(), return(), SaveToDb(), PBSEnergyWell()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, MaterialHelper(), GetMaterialInfo(), Perpetuum.Zones.Terrains.Materials, LoadMaterials()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, MassMailSend, HandleRequest(), Perpetuum.RequestHandlers.Mails, using()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, HandleRequest(), GetAggregateFields(), Perpetuum.RequestHandlers, LoadAggregateInfos()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, CalculateValue(), AddProperty(), ApplyMiningAmountModifier(), Perpetuum.Modules, TryGetMiningAmmoModifier()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Update(), if(), Perpetuum.Robots.Fitting, Insert(), Delete()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, using(), CorporationHangarFolderSectionDelete(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, HandleRequest(), CorporationHangarSetName, Perpetuum.RequestHandlers.Corporations, using()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Perpetuum.Zones.NpcSystem.AI, InactiveAI(), Enter(), ToInactiveAI()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, Log(), CompositeLogger(), foreach(), Perpetuum.Log.Loggers

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Perpetuum.Robots.Fitting, CorporationFittingPresetRepository(), Get(), GetAll()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, SaveMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, Create()

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, ToInsertString(), return(), Perpetuum, Remove()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, Generate(), IMineralNodeGenerator

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneDebugLOS

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, Perpetuum.RequestHandlers, HandleRequest(), foreach(), if()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneRemoveObject()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.PBS, PBSDeployer()

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, HandleRequest(), CharacterSetBlockTrades, Perpetuum.RequestHandlers.Characters

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, IsMember(), if(), Perpetuum.Groups.Gangs

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, LockingTimeProperty(), CalculateValue()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, PseudoThreatManager(), foreach(), lock(), CleanExpiredThreats()

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, CreateAndConfigureRcu(), SetupEffect(), if(), Perpetuum.Modules

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ChannelTypesModule

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, MissionsModule

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, if(), Perpetuum.Zones.NpcSystem, GetEpForNpc()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, HandleRequest(), ExtensionPrerequireList(), Perpetuum.RequestHandlers.Extensions

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitUnitLock(), BuildPacket(), Perpetuum.Zones.Locking, VisitLock()

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionLearntList

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, FreeRoamingPathFinder(), catch(), if(), Node()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NpcReinforcements(), NotImplementedException(), GetNextPresence(), for()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, HandleRequest(), ProximityProbeList(), Perpetuum.RequestHandlers

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, ZoneSetQueueLength, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, EconomyRepository(), if(), using(), return()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, OnPropertyChanged(), OnIsLoadingChanged(), foreach(), TotalOut()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, Perpetuum.RequestHandlers, RelayClose(), HandleRequest()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Quit, HandleRequest(), Perpetuum.RequestHandlers

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, DecorCategoryList, HandleRequest(), Perpetuum.RequestHandlers

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationTransactionHistory

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, YellowPagesGet(), HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, HandleRequest(), ExtensionGetAll(), Perpetuum.RequestHandlers.Extensions

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, ToDictionary(), SparkExtension, Perpetuum.Services.Sparks

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, Convert(), IConverter

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, GetFromStructure(), GetWithItems(), ContainerHelper(), if()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, if(), ProductionDataAccess(), GetDecalibration(), foreach()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, if(), Perpetuum.Host, Stop(), Update()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, Perpetuum.RequestHandlers.Missions, MissionListAgents(), HandleRequest()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, if(), MineralExtractor(), MineralDistance(), for()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators, FieldEccmEffectGeneratorDeployer()

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, if(), ZoneEnvironmentHandler(), CollectEnvironmentFromPosition(), for()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, OnApplyingEffect(), EffectModule(), SetupEffect(), if()

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, Perpetuum.RequestHandlers, HandleRequest(), GetMyHighScores()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, PunchBag, Perpetuum.Zones.PunchBags, ToDictionary()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, Perpetuum.RequestHandlers.Markets, MarketSetState(), HandleRequest()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, ICorePumpHandler, TransferToConnections(), AddToDictionary(), Perpetuum.Zones.PBS

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, OnAction(), Perpetuum.Zones.PBS, if(), ConsumeAmmo()

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, Perpetuum.Zones, foreach(), SendPackets()

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, IEntityVisitor, Visit(), Perpetuum.EntityFramework

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, catch(), OnCommited(), Perpetuum.Data, if()

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, if(), NotOfTypeHolder(), GetEnumerator(), foreach()

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, Perpetuum.Modules, SiegeHackModule(), OnAction()

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, Create(), OnBuild(), Perpetuum.Items.Templates, OnValidate()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnBuild(), OnValidate(), ItemTemplate(), if()

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, foreach(), if(), Perpetuum.Items.Templates, OnBuild()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, CalculateValue(), MaxTargetingRangeProperty(), Perpetuum.Zones.Locking.UnitProperties

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, if(), PerpetuumException(), GetAll(), VolunteerCEORepository()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, SendVolunteerStatusToMembers(), GetExpiredVolunteers(), if(), VolunteerCEOService()

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, FilterWhoBlockedMe(), Perpetuum.Services.Social, SendOnlineStateToFriends()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, ProxyBuilder(), Perpetuum.Builders, Build()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, Perpetuum.RequestHandlers, MtProductPriceList(), HandleRequest()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, DataRecordStepper(), Perpetuum.Data, IDataRecordStepper

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, Perpetuum.RequestHandlers.Characters, CharacterSettingsSet, HandleRequest()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.40
Nodes (5): Observer.cs, Create(), OnNext(), OnDispose(), OnCompleted()

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, Perpetuum.RequestHandlers.Corporations, CorporationGetReputation(), HandleRequest()

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationGetMyInfo, HandleRequest()

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, using(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, HandleRequest(), SystemInfo, Perpetuum.RequestHandlers

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, Perpetuum.AdminTool.NewItem, CloneExtendedData, public()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, Perpetuum.Zones.Terrains, if(), for(), OnUpdating()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, OnAddItemClick(), AutoMarketTradeListView(), Perpetuum.AdminTool.Views

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, if(), CreateAndAddFlock(), DoSelectNpcsFromPool(), DoStrictDefinitionFlocks()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, ZoneRequest(), Request, Perpetuum.Host.Requests

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.40
Nodes (5): SupportRemoteControllerModule.cs, Perpetuum.Modules, CreateAndConfigureRcu(), if(), SetupEffect()

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, Exit(), AttackHostile(), WriteLog(), ToInactiveAI()

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, YellowPagesDelete(), HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Load(), PbsModule, Perpetuum.Bootstrapper.Modules

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, CombatLogHelper(), Perpetuum.Zones.CombatLogs, GetUnitInfo()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, Perpetuum.Selectors, ModuloBasedSelector(), GetNext()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, Perpetuum.Selectors, GetNext(), ISelector

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, ToDictionary(), EntityEnvironmentDescription, Perpetuum.Zones.Environments

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, ConvertTilesToList(), Perpetuum.Zones.Environments, EntityEnvironmentDescription(), LoadEnvironmentSql()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, Perpetuum.Log.Loggers, Log(), ConsoleLogger()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, using(), Perpetuum.RequestHandlers.Markets, PerpetuumException(), HandleRequest()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, BuildConstructionAmmoLoot(), return(), if(), GetByLevel()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, TransportAssignmentListContent, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), AlarmStart

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, TransportAssignmentRunning, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, if(), catch(), TryAdd(), OnPropertyChanged()

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, Perpetuum.RequestHandlers.Characters, CharacterGetZoneInfo, HandleRequest()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, HandleRequest(), CharacterListNpcDeath, Perpetuum.RequestHandlers.Characters

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, Node(), return(), NormalRoamingPathFinder(), if()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Commands(), Perpetuum, GetCommandByText()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, Perpetuum.RequestHandlers.Zone, ZoneCancelEnterQueue, HandleRequest()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, HandleRequest(), ZoneCleanObstacleBlocking, Perpetuum.RequestHandlers.Zone

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, GetAllRewards(), Perpetuum.Zones.Training.Reward, ITrainingRewardRepository

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, UseItem, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Beam.cs, CreateBeams(), if(), CreateBeam(), CreateDebugBeam()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, Perpetuum.Services.Looting, Roll(), PinToString()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, GetTradeInfo(), ToDictionary(), ItemTradeInfoBuilder, Perpetuum.Services.Trading

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelBan()

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.40
Nodes (5): Chat.cs, Perpetuum.RequestHandlers, catch(), if(), HandleRequest()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, HandleRequest(), CorporationBulletinDelete(), Perpetuum.RequestHandlers.Corporations

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinList()

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, CorporationAcceptApplication, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.40
Nodes (5): Trade.cs, TransferCredit(), Trade(), if(), foreach()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, IFittingPresetRepository, DeleteById(), Perpetuum.Robots.Fitting

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, ToArea(), Diagonal(), Position(), Contains()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentConfig()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, foreach(), WriteMiningLogToSql(), MiningLogHandler(), if()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterRemoveFromCache

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, Perpetuum.Zones.PBS, IPBSEventHandler, HandlePBSEvent()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.40
Nodes (5): FakeSessionManager.cs, Perpetuum.Tests.Fakes.Sessions, Add(), Contains(), Get()

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, HandleRequest(), ChannelListAll(), Perpetuum.RequestHandlers.Channels

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, Perpetuum.RequestHandlers.Corporations, CorporationCharacterInvite(), HandleRequest()

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, TradeCancel(), HandleRequest(), Perpetuum.RequestHandlers.Trades

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, EpForActivityLogger, Perpetuum.Accounting, BuildCommand()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, HandleRequest(), CorporationCancelLeave(), Perpetuum.RequestHandlers.Corporations

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.40
Nodes (5): IndustrialRemoteControllerModule.cs, Perpetuum.Modules, if(), SetupEffect(), CreateAndConfigureRcu()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, GetAllByPresence(), IFlockConfigurationRepository, Perpetuum.Zones.NpcSystem.Flocks

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, ISmartCreatureGroup, AddDebugInfoToDictionary(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, if(), GetCapacityInfo(), IsEnoughCapacity(), ToDictionary()

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, SendMail(), MailEventReport(), if(), SendWelcomeMail()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ProductionItemInfo(), ToDictionary(), Perpetuum.Services.ProductionEngine

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, while(), NewItemRepository(), if(), using()

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Perpetuum.Log.Loggers, NullLogger, Log()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, Perpetuum.Data, if(), foreach()

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ItemResearchLevel, Perpetuum.Services.ProductionEngine, ToDictionary()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Perpetuum.Services.ProductionEngine, Factory(), Collect(), if()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, Perpetuum.RequestHandlers.Markets, foreach(), HandleRequest(), using()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, Dispose(), Perpetuum.Tests.Infrastructure, PerpetuumStaticsFixture()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.40
Nodes (5): EngineeringRemoteControllerModule.cs, Perpetuum.Modules.RemoteControl, SetupEffect(), if(), CreateAndConfigureRcu()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, return(), CombineHashCodes(), Perpetuum

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.40
Nodes (5): Mill.cs, foreach(), return(), EndMassProduction(), if()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, DoNextRound(), NextRoundProduction(), Perpetuum.Services.ProductionEngine

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, Create(), _onRollback(), _onCompleted(), AnonymousEnlistmentNotification()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, SetStatus(), if(), foreach(), catch()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Cell(), Perpetuum.Collections.Spatial, ToString()

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, DrawRamp(), for(), foreach(), if()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, Perpetuum.RequestHandlers.Zone, ZoneSwitchDegrade, HandleRequest()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Init(), GetSetIdsForDefinition(), GetThresholds(), Perpetuum.Robots.EquipmentSets

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, ChannelList(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationNameHistory

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, ChannelMyList(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, HandleRequest(), CorporationApply(), Perpetuum.RequestHandlers.Corporations

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, Perpetuum.Groups.Corporations, ToDictionary(), CorporationAlias()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, Perpetuum.Zones.PBS.EffectNodes, PBSMiningTower, FeedWithItems()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, ConvertTo(), GetAllByCorporation(), CorporationApplication(), ToDictionary()

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, if(), MiningAmmoModifier(), MiningCycleTimeModifierProperty(), MiningAmmo()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, Perpetuum.Tests.Integration.Infrastructure, RequiresGameRootFactAttribute(), if()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, OnGathererMaterial(), foreach(), GenerateHeat(), using()

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, CorporationHangarListOnBase, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinStart()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, CorporationBulletinDetails(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, Perpetuum.RequestHandlers.Socials, CreateMessageToClient(), HandleRequest()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Perpetuum.Bootstrapper.Modules, IntrusionsModule, Load()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, HandleRequest(), using(), foreach(), Perpetuum.RequestHandlers.Sparks

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, ParentOf(), ContainsOrEquals(), CategoryFlagsNode, Perpetuum.AdminTool.Entities

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationRoleHistory()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, Perpetuum.AdminTool.NewRobot, if(), RobotTemplateRelationData(), LoadChassisBonusesAsync()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, SignInRequestHandler(), LoadAccount(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, Perpetuum.AdminTool.NewRobot, RobotTemplateRelationData(), LoadFromClone()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, Perpetuum.Zones.Effects, SelfDestructCountdownEffect, OnRemoved()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, using()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, Perpetuum.Modules, CreateAndConfigureRcu(), if(), SetupEffect()

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, NoxEffect, Perpetuum.Zones.Effects, GetTargets()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, TagHelper, Perpetuum.Units, if()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, EPBonusEvent(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, HandleRequest(), CorporationInfo, Perpetuum.RequestHandlers.Corporations

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterCorrectNick()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException(), using()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, ChannelJoin(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, GetHighScores(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGetMutedCharacters

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, SparkList()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, Perpetuum.AdminTool.Entities, while(), BuildRoots(), if()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, Perpetuum.RequestHandlers, HandleRequest(), SetMaxUserCount()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, Perpetuum.RequestHandlers, LoadAccount(), SignIn()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, TeleportList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, Perpetuum.AdminTool.Editing, StringEqualsNullSafe(), ComputeDeleteChanges(), ComputeChanges()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, Perpetuum.RequestHandlers.Socials, HandleRequest(), SocialGetMyList

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RequestHandlersModule

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, Perpetuum.Modules, if(), Init(), GetModifiers()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, Perpetuum.Accounting, BuildCommand(), AccountTransactionLogger

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, CalculateValue(), RemoteCommandTranslatorHarvestingAmountProperty(), Perpetuum.Modules.ModuleProperties

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, HandleRequest(), ChannelGlobalMute, Perpetuum.RequestHandlers.Channels

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, CheckParentRobotAndThrowIfFailed(), if(), CheckParentRobot(), SendUpdateToOwner()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, ChannelGetBannedMembers(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, Perpetuum.Host.Requests, IZoneRequest, IRequest

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Start(), Perpetuum.Zones.Movements, foreach(), Update()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, MissionData(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, Perpetuum.RequestHandlers.Production, ProductionComponentsList(), HandleRequest()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, Perpetuum.RequestHandlers, GoodiePackList(), HandleRequest()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), GetResearchLevels()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Perpetuum.Services.ExtensionService, CleanUpPayingCustomersService, Update()

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, Perpetuum.AdminTool.Packages, OnSelectedPickItemChanged(), if()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, GetCharacterSocial(), Perpetuum.Services.Social, ISocialService

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Add(), Remove(), GetEnumerator(), LazyDictionary()

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, Perpetuum.AdminTool.Packages, LoadSeasonUsageAsync(), LoadPackageItemsAsync(), LoadAllPackagesAsync()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, HandleRequest(), ZoneSetPlantsMode, Perpetuum.RequestHandlers.Zone

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, HandleRequest(), MarketGlobalAveragePrices(), Perpetuum.RequestHandlers.Markets

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, Perpetuum.Services.Daytime, GameTimeObserver(), OnNext()

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, EffectsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, ZoneDecorAdd(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, DeselectCharacter(), HasFreeSlot(), Perpetuum.Services.Sessions

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), NullArtifactGenerator

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, GetAccountsWithCharacters(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.40
Nodes (5): ConnectionActivity.cs, Touch(), ConnectionActivity(), Perpetuum.Network, IsSilentForLongerThan()

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Perpetuum.Items, Paint(), Activate()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorDamageProperty()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValue(), ToString()

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, CompareTo(), AddIndustrialValue(), return()

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, foreach(), Perpetuum.Zones, GetGangMembersByGangId(), GetAlliedTurretsByPlayers()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, if(), Perpetuum, return()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, GetPlayerByCharacterId(), GetPrimaryLockedTileOrThrow(), if(), TryGetPlayer()

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.40
Nodes (5): Effect.cs, Effect(), OnRemoved(), if(), foreach()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, ServerMessage, Perpetuum.RequestHandlers, HandleRequest()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, using(), SendRobotTemplateListWhenTransactionCompleted()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, ServerShutDown(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, CreateDeployableItem(), FieldReactorStabilizerEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Find(), Perpetuum, IFinder

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute(), DeleteMineralNode()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, CreateSapAttackersSpawn(), Perpetuum.Zones.NpcSystem.SapAttackers, ISapAttackersRepository

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, LiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor()

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockKill

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, Perpetuum.RequestHandlers.Zone, ZoneNpcFlockNew(), HandleRequest()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, ChangeSessionPassword()

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, Perpetuum.RequestHandlers.AdminTools, ServerInfoGet(), HandleRequest()

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Perpetuum.Zones.Terrains, Stop(), Update(), Factory()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): IPathFindService.cs, IPathFindService.cs, IPathFindService, Perpetuum.Services.PathFind, EnqueuePathFinding()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.40
Nodes (5): IState.cs, Enter(), AnonymousState(), Exit(), Update()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Perpetuum.Items.Extensions, Combine(), PropertyModifierCollection()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, InfoProperty(), Perpetuum.Items, CalculateValue()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, IConvertible, ConvertTo()

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, IDynamicProperty, Perpetuum.EntityFramework, Clear()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, RawSqlChange(), Perpetuum.AdminTool.Editing, ToSql()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, GetAvailablePoints(), AddAvailablePointsToDictionary(), UpdatePoints(), Perpetuum.Services.TechTree

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), CheckTradersAndThrowIfFailed()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentContainerInfo, HandleRequest()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterTransactionHistory

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, foreach(), GetJoinChannelData()

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, ToDictionary(), HighScore(), Perpetuum.Services.HighScores

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, Perpetuum.RequestHandlers, FreshNewsCount, HandleRequest()

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, InitSelector(), Perpetuum.Zones.NpcSystem.AI, SetPrimaryDwellTime(), Update()

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, CreateInstanceCore(), Perpetuum.AdminTool.Common, BindingProxy

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, ProductionResearchQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionFacilityInfo()

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, Perpetuum.Services.Daytime, IGameTimeService, GetCurrentDayTime()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, Perpetuum.AdminTool.Data, catch(), return()

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, IArtifactScanner, Scan(), Perpetuum.Zones.Artifacts.Scanners

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, AddProperty(), if(), MissileWeaponModule(), ExplosionRadiusProperty()

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, switch(), Perpetuum.Zones.Artifacts.Repositories, foreach(), GetArtifacts()

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, Perpetuum.Threading, _dispose(), AnonymousDisposable()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, Perpetuum.RequestHandlers.Characters, CharacterGetNote, HandleRequest()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterForceDisconnect()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, SafeSpawnPoint, ToDictionary()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetMyProfile

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, Perpetuum.AdminTool.Editing, ChangeApplier(), ExecuteAsync()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, CharacterProfile, ToDictionary(), Perpetuum.Accounting.Characters

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, ProductionSetInsurance, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, Perpetuum.RequestHandlers.Production, ProductionQueryLineNextRound(), HandleRequest()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, ProductionRepairQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Perpetuum.Log.Loggers, Log(), Dispose(), BufferedLogger()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer(), CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Robot, Perpetuum.Robots, Build(), GetOrThrow()

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader(), GetArtifacts()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketTaxLogList

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GetNonPersistentArtifactIds(), GenerateArtifacts(), foreach()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder(), Perpetuum.Units, Build()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionCPRGForgeQuery()

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, using(), Post(), Perpetuum.Network

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, GetCallStack(), Perpetuum, if()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, _onSubscribe(), Perpetuum.Reactive, AnonymousObservable()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, GetAll(), DeleteById(), Get(), CreateRobotFittingPresetFromRecord()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, Perpetuum.Groups.Alliances, ToDictionary(), AllianceDescription

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, IsDefinitionMatching(), MissionEventInfo(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, TestOne(), Perpetuum.Services.MissionEngine, for(), catch()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, HandleRequest(), MarketGetMyItems(), Perpetuum.RequestHandlers.Markets

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelKick()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), SparkTeleportList()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, SendInfoToCorporation(), HandleRequest(), Perpetuum.RequestHandlers.TechTree

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, Perpetuum.RequestHandlers.TechTree, TechTreeInfo(), HandleRequest()

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, ToSql(), Perpetuum.AdminTool.Editing, IPendingChange

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationListMyApplications

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, CorporationInfoFlushCache, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarRentPrice, HandleRequest()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, HandleRequest(), CorporationListApplications, Perpetuum.RequestHandlers.Corporations

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, StartRetreatPath(), if(), FleeAI(), foreach()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), CharacterCorporationHistory

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, ChannelSetPassword(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneGetBuildings

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Load(), MtProductsModule, Perpetuum.Bootstrapper.Modules

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneSelfDestruct()

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, Perpetuum.AdminTool.ViewModels, CanRefresh(), EconomyMoneySupplyViewModel(), RefreshAsync()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Perpetuum.Builders, Build(), IBuilder

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, Perpetuum.RequestHandlers.Characters, CharacterClearHomeBase, HandleRequest()

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, HandleRequest(), ChannelTalk(), Perpetuum.RequestHandlers.Channels

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, GetIntrusionLog(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionStabilityLog(), HandleRequest()

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetStabilityBonusThresholds

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, Perpetuum.Items.Ammos, CalculateValue(), AmmoProperty()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, foreach(), Perpetuum, if()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, IUnitVisibility, Perpetuum.Units, GetLineOfSight()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, ICoreRecharger, Perpetuum.Units, RechargeCore()

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, CharacterSetCredit, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetCharacter(), Perpetuum.Accounting.Characters, SetInvolvedCharacter()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, GetEnums, HandleRequest(), Perpetuum.RequestHandlers

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, Perpetuum.Bootstrapper.Modules, AutoActivatedTypesModule, Load()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionCPRGInfo()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, Perpetuum.RequestHandlers.Gangs, using(), PerpetuumException(), HandleRequest()

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationVoteList

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorRemoteRepairAmountProperty(), CalculateValue()

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, HandleRequest(), _characterFactory(), CreateNewCharacter(), Perpetuum.RequestHandlers.Characters

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, ILogger, Perpetuum.Log, Log()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SiegeItem(), SendProgressToPlayer(), if(), SpecimenProcessingSAP()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, SAPInfo(), ToString(), Perpetuum.Zones.Intrusion

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, DeclareIdVar(), IfNotExistsInsert(), Perpetuum.AdminTool.Export

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, if(), Visit(), ContainerAccessChecker(), CheckAccess()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, ILoginQueueService, EnqueueAccount(), Perpetuum.Services.Relay

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Contains(), Get(), Perpetuum.Services.Sessions, ISessionManager

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ProductionRefreshInfo, ToString(), Perpetuum.Services.ProductionEngine

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.40
Nodes (5): FakeAccountRepository.cs, GetAccessLevel(), Get(), GetAll(), Delete()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Upsert(), Perpetuum.Services.EventServices, IDiscordPinStateRepository

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, HandleRequest(), CharactersOnline(), Perpetuum.RequestHandlers.AdminTools

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceGetMyInfo

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, Perpetuum.RequestHandlers.Intrusion, BaseGetOwnershipInfo, HandleRequest()

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), IZoneUnitReader

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, HandleRequest(), ProductionFacilityOnOff(), Perpetuum.RequestHandlers.Production

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, HandleRequest(), IntrusionGetPauseTime, Perpetuum.RequestHandlers.Intrusion

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLineQuery()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketCreateGammaPlasmaOrders()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, MarketGetState(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, MarketGetAveragePrices, HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, IArgument, Perpetuum, Check()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, IIDGenerator

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, switch(), OnRepair(), OnAction(), if()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, OnTargetScanned(), OnAction(), if(), GetProbability()

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneEntityChangeState

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Create(), Build(), foreach(), Perpetuum.Zones.Scanning.Results

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, EntityAttributeFlags(), RobotTemplateEditorEntity, Perpetuum.AdminTool.Templates

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, foreach(), AddRobotTemplateMergeAsync(), AddChassisBonusAsync(), if()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.40
Nodes (5): Hostile.cs, CompareTo(), return(), Perpetuum.Zones.NpcSystem.ThreatManaging, AddThreat()

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentRegisterSet

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, Perpetuum.Zones.Locking.Locks, Build(), TerrainLockParametersPacketBuilder()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, ProductionInsuranceQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, Perpetuum.Items, GetPropertyModifiers(), DefaultItemPropertyModifiers()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, EPBoost, Perpetuum.Items, Activate()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, ToMaterialType(), Perpetuum.Zones.Terrains.Materials, GetName()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, ProductionInsuranceList, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, GetDistances, HandleRequest(), Perpetuum.RequestHandlers

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.40
Nodes (5): Creature.cs, OnUnitTileChanged(), if(), UpdateVisibility(), SelectOptimalLockIndustrialTargetFor()

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionPublicLog

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, NodeAttackedEventArgs(), Perpetuum.Zones.PBS, PBSEventArgs()

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetAvailablePoints()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, using(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.TechTree

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), Extension()

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetPointParameters()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, ToDictionary(), Perpetuum.Accounting, EpForActivityLogEvent()

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, CharacterForceDeselect(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterDeselect()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, NewsCategory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, Perpetuum.Services.ProductionEngine, IProductionDataAccess, GetDecalibration()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.40
Nodes (5): IntRange.cs, GetHashCode(), Perpetuum, return(), if()

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, ToBytes(), Perpetuum, IMessage

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, LongIDGenerator

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, Perpetuum.Services.Sparks, Get(), CreateSparkFromRecord(), foreach()

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetItem(), SetInvolvedCorporation(), SetCorporation(), SetContainer()

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Load(), SeasonModule, Perpetuum.Bootstrapper.Modules

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationMemberRoleHistory()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, CorporationLogHistory, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, HandleRequest(), RelayOpen(), Perpetuum.RequestHandlers

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, using(), Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionReprocessQuery()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, OnProcessOutputPacketData(), OnProcessReceivedRawData(), Perpetuum.Network, for()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, CalculateValue(), GeoScannerAmmo(), AddProperty(), Perpetuum.Zones.Scanning.Ammos

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, EffectInfo(), Perpetuum.Zones.Effects, ToDictionary()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, ReturnToHomePosition(), if(), WriteLog(), AttackCombatDroneAI()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, return(), Perpetuum, if()

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AllianceRoleHistory

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionReloadCache()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Perpetuum.Services.RiftSystem, Update(), IRiftManager

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, Perpetuum.RequestHandlers, HandleRequest(), PBSGetLog

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, Build(), StripPartRefKeys(), Perpetuum.AdminTool.NewRobot, RawSqlChange()

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, ToString(), FlockConfiguration()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, QuadTreeItem(), Remove(), Perpetuum.Collections.Spatial

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, switch(), Perpetuum.RequestHandlers.Socials, HandleRequest(), SocialFriendRequest

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent(), ToDictionary(), Perpetuum.Services.MarketEngine

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, SendHighScoreToPlayer(), CreateHighScoreFromRecord(), HighScore(), if()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionPrototypeQuery()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, ISparkExtensionsReader, Perpetuum.Services.Sparks, GetAllBySparkID()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, GetMessage(), Perpetuum.Services.EventServices.EventMessages, EventMessageSimple()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, foreach(), GetCalibrationDefault(), if(), GetResearchLevel()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, DistortionMultiplier(), ProductionDecalibration(), Perpetuum.Services.ProductionEngine

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), ZoneUpdateStructure

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, ServerShutDownCancel(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, ZoneGetQueueInfo, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, foreach(), if(), DrawEntriesOnBitmap(), DrawAllTargetsOnZone()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, ProductionSpawnComponents(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, GenerateLoot(), IArtifactLootGenerator, Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, Perpetuum.RequestHandlers, HandleRequest(), AllianceGetDefaults()

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): StaleOnlineFlags.cs, StaleOnlineFlags.cs, ClearForAccount(), Perpetuum.Services.Sessions, if()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, Perpetuum, return(), for()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, HandleRequest(), GetEffects(), Perpetuum.RequestHandlers

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, GetByPresence(), Perpetuum.Zones.NpcSystem.Presences, IRandomFlockReader

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, HandleRequest(), Perpetuum.RequestHandlers, GetCommands

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, Perpetuum.Modules.EffectModules, AcceptVisitor(), SetupEffect(), if()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelSetMemberRole()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, GetZoneEffects(), Perpetuum.Zones.Effects.ZoneEffects, IZoneEffectRepository

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionListRunning()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, GetZone(), if(), foreach(), ContainsZone()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, ToString(), SpawnPortalMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, AccountList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountGetTransactionHistory()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, Perpetuum.RequestHandlers, ServerShutDownState(), HandleRequest()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketListFacilities()

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketItemList()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, HandleRequest(), MassMailNewCount, Perpetuum.RequestHandlers.Mails

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, AccountEpForActivityHistory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, GetNominalExtensionPoints(), ExtensionPoints, Perpetuum.Services.ExtensionService

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, if(), SendStateToClient(), Perpetuum.Services.Relay, ConfigOnlyAllowAdmins()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, NotifyClient(), if(), foreach(), SetPauseInFacility()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, while(), Perpetuum, if()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, switch(), Format(), DefaultLogEventFormatter, Perpetuum.Log.Formatters

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, WeightedCollection, GetRandom(), Perpetuum.Collections, Add()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, SparkTeleport, Perpetuum.Services.Sparks.Teleports, ToDictionary()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, Perpetuum.Units.UnitProperties, CalculateValue(), DetectionStrengthProperty()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, The_cache_reload_runs_outside_any_transaction(), The_recalculation_runs_inside_a_transaction(), Both_statements_run_and_in_order(), Perpetuum.Tests.Regression

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, OnPropertyChanging(), CalculateArmorByPercentage(), Perpetuum.Units.UnitProperties, CalculateValue()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, Perpetuum.Units.UnitProperties, ArmorMaxProperty(), OnAfterPropertyChanging()

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, GetDeployerItemDefinition(), ItemDeployerHelper(), Perpetuum.Deployers

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, OreLayer(), AcceptVisitor()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, CountPlants(), foreach()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, Perpetuum.RequestHandlers.Zone, TeleportQueryWorldChannels, HandleRequest()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, Perpetuum.RequestHandlers.Zone, ZonePBSTest, HandleRequest()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionGetInsurance

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, BeamPacketBuilder(), Build(), Perpetuum.Zones.Beams

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, if(), InformAffectedCharacters(), foreach(), GiveExtensionPointsToAccounts()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionFacilityDescription()

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, HandleRequest(), ProductionForceEnd(), Perpetuum.RequestHandlers.Production

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Update(), GetSpawnPosition(), IsPresenceInSpawningState(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionSetPauseTime

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, ReloadStandingForCharacter(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, TeleportToZoneObject, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, ProductionLineList(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, DeliverMissionByTargetList(), if(), LookUpContainerForMissionDeliverItems(), foreach()

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, WriteHarvestLogToSql(), foreach(), HarvestLogHandler(), if()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, Perpetuum.RequestHandlers.Mails, MailList, HandleRequest()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, Perpetuum, LoggerCache(), ILoggerCache

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, Perpetuum.RequestHandlers.Zone, ZoneServerMessage, HandleRequest()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, HandleRequest(), ServerInfoSet(), Perpetuum.RequestHandlers.AdminTools

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, ILayerAction, Perpetuum.Zones.Terrains, Execute()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailSend

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, HandleRequest(), MailNewCount, Perpetuum.RequestHandlers.Mails

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, IntIDGenerator()

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentUnmonitor

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, DeleteByID(), Perpetuum.Items.Templates, IRobotTemplateRepository

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, OnAction(), AcceptVisitor(), AddProperty(), Perpetuum.Modules

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Load(), ZoneRequestHandlersModule, Perpetuum.Bootstrapper.Modules

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, BlobEmitterUnit, Perpetuum.Zones.Blobs.BlobEmitters, OnUpdate()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, Perpetuum.Accounting, ToDictionary(), AccountTransactionLogEvent()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, Clear(), Perpetuum.EntityFramework, if(), OnPropertyChanging()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, WriteRobotPrices(), IMarketRobotPriceWriter, Perpetuum.Services.MarketEngine

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentMonitor

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, CorporationDocumentList, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.40
Nodes (5): Turret.cs, LockHostile(), Turret(), IsHostile(), if()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetHomeBase

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, GetAllByAccount(), Perpetuum.Accounting.Characters, ICharacterProfileRepository

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, HandleRequest(), CorporationHangarLogList, Perpetuum.RequestHandlers.Corporations

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, CorporationHangarClose(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, Perpetuum.RequestHandlers, ItemCount(), HandleRequest()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, SelectRandomFlockByPresence(), IRandomFlockSelector, Perpetuum.Zones.NpcSystem.Presences

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.40
Nodes (5): Behavior.cs, Behavior(), PassiveBehavior(), RemoteControlledDroneBehavior(), NeutralBehavior()

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailList

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Update(), Perpetuum.Timers, if(), Reset()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRent, HandleRequest()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, TechTreeGroupInfo, ToDictionary(), Perpetuum.Services.TechTree

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, ToDictionary(), Perpetuum.Services.TechTree, Points()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, ZoneCreateIsland, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.ProximityProbes, ProximityProbeDeployer()

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, HandleRequest(), ZoneCreateGarder, Perpetuum.RequestHandlers.Zone

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.40
Nodes (5): Terrain.cs, GetMaterialLayer(), Perpetuum.Zones.Terrains, GetLayerByType(), Terrain

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, HandleRequest(), ChannelSetTopic(), Perpetuum.RequestHandlers.Channels

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, if(), ProcessCreditPayments(), AccountCreditHandler(), ProcessCreditQueue()

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, ChannelRemoveBan(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, HandleRequest_old()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Format(), ILogEventFormatter, Perpetuum.Log

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, UseItem(), Perpetuum.Zones, IUsableItem

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, catch(), foreach(), OnIsLoadingChanged(), if()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, HandleRequest(), TriggerMissionStructure, Perpetuum.RequestHandlers.Zone

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DisplaySpots(), DrawResultOnBitmap()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, UnitOptionalProperty(), Perpetuum.Units, PropertyOnPropertyChanged()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, HandleRequest(), MissionGetSupply, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Save(), Perpetuum.Zones.CombatLogs, ICombatLogSaver

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, HandleRequest(), ProductionServerInfo(), Perpetuum.RequestHandlers.Production

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, HarvestPlant(), IPlantHarvester

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): PathFindInfo.cs, PathFindInfo.cs, Perpetuum.Services.PathFind, HomePathFindInfo(), PathFindInfo()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, ItemSupply(), GetSuppliedItem(), if(), foreach()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, Perpetuum.RequestHandlers.Production, ProductionRefineQuery(), HandleRequest()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, ToDictionary(), Perpetuum.Services.Insurance, InsurancePrice

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneEnvironmentDescriptionList

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneListPresences

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, CreateUpdatePacket(), Perpetuum.Services.Weather, getWeatherState(), Update()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Compute(), Perpetuum.Robots.EquipmentSets, IEquipmentSetBonusCalculator

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterList, HandleRequest()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetMoodMessage

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, Perpetuum.Services.Standing, ToDictionary(), StandingLogEntry

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, ZoneMoveUnit(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneDisplayMissionSpots(), HandleRequest()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneGetPlantsMode

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, if(), DoSummon(), PBSEgg(), SetStartCore()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, GenerateLoot(), foreach(), ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, if(), return(), Set(), SetWithAbsoluteExpiration()

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), IArtifactGenerator

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentList

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Enter(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, Update()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, StandingHistory(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, TransportAssignmentLog, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, Perpetuum.RequestHandlers, MineralScanResultList, HandleRequest()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, if(), IsHostile(), IsCommandBotPrimaryLock(), CombatDrone()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, CorporationBulletinEntry(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, ToDictionary(), CorporationMember, Perpetuum.Groups.Corporations

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinNewEntries()

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, PerpetuumException(), CreateMessageToClient(), using()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): Transactional.cs, Enlist(), if(), InDoubt()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, if(), TrySetPrimaryLock(), TargetMostHated()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockInfo

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, if(), switch(), ZoneMissionInProgress()

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, if(), SeasonRepository(), SendMessageToAll()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.50
Nodes (4): SentryTurretRetreatAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI, Update()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, while(), LoadPresencePicksAsync(), FlockRepository()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, HandleRequest(), GetItemSummary, Perpetuum.RequestHandlers

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): Logger.cs, Info(), Warning(), Log()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, WallBuilderModule(), if(), ForceGrowWall()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.83
Nodes (4): IPathFindInfo.cs, IPathFindInfo.cs, Perpetuum.Services.PathFind, IPathFindInfo

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerEventArgs(), SensorJammerModule(), if()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, if(), GenxyString(), Equals()

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, if(), CreateNewSteamAccount(), SteamListAccounts()

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, INotifyPresenceExpired, Perpetuum.Zones.NpcSystem.Presences

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveLog(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveToDb()

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, LoadAllAsync(), Perpetuum.AdminTool.Templates, while()

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, TranslationStore(), foreach(), if()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, if(), catch(), UpdateStatus()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, Perpetuum.AdminTool.Settings, AppSettings

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow(), Perpetuum.AdminTool.Seasons

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, MarketInfoService(), Perpetuum.Services.MarketEngine

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, SetGroundTypeWithCircle(), for(), if()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, EquipmentSetBonusResult(), Perpetuum.Robots.EquipmentSets

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.50
Nodes (4): ServerWideEpBonusRepository.cs, if(), ClearExpired(), Read()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, ExtensionRemoveLevel(), foreach(), if()

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, for(), if(), RandomWalkableAroundPositionFinder()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, Visit(), ProductionComponentCollector(), CollectProductionComponents()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketNicFlowRow

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): ContentInvariantTests.cs, EXISTS(), new(), COUNT()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, Perpetuum.Services.ExtensionService, foreach(), if()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, Perpetuum.Robots.EquipmentSets, SetBonusThreshold()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, NpcStateAnnouncer(), if(), WriteNPCStateAnnouncerLog()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, ReprocessSessionMember(), foreach(), if()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, RiftsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Start(), Update(), Perpetuum.Zones.Movements

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Build(), foreach(), Perpetuum.Groups.Gangs

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, ZoneCreateTeleportColumn, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, Perpetuum.Zones.NpcSystem.AI, NullAI()

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), using()

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, foreach(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, SendStateToAll(), RelayStateService(), CreateStateMessageBuilder()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, Perpetuum.AdminTool.AutoMarket, AddAutoMarketItemPickItem

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, Perpetuum.AdminTool.Economy, InsurancePriceRow

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, AppendTo(), LockPacketBuilder(), VisitTerrainLock()

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, GetOrAdd(), OnUpdated(), if()

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, Perpetuum.EntityFramework, IEntity

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, Perpetuum.AdminTool.Economy, OnParamValueChanged()

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): Lock.cs, if(), OnChanged(), Equals()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, foreach(), Perpetuum.AdminTool.Editing, Build()

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, GetMostHatedHostile()

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, IAccountWallet, Perpetuum.Accounting

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, QuadTree(), Add(), if()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, GetTargetsByPosition(), OnEffectRemoved(), if()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, MtProduct, Perpetuum.Accounting

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, Perpetuum, if()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, Perpetuum.Groups.Corporations, CorporationDescription, ToDictionary()

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow, Perpetuum.AdminTool.Economy

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.50
Nodes (4): HunterRemoteControllerModule.cs, CreateAndConfigureRcu(), SetupEffect(), Perpetuum.Modules

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitMineralLayer(), VisitOreLayer(), VisitLayer()

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, if(), RetreatCombatDroneAI(), WriteLog()

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, IsInLineOfSight(), OnDebugLOS(), if()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, GetPropertyModifier(), Perpetuum.Items, TryGetPropertyModifier()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, ItemInfo(), if(), Equals()

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, ToAttackCombatDroneAI(), if(), GuardCombatDroneAI()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, WriteLog(), if(), EscortCombatDroneAI()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, if(), CheckDeploymentAndThrow(), MobileStrongholdTeleport()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, ItemHelper(), CreateItem(), return()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, if(), HunterApproachAI(), RepathToTarget()

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, if(), ConfirmRetreat(), AddProperty()

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, NullGenerator, RandomWalkMineralNodeGenerator()

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): IntRange.cs, Equals(), IntRange(), ToString()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, HarvestingIndustrialTurretAI()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, HomingAI(), if(), ToAggressorAI()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, Flush(), if(), OnFlushing()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, Perpetuum, if()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, TryGetOptionalPropertiesForLooting(), WriteToStream(), Perpetuum.Units

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, if(), DynamicCalibrationProgram(), ToDictionary()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, if()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, PunchBagDeployer(), Perpetuum.Zones.PunchBags

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, Perpetuum.AdminTool.AutoMarket, LabelMeta()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, IEntityServices, Perpetuum.EntityFramework, IEntityFactory

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, EconomySnapshotRow, Perpetuum.AdminTool.Economy

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, AutoMarketGatherRow, Perpetuum.AdminTool.AutoMarket

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, Perpetuum.AdminTool.Economy, EconomyMoneySupplyData

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, Perpetuum.AdminTool.Economy, EconomySinkRow

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, EconomyVelocityRow, Perpetuum.AdminTool.Economy

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, Perpetuum.Zones, AddDynamicPresenceToPosition()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, Perpetuum.Units, ReadOnlyOptionalProperty()

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, foreach(), RebuildAvailableFields(), if()

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, Perpetuum.Robots, RobotHead()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, ToHumanTimeString(), Multiply(), if()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, Perpetuum.Accounting.Characters, CharacterWalletFactory()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, ProductionDescription(), if(), foreach()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): SentryTurret.cs, SentryTurret(), if(), IsHostile()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, NewItemLookups, Perpetuum.AdminTool.NewItem

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, InterlockedAddWithOverflowCheck(), if(), ItemPropertyModifier()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CanDeploy(), Perpetuum.Zones.LandMines, CreateDeployableItem()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, if(), Create(), ModuleTemplate()

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, if(), foreach(), RebuildAmmoPicks()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, CorporationData(), if(), Select()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, SparkTeleportDevice, Perpetuum.Items

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, IEventMessage, Perpetuum.Services.EventServices.EventMessages

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, ISparkRepository, Perpetuum.Services.Sparks

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, Perpetuum.Zones.RemoteControl, AcceptVisitor(), if()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, ICharacterTransactionLogger, Perpetuum.Accounting.Characters

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, DiscordPinnableMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordIntegrationMessage()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Perpetuum.Threading, Dispose()

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Perpetuum.Zones.NpcSystem.AI, SupportModuleActivator(), Update()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, GetAffectedTargetsRecursively(), ScorcherModule(), if()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Standings

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, EconomyView(), Perpetuum.AdminTool.Views

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, PassiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.50
Nodes (4): Chat.cs, Chat(), _chatLoggerFactory(), GetChatLogger()

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, if(), CreateAccountFromRecord(), Get()

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, if(), OnPickAttributeClick(), OnRemoveStatClick()

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, if(), RandomMission(), CheckForBrokenLinks()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, if(), ActiveAI(), foreach()

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, IPresenceConfiguration, Perpetuum.Zones.NpcSystem.Presences

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, for(), if(), foreach()

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSGetNetwork

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, OnSpawned(), IsInRange(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, if(), while(), foreach()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): Hostile.cs, Hostile(), OnThreatUpdated(), if()

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, Visit(), AddScannedItem(), UnitScanner()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, InitStateMachine(), RandomSpawningExpiringPresence(), ResetDynamicDespawnTimer()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), if(), GuardIndustrialDroneAI()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.50
Nodes (4): SocketExtensions.cs, if(), Perpetuum.Network, catch()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, SparkRepository(), if(), GetAll()

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, RobotInventoryTemplate(), OnValidate(), Create()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, Perpetuum.AdminTool.EquipmentSets, SetMemberPickItem

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, MineralScanResultBuilder(), if(), for()

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, for(), while(), if()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, NewRobotRepository(), while(), ChassisBonusRow()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, AutoMarketOrderData(), Perpetuum.AdminTool.AutoMarket

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, Perpetuum.AdminTool.Entities, AggregateFieldInfo

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, EconomySinkData, Perpetuum.AdminTool.Economy

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, EconomyWealthRow, Perpetuum.AdminTool.Economy

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, Perpetuum.RequestHandlers.Sparks, using(), HandleRequest()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, TechTreeUnlock(), if(), PerpetuumException()

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfiguration

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, MobileWorldTeleport(), CheckDeploymentAndThrow(), if()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ModuleProperty(), if(), ApplyEffectModifiers()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, OnIndustrialValueUpdated(), if(), IndustrialTarget()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, if(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, SaveLayer(), if(), IntervalLayerSaver()

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, GetPresenceOrThrow(), Perpetuum.Zones.NpcSystem.Presences

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, ItemShopEntry(), PerpetuumException(), if()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateUniversalCoin(), CreateICSCoin(), Coin()

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendWelcomeMessageExitTutorial(), SendNewPlayerTutorialMessage(), Perpetuum.Services.Channels

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, HandleRequest(), YellowPagesSearch, Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, Perpetuum.Zones.Finders, FindOrThrow()

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Find(), while(), Perpetuum.Zones.Finders.PositionFinders

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, if(), return(), HybridRobotBuilder()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, Perpetuum.Tests.Integration.Infrastructure, DatabaseCollection

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, CellCoord(), Equals(), if()

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, OnError(), WebberModule(), if()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, while(), PackageRepository(), PackageUsageRow()

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SendAmmoUpdatePacketToPlayer(), SetAmmo(), if()

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, ApplyEffectModifiers(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, RandomIDGenerator, Perpetuum.EntityFramework, Fix()

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, if(), foreach(), AppendPartStats()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, Perpetuum.AdminTool.NewRobot, OnNameChanged()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, Perpetuum.Log, ILogEvent

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, if(), GetStandingServerEntityToPlayerHierarchy(), SendStandingToDefaultCorps()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, if(), Equals(), TechTreeNode()

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, if(), ToString(), WeatherInfo()

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, TimedProcess(), ProcessDecorator(), Update()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, if(), catch(), foreach()

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): SessionID.cs, New(), SessionID(), Equals()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, StandingInfo(), Perpetuum.Services.Standing

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, AutoMarketConfigView(), Perpetuum.AdminTool.Views

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, ToRange(), Perpetuum

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Update(), while(), Perpetuum.Players

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, OnApplyingEffect(), AddProperty(), SensorBoosterModule()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, action(), EnlistVolatile(), OnCompleted()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, if(), ArgumentOutOfRangeException(), CorporationHandler()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, IBlobEmitter, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, BuildInsert(), RawSqlChange(), if()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition(), GetHomePosition()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, RobotComponentTemplate(), if(), foreach()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexRow

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, EconomyNicFlowRow, Perpetuum.AdminTool.Economy

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, RetreatIndustrialDroneAI(), if(), WriteLog()

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, OnPropertyChanged(), ToString(), DynamicProperty()

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IRandomStaticPresence

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): ConnectionActivity.cs, while(), if(), SilentFor()

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach()

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, HandleRequest(), PBSCheckDeployment, Perpetuum.RequestHandlers.Zone.PBS

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, CharacterSelect(), PerpetuumException(), if()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, PerpetuumException(), if(), CharacterCreate()

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, Perpetuum.Tests.Integration.Infrastructure, TryLoad(), catch()

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, AddEffectModifier(), if(), HarvestingAmountModifierProperty()

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView(), Perpetuum.AdminTool.Views

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Markets

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, if(), EnvironmentalEffectHandler(), OnStateChange()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, Perpetuum.Items.Templates, IRobotTemplateRelation

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, Perpetuum.Zones.Teleporting, if(), CreateDeployableItem()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, SpawnRift(), SpawnAll(), StrongholdRiftManager()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, TemplatePickItem, Perpetuum.AdminTool.Common

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, Visit(), TradeItem(), AddItemTradeInfo()

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, IMtProductRepository, Perpetuum.Accounting

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByCharacter(), GetByAccount(), IsOnline()

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, Perpetuum.Items.Templates, IRobotTemplateServices

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetByAccountTransactionType(), Perpetuum.Accounting, GetProductInfos()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, Perpetuum.Services.EventServices.EventMessages, GameTimeMessage()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.50
Nodes (4): GZip.cs, Perpetuum, fixed(), Decompress()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, Perpetuum.Units, UnitUpdatedEventArgs

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, ExcavatorModule(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, CorporationConfiguration, Perpetuum

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.50
Nodes (4): FakeSessionManager.cs, GetByAccount(), GetByCharacter(), IsOnline()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, Perpetuum.Tests.Infrastructure, PerpetuumStaticsCollection

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, if(), CreateArtifactScanner(), Perpetuum.Zones.Artifacts.Scanners

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, EntityAggregateServices, Perpetuum.Bootstrapper

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, foreach(), OnIsLoadingChanged(), catch()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, if(), OnUnitVisibilityUpdated(), UpdateUnitVisibility()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, Perpetuum.AdminTool.Common, EntityPickItem

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, OnPropertyChanged(), QueueSave(), if()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddNpcLootRowViewModel()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitUnitLock(), VisitTerrainLock(), Perpetuum.Zones.Locking

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, GetLastOnline(), Perpetuum.Host

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, IVolunteerCEORepository, Perpetuum.Groups.Corporations

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, GetGangMembers(), SendPacketToGang(), if()

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, Perpetuum.Zones, StrongHoldZone()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogEvent

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, ContainerFinder(), Visit(), if()

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, ToAggressorAI(), if(), StationaryIdleAI()

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, while(), if(), Clear()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, GetHashCode(), Equals(), Perpetuum.Comparers

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, AcceptVisitor(), Perpetuum.Modules, OnAction()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, Perpetuum.RequestHandlers, if(), catch()

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, FindHostiles(), StationaryCombatAI(), if()

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, foreach(), return(), if()

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, ShiftedConsumerTimer(), action(), IsPassed()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, Perpetuum.Units, ExpiringLosHolder()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketStatisticsView()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, CoreRecharger, Perpetuum.Units, NullCoreRecharger

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, Equals(), TimeRange(), if()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, CharacterSocial(), LoadFromDb(), if()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, ZoneFixPBS, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, Perpetuum.Units, INotifyOptionalPropertyChanged

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, CorporationSetInfo, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, IOptionalProperty, Perpetuum.Units

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, Perpetuum.Zones.Effects.ZoneEffects, if(), GetHashCode()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, ConvertFromString(), WriteEnvironmentToSql(), if()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, AutoMarketOrderRow, Perpetuum.AdminTool.AutoMarket

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, CreateAndJoinChannel(), Perpetuum.Services.Channels, GetChannelMemberRoleByCorporationRole()

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2439 - "Entity (Community 2439)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, catch(), if(), OnPropertyChanged()

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, foreach(), Build(), Perpetuum.Robots

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, ExtensionPickItem(), Perpetuum.AdminTool.NewItem

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, ICharacterWallet, Perpetuum.Accounting.Characters

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, NpcReinforcementsMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapAttackersSpawnMessage()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Dispose(), AddError(), Perpetuum.Items

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, if(), ApplyEffectToTargets(), SetupEffect()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, ExtensionResetCharacter(), if(), PerpetuumException()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, IBlobableUnit, Perpetuum.Zones.Blobs

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, foreach(), MissionFilter(), if()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, catch(), if(), ReloadAsync()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketOrdersView()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): NewItemDialog.xaml.cs, PickCalibrationAttribute_Click(), PickPrototypeAttribute_Click(), if()

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, AbortMissionByRequest()

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, Perpetuum.RequestHandlers.Sparks, using(), HandleRequest()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Perpetuum.Services.TechTree, Kernel

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, PBSReactor(), AddReactorInfo(), if()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, Perpetuum.Zones, PvpZone()

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, ZoneEnterInfo(), Perpetuum.Zones

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Equals(), RemoteChannelEventHandler(), Perpetuum.Zones.RemoteControl

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, DynamicCalibrationTemplate()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, ReownDefaultStructure(), if(), BaseReown()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, Perpetuum.Wallets, IWallet

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetMemberRow

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetOnline

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): Wallet.cs, if(), OnBalanceUpdating(), SetBalance()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, LootGeneratorItemInfo(), Perpetuum.Services.Looting

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, GetGangMembersCached(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, IMarketInfoService, Perpetuum.Services.MarketEngine

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, RobotChassis(), Perpetuum.Robots

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, if(), foreach(), RefreshDerivedAsync()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, SensorDampenerModule(), AddProperty(), if()

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, Deploy(), LogTransaction(), ItemDeployer()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, Equals(), if(), DateTimeRange()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, CalibrationDefault(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, if(), EscortIndustrialDroneAI(), WriteLog()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceFactory()

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, PersistentArtifactGenerator(), if(), ArtifactSpawnRate()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, Perpetuum.Bootstrapper, RobotTemplateServices

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.50
Nodes (4): NewRobotDialog.xaml.cs, if(), PickAttributeInventory_Click(), PickAttributeLeg_Click()

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, ArtifactScanResult, Perpetuum.Zones.Artifacts.Scanners

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, if(), GetRobotInfo(), PerpetuumException()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, Perpetuum.RequestHandlers.Zone, NPCCheckCondition, HandleRequest()

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, WeatherEventMessage()

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, Perpetuum.AdminTool.Common, ZoneSpawnPickItem

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, IMaterialLayer, Perpetuum.Zones.Terrains.Materials

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, PresencePickItem, Perpetuum.AdminTool.Common

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, Perpetuum.AdminTool.Economy, EconomyListingAgeBuckets

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, Perpetuum.AdminTool.NewItem, TechTreeGroupPickItem()

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, StatRow(), Perpetuum.AdminTool.Entities

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, foreach(), if(), RobotTemplate()

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, GameTimeService(), RefreshCurrentDayTime(), SendDayTimeNotification()

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, foreach(), PassableMapBuilder(), if()

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, BarrierInfo(), CalculateBarrier(), TerraformableAltitude()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, foreach(), if(), PackageItemPickItem()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, Perpetuum.AdminTool.Seasons, MaterialPickItem()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, OnPropertyChanged(), if(), RefreshAvailableMaterials()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, if(), RobotTemplateUpdate(), PerpetuumException()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Perpetuum.Services.MissionEngine.MissionStructures, MissionStructureNameGenerator, Generate()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, Perpetuum.AdminTool.Entities, EntitiesSnapshot

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.AutoMarket

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, Perpetuum.AdminTool.EquipmentSets, AggregateFieldPickItem

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMarketHealthView()

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, WeightedEntry(), Perpetuum.Collections

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, GlobalConfiguration, Perpetuum

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, PBSControlTower, Perpetuum.Zones.PBS.ControlTower

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, CorePumpHandler(), if(), foreach()

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, IsPresenceInSpawningState(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, GetSpawnPosition()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, CreateBeam(), DoConstruct(), ConstructionModule()

### Community 2504 - "Entity (Community 2504)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, AggregateFormula.cs, Perpetuum.ExportedTypes

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations

### Community 2502 - "Entity (Community 2502)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs, PlantType.cs

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2516 - "Entity (Community 2516)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, NameOf(), Perpetuum.AdminTool.Translations

### Community 2501 - "Entity (Community 2501)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSLogType.cs, PBSLogType.cs

### Community 2509 - "Entity (Community 2509)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainCondition.cs, TerrainCondition.cs

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcSpecialType.cs, NpcSpecialType.cs

### Community 2510 - "Entity (Community 2510)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, LayerType.cs, LayerType.cs

### Community 2511 - "Entity (Community 2511)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, GetAltitudeAsDouble(), AltitudeLayer()

### Community 2512 - "Entity (Community 2512)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, if(), foreach()

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): BeamType.cs, Perpetuum.ExportedTypes, BeamType.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, Perpetuum.ExportedTypes, AttributeFlags.cs

### Community 2508 - "Entity (Community 2508)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, Perpetuum.ExportedTypes, CategoryFlags.cs

### Community 2506 - "Entity (Community 2506)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, Perpetuum.ExportedTypes, ArtifactType.cs

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, OnRemoveClick(), if()

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, Perpetuum.ExportedTypes, ExtensionNames.cs

### Community 2611 - "Entity (Community 2611)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, Perpetuum.Services.Seasons, SeasonServiceLocator.cs

### Community 2609 - "Entity (Community 2609)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, SapState.cs, SapState.cs

### Community 2615 - "Entity (Community 2615)"
Cohesion: 1.00
Nodes (3): NpcState.cs, Perpetuum.Services.EventServices.EventMessages, NpcState.cs

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, ServerMessageRecipient.cs, Perpetuum.Services.Relay

### Community 2602 - "Entity (Community 2602)"
Cohesion: 1.00
Nodes (3): SocialState.cs, SocialState.cs, Perpetuum.Services.Social

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, LootContainerType.cs, Perpetuum.Services.Looting

### Community 2617 - "Entity (Community 2617)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2605 - "Entity (Community 2605)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine, MissionEnums.cs, MissionEnums.cs

### Community 2618 - "Entity (Community 2618)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Stubs.cs, Perpetuum

### Community 2616 - "Entity (Community 2616)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, CopyToPointer(), Perpetuum

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, PinSlot.cs, PinSlot.cs

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, Perpetuum.Services.Seasons, SeasonActivityType.cs

### Community 2607 - "Entity (Community 2607)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, RelayState.cs, RelayState.cs

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2614 - "Entity (Community 2614)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, Perpetuum.Services.Relay, ServerMessageType.cs

### Community 2603 - "Entity (Community 2603)"
Cohesion: 1.00
Nodes (3): MailFolder.cs, Perpetuum.Services.Mail, MailFolder.cs

### Community 2606 - "Entity (Community 2606)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Insurance, InsuranceType.cs, InsuranceType.cs

### Community 2710 - "Entity (Community 2710)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common.Loggers.Transaction, TransactionType.cs, TransactionType.cs

### Community 2694 - "Entity (Community 2694)"
Cohesion: 1.00
Nodes (3): Relic.cs, Perpetuum.Services.Relics.Relics, Relic.cs

### Community 2700 - "Entity (Community 2700)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2690 - "Entity (Community 2690)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, Create(), MineralNodeGeneratorFactory()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2707 - "Entity (Community 2707)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, foreach(), if()

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine.TransportAssignments, TransportAssignmentEvent.cs, TransportAssignmentEvent.cs

### Community 2702 - "Entity (Community 2702)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, Perpetuum.Groups.Corporations, CorporationDocumentType.cs

### Community 2703 - "Entity (Community 2703)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, GangUpdatePacketBuilder(), if()

### Community 2695 - "Entity (Community 2695)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, PackItem(), Visit()

### Community 2698 - "Entity (Community 2698)"
Cohesion: 0.67
Nodes (3): GZip.cs, Compress(), using()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, if(), foreach()

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (3): GangRole.cs, Perpetuum.Groups.Gangs, GangRole.cs

### Community 2693 - "Entity (Community 2693)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs

### Community 2709 - "Entity (Community 2709)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, EnergyTransfererModule(), if()

### Community 2696 - "Entity (Community 2696)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host, HostState.cs, HostState.cs

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, Perpetuum.Groups.Alliances, AllianceRole.cs

### Community 2691 - "Entity (Community 2691)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, RequestHandlerFactory.cs, Perpetuum.Host.Requests

### Community 2704 - "Entity (Community 2704)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections

### Community 2706 - "Entity (Community 2706)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers

### Community 2701 - "Entity (Community 2701)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Log

### Community 2708 - "Entity (Community 2708)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, Perpetuum.Services.ProductionEngine, ProductionEnums.cs

### Community 2705 - "Entity (Community 2705)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, PresetCorporationRoles.cs, Perpetuum.Groups.Corporations

### Community 2687 - "Entity (Community 2687)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, foreach(), if()

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, if(), Position()

### Community 2672 - "Entity (Community 2672)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Beams, BeamState.cs, BeamState.cs

### Community 2679 - "Entity (Community 2679)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, MarketCreateSellOrder(), if()

### Community 2680 - "Entity (Community 2680)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, Perpetuum.Units, UnitStateFlags.cs

### Community 2673 - "Entity (Community 2673)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Settings, ApplyMode.cs, ApplyMode.cs

### Community 2665 - "Entity (Community 2665)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2666 - "Entity (Community 2666)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, Perpetuum.Zones.Finders, ZonePositionFinder()

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): Program.cs, Perpetuum.ServerService2, Program

### Community 2683 - "Entity (Community 2683)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, ArmorProperty(), if()

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, if(), MarketCancelItem()

### Community 2668 - "Entity (Community 2668)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2671 - "Entity (Community 2671)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, OnPropertyChanged(), if()

### Community 2684 - "Entity (Community 2684)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2667 - "Entity (Community 2667)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, SortChildren(), foreach()

### Community 2676 - "Entity (Community 2676)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, UnitUpdateTypes.cs, Perpetuum.Units

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, CharacterConstants.cs, Perpetuum.Accounting.Characters

### Community 2670 - "Entity (Community 2670)"
Cohesion: 1.00
Nodes (3): EquipmentSetRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs

### Community 2686 - "Entity (Community 2686)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, EntityComparer(), if()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (3): TechTreePlacementRow.cs, TechTreePlacementRow.cs, Perpetuum.AdminTool.NewItem

### Community 2675 - "Entity (Community 2675)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, NonPersistentArtifactGenerator(), if()

### Community 2678 - "File (Community 2678)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2682 - "Entity (Community 2682)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, InvokeRefresh(), Issue039InsuranceTransactionTests()

### Community 2674 - "Entity (Community 2674)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, foreach(), if()

### Community 2720 - "Entity (Community 2720)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, if(), NormalizeDirection()

### Community 2724 - "Entity (Community 2724)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, CoreAcceptHandler.cs, Perpetuum.Zones.PBS

### Community 2717 - "Entity (Community 2717)"
Cohesion: 1.00
Nodes (3): MessageConstants.cs, MessageConstants.cs, Perpetuum

### Community 2722 - "Entity (Community 2722)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationProgramBase.cs

### Community 2721 - "Entity (Community 2721)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, CreateWithRandomEID(), Create()

### Community 2716 - "Entity (Community 2716)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2718 - "Entity (Community 2718)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, GetFacilityPoint(), OutpostReprocessor()

### Community 2723 - "Entity (Community 2723)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, Perpetuum.Containers, ContainerAccess.cs

### Community 2719 - "Entity (Community 2719)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, ZoneType.cs, Perpetuum.Zones

### Community 2714 - "Entity (Community 2714)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2715 - "Entity (Community 2715)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, BasicPanelMode.cs, BasicPanelMode.cs

### Community 2713 - "Entity (Community 2713)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2712 - "Entity (Community 2712)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, Perpetuum.Converters, ConverterExtensions.cs

### Community 2711 - "Entity (Community 2711)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2548 - "Entity (Community 2548)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, if(), foreach()

### Community 2542 - "Entity (Community 2542)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, return(), if()

### Community 2546 - "Entity (Community 2546)"
Cohesion: 1.00
Nodes (3): LockState.cs, LockState.cs, Perpetuum.Zones.Locking

### Community 2541 - "Entity (Community 2541)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs, NewEntityViewModel.cs

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2536 - "Entity (Community 2536)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, if(), Get()

### Community 2532 - "Entity (Community 2532)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, if(), CycleTimeProperty()

### Community 2533 - "Entity (Community 2533)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, NewBonusRow.cs, Perpetuum.AdminTool.NewRobot

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, foreach(), if()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, if(), HunterRetreatAI()

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository, while()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, Perpetuum.Groups.Corporations, CorporationRole.cs

### Community 2540 - "Entity (Community 2540)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, OnPropertyChanged(), if()

### Community 2534 - "Entity (Community 2534)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, if(), LockValidator()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, Perpetuum.Zones.Locking.Locks, TerraformDirection.cs

### Community 2543 - "Entity (Community 2543)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2518 - "Entity (Community 2518)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs, PlantScannerMode.cs

### Community 2517 - "Entity (Community 2517)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2519 - "Entity (Community 2519)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, if(), ExtensionBuyForPoints()

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, StabilityBonusType.cs, Perpetuum.Zones.Intrusion

### Community 2531 - "Entity (Community 2531)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, ResearchCostRow.cs, ResearchCostRow.cs

### Community 2527 - "Entity (Community 2527)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, EnergyVampireModule(), if()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, Perpetuum, EpForActivityType.cs

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs

### Community 2525 - "Entity (Community 2525)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, ErrorCodes.cs, Perpetuum

### Community 2530 - "Entity (Community 2530)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, if(), foreach()

### Community 2524 - "Entity (Community 2524)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Perpetuum, Keywords.cs

### Community 2528 - "Entity (Community 2528)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2520 - "Entity (Community 2520)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2582 - "Entity (Community 2582)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2571 - "Entity (Community 2571)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, ChannelMemberRole.cs, Perpetuum.Services.Channels

### Community 2575 - "Entity (Community 2575)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, MiningAmountModifierProperty(), AddEffectModifier()

### Community 2574 - "Entity (Community 2574)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, AggressorAI(), if()

### Community 2573 - "Entity (Community 2573)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2568 - "Entity (Community 2568)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, Perpetuum.Zones.NpcSystem, NpcTemplateType.cs

### Community 2576 - "Entity (Community 2576)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials, MaterialType.cs, MaterialType.cs

### Community 2577 - "Entity (Community 2577)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, if(), ItemErrorNotifier()

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, MobileTeleportDeployer(), return()

### Community 2578 - "Entity (Community 2578)"
Cohesion: 1.00
Nodes (3): GroundType.cs, Perpetuum.Zones.Terrains, GroundType.cs

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AssaultRemoteControllerModule(), AddProperty()

### Community 2570 - "Entity (Community 2570)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, CombatEventHandler.cs, Perpetuum.Zones.CombatLogs

### Community 2566 - "Entity (Community 2566)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, ChannelType.cs, Perpetuum.Services.Channels

### Community 2572 - "Entity (Community 2572)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, if(), SelfDestructModule()

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, BlockingFlags.cs, Perpetuum.Zones.Terrains

### Community 2567 - "Entity (Community 2567)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, if(), StaticSpawnState()

### Community 2628 - "Entity (Community 2628)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs

### Community 2623 - "Entity (Community 2623)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, Perpetuum.Units, UpdatePacketControl.cs

### Community 2641 - "Entity (Community 2641)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainControlFlags.cs, TerrainControlFlags.cs

### Community 2639 - "Entity (Community 2639)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, if(), FalloffProperty()

### Community 2627 - "Entity (Community 2627)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, ObservableExtensions.cs, Perpetuum.Reactive

### Community 2637 - "Entity (Community 2637)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, using(), if()

### Community 2635 - "Entity (Community 2635)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, if(), CorporationRemoveMember()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 1.00
Nodes (3): Perpetuum.Robots, RobotComponentType.cs, RobotComponentType.cs

### Community 2631 - "Entity (Community 2631)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, if(), PlayerMovement()

### Community 2621 - "Entity (Community 2621)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Artifacts.Repositories, ArtifactReadMode.cs, ArtifactReadMode.cs

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, CombatLogType.cs, Perpetuum.Units

### Community 2626 - "Entity (Community 2626)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, RechargeCore(), if()

### Community 2622 - "Entity (Community 2622)"
Cohesion: 0.67
Nodes (3): SocketExtensions.cs, SetKeepAlive(), checked()

### Community 2632 - "Entity (Community 2632)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2630 - "Entity (Community 2630)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, if(), PathMovement()

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelCommand.cs, ChannelCommand.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 1.00
Nodes (3): TradeState.cs, TradeState.cs, Perpetuum.Services.Trading

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs

### Community 2445 - "Entity (Community 2445)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, Faction.cs, Faction.cs

### Community 2449 - "Entity (Community 2449)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountTransactionType.cs, AccountTransactionType.cs

### Community 2448 - "Entity (Community 2448)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs

### Community 2454 - "Entity (Community 2454)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, ZoneEnterType.cs, Perpetuum.Zones

### Community 2451 - "Entity (Community 2451)"
Cohesion: 1.00
Nodes (3): ITerraformHandler.cs, ITerraformHandler.cs, Perpetuum.Zones.Terrains.Terraforming

### Community 2443 - "Entity (Community 2443)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, foreach(), ModulePropertyModifiersReader()

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, RebuildColumns(), if()

### Community 2444 - "Entity (Community 2444)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, Perpetuum.AdminTool.NewItem, NewComponentRow.cs

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2455 - "Entity (Community 2455)"
Cohesion: 1.00
Nodes (3): TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs, Perpetuum.Zones.Training

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, if(), SetIntrusionSiteMessage()

### Community 2456 - "Entity (Community 2456)"
Cohesion: 0.67
Nodes (3): LoggersModule.cs, return(), if()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, Perpetuum.AdminTool.NewItem, NewStatRow.cs

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2648 - "Entity (Community 2648)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, if(), TechTreePointsHandler()

### Community 2659 - "Entity (Community 2659)"
Cohesion: 1.00
Nodes (3): Perpetuum.Collections.Spatial, GridDistricts.cs, GridDistricts.cs

### Community 2646 - "Entity (Community 2646)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, TeleportGetChannelList(), if()

### Community 2643 - "Entity (Community 2643)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, DefinitionNames.cs, Perpetuum.ExportedTypes

### Community 2654 - "Entity (Community 2654)"
Cohesion: 0.67
Nodes (3): StaleOnlineFlagCensusTests.cs, StaleOnlineFlagCensus(), StaleOnlineFlagCensusTests()

### Community 2661 - "Entity (Community 2661)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, if(), OnRemoveClick()

### Community 2647 - "Entity (Community 2647)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, MtProductHelper(), GetAllProducts()

### Community 2660 - "Entity (Community 2660)"
Cohesion: 1.00
Nodes (3): CharacterSocialExtensions.cs, Perpetuum.Services.Social, CharacterSocialExtensions.cs

### Community 2658 - "Entity (Community 2658)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs, MineralExtractionType.cs

### Community 2656 - "Entity (Community 2656)"
Cohesion: 1.00
Nodes (3): Perpetuum, AccessRoles.cs, AccessRoles.cs

### Community 2653 - "Entity (Community 2653)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, EffectCategory.cs, Perpetuum.ExportedTypes

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, Perpetuum.Services.Seasons, SeasonScoringMode.cs

### Community 2657 - "Entity (Community 2657)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, Perpetuum.Accounting, AccountExtensionPenaltyType.cs

### Community 2652 - "Entity (Community 2652)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, Perpetuum.ExportedTypes, TechTreeGroup.cs

### Community 2649 - "Entity (Community 2649)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, if(), AccountUpdate()

### Community 2645 - "Entity (Community 2645)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, SetStanding(), if()

### Community 2651 - "Entity (Community 2651)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreePointType.cs, TechTreePointType.cs

### Community 2663 - "Entity (Community 2663)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, UnitDataType.cs, Perpetuum.Units

### Community 2644 - "Entity (Community 2644)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, ExtensionGive(), if()

### Community 2650 - "Entity (Community 2650)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TierType.cs, TierType.cs

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, Perpetuum, AccessLevel.cs

### Community 2642 - "Entity (Community 2642)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, if(), GangInviteReply()

### Community 2555 - "Entity (Community 2555)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2556 - "Entity (Community 2556)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, GetFacilityType(), PBSResearchKitForgeEnablerNode

### Community 2553 - "Entity (Community 2553)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2554 - "Entity (Community 2554)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, if(), RemoteChannel()

### Community 2557 - "Entity (Community 2557)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, if(), PBSProductionFacilityNodeHelper()

### Community 2558 - "Entity (Community 2558)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, RobotInfoPacketBuilder(), AppendRobotProperties()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 0.67
Nodes (3): StackTo.cs, if(), using()

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, Perpetuum.ExportedTypes, AggregateField.cs

### Community 2560 - "Entity (Community 2560)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, Perpetuum.Zones.PBS, PBSEventType.cs

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2563 - "Entity (Community 2563)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, SendMessage(), using()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, GetAllInZone(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 2549 - "Entity (Community 2549)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, RawSqlChange(), BuildDeleteLeaderboardReward()

### Community 2564 - "Entity (Community 2564)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, Perpetuum.Services.Channels, ChannelNotify.cs

### Community 2562 - "Entity (Community 2562)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, JoinChannel(), SetMemberRole()

### Community 2561 - "Entity (Community 2561)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.RemoteControl, TurretType.cs, TurretType.cs

### Community 2462 - "Entity (Community 2462)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, if(), PortalSpawner()

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): EngineeringRemoteControllerModule.cs, AddProperty(), EngineeringRemoteControllerModule()

### Community 2471 - "Entity (Community 2471)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, IntrusionEvents.cs, Perpetuum.Zones.Intrusion

### Community 2468 - "Entity (Community 2468)"
Cohesion: 1.00
Nodes (3): EconomyPriceIndexBasketItem.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): EnablerExtensionRow.cs, Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): EventType.cs, Perpetuum.Services.EventServices, EventType.cs

### Community 2467 - "Entity (Community 2467)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): SentryTurretRetreatAI.cs, SentryTurretRetreatAI(), if()

### Community 2464 - "Entity (Community 2464)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2458 - "Entity (Community 2458)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, ZoneCommand.cs, Perpetuum.Zones

### Community 2466 - "Entity (Community 2466)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, if(), SparkUnlock()

### Community 2457 - "Entity (Community 2457)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, if(), RemoteSpawningFlock()

### Community 2470 - "Entity (Community 2470)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, if(), MarketRemoveItems()

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2497 - "Entity (Community 2497)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, if(), using()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, if(), return()

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper

### Community 2495 - "Entity (Community 2495)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, if(), BaseSetDockingRights()

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting

### Community 2490 - "Entity (Community 2490)"
Cohesion: 1.00
Nodes (3): AccountState.cs, AccountState.cs, Perpetuum.Accounting

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, if(), foreach()

### Community 2489 - "Entity (Community 2489)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, if(), CheckRoamingConditions()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, PBSEnergyState.cs, Perpetuum.Zones.PBS

### Community 2494 - "Entity (Community 2494)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, SaveZoneLayers(), ZoneSaveLayer()

### Community 2486 - "Entity (Community 2486)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common, GenxyVersion.cs, GenxyVersion.cs

### Community 2475 - "Entity (Community 2475)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum, Perpetuum.cs

### Community 2484 - "Entity (Community 2484)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, if(), StaticExpiringFlock()

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, ConnectColumns(), TeleportConnectColumns()

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Scanning, MaterialProbeType.cs, MaterialProbeType.cs

### Community 2478 - "Entity (Community 2478)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2482 - "Entity (Community 2482)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, if(), using()

### Community 2473 - "Entity (Community 2473)"
Cohesion: 1.00
Nodes (3): PathFinderNodeType.cs, Perpetuum.PathFinders, PathFinderNodeType.cs

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, CorporationLeave(), if()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, MarketPriceCollector(), if()

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): Perpetuum.GenXY, GenxyToken.cs, GenxyToken.cs

### Community 2480 - "Entity (Community 2480)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): EntityDbState.cs, Perpetuum.EntityFramework, EntityDbState.cs

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, MovePlayer(), if()

### Community 2474 - "Entity (Community 2474)"
Cohesion: 1.00
Nodes (3): Visibility.cs, Visibility.cs, Perpetuum.Zones

### Community 2601 - "Entity (Community 2601)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs

### Community 2588 - "Entity (Community 2588)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, Perpetuum.Modules, SlotFlags.cs

### Community 2585 - "Entity (Community 2585)"
Cohesion: 0.67
Nodes (3): SupportRemoteControllerModule.cs, SupportRemoteControllerModule(), AddProperty()

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2596 - "Entity (Community 2596)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, if(), ZoneArtifactReader()

### Community 2599 - "Entity (Community 2599)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, Perpetuum.Services.Mail, PreMadeMailNames.cs

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, PresetChannelRoles.cs, Perpetuum.Services.Channels

### Community 2590 - "Entity (Community 2590)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, Perpetuum, foreach()

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): DamageType.cs, DamageType.cs, Perpetuum.Modules.Weapons

### Community 2584 - "Entity (Community 2584)"
Cohesion: 0.67
Nodes (3): HunterRemoteControllerModule.cs, HunterRemoteControllerModule(), AddProperty()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, TacticalRemoteControllerModule(), AddProperty()

### Community 2595 - "Entity (Community 2595)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, ArtifactScannerFactory(), foreach()

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, if(), MiningProbeRangeProperty()

### Community 2593 - "Entity (Community 2593)"
Cohesion: 0.67
Nodes (3): IndustrialRemoteControllerModule.cs, AddProperty(), IndustrialRemoteControllerModule()

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): MailType.cs, Perpetuum.Services.Mail, MailType.cs

### Community 2591 - "Entity (Community 2591)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2583 - "Entity (Community 2583)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, if(), ClosestWalkablePositionFinder()

### Community 2592 - "Entity (Community 2592)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2597 - "Entity (Community 2597)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs

### Community 2734 - "File (Community 2734)"
Cohesion: 1.00
Nodes (2): LogType.cs, Perpetuum.Services.TechTree

### Community 2737 - "Entity (Community 2737)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2726 - "Entity (Community 2726)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2731 - "Entity (Community 2731)"
Cohesion: 1.00
Nodes (2): StreamExtensions.cs, if()

### Community 2725 - "Entity (Community 2725)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2728 - "Entity (Community 2728)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2733 - "Entity (Community 2733)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2730 - "Entity (Community 2730)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2736 - "Entity (Community 2736)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2739 - "Entity (Community 2739)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2729 - "Entity (Community 2729)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2740 - "Entity (Community 2740)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2741 - "Entity (Community 2741)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2732 - "Entity (Community 2732)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2735 - "Entity (Community 2735)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2738 - "Entity (Community 2738)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2727 - "Entity (Community 2727)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

