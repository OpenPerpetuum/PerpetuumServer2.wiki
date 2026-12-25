# Graph Report - src  (2026-12-25)

## Summary
- 20812 nodes · 35157 edges · 2747 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `ListContainer` - 3 edges
2. `LootItemRepository` - 3 edges
3. `PackItems` - 3 edges
4. `TrashItems` - 3 edges
5. `UnstackAmount` - 3 edges
6. `ChangeAmmo` - 3 edges
7. `IWeatherService` - 3 edges
8. `RelocateItems` - 3 edges
9. `RemoveModule` - 3 edges
10. `ILootItemRepository` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (75): AdminCommandHandlers.cs, UnlockAllEP(), Unknown(), ShutdownCancel(), Shutdown(), cmd(), AddToChannel(), GetLockedTileProperties() (+67 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, TakeDamage(), StopMoving(), switch(), ApplyPvPEffect(), ApplyEffectPropertyModifiers(), ApplyEffect() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, TryAdvanceTargetGroup(), while(), ToDictionary(), SetRewardDivider(), SpawnRewardItems(), SetIssuerCorporationAndAllianceByLocation(), SendZoneNewMission() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, CheckLearnedExtension(), AddExtensionPointsBoostAndLog(), AddToWallet(), SetActiveRobot(), SendErrorMessage(), SendItemErrorMessage(), return() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, catch(), CamouflageBonus(), CalculateTokensDrop(), UpdateUnitVisibility(), UpdatePlayerVisibility(), UpdateCorporationOnZone(), TryMove() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, if(), HarvestPlantRandomTarget(), GetLevelMultiplier(), CopyZoneInfo(), CopyQuantityFromPrimaryLinkOrScaleAsNpc(), CheckPrimaryQuantityAndThrow() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, if(), HasRole(), WriteValueToDb(), WriteRoleHistory(), WriteMemberHistory(), WriteRenameHistory() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, OnUpdate(), OnTakeLoots(), OnCanApplyDespawnEffect(), LootListPacketBuilder(), LootContainer() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, LootZoneTarget(), LootMissionEventInfo(), Log(), ToDictionary(), SwitchEventInfo(), SummonEggEventInfo() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, while(), switch(), return(), ReadLongArray(), ReadLong(), parser() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, for(), ExtensionSubscriptionStart(), catch(), CalculateCurrentEp(), AddExtensionPoints(), AccountTransactionLogEvent() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, TerrainUpdateNotifier(), SendBeamIfVisible(), ResetLogoutTimer(), Perpetuum.Zones, OnWeatherUpdated(), OnReceived(), OnNext() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, SpawnItemRandomTarget(), SpawnItemMissionTarget(), ScanMineralRandomTarget(), ScanMineralMissionTarget(), ResearchRandomTarget(), ResearchMissionTarget() (+37 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, CheckPrimaryQuantityAndThrow(), CheckMineralAsPrimaryDefinition(), TryScaleByTypeOrCopyPrimaryQuantity(), TryGetResearchableItemFromResearchTarget(), SelectRandomMissionStructure(), SearchForMinimalAmountOfStructures(), SearchForMinimalAmountOfSpots() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, CreatePBSDockingBase(), CheckWallPlantingAndThrow(), CollectFacilityNodeLevelFromInComingConnections(), GetDamagedLootFromBase(), GetCapsuleDefinitionByPBSObject(), DeletePBSDockingBase(), DegradeTowardsOriginal() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, GetProductionsByFacilityAndCharacterToDictionary(), GetFacilityByBaseAndType(), GetProductionDescription(), GetFacilitiesByEid(), FacilityOnOff(), EnqueueNextRoundProduction(), EnqueueProductionMissionTarget() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, PBSProductionFacilityHelper(), PBSCalibrationProgramForgeFacility(), PBSMillFacility(), Perpetuum.Services.ProductionEngine, PBSResearchLabFacility(), PBSResearchKitForgeFacility() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.05
Nodes (44): Outpost.cs, GetOwnerRefundMultiplier(), GetMessageChangeLog(), GetIntrusionStabilityPublicLog(), GetIntrusionStabilityLog(), OnSAPTakeOver(), IsDockingAllowed(), OnEnterZone() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, using(), Update(), Perpetuum.Groups.Corporations, LoadCorporationMembersWithAnyRole(), InviteCycle(), IsInJoinOrLeave() (+36 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, Update(), ToVulnerable(), ToReinforce(), SetNextReinforceCounterIncreaseFromNow(), PBSReinforceHandler(), ReinforceStateBase() (+35 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, ReadSuccessInfo(), IsBranchNeeded(), Perpetuum.Services.MissionEngine.MissionTargets, PrepareInfoDictionary(), GetRewardFee(), ForceComplete(), Factory() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, TryGetMissionById(), TryGetAgent(), while(), GetCompleteMissionLine(), GetAgent(), GetBonusMultiplierDictionary(), FilterStartItems() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_submit_item(), Visit_MissionTarget_spawn_item(), Visit_MissionTarget_scan_unit(), Visit_MissionTarget_RND_spawn_item(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_research() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, PerpetuumException(), MarketTaxChangeLogger(), Perpetuum.Services.MarketEngine, IsVisible(), GetWeekStart(), GetTax(), GetVendorEid() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, OnDockingBaseDeployed(), OnDeleteFromDb(), OnDead(), OnRemovedFromZone(), OnInsertToDb(), OnLoadFromDb() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.05
Nodes (37): Position.cs, Rotate90CCW(), Rotate90CW(), PointF(), ToPoint(), ToCellCoord(), ToDoubleString2D(), ToVector3() (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, CheckAmmo(), AmmoUnloadState(), catch(), AmmoLoadState(), Update(), UnloadAmmo() (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): Robot.cs, FullCoreRecharge(), FindModuleByCategoryFlag(), FullArmorRepair(), EmptyRobot(), OnDamageTaken(), OnEnterZone(), OnDeleteFromDb() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, WriteFailure(), SumRewardsFromTargets(), TrySnapToPeviousMissionStructureTarget(), ResetTargetDictionaries(), OnMissionFailure(), PerpetuumException(), DisplayComponents() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, CreateRequest(), catch(), CreateLocalRequest(), HandleLocalRequest(), ForceQuit(), Factory() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, Read(), Perpetuum.Tests.Fakes.Data, NextResult(), IsDBNull(), GetBytes(), GetByte() (+25 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, SetWeight(), SendEventToNetwork(), return(), PBSConnectionValidator(), OnConnectionDeleted(), PBSConnectionHandler() (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, InsertMissionTargetSpot(), MakeName(), IsTargetNameTaken(), FilterWork(), DeleteByStrucureEid(), Filter(), UpdatePositionById() (+24 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (32): SeasonRepository.cs, GetParticipantRankings(), GetObjectives(), GetPackageItems(), GetLeaderboardRewards(), season_tier_claims(), MarkObjectiveBonusAwarded(), Perpetuum.Services.Seasons (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, catch(), DailyPool(), DeliverLeaderboardReward(), foreach(), DeliverTierReward(), for() (+24 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreateDecorBlockingMap(), CreateControlMap(), CreateBlockingMap(), CreateControlFlagMap(), CreateNPCMap(), CreateNewFlagsMap(), CreateMissionTargetsMap() (+24 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, SetDespawnTime(), SetConfig(), RiftNpcGroupInfo, RiftActivator, Perpetuum.Services.RiftSystem, LogTransaction() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, GetTimePoints(), GetOrCreateCalibrationProgram(), GetTimeEfficiencyPercentage(), GetTimeMultiplier(), ListCalibratedLines(), IsAtZero(), IsDeletable() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): Mill.cs, EndProduction(), DecalibrateLine(), CreateWithRandomEID(), DeleteLine(), using(), RemoveStorage(), TryNextRound() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, OnRemovedFromZone(), OnEnterZone(), OnPropertyChanged(), IsFriendly(), HasFriendsNeedingSupport(), HelpingFor(), ShouldFlee() (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, GetDockingBaseDetails(), GetCharacters(), DockingBase(), Exists(), GetProductionFacilities(), GetPublicContainer() (+23 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): Outpost.cs, RefreshEffectBonus(), ProductionStabilityLoss(), PublishMessage(), ReactStabilityChanges(), CheckIntrusionStartTimeAsync(), catch(), InsertProductionLog() (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, ReadLong(), ReadString(), ReadPosition(), AppendArea(), AppendBool(), AppendObject(), AppendDouble() (+22 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, SetConnected(), ToString(), SendFacilityInfo(), LoadIsOnTrainingZone(), LoadParentEntity(), IsOnTrainingZone(), GetFacilityInfo() (+21 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, OnOnlineStatusChanged(), OnEnterZone(), OnUpdate(), GetDebugInfo(), GetFacilityLevelBase(), GetFacilityType() (+21 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, if(), GetSecondaryLocks(), GetLockByUnit(), GetPrimaryLock(), CancelLock(), AddLock() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, ManualDeliverTransportAssignment(), GetTransportStorageEid(), GetRunningTransportAssignmentsByBaseEid(), GetRunningTransportAssignmentWrapperEids(), TryDeliverPossibleTransportAssignments(), WHERE(), TransportAssignmentHistory() (+20 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, Delete(), cast(), CreateMarketOrderFromRecord(), IMarketOrderRepository, GetOrdersToCleanup(), if() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, UseSwitchMissionTarget(), UseItemsupplyMissionTarget(), TeleportMissionTarget(), MissionTargetProduction(), MassproduceMissionTarget(), LootItemMissionTarget() (+20 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, Update(), SendPacket(), SendStartLogoutPacket(), ZoneSession(), WritePacketLog(), SendBeam(), OnStopped() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, ForceDailyOffset(), FeedWithItems(), CheckAccessAndThrowIfFailed(), SetOnlineStatus(), SendNodeUpdate(), SendNodeDeployed() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, Get(), foreach(), DeleteVote(), GetVoteEntries(), GetVote(), GetOrThrow(), GetOpenVoteIDs() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, ProcessOneAdvancedTarget(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, ProcessAdvamcementForOneTarget(), MissionTargetAdvanceByType(), lock(), MissionTargetAdvanceById() (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, UpdatePlayerVisibility(), SendUpdateToAllPossibleMembers(), ToDictionary(), AcceptVisitor(), ProximityDeviceBase(), OnUpdate(), Perpetuum.Zones.ProximityProbes (+19 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, ToDictionary(), SendBulletinUpdate(), StartBulletin(), UpdateEntry(), GetBulletinList(), GetBulletin() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): Container.cs, TraverseForStructureRootEid(), UnstackItem(), for(), CheckAccess(), CheckAccessAndThrowIfFailed(), AddChild(), AcceptVisitor() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, GetTimeExtensionBonus(), GetMaterialExtensionBonus(), GetSlotExtensionBonus(), StartPrototype(), CreateWithRandomEID(), CancelProduction() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): Zone.cs, Zone(), ToString(), Update(), OnGangCreate(), LoadUnits(), OnConnectionAccepted(), OnCharacterDeselected() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertDateTime(), ConvertDecimal(), ConvertDecimalArray(), ConvertExpandoObject(), ConvertGenxyString(), ConvertIntList(), Perpetuum.GenXY (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): Character.cs, if(), GetSocial(), GetWallet(), GetPrivateCorporation(), GetCacheKey(), Equals(), Get() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, SetTopic(), SessionOnCharacterSelected(), SetPassword(), SetMemberRole(), Announcement(), GetChannelsByMember(), GetChannelByName() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, AddViewer(), CorporationDocumentViewer, CheckOwnerAccess(), CheckRegisteredAccess(), GenerateResultFromDocuments(), DeleteViewerByDocumentId() (+18 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, ScaleMineralAmount(), ScaleNpcAmount(), PerpetuumException(), ProcessMyQuantity(), TryCopyDefinitionFromPrimaryLinkedTarget(), SetPrimaryDefinitionFromItemPools(), SetTargetPosition_RandomTarget() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): SAP.cs, Perpetuum.Zones.Intrusion, RemoveFromZone(), OnUpdate(), RemovePlayerInfo(), ToStabilityAffectingEvent(), SendSapInfoPacketToPlayers(), IncrementScore() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, AddLeaderboardRow(), BuildSeasonScript(), AddTierRow(), Back(), ApplyTimeText(), OnIsRecurringChanged(), OnRecurrenceGapDaysChanged() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): Entity.cs, ToString(), TryAcceptVisitor(), OnCommitedTransaction(), OnDeleteFromDb(), OnDynamicPropertiesUpdated(), ToDictionary(), SetMaxHealth() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, GetHashCode(), Equals(), HandleBossOutpostAggro(), GetNextSpawnTime(), OnDamageTaken(), NpcBossInfo() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, InsertProductionInProgess(), GetRunningProductionsByFacilityAndCharacter(), HasAccess(), SetPause(), SendProductionEventToCorporationMembers(), SendProductionEventToCorporationMembersOnCommitted(), CalculateDurationSeconds() (+17 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, GuardTests, ThrowIfNullOrEmpty_rejects_null_and_empty(), ThrowIfNotType_returns_the_cast_value_and_rejects_the_wrong_type(), ThrowIfNotNull_throws_when_the_value_is_present(), ThrowIfNull_throws_on_null_and_returns_the_value_otherwise(), ThrowIfLess_throws_only_when_strictly_less() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, ToDictionary(), TakeOver(), if(), AcceptVisitor(), DoExplosion(), GetDebugInfo() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, RemoveMissionInProgress(), MissionInProgressCollector(), Perpetuum.Services.MissionEngine.AdministratorObjects, PerpetuumException(), RunningMissionsCount(), TryCreateMission(), StartMission() (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, if(), FindNewAttackPositionAsync(), foreach(), GetValidLocks(), RunModules(), IsLockValidTarget() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, ScanZone(), ProcessPlants(), PopulateZone(), ResetState(), while(), using() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, AddObjective(), AddLeaderboardReward(), Activate(), OnObjectivePropertyChanged(), QueueActivityRateSave(), Perpetuum.AdminTool.ViewModels, OnSelectedTabIndexChanged() (+16 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, Talk(), SetMemberRole(), SetTopic(), SetPassword(), Perpetuum.Services.Channels, KickOrBan() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, WriteLog(), Update(), SelectPrimaryTarget(), TryMakeFreeLockSlotFor(), SetPrimaryDwellTime(), InitSelector(), GetPrimaryHostile() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, ArgumentOutOfRangeException(), AccuracyInfo, SendDrawFunctionFinished(), while(), switch(), InitPoints() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, WeaponModule(), VisitTerrainLock(), UpdateProperty(), VisitLock(), using(), PerpetuumException() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, GetVoteEntries(), EvaluateVote(), GetVote(), GetMyOpenVotes(), Perpetuum.Groups.Corporations, if() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, MissionUpdateOnTileChange(), ResetMissionHandler(), SignalParticipationByLocking(), Perpetuum.Services.MissionEngine, CurrentTargetsByType(), AnyTargetForEventInfo(), GetTargetsForMissionStructure() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, CheckUniqueModule(), CanChangeModule(), ChangeModuleOrThrow(), CanEquipModule(), GetSlotFlagMask(), GetModule(), GetPropertyModifier() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, SpawnState(), RunTask(), SetSpawnDelay(), SpawnFlocks(), IsInRange(), if() (+15 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, TryFindContainerRoot(), using(), ToDictionary(), CollectHangarRentAsync(), catch(), CollectHangarRent(), CheckAccessAndThrowIfFailed() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.18
Nodes (22): FileSystem.cs, FileSystem.cs, ToString(), ReadAllBytes(), ReadAllLines(), ReadAllText(), MoveFile(), MD5SUM() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, OnUpdated(), MineralNodeEventHandler(), OnDecrease(), OnExpired(), Update(), MineralNode() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): Player.cs, RemoveInvulnerableEffect(), if(), Reload(), OnCombatEvent(), ApplyEffect(), AddInCombatWith(), UpdateCombat() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, CancelProduction(), CalculateNominalResearchTimeSeconds(), RemoveStorage(), OnDeleteFromDb(), RealMaxSlotsPerCharacter(), Perpetuum.Services.ProductionEngine.Facilities, EndProduction() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, TryGetDockingBaseEidForMarketEid(), foreach(), catch(), HandleGetAveragePriceByMarket(), HandleInsertAveragePrice(), HandleGetWorldAveragePriceByTrades() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, InitAmmo(), GenerateHeat(), GetLock(), GetBeamType(), Initialize(), InitState(), LockChangedHandler() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, AreaUpdateInfo(), AddUpdateInfo(), if(), Dispose(), GetHashCode(), foreach() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, EndProduction(), CheckProductions(), catch(), CancelProduction(), EmptyNextRoundProduction(), LoadProductionsInProgress(), InitProductionDescriptions() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, GetInsurance(), GetConditions(), foreach(), GetCorporationInsurances(), RemoveAll(), LoadInsurancePrices(), IsPrivateInsured() (+14 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, Perpetuum.Zones.PBS.EffectNodes, OnWarmUpCycle(), OnUpdateToDb(), PBSEffectNode(), TryCollectCoreConsumption(), ToDictionary(), OnUpdate() (+14 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, GetEPData(), FreeLockedEp(), ExtensionSubscriptionStart(), GetActiveCharactersCount(), InsertExtensionRemoveLog(), GetTransactionHistory() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, switch(), MissionDataCache(), SetTriggeredMissions(), ResetMissionDataCache(), PerpetuumException(), InitPossibleMinerals(), InitGeoscanDocuments() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget_RND_find_artifact(), Visit_MissionTarget(), Visit_MissionTarget_RND_drill_mineral(), PerpetuumException(), Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_loot_definition() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, AdministrateNewMission(), catch(), CheckBonusExpire(), CacheRunningMissions(), AddMissionInProgress(), if(), GetOrAddBonusCollector() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, AddSeasonMergeAsync(), AddPackageItemsMergeAsync(), AddObjectivesAsync(), AddPackagesMergeAsync(), foreach(), CollectSetMemberDefsAsync() (+13 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (21): Item.cs, return(), Perpetuum.Items, OnPropertyChanged(), PropertyModifierCollectionFactory(), while(), ToDictionary(), UnstackAll() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, return(), Init(), IEnergyStateFactory, Perpetuum.Zones.PBS, WarmUpCoreUserNodeState(), VisitEnergyState(), VisitActiveState() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, Init(), Factory(), DropLootToZoneFromBase(), GetUpdateDictionary(), using(), TakeOver(), Perpetuum.Zones.PBS (+13 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, GetBlockingRadiusOrDefault(), GetConstructionRadius(), AddThreat(), GetCoreConsumption(), GetTransferEfficiency(), GetItemWorkRangeOrDefault(), GetMiniDebugInfo() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, Perpetuum.AdminTool.ViewModels, SeasonRepository(), OpenSettings(), Logout(), OnCurrentModeChanged(), MainViewModel(), foreach() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, updater(), PutPlant(), UpdateNatureCube(), UpdateAreaFromPacket(), GetRandomPassablePosition(), GetMineralLayerOrThrow(), GetRandomIslandPosition() (+13 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): Channel.cs, SetMember(), SetAdmin(), SendMessageToAll(), SetId(), foreach(), CheckRoleAndThrowIfFailed(), CreateNotificationMessage() (+12 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, InsertMissionTargetTypeToSql(), MissionHelper, Perpetuum.Services.MissionEngine, MissionAdvanceDockInTarget(), ArgumentOutOfRangeException(), Exception(), FindIndustrialMissionGuidWithConditions() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, Update(), UpdateHostile(), WriteLog(), Enter(), ToGuardCombatDroneAI(), SelectPrimaryTarget(), ToEscortCombatDroneAI() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, DoExplosion(), CreateActiveEnergyState(), AcceptVisitor(), CreateWarmUpEnergyState(), Perpetuum.Zones.PBS.Turrets, OnRemovedFromZone(), OnEnterZone() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, Expired(), GetContainer(), CashInOnSubmit(), GiveToVolunteer(), PerpetuumException(), PayCollateralToPrincipal(), Perpetuum.Services.MissionEngine.TransportAssignments (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, UnsubscribeLockEvents(), ResetLocks(), SetPrimaryLock(), SubscribeLockEvents(), IsLocked(), GetSecondaryLocks() (+12 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, Update(), while(), UseRemoteChannel(), foreach(), GetRemoteChannel(), GetRemoteChannelByUnit() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, SteamEncryptedAppTicket_GetUserVariableData(), SteamEncryptedAppTicket_GetTicketAppID(), SteamEncryptedAppTicket_GetTicketIssueTime(), SteamEncryptedAppTicket_GetTicketSteamID(), SteamEncryptedAppTicket_BIsTicketForApp(), SteamEncryptedAppTicket_BUserIsVacBanned() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, using(), StackMany(), Unpack(), UnpackMany(), if(), GetCharacter() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, Perpetuum.Zones.PBS.HighwayNode, OnOnlineStatusChanged(), PBSActiveObjectAction(), OnUpdate(), OnDead(), IsGoodHighwayTarget(), OnConnectionCreated() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, SendToCharacter(), SendByCorporationRole(), SendToAccount(), SendToAll(), SendToOnlineCharacters(), SendToClient() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, AddLoot(), Build(), FieldContainer(), CanRemoveIfEmpty(), if() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, if(), GetMarketOrdersCount(), GetMarketOrdersInfo(), GetMaxReactorPlasmaPrice(), MarketHelper(), LoadDefaultMarketsToDictionary() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, foreach(), Equals(), DamageWallOnTile(), CubeAction(), Perpetuum.Zones.Terrains, ProcessAll(), return() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, BuildMessage(), CheckCombatState(), CheckContainer(), CheckActiveModules(), SendClientMessageOnComplete(), using() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, AddProperty(), AcceptVisitor(), CreateBeam(), CalculateEp(), catch(), ConsumeAmmo() (+11 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, CheckRangeToOtherBases(), while(), return(), WaitForLootGenerator(), using(), LogDockingBaseLoot(), HandleDockingBaseDead() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, CanSetRole(), CanInvite(), CanKick(), Factory(), GetGangData(), Gang() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.11
Nodes (19): Mission.cs, ToDictionary(), ToString(), Init(), GetTypeRelatedExtensionBonus(), Perpetuum.Services.MissionEngine.Missions, MatchStandingToLevel(), CheckPeriodicMissions() (+11 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, GetBonusTimeSeconds(), DecreaseBonus(), GetBonusTimeMultiplier(), FromRecrod(), ToString(), Timeout() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Delete(), DeleteAll(), Update(), IsEmpty(), Get() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, WithException(), ToCharacter(), ToClient(), WithEmpty(), ToOnlineCharacters(), WithOk(), WrapToResult() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, AddAggregateValuesAsync(), AddEntityDefaultsMergeAsync(), AddBeamAssignmentAsync(), AddComponentsAsync(), AddDefinitionConfigAsync(), AddEnablerExtensionsAsync() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, Update(), UnitDespawnStrategy(), UnitDespawnerCanApplyEffect(), RemoveDespawnEffect(), ToString(), TryReApplyDespawnEffect() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, ToHomeAI(), Update(), WriteLog(), Exit(), BaseAI(), Enter() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, ApplyDespawn(), OnPlayerAddToZone(), if(), IStrongholdPlayerStateManager, IsSameZone(), UpdatePlayerState() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), switch(), Perpetuum.Services.EventServices.EventProcessors, SapStateAnnouncer(), Strip(), if() (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.22
Nodes (18): IFileSystem.cs, IFileSystem.cs, MoveFile(), ReadAllBytes(), Perpetuum.IO, MD5SUM(), WriteAllBytesAndMD5(), ReadAllLines() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, IZoneMissionTarget, IsZoneOrPositionValid(), IsInSameGang(), IsEveryNTurn(), GetAttachedDisplayOrderForNpc(), AddDirectPresenceToPosition(), SpawnNpcOnSuccess() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithSapEntityID(), WithSapDefinition(), WithOutpost(), WithOverrideRelations(), WithPoints(), StabilityAffectingEvent (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.11
Nodes (18): NewRobotDialog.xaml.cs, PickPrototypeCategory_Click(), PickPrototypeAttribute_Click(), PickCategoryMain_Click(), PickCategoryLeg_Click(), PickCategoryHead_Click(), PickCategoryInventory_Click(), PickCategoryChassis_Click() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, UnHealPlant(), SetGroundType(), return(), SetPlant(), Perpetuum.Zones.Terrains.Materials.Plants, IsPlantOnMaximumState() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.11
Nodes (18): Npc.cs, UpdateVisibility(), using(), UpdateUnitVisibility(), foreach(), AcceptVisitor(), for(), ShouldFlee() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, Update(), UpdatePresence(), GetRandom(), AddConfigs(), GetId(), foreach() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, GetNodesWithinRange(), HasMineral(), IsNPCSpawningOre(), LoadMineralNodes(), OnNodeUpdated(), OnNodeDecrease(), MineralNode() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, Max(), LimitWithFalloff(), CosineInterpolate(), LinearInterpolate(), unchecked(), while(), ToInt() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, BuildRobotItems(), BuildPartItems(), BuildSummary(), InitializeAsync(), CanSave(), Cancel(), OnCloneHeadChanged() (+10 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.12
Nodes (17): Market.cs, AddCentralBank(), RecordWeeklyRawMatPurchase(), SeasonActivityEvent(), return(), using(), GetTaxChangeLogger(), FiniteVendorBuyOrderTakesTheItem() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, TryAddNew(), OnSelectedRowChanged(), OnFilterTextChanged(), OnIsLoadingChanged(), OnSelectedCategoryNodeChanged(), ExportEntityAsync(), ApplySelectedCategoryToCurrentRow() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, catch(), GetDockingBase(), GetFacilityInfo(), GetMaterialExtensionBonus(), GetAdditiveComponent(), QueryPrices() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, Update(), IEntityRepository, GetName(), GetFirstLevelChildrenByOwner(), GetFirstLevelChildrenByCategoryflags(), LoadRawTree() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, OnUpdate(), if(), OnActiveCycle(), GetKickStartCoreRatio(), DelayedStartState(), Enter(), ActiveCycleWork() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, AspMvcActionAttribute(), AspMvcControllerAttribute(), AspMvcAreaAttribute(), PublicAPIAttribute(), NotifyPropertyChangedInvocatorAttribute(), Perpetuum (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, while(), OnPathFinderDebug(), Perpetuum.PathFinders, ToString(), for(), Backtrace() (+9 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, LootItemRepository, if(), IsEmpty(), LootItem(), GetByDefinition() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, FindSupportPosition(), Enter(), Exit(), FindNewSupportPositionAsync(), Update(), ToHomeAI(), ToAggressorAI() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, InsertComponentToSql(), DeleteComponentFromSql(), FindResearchKitDefinitionByLevel(), GetComponentAmountFromSql(), DeleteAllComponentsFromSql(), CheckReprocessCondition(), SearchForAvailableComponents() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, LogOpen(), UseLotteryItem(), LogRandomItemCreated(), Perpetuum.RequestHandlers, HandleSparkTeleportDevice(), HandleRespecToken() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, VisitSingleTileTerraformingOperation(), VisitLevelTerraformingOperation(), while(), TryDoOperationAndCheckAffectedBySlope(), TerraformingOperationVisitor, TerraformingOperation(), tileAction() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, UseRemoteChannel(), SetupEffect(), Perpetuum.Modules, OnAction(), RemoteControllerModule(), ConsumeAmmo() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.12
Nodes (17): Container.cs, RemoveItem(), RelocateItem(), ReloadItems(), RelocateItems(), AddLogEntry(), AddItem(), using() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, VisitRandomMission(), VisitMission(), CalculateEstimation(), CalculateAllRewards(), Init(), CollectStandingChanges() (+9 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, GetItems(), CheckSubmitConditionsAndThrowIfFailed(), ClearAssignmentId(), GetAssignmentInfo(), AddItem(), AcceptVisitor(), SetAllowDelete() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, if(), RegisterCreator(), DrawNpcPresencesOnGraphic(), CreatePlantMap(), CreateTeleportDecorMaps(), DrawNpcFlocksOnGraphic(), GenerateNewFlagsMap() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, if(), LootItem(), LootItemBuilder(), SetRepackaged(), SetDamaged() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_harvest_plant(), Visit_MissionStructureTarget(), Visit_MissionTarget_RND_fetch_item(), Visit_MissionTarget_RND_drill_mineral(), Visit_MissionTarget_RND_find_artifact(), Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_massproduce() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, CountSelectableSpots(), CountSelectableByType(), Save(), GetTerminalSpotsFromZone(), LoadByZoneId(), Perpetuum.Services.MissionEngine, Init() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, DynamicPresenceExtended(), DynamicPresence(), ClearFlocks(), OnFlockAdded(), ExpiringPresence(), foreach() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, DoUpdate(), CleanValidSessions(), RemoveFromZone(), ReferenceEquals(), PopulateNewSessionlessPlayers(), RemoveExpiredOrphansFromZone() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, SetBody(), Perpetuum.Groups.Corporations, ReadBody(), Rent(), UpdateValidUntil(), WriteBody(), UpdateOwnerToSql() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, IndustrialDrone(), IsHostile(), if(), IsHostileFor(), SetTurretType(), OnUpdate() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, DamageWall(), Check(), CleanPlantOnTile(), SpawnPlants(), RenewMaterial(), SetBlockInfo(), SetPlantInfo() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, IntrusionLootInfo(), GetNpcLootInfos(), if(), Init(), GetFlockLootInfos(), foreach() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, GetHomePos(), if(), GetNextWave(), OreNpcSpawner(), CheckState(), CheckMessage() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, UpdateProperty(), Perpetuum.Modules, OnGathererMaterial(), switch(), ConsumeAmmo(), AddProperty(), catch() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, DrillMineralEventInfo(), catch(), CheckEnablerEffect(), CreateBeam(), DoExtractMinerals(), LargeDrillerModule() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, CleanUpState(), CollectCoreConsumption(), EmitState(), Enter(), Update(), PBSEffectSupplier (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.12
Nodes (16): Flock.cs, SpawnOriginSelector(), Perpetuum.Zones.NpcSystem.Flocks, SpawnAllMembers(), RemoveAllMembersFromZone(), GetSpawnPosition(), foreach(), GetBehavior() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, FindMissionInProgress(), catch(), AbortMissionByRequest(), ServerAddsParticipant(), RunningMissionList(), SendRunningMissionList() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.24
Nodes (16): CustomDictionaryTests.cs, CustomDictionaryTests.cs, MissingEnglishWithBaseDisablesDictionaries(), if(), InvalidGenxyKeysAreSkippedWithoutDiscardingValidEntries(), MissingBasePreservesLegacySelectionIncludingEmptyLocal(), InvalidRequiredInputDisablesDictionaries(), DuplicateLanguageIdsDisableLoadRegardlessOfOrder() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, NextString(), NextFloat(), NextLong(), NextInt(), NextDouble(), if() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, DoGetRelicListDictionary(), GetNextRelicType(), foreach(), for(), FindRelicPosition(), RollNextSpawnTime() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, ToDictionary(), ReturnMarketItem(), PayBackBuyOrder(), Perpetuum.Services.MarketEngine, MarketOrder(), if() (+8 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.13
Nodes (15): Gate.cs, IsVisible(), OnDamageTaken(), OnRemovedFromZone(), OnEnterZone(), UseItem(), GetDebugInfo(), AcceptVisitor() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, SetCooldownInterval(), Perpetuum.Zones.Teleporting, OnUpdate(), OnEnterZone(), ApplyEffect(), AcceptVisitor() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, Perpetuum.Zones.FieldEffectGenerators, OnEnterZone(), OnUpdate(), if(), ApplyEffect(), AddProperty() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, AllowAscii(), RemoveComment(), Perpetuum, IsNickAllowedForPlayers(), IsIPv4(), GetLines() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, UpdateState(), switch(), HandleMessage(), IsUpdatable(), Perpetuum.Services.EventServices.EventProcessors, Strip(), BuildChatAnnouncement() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, catch(), CanRecalculate(), OnIsLoadingChanged(), if(), foreach(), LoadAsync() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, Perpetuum.AdminTool.Seasons, LoadActivityRatesAsync(), LoadActiveLast7DaysAsync(), LoadTodaysDailyObjectivesAsync(), LoadParticipantCountAsync(), LoadTierDistributionAsync(), LoadTiersAsync() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, if(), GetActiveReinforcments(), GetNextWave(), GetHomePos(), CheckMessage(), ExpireWave() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, Perpetuum.Services.ProductionEngine, PBSFacilityConnected(), if(), ProductionManager(), AddPBSBase(), Update() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, EnableModifiers(), Perpetuum.Zones.Effects, Factory(), WithTargetSelector(), WithRadius(), WithRadiusModifier(), WithPropertyModifiers() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteToken(), WriteInteger(), WriteLong(), WriteString(), WritePosition(), WriteEscapedString(), WriteArray() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, OnNewClick(), OnDeleteClick(), OnDiscardClick(), InitializeComponent(), Perpetuum.AdminTool.Views, OnSaveClick() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, ExportTemplateAsync(), CanExport(), Discard(), Save(), ReloadAsync(), RemoveRow(), RobotTemplatesViewModel() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, sizeof(), Reset(), Packet(), Perpetuum.Zones, PutInt(), CombatLogPacket() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, if(), EntityRepository(), foreach(), Delete(), BuildTreeFromList(), Perpetuum.AdminTool.Entities (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, Perpetuum.AdminTool.Seasons, BuildUpdateTier(), BuildUpdate(), BuildUpdateObjective(), BuildUpdateLeaderboardReward(), BuildDeleteObjective(), BuildDeactivate() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, switch(), PerpetuumException(), ResetSparks(), SendSparksList(), ConvertCharacterWizardSparkIdToSpark(), ActivateSpark(), GetUnlockedSparkData() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, Exists(), CountNonEnabledDefinitions(), EntityDefaultReader(), Perpetuum.EntityFramework, LoadAll(), Init() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, CreateSparkTeleport(), GetSparkTeleportDescriptionInfos(), GetCostFromSparkTeleports(), GetCostFromDescriptions(), GetMaxSparkTeleportCount(), GetCommon() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, RemoveEffectsByCategory(), ProcessNewEffects(), ProcessExpiredEffects(), RemoveEffectByToken(), Apply(), AddEffect(), CanApplyEffect() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, Init(), GetRelicInfo(), IsAlive(), isLifeSpanExpired(), GetPosition(), AbstractRelic, GetLifeSpan() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, ZoneTerraformTest, using(), Perpetuum.RequestHandlers.Zone, lock(), TryDoOperationAndCheckAffectedBySlope(), HandleRequest_real(), foreach() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, Every_rejected_keyword_is_reported_in_one_pass(), Absent_or_blank_input_reports_nothing(), ConnectionStringSupportTests, An_unparseable_string_reports_nothing(), A_reported_keyword_can_be_found_in_the_original_string(), A_quoted_value_containing_the_separator_does_not_invent_a_keyword() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, OnFlockAllMembersDead(), if(), OnFlockAdded(), LoadFlocks(), SpawnRandomFlock(), RandomFlockSpawner() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, FlocksViewModel(), catch(), OnRowPropertyChanged(), OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels, ReloadAsync(), SuggestNextPresenceId() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule(), AddProperty(), AcceptVisitor(), BlobEmissionRadiusProperty(), CalculateValue(), if() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, Stop(), RollNextSpawnTime(), Perpetuum.Services.Relics, Start(), IsValidPos(), GetRelicListDictionary(), GetRelicCount() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, catch(), while(), Perpetuum.Services.MissionEngine, InsertChunk(), MissionResolveTester(), LoadTerminalPositions() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, AddDefaultUnit(), ZoneUnitService, RemoveUnit(), UpdateDefaultUnit(), RemoveUserUnit(), ZoneUnitServiceFactory() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, for(), Any(), ToString(), Set(), SetMany(), SetAll() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, for(), Update(), SendWeatherUpdate(), SetCurrentWeather(), Subscribe(), Perpetuum.Services.Weather (+7 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, CreateWaveState(), CreateDelayState(), CreatePortalState(), SpawnFlock(), Init(), foreach() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, EscalatingFlocksReader, EscalatingPresenceFlockSelector(), foreach(), EscalationInfo, if() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, GetTrainingDockingBase(), GetPublicContainer(), GetProductionFacilities(), GetPublicCorporationHangarStorage(), GetStationService(), GetItemShop(), foreach() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, AcceptVisitor(), for(), foreach(), Delete(), Update(), Insert() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, ActiveWork(), ActiveEnergyState(), OnEffectRemoved(), OnEffectChanged(), RemoveCurrentEffect(), SaveToDb(), WarmUpEnergyState() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, RelicSpawnInfoRepository(), RelicSpawnInfo(), RelicSpawnInfoReader(), Position(), GetRelicInfo(), if() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, ResolveTemplateName(), TryAddNew(), SaveAll(), ResolveEntityName(), RobotTemplateRelationsViewModel(), RemoveSelected(), Perpetuum.AdminTool.ViewModels (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, ReloadStandingForCharacter(), GetStandingsList(), Perpetuum.Services.Standing, Init(), GetStandingLogs(), GetReputationFor(), AddMany() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, EquipmentSetsViewModel(), AddThreshold(), AddMember(), DeleteSet(), CreateSet(), RemoveThreshold(), RenameSet() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, StandingRepository, foreach(), CreateStandingInfoFromRecord(), DeleteNeutralStandings(), Delete(), Perpetuum.Services.Standing (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, IsCorporationMember(), GetOrThrow(), GetByCorporation(), GetCharacterMembers(), if(), Create() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, IDecorHandler, InsertDecorSql(), DrawDecorEnvironment(), Perpetuum.Zones.Decors, SampleDecorEnvironment(), DeleteDecor() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, AddProperty(), CalculateCleanDamages(), GetCleanDamages(), GetExplosionRadius(), GetPropertyModifier(), WeaponAmmo (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, ClearFlocks(), LoadFlocks(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, OnWaveSpawn(), OnPresenceExpired(), foreach() (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, Execute_returns_one_record_per_row(), Db_Query_with_command_text_is_the_same_as_setting_it_afterwards(), A_null_parameter_value_is_sent_as_DBNull(), DbQueryTests(), Execute_on_no_rows_returns_an_empty_list(), The_default_timeout_is_thirty_seconds() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonRedeliverLeaderboard(), SeasonDeactivate(), SeasonCreate(), SeasonInfo(), SeasonForceEnd(), var(), SeasonAddLeaderboard() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, IsAtScreenTarget(), FindCoverPosition(), Exit(), FindScreenPath(), FindNewCoverPositionAsync(), Update(), SelectScreenFriendly() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, GenerateNoise(), IsInRangeOfBaseOrTeleports(), CreateMineralNode(), Generate(), FindStartPosition(), switch(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.27
Nodes (14): AStarFinderReusable.cs, AStarFinderReusable.cs, GetNeighbors(), InvalidOperationException(), if(), for(), foreach(), while() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, if(), SeasonRepository(), using(), INSERT(), for(), TierDistributionRow(), return() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, WriteCommandsToFile(), PerpetuumBootstrapper, InvalidOperationException(), GetContainer(), Perpetuum.Bootstrapper, Init(), TerrainFactory() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, Perpetuum.Zones.Scanning.Results, InsertOrThrow(), MoveToFolderById(), GetAll(), MineralScanResultRepository(), if() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, OnReloadClick(), OnAddKeyClick(), OnAddLanguageClick(), OnLanguagesChanged(), OnDataContextChanged(), foreach(), while() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, FindPathAsync(), FindPath(), RegisterDebugHandler(), ToString(), return(), PathFinderNodePassableHandler() (+6 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.14
Nodes (14): SessionManager.cs, switch(), using(), foreach(), catch(), Contains(), Remove(), OnConnectionAccepted() (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, Perpetuum.Services.Channels, if(), Insert(), IsMember(), HasMembers(), GetAllByCharacter() (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, Perpetuum.Zones.Effects.ZoneEffects, ZoneEffectHandler(), RemoveEffect(), OnZoneEffectRemoved(), OnEnterZone(), foreach() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, ListGoodiePacks(), LoadRedeemableItemById(), RedeemPackBySelection(), RedeemableItem(), Perpetuum.Services.Relay, GetNonRedeemedCampaignIds(), CreateItems() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.14
Nodes (14): Egg.cs, EndProgressBar(), Egg(), StartProgressBar(), SendBeamToPlayer(), RemoveSummoner(), Perpetuum.Zones.Eggs, CheckSummoners() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, return(), Perpetuum.Groups.Corporations, switch(), IsFreelancerCorporation(), if(), GetBySchool() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, OnHeadDefinitionChanged(), ModuleData, for(), OnChassisDefinitionChanged(), CategoryFlagsMask(), ToInt(), RobotTemplateEditorViewModel() (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, GetPosition(), GetID(), GetFaction(), GetLevel(), GetEP(), SetPosition() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, OnGangMemberRemoved(), if(), Finish(), GangManager(), JoinMember(), RemoveMember() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, TryGet(), ToDictionary(), Perpetuum.EntityFramework, ToString(), GetOrThrow(), Get() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, OnRemovedFromZone(), GetFieldTerminalInfo(), if(), GenerateName(), GetPublicContainer(), ToDictionary() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, LevelTerraformingOperation(), CreateBeam(), ConsumeAmmo(), if(), GetTerraformingOperation(), TerraformMultiModule() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, RemoveSelected(), OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels, ReloadAsync(), OnRowPropertyChanged(), NpcLootViewModel(), catch() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetId(), SetDescription(), SetActive(), SelectTypeByZones(), Perpetuum.Zones.Teleporting, UseTimeout(), SetListable() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.14
Nodes (14): Area.cs, FromRectangle(), ContainsInInnerCircle(), ForEachXY(), AddBorder(), Perpetuum, GetPositions(), GetOffset() (+6 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, GeoScannerModule(), AddEffectModifier(), AddProperty(), CalculateValue(), ConsumeAmmo(), MiningProbeAccuracy() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, UpdateCorporation(), ToWorldPosition(), using(), IsValidPosition(), Perpetuum.Zones, DoAoeDamageAsync(), FindPassablePointInRadius() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.15
Nodes (13): Area.cs, for(), Clamp(), Contains(), Distance(), Equals(), Union(), Intersect() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, IsWalkable(), IsWalkableForNpc(), Position(), if(), Perpetuum.Zones, GetPassablePositionFromDb() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, OnCompleted(), OnSubscribe(), OnError(), Observable, OnNext(), Unsubscribe() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): Guard.cs, Guard.cs, Equals(), ThrowIfTrue(), ThrowIfNullOrEmpty(), ThrowIfZero(), ThrowIfNotNull(), Perpetuum (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, Insert(), Delete(), DecompressNodeValues(), GetAll(), foreach(), Perpetuum.Zones.Terrains.Materials.Minerals (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, Perpetuum.Groups.Corporations, IsAllianceDefault(), LoadAllianceRaces(), LoadCorporationInfo(), LoadAll(), GetPureCorporationFromAllianceByPostFix(), GetCorporationName() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, LoadCoveredMaterialsAsync(), LoadNicFlowAsync(), LoadDerivedMaterialsAsync(), LoadGatherBreakdownAsync(), LoadConfigAsync(), Perpetuum.AdminTool.AutoMarket, switch() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, ReceiveCallback(), IsConnected(), OnProcessOutputRawData(), Perpetuum.Network, OnProcessOutputPacketData(), OnDisconnected(), StartSending() (+5 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, LoadRawTree(), GetName(), GetFirstLevelChildrenByOwner(), Insert(), LoadByOwner(), Update(), Perpetuum.EntityFramework (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, if(), CallingForHelp(), foreach(), AddThreat(), AddBodyPullThreat(), UpdatePseudoThreats(), SmartCreature() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, NofRunningMissions(), RemoveMissionInProgress(), MissionInProgressCollector, Perpetuum.Services.MissionEngine.AdministratorObjects, Reset(), AnyMissionFromTheListRunning() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, foreach(), ForceUpdateGrids(), DequeueNewUpdates(), EnqueueNewUpdates(), UpdateHolderCell(), UpdateGrid() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, QueueSaveBasketItem(), if(), Perpetuum.AdminTool.ViewModels, foreach(), OnIsLoadingChanged(), AddBasketItem() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, Decrease(), AddOverheatEffect(), RemoveAllOverheatEffects(), switch(), Perpetuum.Robots, lock() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, AllianceRoleHistory(), AllianceNameOrNickTaken(), return(), switch(), if(), GetAllianceInfo() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, while(), Update(), catch(), ActiveLayer(), Start(), ProcessLayerActions() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.29
Nodes (13): CustomDictionary.cs, CustomDictionary.cs, Perpetuum, foreach(), if(), InvalidDataException(), ICustomDictionary, GetDictionary() (+5 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, Update(), Perpetuum.Services.MissionEngine, if(), foreach(), Factory(), Start() (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.29
Nodes (13): FakeSession.cs, FakeSession.cs, DeselectCharacter(), CreateLocalRequest(), Start(), SignIn(), SignOut(), SelectCharacter() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, while(), SubmitItem(), PlayerItemProgress, UpdateOrDeleteItem(), UpdateProgess(), AppendTopScoresToPacket(), GenerateSpecimenProcessingItemList() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, Factory(), CreateRewardItems(), DoTeleport(), CharacterWizardInfo(), switch(), if() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, GetCategoryFlagsTree(), CategoryFlagsExtensions(), foreach(), GetCategoryFlagsMask(), return(), IsCategory() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, DrawDecorEnvironment(), DecorObjectsToDictionary(), DeleteDecor(), DeleteDecorSql(), SpreadDecorDelete(), Perpetuum.Zones.Decors, SpreadDecorChanges() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, OnFilterTextChanged(), LoadSelectedDetailAsync(), LoadAsync(), NewPackage(), DeletePackage(), RemoveItem(), Perpetuum.AdminTool.ViewModels (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, InRange(), HandleRequest(), GetFieldTerminal(), if(), CheckPvpState(), CheckFieldTerminalRange() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, SeedTranslations(), Perpetuum.AdminTool.ViewModels, OnCloneSourceChanged(), SaveAsync(), NewItemDialogViewModel(), LoadCloneAsync(), foreach() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, var(), Perpetuum.AdminTool.Economy, LoadVelocityAsync(), return(), LoadPriceIndexAsync(), LoadBasketAsync() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, catch(), WriteMailToTargets(), return(), WriteToOutbox(), OpenMail(), foreach() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, SetupEffect(), RemoteCommandTranslatorModule(), OnStateChanged(), ItemPropertyModifier(), OnAction(), OnApplyingEffect() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, IsBetterThanOther(), CalibrationProgram(), AcceptVisitor(), if(), CheckTargetForForgeAndThrowIfFailed(), ToString() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, OnPresenceExpired(), HandleMessage(), GetNextWave(), NpcSpawnEventHandler(), GetHomePos(), FindSpawnPosition(), CheckMessage() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, RemoveFromZone(), SetAlive(), SetLoots(), ToDebugDictionary(), Perpetuum.Services.Relics, Init() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, ProcessComponentRequirement(), GetPrototypeDefinition(), GetRequiredComponentsInfo(), Perpetuum.Services.ProductionEngine, Factory(), SpawnRequiredComponentsAdmin(), ToDictionary() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), OnRowPropertyChanged(), OnSelectedRowChanged(), MatchesFilter(), catch(), TryAddNew() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, ZoneSetTilesControl(), SwitchZoneDegrade(), if(), LockOrUnlockZoneLayers(), SendMessageToAll(), HandleLocalRequest(), CheckZoneId() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): ConnectionActivityTests.cs, ConnectionActivityTests.cs, Concurrent_receives_do_not_lose_the_longest_gap(), A_new_connection_has_not_been_silent(), A_connection_that_never_received_anything_reports_no_longest_gap(), The_longest_gap_is_the_widest_interval_between_two_receives(), Receiving_data_resets_the_silence(), The_gap_still_in_progress_does_not_count_towards_the_longest() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, RemoveAt(), Perpetuum.Tests.Fakes.Data, ExecuteNonQuery(), IndexOf(), FakeDbCommand(), ExecuteReader() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, StopShutDown(), StartShutdown(), SendStateToAll(), Shutdown(), SendToAll(), Perpetuum.Host (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.15
Nodes (13): CombatDrone.cs, UpdateVisibility(), UpdateUnitVisibility(), OnUpdate(), IsHostilePlayer(), OnUnitLockStateChanged(), OnAggression(), IsHostileFor() (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.15
Nodes (13): Position.cs, IsWithinRangeOf2D(), TotalDistance2D(), IsInRangeOf2D(), Position(), Point(), if(), for() (+5 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithVisibility(), WithType(), WithState(), WithSlot(), Perpetuum.Zones.Beams, WithBulletTime(), WithSource() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, DeleteFolder(), SendWelcomeMailExitTutorial(), using(), SendWelcomeMailBeginTutorial(), Perpetuum.Services.Mail, ListUsedFolders(), NewMailCount() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, AddToDictionary(), OnSave(), Init(), if(), NetworkMapVisibility(), DockingBaseMapVisibility() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, JoinMember(), IGangManager, GetGangByMember(), CreateGang(), GetGang(), DisbandGang() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, InsurancePriceRefreshService, Refresh(), if(), Perpetuum.Services.Insurance, RefreshAsync(), catch() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, catch(), InitContainer(), Map(), InitRelayManager(), InitGame(), ReleaseAllUpnp(), return() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, ToString(), UpdateWeightToSql(), ToDictionary(), Equals(), GetDisplayType(), InsertToDb(), GetAsUnit() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, Corporation, GetProximityProbeEids(), GetLandMineEids(), Get(), GetOrThrow(), GetMaximumProbeAmount() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage(), ToDictionary(), PerpetuumException(), AcceptVisitor(), if(), CorporationHangarRentInfo (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToOnlineCharacters(), SendToClient(), SendToCharacters(), SendToAll(), Perpetuum, SendToAccount() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, AddEntityInfo(), HandleRequest(), AddItemInfo(), Build(), GetEntityDefaults(), catch() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, Perpetuum.Services.ExtensionService, GetPrerequiredExtensionsOf(), GetExtensionPrerequireTree(), GetExtensionIDsByName(), GetExtensionIDByName(), GetExtensionsByAggregateField(), GetExtensionName() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, CancelLogout(), SendTerrainData(), SendPacket(), Stop(), IZoneSession, Perpetuum.Zones (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, while(), ToVector2(), return(), Distance(), DirectionTo(), OffsetInDirection(), GetNearestPoint() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, Perpetuum.Units, IsDetected(), IsInRangeOf3D(), IsVisible(), GetVisibleUnits(), UpdateVisibilityOf(), UpdateVisibility() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, if(), GetActivePresence(), GetAllActivePresences(), HasActivePresence(), GetNextPresence(), SapAttackers() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, Clear(), Pop(), OnStateChanged(), if(), Perpetuum.StateMachines, DirectClear() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, Refine(), GetFacilityInfo(), GetMaterialMultiplier(), Perpetuum.Services.ProductionEngine.Facilities, RealMaxSlotsPerCharacter(), GetMaterialExtensionBonus() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, foreach(), GetConfigMissionsByCategoryAndLevel(), if(), Init(), FromRecord(), ToDictionary() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, AddOrUpdateIndustrialTargetWithValue(), Contains(), Clear(), foreach(), GetMostValuableTarget(), if() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.17
Nodes (12): Presence.cs, AddDebugInfoToDictionary(), ToDictionary(), ToString(), Update(), Perpetuum.Zones.NpcSystem.Presences, CreateFlock(), FlockFactory() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, TwoPointIslandValidator(), ValidateSelectedPoints(), TargetSelectionValidator(), LoadAllValidators(), foreach(), ITargetSelectionValidator (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, FilterByRaceID(), GetRandomDummyDecoyOthers(), GetRelatedTemplate(), GetRandomIndustrialNpc(), GetRandomByMissionLevelAndRaceID(), FilterByMissionLevel() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, GetByCategoryFlags(), GetByEid(), GetDefinitionsByCategoryFlag(), GetAll(), GetByName(), IEntityDefaultReader (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, UpdateIfRelated(), ToString(), ToDebugString(), IsRelated(), Perpetuum.Items, foreach(), ItemProperty() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, ProductionInProgress(), if(), GetAllByFacility(), PauseProduction(), GetAll(), ToDictionary(), switch() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, GetDestination(), foreach(), Perpetuum.Services.RiftSystem, GetPosition(), IN(), IsExcluded(), ICustomRiftConfigReader (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, DrawMissionTargetLog(), DrawEllipseOnPoint(), ArgumentOutOfRangeException(), SendDrawFunctionFinished(), SendBitmapFinished(), FromRecord(), DrawOneCategory() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, OnUpdate(), CreateSuccessBeam(), CreateInteractionBeam(), GetUseResult(), IsInAlarmSwitchRange(), CanUseAndCheckError(), AcceptVisitor() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, Perpetuum.RequestHandlers.Zone.Containers, using(), UnequipAmmo, CheckActiveModules(), HandleRequest(), CheckCombatState() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.17
Nodes (12): SentryTurret.cs, UpdateUnitVisibility(), UpdateVisibility(), OnUnitLockStateChanged(), IsHostilePlayer(), IsHostileFor(), Kill(), OnAggression() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, SaveServerInfoToDb(), if(), PostCurrentServerInfoToWebService(), Perpetuum.Services.Relay, IServerInfoManager, ServerInfoManager() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, if(), HandleRequest(), ChangeAmmo, using(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, foreach(), ToString(), return(), ReadAll(), IMineralConfigurationReader, MineralConfigurationReader (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, SendPacket(), SendTerrainData(), Stop(), SendBeam(), EnqueueLayerUpdates(), NullZoneSession (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, ReloadItems(), if(), OnLoadFromDb(), Perpetuum.Groups.Corporations, CreateCorporateHangarFolder(), AcceptVisitor() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, AppendToPacket(), Unit, UnitStates(), ToString(), return(), HasFlag() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, using(), UnstackAmount, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, BuildUpsertThreshold(), BuildDeleteThreshold(), BuildInsertMember(), BuildRenameSet(), BuildInsertSet(), BuildDeleteSet() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, catch(), ProcessQueue(), foreach(), Factory(), GetQueueInfoDictionary(), Perpetuum.Zones, RemovePlayer() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, SpawnNextWave(), Update(), SetSpawnDelay(), RunTask(), IsLocalRadiusClearForBase(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, NextWaveReady() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, PresencesView(), while(), Perpetuum.AdminTool.Views, OnSaveClick(), OnAddClick(), OnRemoveClick() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, Perpetuum.Services.MissionEngine.Missions, ToDictionary(), ToString(), MissionReward(), MissionIssuer(), MissionStandingChange() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, GetMaxRegisteredCount(), SendDeviceDead(), SetDespawnTime(), SendDeviceCreated(), ReloadRegistration(), OnDeviceDead(), if() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, AcceptVisitor(), ModifyCycleTime(), GetParentModule(), GetParentRobot(), if(), GetOrLoadParentEntity() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, if(), HandleRequest(), using(), RelocateItems, CheckContainerType() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, ToDictionary(), TryCollectCoreConsumption(), Perpetuum.Zones.PBS.ProductionNodes, OnEnterZone(), CreateWarmUpEnergyState(), GetDebugInfo(), GetLevelIncrease() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, DataRecordStepper(), Contains(), RecordsToDictionary(), GetValue(), IsDBNull(), Perpetuum.Data, GetStepper() (+4 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, UpdateUnitRelations(), Perpetuum.Zones, IsAnyConstructibleWithinRadius2D(), IsOverlappingWithCategory(), GetUnitOrThrow(), GetUnits(), GetUnitsWithinRange2D() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, VisitTerraformingOperation(), VisitSingleTileTerraformingOperation(), VisitBlurTerraformingOperation(), Point(), using(), Update(), switch() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, FloodFill(), while(), Perpetuum.Collections.Spatial, GetCells(), foreach(), for() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, RemoveEffect(), if(), Perpetuum.Modules.EffectModules, OnApplyingEffect(), CanApplyEffect(), AcceptVisitor() (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, SendAsync(), if(), Send(), OnReceived(), Perpetuum.Network, SendHandshakeAsync() (+4 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, CheckDefinitionRelatedConditionsOrThrow(), catch(), Perpetuum.Zones.PBS, PerpetuumException(), using(), OnSummonSuccess(), Initialize() (+4 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, while(), LoadTotalNicAsync(), LoadIdleNicAsync(), LoadTop10CorpAsync(), LoadTop10Async(), LoadSnapshotsAsync() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, WallHealer, Perpetuum.Zones.PlantTools, OnEnterZone(), HealWallsInRadius(), Kill(), IsMedicineLeft(), Initialize() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.17
Nodes (12): Damage.cs, IDamageBuilder, DamageInfo(), foreach(), DamageBuilder, Damage(), CalculateDamages(), Build() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, CalculateCost(), ToString(), while(), GetHashCode(), FindNextRoamingPosition(), Distance(), for() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, Start(), TakeSnapshot(), Init(), Perpetuum.Services.Economy, Stop(), Update() (+4 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, Perpetuum.Services.Standing, GetStandingLogs(), GetReputationFor(), IStandingHandler, GetStandingsList(), ReloadStandingForCharacter() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, GetMax(), CreateRelicZoneConfigFromRecord(), RelicZoneConfigReader(), GetZoneRelicConfiguration(), Perpetuum.Services.Relics, RelicZoneConfig() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, SendModuleStateToPlayer(), SendModuleErrorToPlayer(), HandleOffensivePVPCheck(), ModifyValueByOptimalRange(), IsInRange(), if(), AddProperty() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, switch(), foreach(), if(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, GetColorBySpotType(), DrawWorstSpotsMap() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, OnSaveClick(), while(), OnPickCategoryClick(), Perpetuum.AdminTool.Views, OnDeleteEntityClick(), FindParentEntitiesVm(), InitializeComponent() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, AsTimed(), AsyncProcess(), CompositeProcess(), TimedProcess(), while(), ToCompositeProcess() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, Delete(), Perpetuum.Groups.Gangs, Get(), Insert(), GetGangIDByMember(), GetAll(), UpdateMemberRole() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, ToDictionary(), RobotTemplateFactory(), Perpetuum.Items.Templates, OnValidate(), OnBuild(), CreateFromDictionary(), ModulesFromDictionary() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, ToDictionary(), Position(), Perpetuum.Zones.Environments, ListEnvironmentDescriptions(), Tile, SampleEnvironment(), FromDictionary() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, ApplyBlobPenalty(), Perpetuum.Zones.Blobs, BlobEffectProperty(), if(), BlobHandler(), CalculateValue() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests, while(), ProcedureNameFromDocumentedFileName(), RoutineNames(), Perpetuum.Tests.Integration.Schema, Every_documented_function_exists() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, ComputeDistrict(), Area(), Perpetuum.Collections.Spatial, GetNeighbours(), FromXY(), IsNeighbouring(), GetHashCode() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, LootGenerator(), Perpetuum.Services.Looting, if(), SplittableLootGenerator(), GetInfos(), for() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, When(), Record(), lock(), RowsAffectedFor(), Perpetuum.Tests.Fakes.Data, Install() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, while(), ContainsToken(), ContainsEffect(), Remove(), if(), foreach(), EffectHandler() (+3 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, if(), Extension(), FromDbDataRecord(), GetHashCode(), Equals(), ToString() (+3 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.35
Nodes (11): StaleLoginReportingTests.cs, StaleLoginReportingTests.cs, StaleLoginReportingTests(), Perpetuum.Tests.Unit, LoadAccount(), return(), An_ordinary_login_reports_no_ghost_at_all(), private() (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, return(), if(), PlantHarvester(), PerpetuumException(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, HarvestPlant() (+3 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Packages, foreach(), BuildInsertPackageWithItems(), BuildDeletePackage(), BuildInsertPackageItem() (+3 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, AppendToPacket(), Add(), AddToDictionary(), ToString(), NormalizeExtensionBonus(), Perpetuum.Items, ResetToDefaultValue() (+3 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, PrivateCorporation(), return(), AddMember(), LogTransaction(), CancelAllCorporationOrders(), CanTransfer(), CanPayOut() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, ToDictionary(), while(), Update(), InsertAndGetIdentity(), CalculateHashCode(), Insert() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, CompositeProcess(), AddProcess(), AnonymousProcess(), _updater(), Stop(), Start() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, SelectById(), if(), GetLevel(), Perpetuum.Services.ExtensionService, GetEnumerator(), foreach() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Update(), Perpetuum.Services.Channels, Insert(), HasMembers(), GetAllByCharacter(), IChannelMemberRepository (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, Perpetuum.Zones.PBS.ArmorRepairers, GetChargeAmount(), OnUpdate(), OnEnterZone(), GetDebugInfo(), TryCollectCoreConsumption(), PostCoreSubtract() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.18
Nodes (11): Presence.cs, OnUpdate(), OnFlockRemoved(), Presence(), OnFlockAdded(), if(), CreateAndAddFlocks(), CreateAndAddFlock() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, BuildScanResultPacket(), ScanItems(), foreach(), Perpetuum.Zones.Scanning.Modules, OnTargetScanned(), if() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.35
Nodes (11): RoamingState.cs, RoamingState.cs, switch(), RunTask(), Update(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, foreach(), if() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, GetNextRelicType(), for(), FindRelicPosition(), Perpetuum.Services.Relics, RollNextSpawnTime(), RefreshBeam() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, Perpetuum.Modules, NoxModule(), OnAction(), OnError(), if(), AddProperty() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, ToDictionary(), ToString(), ZoneMissionTarget(), DropLootFromSecondaryDefinitionToZone(), OnHandleMissionEvent(), if(), HandleMissionEvent() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, SubmitMore(), Update(), using(), Start(), Perpetuum.Zones.PBS, Factory(), IsPointWithinRange() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, ContainerLocator, Perpetuum.Services.MissionEngine.MissionStructures, FromRecord(), Insert(), Init(), GetIssuerCorporationByCategory(), ToString() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI(), WriteLog(), UpdateIndustrialTarget(), ReturnToHomePosition(), ToRetreatIndustrialDroneAI(), Update() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), OnSaveClick(), OnRemoveClick(), OnReloadClick(), InitializeComponent() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, IntrusionHelper, DoSiegeCorporationSharePayOut(), GetMySitesLog(), DoSiegeCorporationSharePayOutAsync(), foreach(), using() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.18
Nodes (11): Module.cs, ToDictionary(), UpdateProperty(), Unequip(), SimulateRobotPropertyModifiers(), BuildModuleInfoPacket(), GetPropertyModifiers(), AcceptVisitor() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, ToAggressorAI(), FillModuleActivators(), ShouldStopFleeing(), Perpetuum.Zones.NpcSystem.AI, Enter(), WriteLog(), Update() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, TryGetMinSlope(), while(), TryGetMaxHomeRange(), GetHashCode(), CompareTo(), FindNextRoamingPosition(), foreach() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.18
Nodes (11): CombatAI.cs, TryPriorityStrategy(), if(), SetPrimaryUpdateDelay(), SetLockForHostile(), ProcessHostiles(), UpdatePrimaryTarget(), while() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, IsQualifyingTarget(), if(), IsInRangeOf3D(), IsDetected(), HunterDrone(), UpdateUnitVisibility() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, ZoneRiftConfigReader(), GetMaxRifts(), ZoneRiftConfig(), Perpetuum.Services.RiftSystem, GetZoneConfig(), ZoneRiftConfigRepository() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, if(), switch(), SerializeObject(), ConvertIntArray(), ConvertFloat(), converter(), ConvertInt() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): FileSystemExtensions.cs, FileSystemExtensions.cs, while(), MoveLayerFile(), ReadLayerAsByteArray(), Perpetuum.IO, MD5(), CreateLayerPath() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, Perpetuum.Groups.Corporations, SetRole(), IsAnyRole(), HasRole(), GetHighestContainerAccess(), CleanUpCharacterPBSRoles(), ClearRole() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, foreach(), CheckFacilitySlots(), CreateSystemStorage(), if(), OnRemoveFromGame(), InitConnected(), GetPricePerSecond() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, Perpetuum.Services.Channels, if(), MemberJoin(), MemberLeft(), Log(), ChannelLoggerFactory() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, OnPropertyChanged(), if(), OptionalPropertyChangeEventHandler(), OptionalPropertyCollection, Perpetuum.Units, Add() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, HasDuplicateIngredients(), Initialize(), LoadFromClone(), if(), foreach(), UpdateCategory() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, catch(), while(), using(), PerpetuumException(), Deploy(), foreach(), Perpetuum.Zones.PlantTools (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow(), catch(), Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), OnSaveClick() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Clear(), BeamService(), Add(), foreach(), if(), Subscribe() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.18
Nodes (11): SAP.cs, BroadcastSAPInfoPacket(), AppendTopScoresToPacket(), using(), SendSAPPlayerInfoPacketToPlayer(), if(), OnTakeOver(), SAPPlayerInfo() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, ToString(), return(), ToDictionary(), TierInfo(), Perpetuum.EntityFramework, GetHashCode() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, TeleportColumn(), OnRemovedFromZone(), OnEnterZone(), Perpetuum.Zones.Teleporting, if(), GetTeleportDescriptions() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, LoadInsuranceCoverageAsync(), if(), EconomySinkRepository(), LoadAsync(), LoadActivePlayerCountAsync(), while() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.18
Nodes (11): Egg.cs, OnSummonSuccess(), WaitForSummonersState(), Summoner(), Update(), Exit(), BeginSummonState(), Enter() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, foreach(), GetOrAddHostile(), Clear(), Contains(), if(), Remove() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, StartServer(), if(), Perpetuum.ServerService2, ServerStart(), PerpetuumServerService2(), catch() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, return(), GetBySteamId(), Insert(), PerpetuumException(), Perpetuum.Accounting, Delete(), GetAccessLevel() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Start(), Perpetuum.Threading.Process, IProcessManager, RemoveProcess(), RemoveFirstProcess(), if() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, DeleteNeutralStandings(), Delete(), IStandingRepository, GetStandingLogs(), GetStandingForCharacter(), InsertOrUpdate() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), Perpetuum.Log, ToDictionary(), Perpetuum.Services.TechTree, LogEventBase() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Log(), Perpetuum.Zones.CombatLogs, Save(), Update(), Factory(), catch() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, if(), Perpetuum.AdminTool.Editing, RawSqlChange(), foreach(), ComputeChanges(), AddIfChanged() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetPropagatedPrimary(), TargetRandom(), primaryLockSelectionStrategy(), TargetMostHatedOrClosest(), TargetClosest(), TryInvokeStrategy(), GetStrategy() (+3 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, if(), Perpetuum.RequestHandlers.Zone, ZoneCreateTerraformLimit, SetRadiusOnTeleports(), for(), Clear() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, Perpetuum.AdminTool.NewItem, AddAggModRow(), foreach(), AddModPropertyRow(), LoadFromClone(), Initialize() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, InitAmmo(), GetAmmo(), ConsumeAmmo(), ClearChildren(), UnequipAmmoToContainer(), Perpetuum.Modules, CheckLoadableAmmo() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, TradeAccept(), using(), HandleRequest(), lock(), if(), CheckTradersAndThrowIfFailed() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, HandleRequest(), CreateMessageToClient(), PerpetuumException(), Perpetuum.RequestHandlers.Socials, switch(), SocialConfirmPendingFriendRequest (+2 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, CheckState(), GetActiveReinforcments(), ExpireWave(), GetNextWave(), OnSpawning(), FindSpawnPosition(), CheckMessage() (+2 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, if(), Set(), Perpetuum.AdminTool.Entities, IsSet(), Describe(), AttributeFlagsCatalog() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, BinaryStream(), AppendByteArray(), AppendGuid(), AppendLong(), AppendByte(), AppendInt(), ReadBytes() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, using(), Update(), foreach(), if(), Perpetuum.Services.MarketEngine, MarketCleanUpService() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, UnpackItems(), using(), HandleRequest(), CheckFieldTerminalRange(), CheckContainerType() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, ZonesModule, WeatherEventListener(), Load(), foreach(), if(), Perpetuum.Bootstrapper.Modules (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.20
Nodes (10): RemoteControlledCreature.cs, RemoteChannelDeactivated(), OnUpdate(), OnBeforeRemovedFromZone(), Perpetuum.Zones.RemoteControl, IsHostilePlayer(), Scoop(), SetBandwidthUsage() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, Visit(), if(), CalculateTime(), BuildReinforcePacket(), GetRandomModifier(), BuildIntrusionPacket() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, Perpetuum.Zones, using(), TryDecrypt(), ZoneTicket(), Encrypt(), CreateAndEncryptFor() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, LoadRobotOrThrow(), GetRobot(), IsSelected(), if(), LoadRobot(), GetOrLoadRobotForCharacter() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Stop(), OnMessageReceived(), Start(), Log(), foreach(), Perpetuum.Services.EventServices, while() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, HandleRequest(), using(), SetItemName(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, PlaceConcreteOrThrow(), if(), IsPositionValidForPlantingOrThrow(), IsWallConditionsMatch(), IsWallAmountMatch(), for(), PutPlantOrThrow() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.20
Nodes (10): NewItemDialog.xaml.cs, InitializeComponent(), Close(), PickCategoryMain_Click(), Perpetuum.AdminTool.Views, NewItemDialog(), PickCalibrationCategory_Click(), OnPreviewKeyDown() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, ScoringModeOption(), OnPropertyChanged(), ObjectiveFilterOption(), if(), foreach(), ActivityTypeOption(), BuildMaterialLists() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, OnUpdateToDb(), GetDebugInfo(), OnLoadFromDb(), OnInsertToDb(), ExtractWithinRange(), ToDictionary(), Perpetuum.Zones.PBS.EnergyWell (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, LoadFromClone(), HasDuplicates(), RemoveRow(), Perpetuum.AdminTool.NewRobot, Initialize(), ExtensionPickItem() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, OnBeforeRemovedFromZone(), IsHostileFor(), catch(), foreach(), Save(), using(), SetTurretType() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Update(), Perpetuum.Items.Templates, Delete(), Insert(), GetAll() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, LoadFromClone(), foreach(), HasDuplicateConfigColumns(), if(), AddConfigRow(), Initialize() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, GetArtifactLoots(), ArtifactRepository(), DeleteArtifact(), GetArtifactInfo(), DeleteArtifactsByMissionGuid(), Perpetuum.Zones.Artifacts.Repositories (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Delete(), UserZoneUnitRepository(), if(), Insert(), Perpetuum.Zones.ZoneEntityRepositories, GetAll() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, Receive(), if(), OnProcessReceivedRawData(), Disconnect(), OnHandleSocketException(), OnReceived(), while() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, PackItems, HandleRequest(), using(), CheckFieldTerminalRange(), CheckContainerType() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RefreshOriginalFromCurrent(), ApplySnapshot(), CreateNew(), OnPropertyChanged(), Perpetuum.AdminTool.Templates, OnIsQueuedChanged() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, OnAddMemberClick(), InitializeComponent(), if(), EquipmentSetsView(), Perpetuum.AdminTool.Views, OnReloadClick() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, foreach(), PickClosestTerminalForProduction(), GenerateFakeInfoForFetch(), if(), GenerateFakeInfoWithSearchOriginAndRandom(), MissionTargetSuccessInfoGenerator(), PickClosestMissionLocation() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, OnUpdate(), WarmUpCoreState(), IsHostileCorporation(), PBSTurret(), if(), ActiveCoreState(), Enter() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, TransportAssignment(), PaybackCollateral(), PaybackHalfCollateral(), PaybackReward(), if(), ReturnToLocalPublicContainer(), DeleteFromDb() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, Perpetuum.AdminTool.Translations, InvalidOperationException(), Load(), Save(), UnusedLanguages(), TryAddKey(), TryAddLanguage() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Perpetuum.Services.Sparks.Teleports, Update(), Insert(), GetAllByDockingBase(), Delete(), Get(), GetAll() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, for(), ToPosition(), Point(), GetNeighbours(), SqrDistance(), if(), Position() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, SubtractFromWallet(), walletFactory(), TransferCredit(), Perpetuum.Accounting.Characters, CharacterWalletHelper(), if() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, RealMaxSlotsPerCharacter(), GetTimeExtensionBonus(), InsuranceQuery(), GetSlotExtensionBonus(), Perpetuum.Services.ProductionEngine.Facilities, GetFacilityInfo(), catch() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.20
Nodes (10): Layer.cs, Perpetuum.Zones.Terrains, fixed(), GetValue(), if(), SetValue(), SetArea(), GetArea() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, Perpetuum.Accounting, GetBalance(), OnCommited(), AccountWallet(), if(), OnBalanceUpdating() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, EntityDefaultRow(), CreateNew(), ApplySnapshot(), OnIsQueuedChanged(), OnPropertyChanged(), Perpetuum.AdminTool.Entities (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, SetRounds(), LoadByProductionId(), IsActive(), return(), ProductionLine(), GetDecalibratedEfficiencies(), CreateFromRecord() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, BlockingInfo(), CleanEnvironmentByUnit(), DrawEnvironmentForDecor(), DrawEnvironmentByUnit(), DrawEnvironmentByDefinitionAndPosition(), DrawBlockingByDefinition(), Perpetuum.Zones (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, catch(), Perpetuum.AdminTool.Views, InitializeComponent(), MainWindow(), Close(), OnCommitClick() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, JoinChannel(), IsDeconstructAllowed(), foreach(), AuthorizedCorpOfficers(), OnEnterZone(), OnUpdate(), SetDeconstructionRight() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, Perpetuum.Robots, UpdateRelatedProperties(), CheckPowerGridForModule(), CamouflageBonus(), CheckCpuForModule(), BuildPropertiesDictionary(), CamouflageUpdate() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): ServerWideEpBonusStateTests.cs, ServerWideEpBonusStateTests.cs, Five_plus_five_activations_stack_to_plus_twenty_five_for_one_hundred_twenty_hours(), Bonus_above_twenty_five_is_rejected(), Expired_state_is_not_reactivated_or_extended(), Duration_above_fourteen_days_is_rejected(), Activation_adds_duration_to_remaining_time(), ServerWideEpBonusStateTests (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, Enter(), AddUnit(), Perpetuum.Zones, RemoveUnit(), IZone, GetUnit() (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, TryAdd(), Remove(), if(), QuadTreeNode(), GetItems(), Perpetuum.Collections.Spatial (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, OnNewEntityClick(), InitializeComponent(), EntitiesView(), OnCategoryTreeSelectedItemChanged(), OnApplyCategoryClick(), Perpetuum.AdminTool.Views, while() (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, ToLong(), RobotTemplateEditorRepository(), ToInt(), ToIntArray(), LoadAllAsync(), Perpetuum.AdminTool.Templates (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, ModifyValueByReactorRadiation(), AcceptVisitor(), AddProperty(), GetDamageBuilder(), foreach(), Perpetuum.Modules, UnitVisibility() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Insert(), Delete(), GetAll(), Get(), Perpetuum, Update() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, GetBonusWithConditions(), MissionBonusCollector, Perpetuum.Services.MissionEngine.MissionBonusObjects, RemoveBonus(), foreach(), AddBonus() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, OnTick(), CorporationEffect, GetTargets(), OnRemoved(), if(), SetupEffect() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SetOnlineStatus(), OnOnlineStatusChanged(), OnOrphanedStateChanged(), SendNodeUpdate(), OnConstructionLevelChanged(), SendAttackAlert(), ForceDeconstruct() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, Sender(), HandleRequest(), if(), SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, GetFittingPresetRepository() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, using(), TransactionScope(), Query(), CreateTransaction(), Perpetuum.Data, DbQueryFactory() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, ResetDynamicDespawnTimer(), OnSpawned(), OnUpdate(), RemoveFlock(), OnFlockAllMembersDead(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, OnFlockAdded() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, for(), action(), ExecutionTimeOf(), CreateUpdateProfiler(), Profiler, Perpetuum (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketModifyOrder(), if(), foreach() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, TerraformHandler(), while(), ProcessAffectedPositions(), SendAffectedPositions(), foreach(), EnqueueTerraformingOperation(), DequeueTerraformingOperations() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule(), if(), OnApplyingEffect(), Perpetuum.Modules.EffectModules, CanApplyEffect(), OnError() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnRollbackTransaction(), OnSaveToDb(), OnEnlistTransaction(), OnPropertyChanged(), Entity(), BaseInfoToDictionary(), foreach() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, IsPrototypeDefinition(), Perpetuum.Services.ProductionEngine, IsItemResearchable(), GetProductionPriceModifier(), GetOriginalDefinitionFromPrototype(), GetProductionDuration(), GetItemReserchLevelByCalibrationProgram() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, WriteLock(), TimeoutException(), Dispose(), if(), Perpetuum.Threading, Read() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, Perpetuum.Services.MarketEngine, SparkActivator(), if(), PerpetuumException(), ExtensionPointActivator(), CreditActivator() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Encrypt(), Decrypt(), Crypt(), lock(), Rc4InitializeByte(), Rc4() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants, GetPlantInfoForClient(), GetPlantRule(), GetWinnerPlantTypeBasedOnFertility(), GetSpreadingBasedWinnerPlantType(), foreach() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, RefreshBeam(), while(), using(), SpawnRelic(), UpdateRelics(), DoGetRelicListDictionary(), AddRelicToZone() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, BeamExpiredCallback(), Beam(), BeamBuilder(), if(), NewBuilder(), Perpetuum.Zones.Beams (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, switch(), UpdateProperty(), ShieldGeneratorModule(), AddProperty(), AcceptVisitor(), SetupEffect() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonObjective, Season, Perpetuum.Services.Seasons, SeasonCharacterPoints, SeasonActivityRate, SeasonLeaderboardReward (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, SetParameters(), Timeout(), return(), using(), Perpetuum.Data, ExecuteNonQuery(), CommandText() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, ToDictionary(), GetStorage(), Perpetuum.Zones, IZoneConfigurationReader, foreach(), GetAll() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, ToDictionary(), CreateFromDataRecord(), Perpetuum.Services.TechTree, GetHashCode(), Extension(), GetEnablerExtension(), while() (+2 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, ToDictionary(), ZoneSectorList(), ZoneSector, LoadAll(), if(), HandleRequest() (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, Perpetuum.Tests.Fakes.Data, Open(), ChangeDatabase(), FakeDbConnection(), Dispose(), Close() (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, Initialize(), Perpetuum.Zones.Eggs, OnSummonSuccess(), IsHostileFor(), foreach(), AreaBomb (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.20
Nodes (10): Flock.cs, OnNpcCreated(), RemoveMember(), OnAllMembersDead(), CreateMemberInZone(), if(), LootGenerator(), Log() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.20
Nodes (10): Item.cs, CanStackTo(), AddPropertiesToDictionary(), Unstack(), if(), GetBasePropertyModifier(), StackTo(), CheckOwnerOnlyCharacterAndThrowIfFailed() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, ResetFinishedMissionsOnServer(), if(), GetSuccessfullyFinishedMissions(), GetFinishedAndLastMissions(), AddToFinishedMissions() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, StopAndDispose(), Stop(), Start(), foreach(), Perpetuum.Players, ProcessQueue(), IsUpdateValid() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, Perpetuum.Log.Loggers, Flush(), foreach(), if(), Factory(), FileLogger() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, SetCurrentTargetOrder(), LoadZoneTargets(), Perpetuum.Services.MissionEngine.Missions, ToString(), Init(), CreateFromRecord(), GetRunningMissionsSql() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, GetFormula(), AggregateFieldExtensions(), GetDefaultValue(), return(), Perpetuum, switch() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, ClearVolunteer(), AddVolunteer(), SendVolunteerStatusToMembers(), GetExpiredVolunteers(), Perpetuum.Groups.Corporations, TakeOverCeoRole() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, Perpetuum.Zones.Teleporting, CreateTeleportDescriptionFromRecord(), GetAll(), in(), Insert(), if() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.38
Nodes (10): FakeRelayServices.cs, FakeRelayServices.cs, Stop(), Update(), SendStateToClient(), EnqueueAccount(), Perpetuum.Tests.Fakes.Sessions, FakeRequest() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, RelayInfoBuilder(), Factory(), RelayInfo, Perpetuum.Services.Relay, if(), ConfigOnlyAllowAdmins() (+2 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, SendCommandWithTransportAssignmentsAndContainer(), PrepareDeliverOneAssignment(), TransportAssignment(), using(), foreach(), catch(), AdministerDelivery() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, WriteLogEventToDb(), Perpetuum.Players, NpcDeathLogEvent, if(), Write(), PlayerDeathLogger() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, MarketAddCategory(), if(), foreach(), HandleRequest(), using(), Perpetuum.RequestHandlers.Markets (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, GetOrAddStandingHolder(), foreach(), SetStanding(), SendStandingDataChangedToHosts(), OnStandingUpdated(), StandingHandler(), StandingsHolder() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, Initialize(), ModifyDroneMiningAmount(), ModifyDroneArmorMax(), ModifyDroneHarvestingAmount(), ModifyDroneRemoteRepairAmount(), ModifyDroneDamage(), AcceptVisitor() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, WarmUpEnergyState(), RefreshAll(), foreach(), if(), EnergyStateFactory(), ActiveEnergyState(), Enter() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, AutoMarketViewModel(), CanRefreshNow(), catch(), OnIsRefreshingChanged(), RefreshNow(), Perpetuum.AdminTool.ViewModels (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, Scan(), CreateLoots(), ArtifactScanner(), if(), Perpetuum.Zones.Artifacts.Scanners, foreach() (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, Perpetuum.AdminTool.NewItem, RawSqlChange(), if(), foreach(), FormatConfigValue(), AppendEntityInsert() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetTerrafomProtectionCircle(), Perpetuum.Zones.Terrains, action(), ClearConcreteCircle(), CreateGarden(), ClearPlantsCircle(), foreach() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, OnCompleted(), OnError(), NotImplementedException(), Perpetuum.Services.EventServices.EventProcessors, OnNext(), HandleMessage() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, PBSCoreTransmitter(), if(), AcceptVisitor(), PBSActiveObjectAction(), GetDebugInfo(), Perpetuum.Zones.PBS.CoreTransmitters (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, GetEntry(), foreach(), Perpetuum.Services.ItemShop, IsInOperationRange(), EntriesToDictionary(), ItemShopEntry(), CreateItemShopEntryFromRecord() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, Visit(), CheckExtensions(), CheckItemEnablerExtensions(), if(), Perpetuum.Items, ItemEnablerExtensionChecker() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.22
Nodes (9): Creature.cs, OnUnitLockStateChanged(), OnUnitEffectChanged(), switch(), UpdateUnitVisibility(), SelectOptimalLockTargetFor(), UpdatePlayerVisibility(), OnUnitVisibilityUpdated() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, return(), ToDictionary(), ToScanResult(), Perpetuum.Zones.Scanning.Results, MineralScanResultItem(), if() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, Perpetuum.AdminTool.Views, if(), OnReloadClick(), InitializeComponent(), OnLoaded(), SeasonsView() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectDefaultModifiers(), foreach(), EffectHelper(), GetEffectInfosDictionary(), GetEffectInfo(), Perpetuum.Zones.Effects (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, SetOwner(), ToDictionary(), Perpetuum.Zones.Intrusion, if(), IntrusionSiteInfo(), Get() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, Update(), OnPropertyChanging(), NullProperty(), if(), CalculateValue(), OnPropertyChanged(), OnAfterPropertyChanging() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, if(), CreateSuccessBeam(), AcceptVisitor(), CanUseAndCheckError(), Use(), Perpetuum.Services.MissionEngine.MissionStructures (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, ToString(), SapAttackerPresence(), DeactivatePresence(), IsActivePresence(), ReferenceEquals(), Perpetuum.Zones.NpcSystem.SapAttackers (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, GetNodesByArea(), AddNode(), GenerateNewNode(), foreach(), WriteLog(), TryGetNode(), if() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, ForceSpawnRelicAt(), GetRelicListDictionary(), Stop(), Update(), Start(), IRelicManager (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, ShowSeasons(), SeasonsViewModel(), Perpetuum.AdminTool.ViewModels, OnIsInDetailChanged(), foreach(), BackToList(), OnShowPackagesChanged() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, for(), CreateFromRecord(), GoodiePackHandler(), Redeem(), RedeemableItemInfo(), RedeemDone(), if() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, using(), Perpetuum.RequestHandlers, if(), HandleRequest(), GetTargetContainer(), CreateItemRequestHandler() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, foreach(), GetAllSparkExtensions(), Perpetuum.Services.ExtensionService, GetRobotComponentExtensionBonus(), GetExtensions(), GetAllSchoolExtensions(), GetAllCorporationExtensions() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, GetFlockOrThrow(), MembersCount(), SpawnAllMembers(), Perpetuum.Zones.NpcSystem.Flocks, GetMembers(), GetFlock() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.22
Nodes (9): Lock.cs, Update(), switch(), Start(), Perpetuum.Zones.Locking.Locks, AcceptVisitor(), LockEventHandler(), Lock() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, EffectToken(), Equals(), Perpetuum.Zones.Effects, ToString(), if(), NewToken() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, return(), SetFlags(), TerrainControlInfo, Perpetuum.Zones.Terrains, Equals(), ClearAllConcrete() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, return(), CreateWithRandomEID(), if(), Perpetuum.Containers, GetOrThrow(), PublicContainer (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, BuildDelete(), RawSqlChange(), foreach(), ComputeBulkChanges(), BuildInsert(), if() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, SaveParticipantsToDb(), Save(), Perpetuum.Zones.CombatLogs, if(), CreateReportData(), foreach() (+1 more)

### Community 617 - "Entity (Community 617)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, DirectionTo(), Vector2(), DirectionToVector(), TensionedEaseInEaseOut(), DistanceFalloff(), Perpetuum, DistanceFromLineSegment() (+1 more)

### Community 616 - "Entity (Community 616)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, foreach(), WriteLog(), UpdateMovement(), if(), PruneInactiveHostiles(), while(), BuildPath() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, catch(), Stop(), if(), Perpetuum.Threading.Process, AsyncProcess(), while() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, SelectOpposingAlliance(), GetIndustrialCorpByAlliance(), if(), GetAllianceEidByRace(), LoadAllianceInfo(), IsCorporationDefault(), GetAllianceEidByPostFix() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, FromDictionary(), ToDictionary(), IsEmpty(), Perpetuum.GenXY, ToString(), string(), GetHashCode() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, IsPassed(), Perpetuum.Timers, Update(), Reset(), if(), action() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, ConsolidateStatisticsAsync(), RecalculatePricesAndRenewOrdersAsync(), Perpetuum.Services.MarketEngine, MarketAutoOrdersManager, Start(), Stop(), Update() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, Load(), ArgumentOutOfRangeException(), if(), foreach(), switch(), TerrainsModule (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, catch(), CanRefresh(), EconomySinkEffectivenessViewModel(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), foreach() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, Perpetuum.Services.EventServices, using(), NpcChatEcho(), ChatEcho(), HandleMessage(), DirectMessenger() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, foreach(), WriteSessionToSql(), ReprocessSession(), GetQueryDictionary(), Perpetuum.Services.ProductionEngine, Factory() (+1 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, values(), WriteLog(), Perpetuum.Services.TechTree, if(), GetLogEventRecords(), CreateLogEventFromRecord() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, ArtifactInfo(), ToString(), if(), DynamicArtifactInfo(), NonPersistentArtifactInfo(), GenerateArtifactInfo() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, GetCorporationApplications(), ToDictionary(), Perpetuum.Groups.Corporations.Applications, foreach(), DeleteAll(), GetApplicationsByCharacter() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, UpdateProperty(), CalculateValue(), Perpetuum.Modules.Weapons, switch(), ApplyEffectModifiers(), GetDamageBuilder(), CheckAccuracy() (+1 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, Perpetuum.Zones.CombatLogs, CombatSummary(), if(), Factory(), HandleCombatEvent(), switch() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, foreach(), BuildDelete(), ComputeBulkChanges(), BuildInsert(), Perpetuum.AdminTool.Editing, RawSqlChange() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, AcceptVisitor(), OnError(), if(), OnAction(), RemoteArmorRepairModule(), OnRepair() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, ToString(), foreach(), CoinQuantity(), LoadIssuer(), Perpetuum.Services.MissionEngine.Missions, IsExistingIndex(), CheckConsistency() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, GenerateLoot(), foreach(), CreateRelicLootFromRecord(), Perpetuum.Services.Relics, RelicLootReader, IRelicLoot, GetRelicLoots() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Stop(), Start(), Update(), Perpetuum.Services.Relay, catch(), foreach(), EnqueueAccount() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, BuildPacket(), RandomizeDirection(), OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners, Visit(), if() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, SetData(), ToString(), PerpetuumException(), if(), Create(), foreach() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, HunterPatrolAI(), Enter(), ToHunterApproachAI(), ToHunterRetreatAI(), Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, Perpetuum.AdminTool.Editing, RawSqlChange(), foreach(), BuildDelete(), BuildInsert(), ComputeBulkChanges() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, GetAll(), Get(), foreach(), CreateRobotTemplateRelationFromRecord(), Perpetuum.Items.Templates, RobotTemplateRelations() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, TradeService, ClearTrade(), if(), Perpetuum.Services.Trading, lock(), GetTrade() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, Remove(), GetAllByAccount(), Perpetuum.Accounting.Characters, Get(), GetAll(), NotImplementedException() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, GetTargetUnits(), foreach(), ApplyEffect(), CheckDeploymentAndThrow(), OnUpdate(), OnEnterZone(), SetDespawnTime() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, Perpetuum.Zones.PBS.ProductionNodes, PBSResearchLabEnablerNode, PBSRepairEnablerNode, PBSMillEnablerNode, PBSCalibrationProgramForgeEnablerNode, PBSPrototyperEnablerNode, PBSRefineryEnablerNode (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, Perpetuum.AdminTool.NewItem, RemoveRow(), LoadFromClone(), foreach(), AddRow(), HasDuplicateFields() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, ToString(), NpcReinforcementWave(), IsActivePresence(), Perpetuum.Zones.NpcSystem.Reinforcements, ReferenceEquals(), SetActivePresence() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, ResearchKit(), Perpetuum.Services.ProductionEngine.ResearchKits, GetCalibrationDefaults(), if(), GetResearchLevelByDefinition(), IsMatchingWithItem() (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.22
Nodes (9): LandMine.cs, IsInRangeOf3D(), AcceptVisitor(), GetNoticedUnits(), OnUnitsFound(), UpdateUnitVisibility(), OnUpdate(), Perpetuum.Zones.LandMines (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, return(), CalculateBufferOffset(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, CheckExtensionLevelAndThrowIfFailed(), SparkTeleportUse(), HandleRequest(), if(), Perpetuum.RequestHandlers.Sparks, PerpetuumException() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetCreditChange(), SetInvolvedCharacter(), SetTransactionType(), TransactionLogEventBuilder, SetCreditBalance(), SetCharacter(), Build() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, FillBufferWithCurrentAltitude(), AcceptVisitor(), DoTerraform(), return(), VisitTerraformingOperation(), ProcessAreaHelper(), Prepare() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.22
Nodes (9): Gate.cs, OpenOrClose(), using(), UseGateWithCharacter(), if(), DeleteAndCleanUp(), HasAccess(), Gate() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, if(), PBSMakeConnection, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), foreach(), using() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, DeleteRegisteredMembers(), foreach(), ClearMembersFromSql(), PBSRegGetEidsByRegisteredCharacter(), Perpetuum.Zones.ProximityProbes, WriteRegistersToDb() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, ToGenxyString(), Perpetuum.EntityFramework, Set(), return(), Remove(), EntityDynamicProperties, Clear() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, GetTargetUnits(), ApplyEffect(), foreach(), CheckDeploymentAndThrow(), SetDespawnTime(), Perpetuum.Zones.FieldEffectGenerators, OnEnterZone() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, AuthOutcome, AuthenticateAsync(), Authenticator(), Perpetuum.AdminTool.Data, if(), ToSha1() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, SendReplyCommand(), RemovePlayer(), LoadPlayerAndSendReply(), EnqueuePlayer(), IZoneEnterQueueService, GetQueueInfoDictionary() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, UnBan(), GetBannedCharacters(), IChannelBanRepository, Perpetuum.Services.Channels, Ban(), IsBanned() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, while(), Perpetuum.AdminTool.Common, RefreshAllAsync(), RefreshEntitiesAsync(), LookupCache, RefreshTemplatesAsync() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, foreach(), EffectTargetSelector(), AuraEffect, OnRemoved(), OnTick(), Perpetuum.Zones.Effects, ToString() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, ToString(), Perpetuum.Zones.PBS, PBSStandingController(), IHaveStandingLimit, if(), AddStandingInfoToDictonary() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned, Perpetuum.RequestHandlers.Zone, foreach(), catch(), if(), HandleRequest() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, Enter(), ToHomeAI(), Update(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), if() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, if(), SimulateFitting(), PowerGridProperty(), DecayChanceProperty(), CalculateValue(), CpuProperty(), AddProperty() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, SetBalance(), GetBalance(), CharacterWallet(), OnCommited(), OnBalanceUpdating(), Perpetuum.Accounting.Characters (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, Visit(), OnMineralScanned(), using(), if(), foreach(), Perpetuum.Zones.Scanning.Scanners (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, RemoveFriend(), GetFriends(), Perpetuum.Services.Social, ICharacterSocial, GetFriendSocialState(), ToDictionary() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, OnCancelClick(), InitializeComponent(), if(), CategoryFlagsPickerWindow(), OnDoubleClick(), OnOkClick() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, SaveBitmapHelper(), if(), CreateBitmap(), CreatePassableBitmap(), Bitmap(), SaveBitmap() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, CreateEffect(), if(), EccmModule(), GetProperties(), OnAction(), Perpetuum.Modules.EffectModules (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, ModuleInfo(), ToGenxyString(), ToDictionary(), Perpetuum.Robots.Fitting, if(), CreateFrom() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, Ban(), GetBannedCharacters(), Perpetuum.Services.Channels, IsBanned(), ChannelBanRepository, UnBan() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, CheckTutorialMissions(), GetConfigMissionsByCategoryAndLevel(), IsCollectorAvailable(), IsMissionRunningWithThisCategoryAndLevel(), IsMissionRunningWithThisCategory(), IsRandomMissionAvailable(), Perpetuum.Services.MissionEngine (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): EntitiesModule.cs, EntitiesModule.cs, Perpetuum.Bootstrapper.Modules, InitItems(), if(), NamedParameter(), foreach(), Load() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, if(), SetupMessageSender(), WithError(), ToCorporation(), ToCharacters(), SetData(), SetCommand() (+1 more)

### Community 618 - "Entity (Community 618)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, Perpetuum.AdminTool.Seasons, if(), OnPropertyChanged(), OnUnitScaleChanged(), GetEffectiveRateLabel(), OnPointsPerUnitChanged() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Update(), Channel(), ChannelRepository(), Perpetuum.Services.Channels, Insert(), Delete() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, catch(), AutoMarketConfigViewModel(), LoadAsync(), QueueSave(), Perpetuum.AdminTool.ViewModels, if() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.22
Nodes (9): Mission.cs, Mission(), switch(), LoadIssuer(), InitIssuer(), if(), ArgumentOutOfRangeException(), GenerateMissionFromRecord() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, ToDictionary(), switch(), ProductionComponent(), EffectiveAmount(), Perpetuum.Services.ProductionEngine, IsSkipped() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, foreach(), EnsureLock(), BuildPath(), if(), UpdateMovement(), RunSupportModules(), SupportAI() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, RareMaterialHandler(), RareMaterialInfo(), Perpetuum.Zones.Terrains.Materials, GenerateRareMaterials(), foreach(), CreateFromDbDataRecord() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, GetTeleportDescription(), Perpetuum.RequestHandlers.Zone, CreateTeleportStrategy(), using(), GetTeleport(), HandleRequest(), VisitMobileWorldTeleport() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.22
Nodes (9): ContentInvariantTests.cs, Perpetuum.Tests.Integration.Content, Every_documented_content_invariant_holds(), if(), foreach(), Invariant(), FROM(), ContentInvariantTests (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, Perpetuum.RequestHandlers, ContainerMover, HandleRequest(), ContainerFinder(), if(), foreach() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, Save(), EnqueueDelete(), EntityDetailViewModel(), Perpetuum.AdminTool.ViewModels, RemoveSelectedStat(), OnRowChanged(), AddStat() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, MissionStructure(), Perpetuum.Services.MissionEngine.MissionStructures, if(), IsBeamPublic(), CreateSuccessBeam(), CreateInteractionBeam() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, SeasonSnapshot, SeasonRow(), CreateNew(), if(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Seasons (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, BuildDelete(), ComputeBulkChanges(), if(), foreach(), BuildInsert(), RawSqlChange() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, UpdateLeader(), GetGangIDByMember(), InsertMember(), DeleteMember(), Perpetuum.Groups.Gangs, IGangRepository (+1 more)

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, Close(), Perpetuum.AdminTool.Views, InitializeComponent(), OnFinishOrNextClick(), if(), SeasonWizardWindow()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, SetArea(), ILayer, GetArea(), Perpetuum.Zones.Terrains, GetValue(), SetValue()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketInsertAverageForCF(), if(), foreach(), using()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, Perpetuum.Containers, AddItem(), AcceptVisitor(), CheckCapacityAndThrowIfFailed(), LimitedCapacityContainer, GetMaximalQuantity(), PerpetuumException()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, Perpetuum.Groups.Corporations, RemoveFromCache(), FlushCache(), Get(), GetAnyInfoDictionary(), LoadCorporateInfo(), ToDictionary()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, SessionManager(), GetByAccount(), if(), OnSessionAdded(), GetByCharacter(), Add(), Stop()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, catch(), Remove(), LoadAsync(), QueueSave(), Perpetuum.AdminTool.ViewModels, AutoMarketTradeListViewModel(), AddItem()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, ListContainer, HandleRequest(), using(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, GetAll(), if(), Get(), Perpetuum.Items.Templates, CreateRobotTemplateFromRecord(), RobotTemplateReader

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, Perpetuum.AdminTool.Views, foreach(), InitializeComponent(), OnAddClick(), OnCancelClick(), AddFlockRowWindow()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, return(), DeleteInsurance(), IsInsured(), if(), InsuranceHelper(), DeleteAndInform(), SendInsuranceListToCharacter()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.25
Nodes (8): EPBonusEventService.cs, Update(), CalculateNextState(), GetBonus(), Start(), GetTimeRemained(), Perpetuum.Services.EventServices, Activate()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, Equals(), ToDictionary(), if(), Perpetuum.Services.ExtensionService, GetHashCode(), ExtensionBonus()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, if(), CalculateValue(), ApplyEffectModifiers(), AddEffectModifier(), OptimalRangeProperty(), Perpetuum.Modules.ModuleProperties

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, Perpetuum.Zones.Intrusion, ActiveHackingSAP(), IncrementPlayerScore(), AppendPlayerTopScoresToPacket(), OnModuleUse(), AppendTopScoresToPacket()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.25
Nodes (8): PathFindService.cs, Stop(), for(), Start(), Perpetuum.Services.PathFind, ProcessPathFindingQueue(), EnqueuePathFinding(), Update()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, DoTeleport(), Factory(), DoTeleportAsync(), if(), Perpetuum.Zones.Teleporting.Strategies, TeleportToAnotherZone()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, foreach(), EffectBuilder(), WithOwner(), if(), WithDuration(), Build(), WithPropertyModifier()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation(), if(), return(), Perpetuum.Zones.Terrains.Terraforming.Operations, AcceptVisitor(), ProduceDirection()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, RefreshAsync(), AutoMarketRawMaterialsViewModel(), catch(), CanRefresh(), foreach(), OnIsLoadingChanged(), Perpetuum.AdminTool.ViewModels

### Community 838 - "Entity (Community 838)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, catch(), DoTeleportAsync(), Factory(), Perpetuum.Zones.Teleporting.Strategies, if(), TeleportWithinZone()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, OnCancelClick(), if(), OnOkClick(), Perpetuum.AdminTool.Views, InitializeComponent(), RobotTemplateEditorWindow()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, IsRobotNotAllowed(), ChangeModule(), EquipModule(), foreach(), InitModules(), if(), return()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.25
Nodes (8): Robot.cs, ResetTimer(), GetRobotComponent(), CheckEnergySystemAndThrowIfFailed(), InitComponents(), if(), foreach(), StopAllModules()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, while(), FindPositionWithinIsland(), Find(), Perpetuum.Zones.Finders.PositionFinders, if(), RandomPassablePositionFinder()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, Perpetuum.Zones.NpcSystem.Presences, Log(), IRoamingPresence, OnUpdate(), OnSpawned(), RoamingPresence()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, ToDictionary(), foreach(), DeleteRelatedExtensions(), SetRelatedExtensions(), Perpetuum.Services.Sparks, Spark

### Community 735 - "Entity (Community 735)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, LootItem(), AppendToPacket(), ToString(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, if(), using(), Perpetuum.RequestHandlers.Sparks, SparkTeleportSet(), PerpetuumException(), HandleRequest()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, switch(), if(), IsRelated(), Perpetuum.Units.ItemProperties, SpeedMaxProperty(), CalculateValue()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifactLoots(), GetArtifactInfo(), if(), GetArtifacts(), CreateArtifactFromRecord()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, while(), InitializeComponent(), Perpetuum.AdminTool.Views, OnReloadClick(), OnSaveClick(), OnAddClick(), RobotTemplateRelationsView()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, Perpetuum.Modules, AcceptVisitor(), DoHarvesting(), OnAction(), if(), RemoteControlledHarvesterModule()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, foreach(), if(), Perpetuum.AdminTool.Entities, CategoryFlagsCatalog(), Entry(), Describe()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, SendRobotTemplateListWhenTransactionCompleted(), HandleRequest(), RobotTemplateAdd(), Perpetuum.RequestHandlers.RobotTemplates, if(), using()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, using(), CorporationVolunteerForCeo(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations, if()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, while(), if(), SendQueueInfoToWaitingClients(), lock(), LoginQueueService(), DequeueAccountInfo(), SignInInfo()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, if(), CategoryFlagsDescriptionConverter, AttributeFlagsDescriptionConverter, ConvertBack(), Convert(), Perpetuum.AdminTool.Common

### Community 702 - "Entity (Community 702)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, RemoveProcess(), Perpetuum.Threading.Process, Start(), Stop(), UpdateLoop(), AddProcess(), while()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, SaveToDb(), in(), LogsToDictionary(), ClearLog(), Perpetuum.Containers, and(), ContainerLogEntry

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, SendStartProgressBar(), foreach(), SendEndProgressBar(), SendPacket(), Perpetuum.Players.ExtensionMethods, ToCharacters()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterRetreatAI(), ToHunterApproachAI(), ToHunterPatrolAI(), HunterDroneAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterSelfDestructAI()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, Perpetuum.Accounting.Characters, CharacterCleaner(), MissionForceAbort(), CleanUp(), if(), ProductionAbort()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, MissionHandler(), EnqueueMissionEventInfo(), CollectTargetsFromAllGangMembers(), if(), foreach(), EnqueueMissionEventInfoLocally(), SignalParticipationAsync()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, while(), PlantPhase, GetNextState(), if(), IsBlocking(), Perpetuum.Zones.Terrains.Materials.Plants, ToDictionary()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): IServerWideEpBonusRepository.cs, IServerWideEpBonusRepository.cs, ClearExpired(), IServerWideEpBonusRepository, GetForUpdate(), Perpetuum.Services.EventServices, Get(), Save()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUnitEffectChanged(), AddLock(), OnEnterZone(), AcceptVisitor(), OnUnitTileChanged(), Perpetuum.Zones.NpcSystem, OnUpdate()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, TimerAction(), if(), _action(), Perpetuum.Timers, CreateWithRandom(), Update()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, Perpetuum.Zones.Intrusion, OnUpdate(), AppendPlayerTopScoresToPacket(), AppendTopScoresToPacket(), GetPlayersInSAPRange(), IncrementPlayerScore(), RemovePlayerInfo()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.25
Nodes (8): Coin.cs, CreateASICoin(), Perpetuum.Services.ItemShop, PerpetuumException(), AddInfoToDictionary(), CreateTMCoin(), if(), RemoveFromContainer()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, ZoneDecorDelete, Perpetuum.RequestHandlers.Zone, PerpetuumException(), HandleRequest(), using(), if()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, VisitTeleport(), if(), ValidatePlayer(), TeleportPlayerValidator(), TeleportUse(), VisitMobileTeleport(), switch()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, foreach(), Perpetuum.Zones.Terrains.Materials.Plants, if(), LoadPlantRulesWithOverrides(), LoadRuleByName(), PlantRuleLoader()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, NpcLootRow(), NpcLootSnapshot, ApplySnapshot(), Perpetuum.AdminTool.Loot, CreateNew(), RefreshOriginalFromCurrent()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, CreateIZGroupFromRecord(), CreatePresenceConfigurationFromRecord(), foreach(), GetAll(), InterzonePresenceConfigReader

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, OnCancelClick(), InitializeComponent(), AddAutoMarketItemWindow(), if(), OnAddClick(), Perpetuum.AdminTool.Views

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, ISplittableLootGenerator, ILootGenerator, GetGenerators(), Generate(), GetInfos(), Perpetuum.Services.Looting

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, WriteSessionCountToDb(), Stop(), Start(), Update(), Perpetuum.Services.Sessions, SessionCountWriter()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, ZoneEnterQueueService(), if(), LoadPlayerAndSendReply(), while(), SendReplyCommand(), lock(), OnQueueChanged()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, TcpConnectionEventHandler(), Send(), Receive(), ITcpConnection, Disconnect(), Perpetuum.Network

### Community 640 - "Entity (Community 640)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, EconomyNicFlowViewModel(), TotalIn(), var(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), catch(), CanRefresh()

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitUnitLock(), ILockVisitor, VisitTerrainLock(), VisitLock(), Perpetuum.Zones.Locking, LockVisitor

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Stop(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, foreach(), InterzonePresenceManager(), Start(), Update()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, var(), PartRef(), return(), Perpetuum.AdminTool.Export, ParsePartIds(), ExportAsync(), while()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.25
Nodes (8): ZoneExtensions.Beam.cs, Perpetuum.Zones, CreateAlignedDebugBeam(), for(), CreateSingleBeamToPositions(), builderAction(), foreach(), SendBeamsToPlayer()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, GetProductionCostByED(), ProductionCost, IProductionCostReader, Perpetuum.Services.ProductionEngine, GetProductionCostModByED(), ProductionCostReader()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayQuantityAndReward(), MissionTargetRewardCalculator(), PayAsMineral(), if(), PayAsArtifact(), Log(), PayReward()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, EnqueueProgressInfo(), Factory(), DeliveryHelper(), if(), AddKeys(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, Perpetuum.AdminTool.ViewModels, foreach(), MatchesFilter(), if(), OnFilterTextChanged(), AddAutoMarketItemViewModel()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, while(), IsNullOrEmpty(), default(), return(), action(), Perpetuum, for()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, Perpetuum.AdminTool.Views, AddSetThresholdWindow(), if(), OnAddClick(), OnCancelClick(), InitializeComponent()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, PerpetuumException(), HandleRequest(), KioskSubmitItem, if(), Perpetuum.RequestHandlers.Zone, using()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TryAddKey(), Perpetuum.AdminTool.ViewModels, RemoveSelected(), TranslationsViewModel(), Save(), Load(), TryAddLanguage()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Update(), Delete(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ISafeSpawnPointsRepository, GetAll(), Add()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, IsAny(), switch(), IsAnyPrivilegeSet(), return(), Perpetuum, IsAdminOrGm()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, while(), BuildFilteredList(), return(), MatchesAnyRoot(), GetTierLabel(), Perpetuum.AdminTool.Packages, CategoryFlagsMask()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestName(), LoadFromClone(), OnDefinitionNameChanged(), OnCategoryFlagsChanged(), Perpetuum.AdminTool.NewItem, BasicPanelViewModel(), SuggestDescriptionToken()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, Sender(), HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, AddSafeSpawnPoint(), if(), SendSafeSpawnPoints()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, Perpetuum.AdminTool.Views, AddPresenceRowWindow(), foreach(), InitializeComponent(), OnCancelClick(), OnAddClick()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, using(), AdminMissionStartByRequest(), MissionStartForRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, StartMission(), StartAsync(), while()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TryInvokeStrategy(), GetStrategy(), TargetPoorestTile(), TargetRichestTile(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialTargetSelectionStrategy(), TargetRandomTile()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, if(), using(), PerpetuumException(), CreateCorporationHangarStorage(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, INpcPresences, GetNextPresence(), HasActivePresence(), GetAllActivePresences(), GetActivePresence(), Perpetuum.Zones.NpcSystem

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, ForceUpdate(), foreach(), Perpetuum.EntityFramework, DeleteTree(), LoadOrThrow(), DeleteTreeButNotRoot()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, Perpetuum.Services.MissionEngine.MissionStructures, CanUseAndCheckError(), CreateInteractionBeam(), MissionSwitch(), GetUseResult(), CheckErrorAndOmitSwitchActive(), Use()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences, CreatePresenceConfigurationFromRecord(), Get(), GetAll(), if(), PresenceConfigurationReader

### Community 750 - "Entity (Community 750)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, TakeOverCeoRole(), catch(), AddVolunteer(), Perpetuum.Groups.Corporations, ClearVolunteer(), GetVolunteer(), using()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, return(), CalculateSlope(), OnAltitudeAreaUpdated(), Perpetuum.Zones.Terrains, if(), OnAltitudeUpdated(), SetValue()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, var(), ConnectionSettingsViewModel(), BuildSnapshot(), Save(), TestAsync(), Perpetuum.AdminTool.ViewModels

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, switch(), if(), Load(), return(), NpcsModule, Perpetuum.Bootstrapper.Modules

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, MtProductRepository, Get(), GetAll(), CreateMtProductFromRecord(), if(), Perpetuum.Accounting

### Community 824 - "Entity (Community 824)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, OnSpawned(), for(), GrowSpawnState(), NPCBaseSpawnState(), if(), GrowthState(), NPCBaseGrowthState()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, Create(), InfiniteBoxContainer, if(), return(), Perpetuum.Containers, AcceptVisitor()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, ToDictionary(), ChannelMember(), WithRole(), ToString(), Perpetuum.Services.Channels, HasRole()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.25
Nodes (8): Transactional.cs, SetValue(), Commit(), Perpetuum.Data, Prepare(), GetValue(), Rollback(), Transactional

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, GetRandomTargetPosition(), TeleportDescription, Perpetuum.Zones.Teleporting, if(), IsValid(), ToDictionary()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, ExtensionRevert, if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Extensions, using()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, ResetDecayTimer(), if(), Perpetuum.Zones.Intrusion, OutpostDecay(), OnUpdate(), DoDecay()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CollectComponentsFromIndustrialMissions(), SetTargetDefinition(), ToDictionary(), OnInsertToDb(), ToString(), SetComponentsFromRunningTargets()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, if(), TryActiveModule(), Update(), ModuleActivator(), Perpetuum.Zones.NpcSystem.AI, Visit()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, while(), CombatDroneAI(), UpdatePrimaryTarget(), SetPrimaryUpdateDelay(), BuildPath(), if(), SetLock()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, using(), HandleRequest(), PerpetuumException(), CorporationRentHangar(), if(), Perpetuum.RequestHandlers.Corporations

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, if(), foreach(), SparkSetDefault(), HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationRow(), ApplySnapshot(), Perpetuum.AdminTool.Templates, CreateNew(), RefreshOriginalFromCurrent(), RobotTemplateRelationSnapshot

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Stop(), AnonymousProcess(), Create(), Start(), Perpetuum.Threading.Process, Update()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, Update(), foreach(), MarketRobotPriceWriter(), Perpetuum.Services.MarketEngine, if(), WriteRobotPrices()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, Update(), Exit(), Enter(), SelectPrimaryTarget(), AttackHostile(), ToActiveAI(), Perpetuum.Zones.NpcSystem.AI

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, PerpetuumException(), GangLeave(), if(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, using()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, SetBalance(), GetBalance(), OnBalanceUpdating(), CorporationWallet(), Perpetuum.Groups.Corporations, OnCommited()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Upsert(), if(), return(), public(), Perpetuum.Services.EventServices, DiscordPinStateRepository

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, Perpetuum.RequestHandlers.Trades, catch(), lock(), HandleRequest(), CheckTradersAndThrowIfFailed(), TradeSetOffer()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, if(), FromCurrentTime(), GetDayState(), GameTimeInfo(), FromTime(), Perpetuum.Services.Daytime

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, using(), foreach(), Perpetuum.RequestHandlers.TechTree, HandleRequest(), if(), TechTreeDonate()

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, LoadPricesAsync(), while(), RecalculateAsync(), EconomyInsuranceRepository(), Perpetuum.AdminTool.Economy, LoadConfigAsync()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), Perpetuum.Server, DisplayException(), if(), foreach(), catch()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, ComposeValue(), AttributeFlagsPickerViewModel(), BitItem(), if(), foreach()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, foreach(), while(), FindArtifactPosition(), GenerateArtifacts(), GetNextArtifactType(), Perpetuum.Zones.Artifacts.Generators, HasArtifacts()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, Update(), ApplySetEffect(), SetBonusEffectApplicator, Perpetuum.Robots.EquipmentSets, if(), foreach()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, Perpetuum, LineTo(), IsInRange(), GetAngle(), for(), if()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, PerpetuumException(), Get(), foreach(), LoadAllConfig(), Insert(), Perpetuum.Zones.NpcSystem.Flocks, Update()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, PresenceSnapshot, CreateNew(), Perpetuum.AdminTool.Npc, PresenceRow(), ApplySnapshot(), RefreshOriginalFromCurrent()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, Update(), CentralBank, AddAmount(), SubAmount(), Perpetuum.Common, ICentralBank

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, ToString(), Extend(), Perpetuum.Timers, TimeTracker(), Reset(), Update()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, ToDictionary(), ToString(), Perpetuum.Zones.NpcSystem.Flocks, OnMemberDead(), GetRespawnTime(), GetNextSpawnTime(), Update()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, StackItems, CheckFieldTerminalRange(), CheckContainerType(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers, using()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, foreach(), GenerateNoise(), if(), while(), RandomWalkMineralNodeGenerator()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, UpdatePositionById(), GetRaceSpecificCoinDefinition(), GetSolvableRandomMissionsAtLocation(), if(), PerpetuumException(), MissionLocation(), Visit()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, MineralScanResult(), ToItem(), ToPacket(), ToString(), ToDictionary(), Perpetuum.Zones.Scanning.Results

### Community 843 - "Entity (Community 843)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, PresenceWithNoFlocks(), Issue033EmptyFlockTests(), Perpetuum.Tests.Regression, TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception(), TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), Invoke()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, TargetBlinderModule(), SetupEffect(), AddProperty(), AcceptVisitor(), if(), Perpetuum.Modules.EffectModules

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, Perpetuum.Modules, ModifyValueByReactorRadiation(), if(), EnergyDispersionModule(), EnergyDispersionEventArgs(), AddProperty()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.25
Nodes (8): Npc.cs, SetEP(), IsHostile(), EnqueueKill(), IsWalkable(), if(), SearchForMissionOwnerAndSubmitKill(), Npc()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, SendUpdateToOwnerAsync(), ReloadItems(), RobotInventory, AcceptVisitor(), RelocateItem(), Perpetuum.Robots, AddItem()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, SensorDampenerEventArgs, DamageTakenEventArgs, CombatEventArgs, DemobilizerEventArgs, KillingBlowEventArgs, Perpetuum.Zones.DamageProcessors

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, Update(), SentryTurretCombatAI(), TryPriorityStrategy(), if(), InitSelector(), Perpetuum.Zones.NpcSystem.AI

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, AwardPseudoThreats(), AddOrRefreshExisting(), IPseudoThreatManager, Update()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, using(), catch(), foreach(), Update(), Start(), Perpetuum.Accounting, Stop()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, using(), CorporationVoteCast, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations, if()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, PerpetuumException(), HandleRequest(), if(), GangKick(), Perpetuum.RequestHandlers.Gangs, using()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.46
Nodes (8): SessionDiagnosticsTests.cs, SessionDiagnosticsTests.cs, Perpetuum.Tests.Unit, A_closing_session_is_reported_with_everything_needed_to_stitch_the_other_lines(), A_census_reports_the_flags_that_have_nobody_connected_behind_them(), A_stale_login_that_still_holds_a_session_reports_how_long_it_has_been_silent(), A_stale_login_with_no_session_left_is_reported_as_a_flag_nobody_cleared(), SessionDiagnosticsTests

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, using(), DockAll(), catch(), HandleRequest(), Perpetuum.RequestHandlers, foreach()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, using(), MixValues(), HandleRequest(), PerpetuumException(), RampSample, Perpetuum.RequestHandlers.Zone, ZoneDrawRamp

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Delete(), Add(), NpcSafeSpawnPointsRepository(), GetAll(), Update()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Perpetuum.Zones.Terrains.Materials.Minerals, Delete(), IMineralNodeRepository, GetAll(), Insert(), Update()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, SAPRelic, BuildAndAddToZone(), Perpetuum.Services.Relics, PopRelic(), if(), SetOutpost()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, PerpetuumException(), GateSetName, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), using()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, Perpetuum.RequestHandlers.Markets, ActivityEvent(), MarketBuyItem(), if(), HandleRequest(), using()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, AddProperty(), if(), AcceptVisitor(), TargetPainterModule()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Update(), Delete(), Perpetuum.Groups.Corporations, Insert(), CreateVolunteerCEOFromRecord(), NotImplementedException(), Get()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests, Max_returns_the_higher_of_the_two(), ToBool_is_true_only_above_zero(), Perpetuum.Tests.Unit, Min_returns_the_lower_of_the_two(), Clamp_int_bounds_the_value()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, using(), AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures, CreateSuccessBeam(), CreateInteractionBeam(), OnPeriodOver(), catch()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, Trashcan, return(), MoveToTrash(), Perpetuum.Containers.SystemContainers, IsItemTrashed(), Get()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithSourcePosition(), if(), WithOptimalRange(), WithExplosionRadius(), WithDamage(), WithFalloff(), WithAttacker()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, if(), Perpetuum, foreach(), CheckArguments(), ToString(), Command()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, SetupEffect(), while(), switch(), Unequip(), SetRenewRequired(), RegisterDamage(), Perpetuum.Modules.AdaptiveAlloy

### Community 835 - "Entity (Community 835)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, if(), using(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, ZonePutPlant

### Community 834 - "Entity (Community 834)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, for(), if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, ZonePlaceWall

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, SetFlags(), HasFlags(), return(), Equals(), Perpetuum.Zones.Terrains, BlockingInfo()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, Perpetuum.RequestHandlers, HandleRequest(), foreach(), MineralScanResultDelete, if(), using()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, IWeatherService, GetCurrentWeather(), SetCurrentWeather(), Perpetuum.Zones, Perpetuum.Services.Weather

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Perpetuum.Network, AcceptSocketCallback(), if(), catch(), ListenerHelper(), Start()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, ScanItems(), BuildScanResultPacket(), if(), OnTargetScanned(), foreach(), Perpetuum.Zones.Scanning.Modules, UnitScannerModule

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, ToString(), Equals(), AcceptVisitor(), Perpetuum.Zones.Locking.Locks, if(), UnitLock()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, MissionSpotStat(), if(), foreach(), GenerateMissionSpotsFromPositions(), GetTerminalPositionsFromZone(), GetRandomPointSpotsFromTargets(), MissionSpot()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, ExpiringLosHolder(), GetLineOfSight(), ResetLineOfSight(), Perpetuum.Units, if(), UnitVisibility()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetExtensions(), Perpetuum.Services.ExtensionService, GetRobotComponentExtensionBonus(), GetCharacterDefaultExtensions(), GetEnablerExtensions(), IExtensionReader

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, Perpetuum.Services.Insurance, PayOut(), InsuranceDescription, if(), InsurancePayOut(), ToString()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, if(), AcceptVisitor(), Perpetuum.Zones.Training, return(), GetTrainingCorporation(), TrainingDockingBase()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, MineDetectorModule(), AcceptVisitor(), AddProperty(), if(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 739 - "Entity (Community 739)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, GetFacilityInfo(), return(), foreach(), GetMaterialExtensionBonus(), GetAdditiveComponent(), GetMaterialMultiplier(), Perpetuum.Services.ProductionEngine.Facilities

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): StaleOnlineFlagCensus.cs, StaleOnlineFlagCensus.cs, Stop(), Report(), StaleOnlineFlagCensus(), Perpetuum.Services.Sessions, Start(), Update()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, ToDictionary(), foreach(), GetFriends(), RemoveFriend(), Perpetuum.Services.Social, SetFriendSocialState(), GetFriendSocialState()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.25
Nodes (8): Effect.cs, Update(), ApplyTo(), EffectEventHandler(), OnTick(), EffectFactory(), AppendToStream(), Perpetuum.Zones.Effects

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, RepathToTarget(), if(), HunterSelfDestructAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Update()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, Perpetuum.RequestHandlers.FittingPreset, FittingPresetApply(), HandleRequest(), if(), foreach(), using()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, GetCommands(), Perpetuum.Bootstrapper.Modules, foreach(), Load(), typeof(), CommandsModule

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, Perpetuum.RequestHandlers.Trades, CheckTradersAndThrowIfFailed(), catch(), HandleRequest(), if(), TradeBegin()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, ProcessEnquedAreas(), foreach(), if(), Init(), for(), PBSHighwayHandler(), ProcessStuff()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, PBSEffectEmitter, CollectCoreConsumption(), OnApplyEffect(), foreach(), OnPropertyChanged(), GetTargetUnits(), Perpetuum.Zones.PBS.EffectNodes

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, Visit(), foreach(), Perpetuum.Zones.Scanning.Scanners, BuildScanArtifactResultPacket(), CreateArtifactScanner(), using()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Perpetuum.Zones.Movements, Update(), if(), Start(), RandomMovement(), SelectRandomDirection()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Perpetuum.Services.MarketEngine, MarketTaxChangeLogger(), LogEventFormatter(), Format(), GetHistory(), Log()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, Undock, PerpetuumException(), Perpetuum.RequestHandlers, if(), CheckUndockConditionsAndThrowIfFailed(), HandleRequest()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, foreach(), BlurTerraformingOperation(), AcceptVisitor(), if(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, Perpetuum.Units, foreach(), CalculateValue(), IsRelated(), if(), UnitProperty()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, InitializeComponent(), OnAddClick(), OnReloadClick(), OnSaveClick(), Perpetuum.AdminTool.Views, NpcLootView(), while()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, CalculateAbsorbedDamage(), while(), ProcessFirstDamage(), foreach(), Perpetuum.Zones.DamageProcessors, CalculateKersValue(), TakeDamage()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Perpetuum.Services.Channels, Insert(), IChannelRepository, GetAll(), Delete(), Update()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult(), EquipmentSetBonusCalculator(), if(), foreach(), Compute()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, return(), LoadItemAndResearchKit(), PerpetuumException(), CalculateMaterialAndTimeEfficiency(), if(), EndResearch(), CalculateFinalResearchTimeSeconds()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, if(), RedeemableItemRedeem(), Perpetuum.RequestHandlers, using(), HandleRequest(), foreach()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, Translate(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), OnCategoryFilterChanged(), catch(), AutoMarketOrdersViewModel(), RefreshAsync()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Remove(), GetAll(), Perpetuum, NotImplementedException(), Get(), CachedReadOnlyRepository()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, NpcReinforcementsRepository, CreateFromRecord(), NpcReinforcements(), CreateOreNPCSpawn(), CreateNpcBossAddSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 845 - "Entity (Community 845)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, AcceptVisitor(), if(), WeightInfo(), PickRandomItem(), LotteryItem(), Perpetuum.Items

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Perpetuum.Timers, SetStart(), Reset(), Start(), TimeKeeper(), Update()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, WriteLogEventToDb(), CorporationLogger(), Factory(), GetHistory(), Perpetuum.Groups.Corporations.Loggers, SetMemberRole()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, ZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories, GetAll(), if(), catch(), CreateUnit()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, while(), if(), PriorityQueue(), Perpetuum.Collections, TryDequeue(), Enqueue()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, FindQuaternionRotation(), GetServerPosition(), DecorDescription, GetHomogeneousPosition(), Perpetuum.Zones.Decors, ToDictionary(), FindQuaternionRotationAndMirror()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, Mix(), if(), Clamp(), IsZero(), IsInRange(), IsApproximatelyEqual(), return()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Perpetuum.Services.ExtensionService, Clear(), CharacterExtensions(), Remove(), if(), Get()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, TechTreeService(), GetInfo(), NodeUnlocked(), GetUnlockedNodes(), Perpetuum.Services.TechTree, AddInfoToDictionary()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, AddLanguageWindow(), Perpetuum.AdminTool.Views, if(), InitializeComponent(), OnAddClick(), OnCancelClick()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, Perpetuum.AdminTool.ViewModels, AddSetThresholdViewModel(), foreach(), MatchesFilter(), if(), OnFilterTextChanged()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems(), foreach(), HandleRequest(), Perpetuum.RequestHandlers, if(), using()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, Perpetuum.Modules, AcceptVisitor(), OnAction(), DoExtractMinerals(), if(), RemoteControlledDrillerModule()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, SystemContainer(), GetByName(), if(), return(), Perpetuum.Containers.SystemContainers, AcceptVisitor()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, if(), GangDelete(), using()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, CreateCharacterProfileFromRecord(), GetAllByAccount(), Perpetuum.Accounting.Characters, Get(), GetAll(), CharacterProfileRepository

### Community 786 - "Entity (Community 786)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, switch(), if(), SetTargetPosition_ConfigTarget(), PerpetuumException(), Log(), CheckTargetConsistency(), ResetMyDictionary()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, using(), if(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, GangSetRole()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitGravelLayer(), Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, GenerateMineralNode(), if(), VisitMineralLayer()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, Perpetuum.Common.Loggers, ChatLoggerFactory(), Format(), ChatLogFormatter, ChatLogEvent(), LogMessage()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, if(), Perpetuum.Zones.Effects, GangEffect, GetTargets(), OnTick(), OnRemoved()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, Perpetuum.RequestHandlers, foreach(), HandleRequest(), MineralScanResultMove, if(), using()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, PerpetuumException(), GangSetLeader(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), using()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, _presenceFactory(), Factory(), LoadAll(), GetPresences(), OnPresenceExpired(), Perpetuum.Zones.NpcSystem.Presences, Update()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, Empty(), ArgumentException(), Perpetuum.Tests.Fakes.Data, FromRows(), foreach(), if()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, AddEnablerExtension(), LoadFromClone(), Perpetuum.AdminTool.NewItem, AddTechTreeRow(), AddResearchCost(), Initialize(), var()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, RecordToMissionHistory(), Perpetuum.RequestHandlers.Missions, if(), HandleRequest(), MissionLogList, GetMissionLog()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Npc, FlockRow(), FlockSnapshot, CreateNew(), ApplySnapshot()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException(), ItemShopBuy, if(), using()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, foreach(), Perpetuum.Zones.Teleporting, GetDestinationZones(), IMobileTeleportToZoneMap, MobileTeleportZoneMapCache(), GetAll()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, while(), PresenceRepository(), LoadZoneSpawnPicksAsync(), Perpetuum.AdminTool.Npc, LoadAllAsync(), PresenceLoad

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, if(), Perpetuum.AdminTool.Views, OnAddClick(), AddSetMemberWindow(), InitializeComponent(), OnCancelClick()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, LoginAsync(), switch(), Perpetuum.AdminTool.ViewModels, LoginViewModel(), OpenSettings(), Cancel()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, Perpetuum.Services.Trading, ClearTrade(), GetTrade(), AddTrade(), ITradeService

### Community 945 - "Entity (Community 945)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, IsPassable(), if(), for(), DamageToPlantOnArea(), ClearPlantBlocking(), IsBlocked()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, Perpetuum.RequestHandlers, PBSSetReimburseInfo, if(), using(), HandleRequest()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, ProductionInProgressCorporation(), Perpetuum.RequestHandlers.Production, if(), foreach(), HandleRequest()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, Perpetuum.Modules, LargeHarvesterModule(), DoHarvesting(), catch(), CreateBeam(), if()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, IncrementNpcScore(), OnTakeOver(), IncrementPlayerScore(), Perpetuum.Zones.Intrusion, foreach(), OnDamageTaken()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, while(), EnqueueHarvestLog(), Factory(), HarvestLogEntry, Update(), Perpetuum.Zones

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, LoginWindow(), if(), Perpetuum.AdminTool.Views, InitializeComponent(), PwdBox_PasswordChanged()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, if(), InitializeComponent(), Perpetuum.AdminTool.Views, PackagesView(), OnReloadClick()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, GetAll(), CheckStanding(), ItemShop(), PerpetuumException(), if(), UpdateGlobalPurchaseCount()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateDelete(), using(), HandleRequest()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, await(), InitializeComponent(), Perpetuum.AdminTool.Views, OnFirstLoaded(), EconomyNicFlowView()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, GetSetIdsForDefinition(), Perpetuum.Robots.EquipmentSets, GetThresholds(), Init(), IEquipmentSetRepository

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, OfNullableInt(), Perpetuum.AdminTool.Editing, Of(), OfNullableLong(), Identifier()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, MissionTargetInProgress(), AdvanceTarget_WithQuantity(), Advance_SimpleTarget(), PerpetuumException(), if(), WriteSuccessLog()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, SelectAndStartConfigMission(), SelectAndStartRandomMission(), PerpetuumException(), if(), GetFinishedAndLastMissions(), TriggeredMissionStart()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, MissionResolveInfo, InsertToDb(), if(), Perpetuum.Services.MissionEngine.Missions, FromRecord()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, PerpetuumException(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationSearch

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, GetUnlockedNodes(), NodeUnlocked(), AddInfoToDictionary(), CachedTechTreeService(), Perpetuum.Services.TechTree

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, CorporationDropRoles, HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, Perpetuum.RequestHandlers.Markets, using(), foreach(), MarketFlush(), HandleRequest()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, OnPropertyChanged(), if(), HasValue(), TranslationRow, Perpetuum.AdminTool.Translations

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, TechTreeResearch, using(), HandleRequest(), Perpetuum.RequestHandlers.TechTree, foreach()

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): StaleOnlineFlagsTests.cs, StaleOnlineFlagsTests.cs, Clearing_stale_flags_says_nothing_when_none_were_set(), Clearing_stale_flags_reports_how_many_it_cleared(), StaleOnlineFlagsTests(), Perpetuum.Tests.Unit, Clearing_stale_flags_only_matches_rows_that_are_actually_set()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, Message(), ToString(), ToBytes(), Perpetuum, Parse()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, InitializeComponent(), SeasonDetailView(), Perpetuum.AdminTool.Views, while(), OnBackClick()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, Perpetuum.RequestHandlers, RemoveAmmo(), if(), HandleRequest(), using()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, Perpetuum.RequestHandlers.AdminTools, if(), AccountOpenCreate(), HandleRequest(), PerpetuumException()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Channels, ChannelCreateForTerminals(), foreach()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.29
Nodes (7): IState.cs, Create(), _onExit(), _onEnter(), _onUpdate(), Perpetuum.StateMachines, IState

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, Perpetuum.Timers, Update(), TimerList, Add(), foreach()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, OnCreateClick(), InitializeComponent(), NewEntityWindow(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, PerpetuumException(), Perpetuum.RequestHandlers, if(), BaseGetMyItems(), HandleRequest()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, Build(), Perpetuum.Zones.NpcSystem.TargettingStrategies, WithStrategy(), IndustrialPrimaryLockSelectionStrategyBuilder(), IndustrialPrimaryLockSelectionStrategySelector()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, HandleRequest(), NpcPlaceSafeSpawnPoint, AddSafeSpawnPoint(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, Perpetuum.RequestHandlers.Gangs, if(), GangInvite(), HandleRequest(), PerpetuumException()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), using(), SendAllPresetsToCharacter(), FittingPresetSave()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), if(), using(), ProductionRemoveFacility()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, if(), GetAllByPresence(), GetAll(), FlockConfigurationRepository(), cast(), Delete()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, if(), BaseListFacilities(), switch(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, CreateDeployableItem(), FieldContainerCapsule(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, UpdateHighScore(), Perpetuum.Services.HighScores, GetHighScores(), GetCharacterHighScores(), IHighScoreService

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, if(), using(), Perpetuum.RequestHandlers.Corporations, CorporationHangarPayRent, HandleRequest()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, if(), Perpetuum.Services.Relics.Relics, ArenaRelic, SetAlive(), PopRelic()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, PerpetuumException(), if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDecorSet

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, IsActivePresence(), INpcPresence, SetActivePresence(), Perpetuum.Zones.NpcSystem, DeactivatePresence()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, Perpetuum.Log.Loggers, switch(), Log(), ColoredConsoleLogger(), lock()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, catch(), if(), foreach(), OnPropertyChanged(), RebuildPickItems(), RefreshFilter()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), if(), using(), ProductionInsuranceBuy()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, ProductionLineStart(), using(), Perpetuum.RequestHandlers.Production, if(), HandleRequest()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, if(), using(), HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionDeliver()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, ToGuardCombatDroneAI(), Update(), ToRetreatCombatDroneAI(), ToAttackCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, DatabaseFixture(), InvalidOperationException(), if(), Perpetuum.Tests.Integration.Infrastructure, OpenConnection()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, Perpetuum.Data, if(), FindUnsupportedKeywords(), catch(), foreach()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitTeleport(), VisitMobileWorldTeleport(), Perpetuum.Zones.Teleporting, VisitMobileStrongholdTeleport(), VisitMobileTeleport()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, NormalFlock(), RespawnAllDeadNpcs(), ModifyRespawnMultiplier(), CreateMemberInZone(), if(), Log()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone, catch(), ZoneDrawDecorEnvByDef

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, using(), CharacterDelete(), HandleRequest(), Perpetuum.RequestHandlers.Characters, if()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), AutoMarketView(), if(), OnFirstLoaded()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, HandleRequest(), FieldTerminalInfo, Perpetuum.RequestHandlers.Zone, if(), PerpetuumException()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, OnFilterChanged(), CategoryFlagsPickerViewModel(), MatchesFilter(), if()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, ForceFactionStandings(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Standings, using()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Remove(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IIndustrialValueManager, Contains(), Clear()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, if(), Perpetuum.Services.ProductionEngine.ResearchKits, IsMatchingWithItem(), RandomResearchKit(), GetCalibrationDefaults()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, HandleRequest(), foreach(), CharacterGetProfiles(), Perpetuum.RequestHandlers.Characters, if()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, OnApplyingEffect(), CanApplyEffect(), AddProperty(), SetupEffect(), Perpetuum.Modules.EffectModules, AcceptVisitor()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionSAPGetItemInfo, if(), PerpetuumException()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, TerrainLock(), Perpetuum.Zones.Locking.Locks, if(), AcceptVisitor(), Equals()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, LoadAsync(), catch(), NewSeason(), NavigateToSeason(), OnPropertyChanged(), ShowPackagesPanel()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, if(), IsArmed(), Perpetuum.Zones.Effects, Detonate(), Arm()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, GetCharacterIDs(), Perpetuum.Accounting.Characters, ToCharacter(), if(), foreach()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, IAccountRepository, Perpetuum.Accounting, GetBySteamId(), GetAccessLevel(), Get()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, SendAllPresetsToCharacter(), HandleRequest(), using(), Perpetuum.RequestHandlers.FittingPreset, FittingPresetDelete

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS, if(), PBSSetStandingLimit

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, if(), Perpetuum.RequestHandlers.AdminTools, AccountBan(), HandleRequest(), PerpetuumException()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, CreateCollector(), IsVisible(), InsertAveragePrice(), Perpetuum.Services.MarketEngine, GetAveragePriceByMarket(), GetBaseEid()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, SignInSteam(), Perpetuum.RequestHandlers, PerpetuumException(), if(), LoadAccount()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, Perpetuum.RequestHandlers, ProximityProbeRegisterSet(), using(), if(), HandleRequest()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, BuildCommand(), CorporationTransactionLogger, Perpetuum.Groups.Corporations, values(), if()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, AddInvite(), GetInvites(), RemoveInvite(), Perpetuum.Groups.Gangs, IGangInviteService

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, PlaceOneType(), SendDrawFunctionFinished(), GenerateRandomPointsOnly(), foreach()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, if(), BodyPullThreatHelper(), Visit(), ProcessNpcThreats(), Perpetuum.Zones.NpcSystem.AI

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, using(), ProximityProbeRemove, Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, ZoneDrawAllDecors, Perpetuum.RequestHandlers.Zone, foreach(), catch(), HandleRequest()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick(), AddTemplateRelationRowWindow()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), NewTemplateWindow(), OnCreateClick()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow(), OnConfirmClick(), OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, EnergyStateFactory(), ActiveEnergyState(), WarmUpEnergyState(), PBSArmorRepairerNode(), if(), foreach()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, if(), AcceptVisitor(), ModifyCycleTime(), IntrusionScannerAmmo(), Perpetuum.Zones.Scanning.Ammos

### Community 881 - "Entity (Community 881)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, HandleRequest(), foreach(), TryGetRobotFromZone(), using(), switch(), Perpetuum.RequestHandlers

### Community 880 - "Entity (Community 880)"
Cohesion: 0.29
Nodes (7): Trade.cs, SetOffer(), GetItems(), TransferItems(), Perpetuum.Services.Trading, SendFinishCommand(), Factory()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostRefinery, OutpostMill, OutpostPrototyper, Perpetuum.Services.ProductionEngine, OutpostResearchLab, OutpostRepair

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, PerpetuumException(), if(), ItemShopList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, PerpetuumException(), HandleRequest(), AccountUnban(), Perpetuum.RequestHandlers.AdminTools, if()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, NotImplementedException(), InsertMember(), PerpetuumException(), if(), foreach(), GangRepository()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, using(), Perpetuum.RequestHandlers.Extensions, ExtensionBuyEpBoost(), if(), HandleRequest()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneSetReinforceCounter, using()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, using(), Perpetuum.RequestHandlers.Missions, if(), HandleRequest(), MissionStart()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.29
Nodes (7): LandMine.cs, OnDead(), UpdateVisibility(), GetThis(), CheckDeploymentAndThrow(), IsDetected(), if()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, InsuraceFacility(), if(), foreach(), GetInsurancePrice(), return(), InsuranceBuy()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, using(), SendMailStatusAsync(), OnFirst(), BuildStatusMessage(), if(), ExpiringPBSDockingBase()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, HasActivePresence(), GetActivePresence(), GetAllActivePresences(), Perpetuum.Zones.NpcSystem.Reinforcements, ToString(), if()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, CalculateCorePerTick(), AddProperty(), StealthModule(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, GetProperties(), CreateEffect(), Perpetuum.Modules.EffectModules, ShieldHardenerModule(), UpdateAllProperties()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, ContainsKey(), Contains(), TryGetValue(), Clear(), Perpetuum.Collections, CopyTo()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationSetMembersNeutral(), foreach()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, Perpetuum.RequestHandlers.TransportAssignments, TakeTransportAssignment(), HandleRequest(), using(), TransportAssignmentTake

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Create(), AnonymousDisposable(), Dispose(), if(), Perpetuum.Threading

### Community 944 - "Entity (Community 944)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackersRepository, SapAttackers(), Perpetuum.Zones.NpcSystem.SapAttackers, CreateFromRecord(), CreateSapAttackersSpawn()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, Perpetuum.AdminTool.Common, EnumIntConverter, ConvertBack(), Convert(), if()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, ToHunterRetreatAI(), ToHunterSelfDestructAI(), Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), ToHunterPatrolAI()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers, if()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, The_insurance_prices_query_runs_and_returns_the_expected_columns(), The_insurance_prices_columns_have_the_types_the_code_reads_them_as(), InsuranceQueryTests, The_insurance_price_recalculation_procedure_exists(), Perpetuum.Tests.Integration.Data

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, if(), Perpetuum.Zones.Effects, OnTick(), InvulnerableEffect, OnRemoved()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using(), HandleRequest(), AddSafeSpawnPoint(), NpcAddSafeSpawnPoint

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Perpetuum.Items, Visit(), Repair(), ItemRepairer, foreach()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, GetArtifactInfo(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), IArtifactReader, GetArtifactLoots()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, CoreFromEnergyWell(), ToDictionary(), GetDebugInfo(), Perpetuum.Zones.PBS.Reactors, PBSActiveObjectAction(), FeedWithItems()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, GetUnlockedNodes(), AddInfoToDictionary(), ITechTreeService, NodeUnlocked(), Perpetuum.Services.TechTree

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, SetCorePerTick(), Perpetuum.Zones.Effects, if(), OnTick(), CoTEffect

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, Perpetuum.Zones, GetEnumDictionary(), foreach(), DistanceConstants, if()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, using(), if(), Perpetuum.RequestHandlers, HandleRequest(), PollAnswer

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, OnApplyingEffect(), CanApplyEffect(), AcceptVisitor(), Perpetuum.Modules.EffectModules, SetupEffect(), OnError()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, LoadFlocks(), _flockConfigurationBuilderFactory(), for(), Perpetuum.Zones.NpcSystem.Presences, CreateFlockConfigurationBuilder(), DirectPresence()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, Factory(), FromDictionary(), action(), Perpetuum.Zones.NpcSystem.Flocks, SetHomeRange(), WithIDGenerator()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, SettingsLoader(), Perpetuum.Common, if(), LoadSettingsFromFile(), foreach()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveEnablerExtension(), HasDuplicatePointTypes(), RemoveResearchCost(), foreach(), if(), RemoveTechTreeRow()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, foreach(), CorporationDocumentOpen, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, ForceDock, ForceDockAdmin(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, if(), Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetDefinitionAveragePrice(), PerpetuumException()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma, if(), for(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, DoTerraform(), Perpetuum.Zones.Terrains.Terraforming, AcceptVisitor(), Prepare(), TerrainDegradeOperation()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, Perpetuum.Services.Sparks.Teleports, GetAllByDockingBase(), GetAllByCharacter(), ISparkTeleportRepository, GetCommon()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, action(), Perpetuum, if(), using(), for()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, if(), LayerFileIO(), CreateTerrainDataFilename(), foreach(), for(), while()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, NpcBossInfoBuilder(), if(), CreateBossInfoFromDB(), GetBossInfoByFlockID(), Perpetuum.Zones.NpcSystem

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSRenameNode, using(), if(), HandleRequest()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, GetNpcLootInfos(), ILootService, Perpetuum.Services.Looting, GetIntrusionLootInfos(), GetFlockLootInfos()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, CreateUnit(), DockingBaseHelper(), if(), return(), GetAllPublicDockingBases(), UnitHelper()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, while(), VisitOreLayer(), VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, CompareTo(), VisitLiquidLayer()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, GetKioskInfo(), Kiosk(), if(), AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 943 - "Entity (Community 943)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, CategoryFlagsMask(), PopulateModulePicks(), OnModuleDefinitionChanged(), while(), RobotTemplateSlotViewModel(), Perpetuum.AdminTool.ViewModels

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, Perpetuum.EntityFramework, Position(), ToGenxyString(), return(), EntityDefaultOptions()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, LineOfSight(), GetAltitude(), Perpetuum.Zones, LOSResult, CylinderIntersection(), for()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, GetMyKillReports, HandleRequest(), return(), switch(), Perpetuum.RequestHandlers

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, IsBetween(), Perpetuum, FromDelta(), return(), ToString(), GetHashCode()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, Perpetuum.Zones.Terrains.Terraforming.Operations, if(), LevelTerraformingOperation(), AcceptVisitor(), ProduceDirection()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.52
Nodes (7): NpcScannerAmmo.cs, NpcScannerAmmo.cs, GetScanRange(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, if(), NpcScannerAmmo()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, UpdatePlayerScores(), CheckInactivePlayers(), if(), CheckPlayersInRange(), PassiveHackingSAP(), foreach()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, UpdateChannel(), LeaveChannel(), foreach(), ChannelManager(), DiscordIntegrationMessage(), if()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, using(), if(), SparkTeleportDelete(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, UnlockSpark(), CreateSparksListMessage(), CreateUnlockedSparkFromRecord(), if(), SetSparkState(), SparkHelper()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, if(), CorporationInviteReply(), HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Update(), IZoneUnitRepository, Insert(), Perpetuum.Zones.ZoneEntityRepositories, Delete()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, Perpetuum.Common.Loggers, Log(), PerpetuumException(), BuildCommand(), if()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, foreach(), AddMany(), AddWithStack(), if(), Perpetuum.Services.Looting

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithPosition(), WithDuration(), WithTargetPosition(), if(), WithSourcePosition(), BeamBuilder()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, ProductionLineSetRounds(), HandleRequest(), Perpetuum.RequestHandlers.Production, if(), using()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, UpdateHostile(), Update(), ToRetreatCombatDroneAI(), Exit()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, HandleRequest(), PBSSetTerritoryVisibility, if(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, AcceptVisitor(), Perpetuum.Modules, ModifyValueByReactorRadiation(), OnAction(), OnError(), AddProperty()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, SampleEnvironment(), Perpetuum.Zones.Environments, ListEnvironmentDescriptions(), CollectEnvironmentFromPosition(), IEnvironmentHandler

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateRequestHandler(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateList()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, if(), Perpetuum.RequestHandlers.Zone, ZoneSetLayerWithBitMap(), using(), HandleRequest()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, ArmorHardenerModule, SetupEffect(), AcceptVisitor(), Perpetuum.Modules.EffectModules, if()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, CommandDelegate(), IsAdminCommand(), Perpetuum.Services.Channels.ChatCommands, IsAdmin(), TryParseAdminCommand(), commandMethod()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, SetAlive(), PopRelic(), SetLoots(), using(), if(), incrementLifeSpan()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): SessionDiagnostics.cs, SessionDiagnostics.cs, DescribeCensus(), DescribeStaleLogin(), Seconds(), DescribeClosing(), Perpetuum.Services.Sessions

### Community 938 - "Entity (Community 938)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, Update(), Perpetuum.Services.Daytime, Subscribe(), GetCurrentDayTime(), if(), OnSubscribe()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, using(), if(), ZoneForceDeconstruct, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, SendSafeSpawnPoints(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), NpcDeleteSafeSpawnPoint

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ValidateStep1(), ActivityTypeOption(), OnPropertyChanged(), ScoringModeOption(), if(), foreach()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, ReloadRegistration(), CharactersRegisterHelper(), GetMaxRegisteredCount(), GetRegisteredCharacters(), Perpetuum.Zones.PBS

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Insert(), Get(), GetAll(), CharacterFittingPresetRepository(), Perpetuum.Robots.Fitting

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, Perpetuum.Zones.Effects.ZoneEffects, OnEnterZone(), RemoveEffect(), IZoneEffectHandler, AddEffect()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, Perpetuum.Services.MarketEngine, ProfitingOwnerSelector, GetProfitingOwner(), if(), Visit()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.29
Nodes (7): Zone.cs, UpdateUnits(), UpdatePlayerPresence(), foreach(), if(), MeasureUpdate(), UpdateSessions()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnSpawned(), OnUpdate(), if(), OnPresenceExpired(), foreach()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, SocialDeleteFriend, if(), HandleRequest(), Perpetuum.RequestHandlers.Socials, using()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, if(), Perpetuum.Groups.Gangs, GangInviteInfo(), Update(), ForceRemove()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, foreach(), if(), GetInvite(), RemoveInvitesByGang(), Perpetuum.Groups.Gangs

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, if(), lock(), NotifyListeners(), PublishMessage(), EventListenerService(), catch()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick(), AddNpcLootRowWindow(), InitializeComponent()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, DeleteAllRegistered(), foreach(), CorporationDocumentConfig(), ToDictionary(), CorporationDocument(), if()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, using(), if(), HandleRequest(), MissionReset(), Perpetuum.RequestHandlers.Missions

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, ArtifactLootItems(), TrainingArtifactLootGenerator(), Perpetuum.Zones.Artifacts.Generators.Loot, if(), GenerateLoot()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder(), Build(), WithStrategy(), CombatPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, if(), RandomFlockSelector(), SelectRandomFlockByPresence(), foreach(), Perpetuum.Zones.NpcSystem.Presences

### Community 855 - "Entity (Community 855)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, if(), DoSpawning(), CheckReinforcements(), DoBeams(), ExpireWave(), OnSpawning()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, UpdateActive(), Perpetuum.Zones.Teleporting, Insert(), GetAll(), ITeleportDescriptionRepository

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, foreach(), Perpetuum.Zones.Teleporting, if(), GetWorldTargets(), TeleportWorldTargetHelper()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, Perpetuum.Services.Relay, GoodiePack, if(), ToDictionary(), for()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, Writes_are_disabled_unless_explicitly_allowed(), The_connection_string_comes_from_perpetuum_ini(), The_database_accepts_a_connection(), EnvironmentDiscoveryTests, Perpetuum.Tests.Integration.Infrastructure

### Community 953 - "Entity (Community 953)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, ArmorRepairModule(), ArmorRepairerBaseModule(), AcceptVisitor(), AddProperty(), Perpetuum.Modules, UpdateProperty()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, OnLoaded(), InitializeComponent(), Perpetuum.AdminTool.Views, if(), EconomyInsuranceView()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, if(), GetAll(), foreach(), DefaultZoneUnitReader()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, OnUnitsFound(), GetNoticedUnits(), AcceptVisitor(), Perpetuum.Zones.ProximityProbes, ProximityProbe, UpdatePlayerVisibility()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, foreach(), ZoneDrawBlockingByDefinition(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, Perpetuum.Services.TechTree, TechTreeInfoService, GetPrices(), GetGroupInfos(), GetNodes()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, AddProperty(), Perpetuum.Modules.Weapons, FirearmWeaponModule(), CheckAccuracy(), GetDamageBuilder()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, if(), Perpetuum.Items, Activate(), RespecToken, PerpetuumException()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, if(), HandleRequest(), catch(), CharacterCheckNick(), Perpetuum.RequestHandlers.Characters

### Community 982 - "Entity (Community 982)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetSourceTeleport(), SetType(), SetSourceZone(), SetTargetZone(), SetTargetTeleport(), TeleportDescriptionBuilder()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, Perpetuum.RequestHandlers, GetDefinitionConfigDict(), HandleRequest(), GetDefinitionConfigUnits(), return()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, return(), Get(), Perpetuum.Zones, GetNameByZoneId(), ZoneStorage

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, AccountConfirmEmail(), PerpetuumException(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick(), AddKeyWindow(), InitializeComponent()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, KioskInfo, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), PerpetuumException()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, SendMessageToPlayers(), GetPlayer(), GetPlayerOrThrow(), GetCharacters(), Perpetuum.Zones, ToPlayerOrGetOwnerPlayer()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Perpetuum.Groups.Corporations.Applications, GetAllByCharacter(), DeleteFromDb(), Convert(), Converter, InsertToDb()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, GetInvites(), OnGangDisbanded(), RemoveInvite(), foreach(), Perpetuum.Groups.Gangs, Stop()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, DivideTicks(), Average(), Min(), Max(), Divide(), Perpetuum

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, _onNext(), _onCompleted(), AnonymousObserver(), _onError(), Perpetuum.Reactive

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, GetTeleportDescriptions(), AcceptVisitor(), Perpetuum.Zones.Teleporting, ToDictionary(), if()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, OnAction(), if(), ConsumeAmmo(), CoreBoosterModule(), Perpetuum.Modules

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, catch(), PresenceFlocksViewModel(), Perpetuum.AdminTool.ViewModels, foreach(), ReloadAsync()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, if(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCleanBlockingByDefinition()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.29
Nodes (7): Logger.cs, Error(), DebugWarning(), DebugInfo(), Perpetuum.Log, Logger(), Exception()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Stop(), IProcess, Start(), Update(), Perpetuum.Threading.Process

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Remove(), if(), AwardPseudoThreats(), Perpetuum.Zones.NpcSystem.ThreatManaging, Update(), AddOrRefreshExisting()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, Perpetuum.Modules, OnAction(), OnError(), AcceptVisitor(), AddProperty(), ModifyValueByReactorRadiation()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel(), Perpetuum.AdminTool.ViewModels, Refresh(), LoadAsync(), foreach()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), PerpetuumException(), ZoneNpcFlockSet()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, GetCharacterHighScores(), HighScoreService, Perpetuum.Services.HighScores, UpdateHighScore(), where(), GetHighScores()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Initialize(), Perpetuum.Items, Activate(), ServerWideEpBooster, AddProperty()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, ExportScriptViewModel(), if(), Perpetuum.AdminTool.Export, SaveAs(), CopyToClipboard()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, ReadMissionInProgressByRecord(), FindMyStructure(), foreach(), if(), for(), switch()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, Factory(), MiningLogEntry, while(), EnqueueMiningLog(), Perpetuum.Zones, Update()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using(), if(), CorporationHangarSetAccess

### Community 852 - "Entity (Community 852)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Commit(), _onCommit(), Perpetuum.Data, Prepare(), InDoubt(), Rollback()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged(), OnTargetDefinitionIdChanged(), OnSelectedPackageChanged(), OnActivityTypeChanged(), InitializeMaterialLists()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, AddGenerator(), CompositeArtifactGenerator(), foreach(), GenerateArtifacts()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, Perpetuum, PerpetuumException(), if(), Check(), Argument()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, OnAction(), foreach(), if(), NeuralyzerModule(), Perpetuum.Modules

### Community 958 - "Entity (Community 958)"
Cohesion: 0.29
Nodes (7): Scanner.Npc.cs, Position(), Visit(), PerpetuumException(), Perpetuum.Zones.Scanning.Scanners, GetNpcScanPosition(), foreach()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Update(), Insert(), Delete(), Perpetuum.Zones.ZoneEntityRepositories, DefaultZoneUnitRepository()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.29
Nodes (7): Module.cs, ApplyRobotPropertyModifiers(), AddProperty(), Module(), OnUpdateProperty(), if(), foreach()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, GathererModule(), Perpetuum.Modules, CalculateEp(), OnGathererMaterial(), if()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using(), NpcSetSafeSpawnPoint, HandleRequest()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, UpdateAggro(), foreach(), SpreadAggro(), CleanupAllAttackers(), NpcReinforcementSpawner(), if()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Clear(), Remove(), Contains(), Perpetuum.Zones.NpcSystem.ThreatManaging, IThreatManager

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, Perpetuum.ExportedTypes, EntityAttributeFlags(), return(), HasFlag(), SetFlag()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, if(), Perpetuum.Host, OnStateChanged(), HostStateService, catch()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnSeasonCountChanged(), OnItemCountChanged(), OnNameChanged(), OnPropertyChanged(), Perpetuum.AdminTool.Packages

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, if(), IntrusionSetDefenseThreshold, Perpetuum.RequestHandlers.Intrusion, using(), HandleRequest()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, Generate(), Perpetuum.Services.Looting, GetInfos(), foreach(), CompositeLootGenerator()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Clear(), Perpetuum.AdminTool.Editing, AddNewEntityName(), ChangeQueue, Add()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, AccountDelete(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools, if(), PerpetuumException()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, SocialBlockFriend, HandleRequest(), Perpetuum.RequestHandlers.Socials, if(), using()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Save(), Load(), Perpetuum.AdminTool.Settings, if(), AppSettingsStore

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategySelector(), IndustrialPrimaryLockSelectionStrategyBuilder(), Create()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, DeleteArtifact(), InsertArtifact(), ZoneArtifactRepository(), values(), Perpetuum.Zones.Artifacts.Repositories

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, HandleRequest(), catch(), MarketGetInfo, Perpetuum.RequestHandlers.Markets, foreach()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, WriteToSql(), for(), ToDictionary(), Factory(), Init(), Perpetuum.Services.ProductionEngine

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, Perpetuum.IDGenerators, IntIDGenerator(), CreateIntIDGenerator(), CreateLongIDGenerator(), LongIDGenerator()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, CharacterWizardData(), Perpetuum.RequestHandlers.Characters, HandleRequest(), LoadCwData(), CreateCharacterWizardData()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, ToDictionary(), SelectMany(), Perpetuum.Zones.Teleporting, if(), foreach()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow(), OnOkClick(), OnCancelClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), if(), AccountGet(), HandleRequest()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, GetConstructionAmmoLootOnDead(), GetConstructionAmmoLootOnDeconstruct(), ComputeAmountOnDeconstruct(), ComputeAmountOnDead(), Perpetuum.Zones.PBS, GetByTargetDefinition()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, CharacterRename(), if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Characters

### Community 986 - "Entity (Community 986)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), CheckFieldTerminalRange(), CheckCombatState(), CheckActiveModules()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, Execute(), ExecuteHelper(), if(), SetParameter(), foreach(), DbQuery()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, if(), TryCreate(), Factory, Perpetuum, RegisterCreator()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, TryUseStrategy(), CombatPrimaryLockSelectionStrategyBuilder(), Create(), CombatPrimaryLockSelectionStrategySelector()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, OnRiftRemovedFromZone(), Perpetuum.Services.RiftSystem, RiftSpawnPositionFinder(), while(), Update(), if()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, CleanEnvironmentFromLayers(), CleanEnvironmentWithMirrorAndTurns(), foreach(), if(), using(), DrawEnvironmentWithMirrorAndTurns()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.29
Nodes (7): StaleOnlineFlagCensusTests.cs, Two_flags_on_one_account_with_no_session_are_both_counted(), Perpetuum.Tests.Unit, The_census_reports_every_cycle_so_a_quiet_server_is_told_apart_from_a_dead_census(), A_flag_whose_account_has_no_session_is_counted_as_orphaned(), Nothing_is_orphaned_while_every_flag_has_a_session_behind_it(), The_census_takes_a_reading_as_soon_as_it_starts()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, Perpetuum.Items, LoadPrices(), GetAverageWorldPriceByComponents(), Factory(), GetAveragePrice(), GetDefaultPrice()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, if(), Perpetuum.Threading, while(), Update(), fixed()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, Perpetuum.RequestHandlers.Zone, ZoneSetRuntimeZoneEntityName, using(), if(), HandleRequest()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, AddPresence(), GetPresences(), CreatePresence(), Perpetuum.Zones.NpcSystem.Presences, IPresenceManager

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow(), OnCloseClick(), Perpetuum.AdminTool.Views, InitializeComponent(), OnReloadClick()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, if(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneItemShopList

### Community 887 - "Entity (Community 887)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, if(), CalculateBufferOffset(), FillBufferWithCurrentAltitude(), ExecuteTerraforming(), DisplaySlopesFromBuffer(), return()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, _calculator(), HeuristicCalculator(), Perpetuum.PathFinders, Calculate(), Heuristic()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, PerpetuumException(), ItemPacker, if(), foreach(), Pack(), Perpetuum.Items

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, Perpetuum.RequestHandlers.Missions, foreach(), HandleRequest(), MissionFlush(), using()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, EjectCargo(), IsHostile(), Kill(), if(), IndustrialTurret()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, if(), OneTileScannerAmmo, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, while(), using(), new(), AutoMarketRepository(), if()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, PerpetuumException(), LoadItemOrThrow(), LoadItem(), Perpetuum.Items.Helpers, if()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, ZoneUploadScanResult(), using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, HandleRequest(), lock(), TradeRetractOffer(), Perpetuum.RequestHandlers.Trades

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, SetupEffect(), AddProperty(), Perpetuum.Modules.EffectModules, DetectionModule()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, HandleRequest(), StandingList(), Perpetuum.RequestHandlers.Standings, if()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, GiveExtensionPointsService, DoGiveExtensionPointsToAccounts(), WasExtensionPointsCheckToday(), Perpetuum.Services.ExtensionService, Update()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, HandleRequest(), CorporationDocumentDelete, if(), Perpetuum.RequestHandlers.Corporations

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Remove(), ICharacterExtensions, Get(), Perpetuum.Services.ExtensionService

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, Multiply(), Threat(), ToString()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, AddWeight(), GetHashCode(), WriteLog(), PBSConnection(), if()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, SlopeLayer(), UpdateSlope(), UpdateSlopeByArea(), for(), CheckSlope()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, for(), UpdateControlInfoWithinRange(), using(), ProcessCircleHardEdge(), if()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, WarmUpenergyState(), if(), PBSFacilityUpgradeNode(), ActiveEnergyState(), EnergyStateFactory()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, AddToDictionary(), OnSave(), Init(), Perpetuum.Zones.PBS.ProductionNodes, OnConnectionCreated()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, foreach(), CompositeLogger(), Log(), Perpetuum.Log.Loggers

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, TryGetGameTimeMessage(), Perpetuum.Services.EventServices.EventProcessors, GetEffect(), TryGetWeatherMessage(), HandleMessage()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), DiscordIntegrationHandler(), if()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, foreach(), Clear(), DateTimeOffset(), Perpetuum, HandleRemovedCacheItem()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, ToDictionary(), Activate(), GetTeleportDescriptions(), Perpetuum.Zones.Teleporting, AcceptVisitor()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, Visit(), Perpetuum.Zones.Scanning.Scanners, if(), OnMineralScanned()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, Perpetuum.Modules.EffectModules, OnAction(), OnStateChanged(), CanApplyEffect(), AcceptVisitor()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, HandleRequest(), PBSFeedableInfo, Perpetuum.RequestHandlers.Zone.PBS, if()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, Update(), PseudoThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, RefreshThreat()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, SignOut, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, ZoneDecorLock, HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDrawBeam, if()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.33
Nodes (6): Behavior.cs, Create(), AggressiveBehavior(), switch(), Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete(), Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, IArtifactRepository, Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), DeleteArtifact()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, GetContainersWithItems(), Container, Perpetuum.Containers, return(), GetOrThrow()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, return(), ValidateMessage(), TryGetValidPosition(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, PBSActiveObject(), OnUpdate(), PBSActiveObjectAction(), Perpetuum.Zones.PBS, LazyInitCycleTime()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, HandleRequest(), ProximityProbeSetName(), using(), Perpetuum.RequestHandlers

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, HandleRequest(), ChangeModule(), using(), Perpetuum.RequestHandlers

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Perpetuum.Services.Looting, Generate(), NullLootGenerator, GetInfos()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, if(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, DirectionalScannerAmmo

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionTargetProduction(), Visit_RandomMissionTarget(), Visit_MissionStructureTarget(), Visit_MissionTargetRunsOnZone(), Visit_MissionTarget()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, HandleRequest(), CharacterSetAvatar, Perpetuum.RequestHandlers.Characters, if()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, UpdateNews, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, CharacterSettingsGet, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, Perpetuum.RequestHandlers, HandleRequest(), while(), using(), foreach()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, if(), CollectReprocessSession(), ReprocessQuery(), Reprocessor(), RealMaxSlotsPerCharacter()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Perpetuum.Log.Formatters, _formater(), Format(), DelegateLogEventFormatter()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionPrototypeStart()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, OnCharacterLogin(), ISeasonService, Perpetuum.Services.Seasons, RecordActivity()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, TransportAssignmentDeliver, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, using()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterTransferCredit

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, GenerateTerritoryDictionary(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSGetTerritories

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, WriteLog(), ContainerLogger(), if(), foreach(), AddLogEntry()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails, MassMailDelete

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, foreach(), MarketCleanUp(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, MatchesFilter(), AddSetMemberViewModel(), foreach(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, if(), PerpetuumException(), GenxyException(), switch(), CanUse()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetFinishedAndLastMissions(), GetOptionsByRequest(), GenerateConfigMissionOptions(), GenerateRandomMissionOptions()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteSetTopic, using()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, EnableSelfTeleport()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, Perpetuum.RequestHandlers, EpForActivityDailyLog, HandleRequest(), foreach()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, CorporationGetDelegates, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, Perpetuum.Zones.Terrains.Materials, MaterialInfo, ToItem(), ItemInfo()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationPayOut

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ExtensionInfo(), ToString(), ToDictionary(), Perpetuum.Services.ExtensionService

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Init(), Perpetuum.Zones.NpcSystem.Presences, RandomFlockReader, GetByPresence()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, Perpetuum.Items, Init(), GetByDefinition(), DefaultPropertyModifierReader

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, AcceptVisitor(), if(), TileScannerAmmo()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, DamageProcessor(), lock(), if(), ProcessDamage(), OnRequipUnit()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, ToHunterPatrolAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Update(), Enter(), ToHunterRetreatAI()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, using(), HandleRequest(), PBSSetBaseDeconstruct, Perpetuum.RequestHandlers.Zone.PBS

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, using(), RemoveMissionStructure

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Production, ProductionHistory

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, if(), AcceptVisitor(), ArtifactScannerAmmo()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, RemoteControlledUnit, Perpetuum.Zones.RemoteControl, AddProperty(), Initialize()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentUpdateBody

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), BaseSelect

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, Perpetuum.Zones.NpcSystem.AI, Exit(), ToAggressorAI(), Update(), ReturnToHomePosition()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, if(), Perpetuum.RequestHandlers, BaseGetInfo(), HandleRequest()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, using(), MarketTaxChange, Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, ToString(), PresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences, DirectPresenceConfiguration()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, INpcReinforcementsRepository, CreateOreNPCSpawn(), CreateNpcBossAddSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, CollectComponentsFromMission(), SetComponents(), RandomCalibrationProgram(), if(), foreach()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, using(), Perpetuum.RequestHandlers.Production, ProductionMergeResearchKitsMulti(), HandleRequest()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, HandleRequest(), ProductionReprocess(), using(), Perpetuum.RequestHandlers.Production

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Update(), ToEscortCombatDroneAI(), ToRetreatCombatDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), AddReader(), CompositeArtifactReader()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, PopulatePicks(), if(), RebuildSlots(), foreach(), LoadFromGenxy()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, GetLootItemBuilder(), RelicLoot(), RelicLootItems(), RelicLootGenerator(), if()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, LoadAllAsync(), LoadByPresenceAsync(), Perpetuum.AdminTool.Npc, FlockSummary, FlockLoad

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, IRelayStateService, ConfigOnlyAllowAdmins(), SendStateToClient(), Perpetuum.Services.Relay

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): ServerWideEpBonusState.cs, ServerWideEpBonusState.cs, IsActive(), ServerWideEpBonusState(), GetRemaining(), Perpetuum.Services.EventServices

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, PresenceManager(), AddPresence(), if(), CreatePresence(), foreach()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Perpetuum.RequestHandlers, if(), Ping, HandleRequest()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, MassMailOpen, Perpetuum.RequestHandlers.Mails, using(), HandleRequest()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, HandleRequest(), MissionAdminListAll(), foreach(), Perpetuum.RequestHandlers.Missions

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetConnectionWeight

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, VolunteerCEO, Perpetuum.Groups.Corporations, ToString(), ToDictionary()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.33
Nodes (6): HomingAI.cs, FillModuleActivators(), ToHomeAI(), Enter(), Update(), Perpetuum.Zones.NpcSystem.AI

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, catch(), RecalculatePricesAndRenewOrders(), using(), if(), Init()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, INotifyLayerUpdated, Perpetuum.Zones.Terrains, LayerUpdated(), LayerAreaUpdated()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, Perpetuum.Zones.PBS, Update(), PBSObjectSaver(), if()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.33
Nodes (6): FakeAccountRepository.cs, Update(), GetBySteamId(), Insert(), FakeAccountRepository(), Perpetuum.Tests.Fakes.Sessions

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, ZoneSOS(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, ToInactiveAI(), Enter(), InactiveAI(), Perpetuum.Zones.NpcSystem.AI

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, IRoamingPathFinder, FindSpawnPosition(), FindNextRoamingPosition(), Perpetuum.Zones.NpcSystem.Presences.PathFinders

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, using(), HandleRequest(), ForceStanding(), Perpetuum.RequestHandlers.Standings

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, if(), Perpetuum.Zones.Terrains, IsValidPosition(), for()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, IContainerAccessChecker, switch(), Create(), Perpetuum.Containers, CheckDockedState()

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, TechTreeGetLogs, if(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, RobotSetup(), if(), foreach(), Perpetuum.Robots

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), ZoneItemShopBuy

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, IUpdateableLayer, Perpetuum.Zones.Terrains, CopyFromStreamToArea(), CopyAreaToByteArray()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, if(), GangInfo(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, if(), Perpetuum.Services.EventServices.EventProcessors, AffectOutpostStability(), HandleMessage()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, RefreshAsync(), AutoMarketStatisticsViewModel(), Perpetuum.AdminTool.ViewModels, CanRefresh(), Translate()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, CompareTo(), Perpetuum.Zones.NpcSystem.AI, GetHashCode(), Node()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, LongToForegroundConverter, ConvertBack(), Convert(), Perpetuum.AdminTool.Common

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToDictionary(), Perpetuum.Zones.Artifacts, Artifact(), ToString()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, for(), Perpetuum.AdminTool.NewItem, LoadAsync(), LoadCloneExtendedAsync(), IN()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, Perpetuum.Modules, SetupEffect(), GangModule(), AddProperty()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, foreach(), SaveToDb(), PBSEnergyWell(), return(), if()

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationVoteStart, HandleRequest()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, IZoneManager, TryGetPlayer(), ZoneManager, GetPlayer(), Perpetuum.Zones

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty(), Perpetuum.Zones.Locking.UnitProperties, if(), CalculateValue()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, Update(), ToEscortIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI(), Enter(), ToEscortIndustrialDroneAI()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), GetZoneInfo(), GetZoneConfigDictionary()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.33
Nodes (6): StackTo.cs, Perpetuum.RequestHandlers, StackTo, foreach(), catch(), HandleRequest()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationTransfer

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, OnPropertyChanged(), TryAdd(), if(), foreach(), catch()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, LoadAutoMarketRowsAsync(), while(), var(), LoadCategoryRowsAsync(), Perpetuum.AdminTool.Economy

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, PriceCalculator(), foreach(), ItemPriceHelper(), if(), Visit()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Convert(), _converter(), Perpetuum.Converters, DelegateConverter()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, Perpetuum.Zones.Effects.ZoneEffects, GetStaticZoneEffects(), catch(), CreateZoneEffectFromRecord()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, HandleRequest(), ExtensionReset, using(), Perpetuum.RequestHandlers.Extensions

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, ToAggressorAI(), if(), Perpetuum.Zones.NpcSystem.AI, SentryTurretIdleAI()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, GetValueByPlantType(), switch(), ApplyEffectModifiers()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, if(), Destination(), GetById(), CustomRiftConfig(), CustomRiftConfigReader()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, TrackedMail, Perpetuum.Services.Mail, if(), toDictionary()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, MassMail, ToSimpleDictionary(), Perpetuum.Services.Mail, ToDetailedDictionary()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ProductionDecalibration(), ProductionComponent(), Init(), Perpetuum.Services.ProductionEngine, ItemResearchLevelFilter()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, foreach(), Perpetuum, IsNullOrEmpty(), if()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionCPRGForge(), using()

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, CheckConsistency(), PlantRule(), return(), ToString(), GetBlockingHeight()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using(), MissionStartFromZone()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): PlantRuleTests.cs, PlantRuleTests.cs, PlantRule_Devrinol_ConcreteLayer_Has50kEffectiveHealth(), PlantRule_Health_ClampedToByteRange(), PlantRuleTests, Perpetuum.Tests.Unit

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, HandleRequest(), if(), CorporationBulletinModerate(), Perpetuum.RequestHandlers.Corporations

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Start(), Perpetuum.Threading.Process, Stop(), catch(), if()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, TransactionLogEvent, TransactionLogEventBuilder(), Perpetuum.Common.Loggers.Transaction, Builder()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, Perpetuum.Zones.Training, TrainingKillSwitch, UseItem(), if()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, if(), WallHealerDeployer(), InitMedicine(), DecreaseMedicineAmount(), return()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus, using(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, foreach(), CalculateValue(), AddEffectModifier(), Perpetuum.Modules.ModuleProperties, IsRelated()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionEnabler(), foreach()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, WeatherMonitor(), WeatherEventListener(), Perpetuum.Services.Weather, _onNext()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, Perpetuum.RequestHandlers.Missions, MissionGetOptions(), if(), HandleRequest()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI, TurretAI(), ToActiveAI(), Update()

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Start(), Update(), NullMovement, Perpetuum.Zones.Movements

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, Perpetuum.Zones.Artifacts, ArtifactLoot(), IArtifactLoot, GetLootItemBuilder()

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, using(), MailMoveToFolder, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, ProductionInsuranceDelete(), Perpetuum.RequestHandlers.Production, HandleRequest(), if()

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, PBSSetEffect, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, Perpetuum.RequestHandlers.Mails, using(), MassMailSend, HandleRequest()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationVoteDelete, using()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, CheckResult(), GetRandomPos(), FindClosestWalkable(), Find(), Perpetuum.Zones.Finders.PositionFinders

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetReinforceOffset

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSNodeInfo, if()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, CorporationHangarLogClear, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactReader, GetArtifacts(), Artifact()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, Perpetuum.Host.Requests, RequestHandlerProfiler(), IRequestHandler, HandleRequest()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, CorporationHangarSetName, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository, Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact(), InsertArtifact()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, if(), AreaBombDeployer(), CanDeploy(), Perpetuum.Deployers

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Initialize(), Perpetuum.Zones.NpcSystem, NpcEgg, OnSummonSuccess()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, if(), GetTargetsByPosition(), FieldReactorStabilizerEffectGenerator(), AddProperty(), ApplyFieldEffect()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, GetMarketState(), MarketStateRequestHandler(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, WithinRangeOfNPCBase(), InitStateMachine(), GrowingNPCBasePresence()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, HandleRequest(), Perpetuum.RequestHandlers, MineralScanResultCreateItem, using()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, AccountCreate(), if(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.33
Nodes (6): PathFindService.cs, while(), catch(), PathFindService(), if(), lock()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, GangInviteService(), Update(), if(), Start(), AddInvite()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, IsPassable(), while(), Perpetuum.Zones.Terrains, Build(), Generate()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailDeleteFolder, using()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, Perpetuum.RequestHandlers, using(), StackSelection, HandleRequest()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationForceInfo, HandleRequest()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, if(), GenerateArtifacts(), MissionArtifactGenerator(), Perpetuum.Zones.Artifacts.Generators

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, UpdateBlob(), IBlobHandler, Perpetuum.Zones.Blobs, ApplyBlobPenalty()

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, NpcLootRepository(), Perpetuum.AdminTool.Loot, while(), LoadAllAsync()

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, ExtensionCategoryList(), LoadExtensionCategories(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, YellowPagesSubmit(), HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter(), ToGatheringIndustrialDroneAI(), ToRetreatIndustrialDroneAI()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, Perpetuum.Services.Social, GetCharacterSocial(), if(), SocialService

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, GetValue(), IAltitudeLayer, return(), Perpetuum.Zones.Terrains, GetAltitude()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, if(), RelicsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, Visit(), SelectSpawnPosition(), UndockSpawnPositionSelector, Perpetuum.Units.DockingBases

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, ZoneExtensions, foreach(), FindContainerOrThrow(), FindContainer(), Perpetuum.Zones

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, TryGetPropertyModifier(), IPropertyModifierCollection, Perpetuum.Items, GetPropertyModifier()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, Update(), FiniteStateMachine, ChangeState(), Perpetuum.StateMachines

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, PlayerMoveCheckQueue(), if(), PlayerMoveChecker(), Dispose(), catch()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, OnBuild(), Perpetuum.Items.Templates, CreateFromDictionary(), OnValidate(), ToDictionary()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, GenerateDeliveryHelpers(), PerpetuumException(), DeliverSingleMission(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, DeliverMissionByRequest()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, ApplyMiningAmountModifier(), AddProperty(), Perpetuum.Modules, TryGetMiningAmmoModifier(), CalculateValue()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, if(), DoExtractMinerals(), foreach(), CheckEnablerEffect(), DrillerModule()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, GetGroupInfos(), GetNodes(), Perpetuum.Services.TechTree, ITechTreeInfoService

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, if(), foreach()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, catch(), using(), Perpetuum.Services.ProductionEngine.Facilities, OnPBSStopFacility(), OnPBSStartFacility()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, CommandArgs(), AdminCommandData, Perpetuum.Services.Channels.ChatCommands, Create()

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, CharacterSetNote, HandleRequest(), if(), Perpetuum.RequestHandlers.Characters

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, Perpetuum.Services.ItemShop, RemoveFromContainer(), ToDictionary(), CheckGlobalLimit(), CreateTargetItem()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, HandleRequest(), ProductionRefine(), Perpetuum.RequestHandlers.Production, using()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, ToRetreatCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), ToEscortCombatDroneAI(), Update()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, ItemUnpacker, Unpack(), Perpetuum.Items, Visit()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, if(), ZoneClearWalls, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, HandleRequest(), ExtensionFreeAllLockedEpByCommand(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, EffectPacketBuilder(), Build(), Perpetuum.Zones.Effects, if()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Perpetuum.Services.Relay, if(), Update(), ServerInfoService()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, RedeemableItemActivate()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, ToDictionary(), Validate(), Perpetuum.Items.Templates, Create(), Build()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, MailOpen, Perpetuum.RequestHandlers.Mails, HandleRequest(), using()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, PrintDebug(), if(), IsInAssignment(), foreach(), GetLootItems()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadThresholdsAsync(), LoadMembersAsync(), LoadAllSetsAsync(), LoadAggregateFieldsAsync(), Perpetuum.AdminTool.EquipmentSets

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, builder(), Build(), Perpetuum.Builders, AnonymousBuilder()

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences, GetAll(), Get(), IPresenceConfigurationReader

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, SendReimburseInfo()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, Perpetuum.RequestHandlers, SendReimburseInfo(), HandleRequest(), PBSGetReimburseInfo

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, HandleRequest(), MissionAdminTake(), Perpetuum.RequestHandlers.Missions, using()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, using(), MissionAbort()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, Perpetuum.Items, Activate(), CalibrationProgramCapsule(), CalibrationCapsuleRecord()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, using(), Perpetuum.RequestHandlers, AddNews, HandleRequest()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, AdminCommandRouter(), ParseAdminCommand(), if(), WriteLogToDb(), TryInvokeCommand()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository(), Get(), Perpetuum.Robots.Fitting, GetAll()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, RiftManager(), PvpRiftSpawnPositionFinder(), PveRiftSpawnPositionFinder(), SpawnRift(), FindSpawnPosition()

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository(), Perpetuum.AdminTool.Templates, while(), LoadAllAsync()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Build(), WreckBeamBuilder(), GetWreckBeamType(), Perpetuum.Units

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, Contains(), LazyLookup(), Perpetuum.Collections, GetEnumerator()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, TrashItems, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, Perpetuum.Services.Sparks, ToDictionary(), UnlockedSpark(), if()

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, using(), ZoneSampleDecorEnvironment, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, CheckAllowedTypesForAddAndThrowIfFailed(), HasAccess(), if(), foreach(), return()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, ToString(), ToDictionary(), StabilityBonusThreshold(), Perpetuum.Zones.Intrusion

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, Install(), if(), Perpetuum.Tests.Infrastructure, lock()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetMessage(), Perpetuum.Services.EventServices.EventMessages, NpcMessage(), GetPlayerKiller()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, Perpetuum.RequestHandlers.Zone, ZoneNpcFlockDelete(), using(), HandleRequest()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, if(), WriteHexInteger(), for(), GenxyWriter(), WriteChar()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetAllRaceExtensions(), GetCharacterDefaultExtensions(), GetEnablerExtensions(), if(), ExtensionReader()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnCreateBuybackOrdersChanged(), OnAmountChanged(), Perpetuum.AdminTool.AutoMarket, OnCreateSellOrdersChanged()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, using(), CorporationHangarFolderSectionCreate(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), using(), RobotTemplateBuild()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarLogSet, HandleRequest(), using()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, Perpetuum.Zones.Teleporting.Strategies, ITeleportStrategyFactories, ITeleportStrategy, DoTeleport()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, MarketAveragePriceEntry(), if(), Perpetuum.Services.MarketEngine, LoadAveragePrice()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, Perpetuum.Data, while(), return(), ToEnumerable()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Perpetuum.Units, UnitPropertiesUpdatePacketBuilder(), foreach(), Build()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, HandleRequest(), Perpetuum.RequestHandlers, ItemCountOnZone(), if()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, RequestInfiniteBox, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, SelectActiveRobot(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, Perpetuum.RequestHandlers.Production, using(), ProductionScaleComponentsAmount(), HandleRequest()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, HandleRequest(), ProductionLineCalibrate(), using(), Perpetuum.RequestHandlers.Production

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, GetAll(), Perpetuum.Items.Templates, CachedRobotTemplateReader(), Init()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, GetThis(), CreateInfoDictionaryForProximityProbe(), if(), GetVisibleUnits(), UpdateVisibility()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, Perpetuum.RequestHandlers.Extensions, using(), ExtensionTest(), HandleRequest()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, SendStandingToDefaultAlliances(), GetStandingForDefaultCorporations(), GetStanding(), Perpetuum.Services.Standing, GetStandingForDefaultAlliances()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingRewardRepository(), Perpetuum.Zones.Training.Reward, TrainingReward(), GetAllRewards()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, using(), HandleRequest(), EquipAmmo(), Perpetuum.RequestHandlers

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, Create(), ItemPropertyModifier(), if(), switch(), Modify()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, IsPassed(), Perpetuum.Timers, GlobalTimer(), if()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, Query(), foreach(), while(), for(), Perpetuum.Collections.Spatial

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, GetMaterialInfo(), LoadMaterials(), MaterialHelper(), Perpetuum.Zones.Terrains.Materials

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), HandleRequest(), NpcListSafeSpawnPoint

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, foreach(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneRemoveByDefinition

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, Perpetuum.Zones.Training.Reward, TrainingRewardBuilder(), Build(), if()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, DelegateLogger(), Perpetuum.Log.Loggers, Log(), _logger()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone, ZoneMakeGotoXY()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, OnAction(), using(), ConsumeAmmo(), Perpetuum.Modules.Terraforming, CreateBeam()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, LoadAggregateInfos(), Perpetuum.RequestHandlers, HandleRequest(), GetAggregateFields()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, Perpetuum.RequestHandlers.Production, ProductionInProgressHandler(), HandleRequest(), if()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionSiteInfo, if()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion, IntrusionSAPSubmitItem

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, Perpetuum.RequestHandlers.Zone, Dock, HandleRequest(), using()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, HandleRequest(), using(), MissionSpotPlace, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, if(), HandleRequest(), GetRifts, Perpetuum.RequestHandlers.Zone

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationCreate()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, Perpetuum.RequestHandlers.Characters, foreach(), CharacterNickHistory, HandleRequest()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, SetCredit(), Perpetuum.Accounting.Characters, GetCredit(), ICharacterCreditService

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, GetAllBySparkID(), foreach(), Perpetuum.Services.Sparks, SparkExtensionsReader

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSampleEnvironment, using()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Grid, CalculateGridSize(), Perpetuum.Collections.Spatial, Size()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, Perpetuum.RequestHandlers, RobotEmpty, HandleRequest(), using()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, Info_is_recorded(), Exception_is_recorded_as_an_exception_event(), RecordingLoggerTests(), Perpetuum.Tests.Unit

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, HandleRequest(), ZoneClearLayer, switch(), Perpetuum.RequestHandlers.Zone

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), PickRandom(), IsGroundTypeFilled(), ZoneFillGroundTypeRandom

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, Perpetuum.Modules, OnError(), AcceptVisitor(), AddProperty(), OnAction()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, GetCenter(), Point(), Perpetuum, Ground(), GetRandomPosition()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, using(), Perpetuum.RequestHandlers.Mails, MailDelete, HandleRequest()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Scanner(), OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners, Factory()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, if(), DecorHandler(), catch(), SetDecor(), return()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, if(), GetNews, Perpetuum.RequestHandlers, HandleRequest()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, if(), CanDeploy(), CreateDeployableItem(), PerpetuumException(), Perpetuum.Deployers

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, ZoneCopyGroundType(), for(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, if(), HandleRequest(), CharacterSearch, Perpetuum.RequestHandlers.Characters

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnUpdated(), for(), OnUpdating(), Layer(), OnAreaUpdated()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Delete(), if(), Perpetuum.Robots.Fitting, Update(), Insert()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.33
Nodes (6): Channel.cs, SendToAll(), GetMember(), if(), Channel(), SendToOne()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, if(), foreach(), AlarmSwitch(), OnPeriodOver(), RegisteredPlayer()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, return(), Perpetuum, FromLength(), GetHashCode(), ToString()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, ProductionUnrepairItem, Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, InterzoneRoamingPresence(), InterzonePresence(), if(), OnFlockRemoved(), OnPresenceExpired()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionLineDelete()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, using(), HandleRequest(), MissionSpotUpdate, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, ApplyFieldEffect(), FieldEccmEffectGenerator(), AddProperty(), GetTargetsByPosition(), if()

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, HandleRequest(), CorporationDocumentCreate, Perpetuum.RequestHandlers.Corporations, if()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using(), CorporationDocumentTransfer

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, WithDefinition(), With(), Build(), FlockConfigurationBuilder(), SetID()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, EPBonusEventService(), RestoreFromDatabase(), PublishCommittedState(), if(), lock()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, FriendInfo(), ToString(), Perpetuum.Services.Social, ToDictionary()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Clear(), IBeamService, Add(), Perpetuum.Zones.Beams

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, SetCredit(), Perpetuum.Accounting.Characters, GetCredit(), CharacterCreditService

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, ExportScriptWindow(), OnCloseClick(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, MissionResolveTest(), if(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationRename(), HandleRequest()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Markets, MarketInsertStats

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, if(), MailUsedFolders, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, Perpetuum.Zones.Beams, GetBeamByDefinition(), if(), GetBeamDelay()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, EntityFactory(), if(), Create(), Perpetuum.EntityFramework

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, for(), return(), ToEnumerable(), if(), GetNames()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.33
Nodes (6): Observer.cs, OnError(), Perpetuum.Reactive, Dispose(), Subscribe(), Observer

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, DestructionSAP(), if(), OnDead(), GetWinnerCorporationEid(), AppendTopScoresToPacket()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, Activate(), AcceptVisitor(), Perpetuum.Zones.Teleporting, ToDictionary(), GetTeleportDescriptions()

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionResearch()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionSpawnCPRG, using()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), SetRobotTint

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, ConvertBack(), InverseBoolConverter, Perpetuum.AdminTool.Common, Convert()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentCancel, using()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, if(), catch(), Perpetuum, LogExceptions()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, ArtifactRefresher, Update(), Perpetuum.Services, DoRefresh()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.33
Nodes (6): SessionID.cs, if(), int(), GetHashCode(), ToString(), Perpetuum.Services.Sessions

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), FittingPresetList

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, Perpetuum.RequestHandlers.Production, ProductionRepair(), using(), HandleRequest()

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Tag(), Perpetuum.Units, ITaggable, GetTagger()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, if(), AcceptVisitor(), Perpetuum.Containers, LimitedBoxContainer

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.33
Nodes (6): ServerWideEpBonusRepository.cs, GetForUpdate(), ServerWideEpBonusState(), Get(), Perpetuum.Services.EventServices, Save()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, Perpetuum.Zones.Terrains, ITerrain, GetMaterialLayer(), GetLayerByType()

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), PollGet

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, CachedTechTreeInfoService(), Perpetuum.Services.TechTree, GetGroupInfos(), GetNodes()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, Factory(), HandleCorporationCommand(), GetOrAddCorporation(), switch(), Perpetuum.Groups.Corporations

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, GoodiePackRedeem(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, BuildConnectionString(), ConnectionSettings, Perpetuum.AdminTool.Settings, if()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, DefinitionConfig(), if(), Perpetuum.EntityFramework, ToDictionary()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, ZoneHealAllWalls, if(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationMyStandings(), HandleRequest()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, ItemScannerModule(), Perpetuum.Zones.Scanning.Modules, HandleOffensivePVPCheck(), BuildScanResultPacket(), ScanItems()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.33
Nodes (6): LoggersModule.cs, LoggersModule, LoggerCache(), ChannelLogger(), Load(), Perpetuum.Bootstrapper.Modules

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, RobotTemplatesModule, Perpetuum.Bootstrapper.Modules, CachedRobotTemplateReader(), Load()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Build(), Perpetuum.Players, Packet(), ErrorPacketBuilder()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, GetExtensionHistory(), ExtensionHistory()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, TransferData(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, CorporationDeleteApplication, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, Perpetuum.RequestHandlers.Channels, using(), ChannelCreate(), HandleRequest()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, PBSFeedItemsHander, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), using()

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, ChannelLeave(), HandleRequest(), Perpetuum.RequestHandlers.Channels, if()

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Perpetuum.Zones.Gates, Deploy(), CheckBlockingAndThrow(), GateDeployer()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, Log(), Perpetuum.Tests.Fakes, Clear(), lock()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, return(), Create(), Perpetuum.Containers.SystemContainers, DefaultSystemContainer

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.33
Nodes (6): Wallet.cs, ToString(), OnCommited(), Perpetuum.Wallets, GetBalance(), Wallet()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, catch(), foreach(), if(), StopProcess(), ProcessManager()

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, Visit(), Perpetuum.RequestHandlers.Zone, if(), UseItemVisitor()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, Account, ForceConfirmEmail(), ToDictionary(), Perpetuum.Accounting

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, return(), Perpetuum.Services.RiftSystem.StrongholdRifts, if(), foreach(), Update()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterIsOnline()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, RedeemableItemList(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, using(), RequestStarterRobot, Perpetuum.RequestHandlers, HandleRequest()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, foreach(), CanRefresh(), ApplyFilter(), if(), OnOrderTypeFilterChanged()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, ZoneKillNPlants, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, GetRandomPos(), RandomWalkableOnCircle(), Perpetuum.Zones.Finders.PositionFinders, CheckResult()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, if(), CharacterTransactionLogger, BuildCommand(), Perpetuum.Accounting.Characters

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, if(), HandleRequest(), CorporationBulletinEntryDelete(), Perpetuum.RequestHandlers.Corporations

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, HandleRequest(), TransportAssignmentGiveUp, using(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers, CheckCombatState(), CheckPvpState(), CheckContainerType()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, foreach(), CharacterList(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralLayerVisitor, VisitLiquidLayer(), LayerVisitor, VisitGravelLayer()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionMySitesLog, if()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, GetStrongholdTargets(), StrongholdTeleportTargetHelper(), Perpetuum.Zones.Teleporting, foreach()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Open(), Gift(), LootInfo(), Perpetuum.Items

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, Perpetuum.Items, ToString(), GetHashCode(), randomQuantity(), ToDictionary()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, GetDynamicTemplateDefinition(), CheckTargetForForgeAndThrowIfFailed(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb(), IsDefinitionDynamic()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, HandleRequest(), ProductionCancel(), using(), Perpetuum.RequestHandlers.Production

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, Perpetuum.RequestHandlers, HandleRequest(), GiftOpen(), using()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateList(), SendRobotTemplateList()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, CreateFromRecord(), PerpetuumException(), SparkTeleportRepository(), if(), NotImplementedException()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarListAll(), foreach(), HandleRequest()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, Perpetuum.RequestHandlers.Gangs, using(), HandleRequest(), GangCreate()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, using(), HandleRequest(), CorporationSetColor, Perpetuum.RequestHandlers.Corporations

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, Update(), Perpetuum.Groups.Corporations, VolunteerCEOProcessor(), foreach()

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, if(), Perpetuum.AdminTool, OnStartup(), Shutdown()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, using(), ExtensionFreeLockedEp(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, using(), PBSBreakConnection, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentRetrieve

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, Perpetuum.RequestHandlers.TransportAssignments, using(), HandleRequest(), TransportAssignmentSubmit

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, JumpAnywhere(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, HandleRequest(), ProximityProbeList(), Perpetuum.RequestHandlers

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, ToString(), Perpetuum.Services.EventServices.EventMessages, SpawnPortalMessage()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSpawnComponents()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionServerInfo()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Build(), Robot, Perpetuum.Robots, GetOrThrow()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, Build(), TerrainLockParametersPacketBuilder(), Perpetuum.Zones.Locking.Locks

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, CharacterSetBlockTrades, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, Perpetuum.RequestHandlers.Characters, CharacterSettingsSet, HandleRequest()

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, Perpetuum.RequestHandlers.Characters, CharacterSetMoodMessage, HandleRequest()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, IUsableItem, UseItem(), Perpetuum.Zones

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, GetPropertyModifiers(), Perpetuum.Items, DefaultItemPropertyModifiers()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, OnAction(), AcceptVisitor(), AddProperty(), Perpetuum.Modules

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, EntityEnvironmentDescription, ToDictionary(), Perpetuum.Zones.Environments

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, CollectEnvironmentFromPosition(), if(), for(), ZoneEnvironmentHandler()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, Perpetuum.RequestHandlers.Characters, CharacterTransactionHistory, HandleRequest()

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, if(), AcceptVisitor(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, Perpetuum.RequestHandlers.Characters, foreach(), GetJoinChannelData(), HandleRequest()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), UseItem

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, Perpetuum.RequestHandlers, HandleRequest(), MineralScanResultList

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, Perpetuum.RequestHandlers.Missions, MissionListRunning(), HandleRequest()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, MissionGetSupply

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, Perpetuum.RequestHandlers.Socials, SocialFriendRequest, switch(), HandleRequest()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, Perpetuum.Services.Social, ISocialService, GetCharacterSocial()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, ICombatLogSaver, Save(), Perpetuum.Zones.CombatLogs

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, GetSetIdsForDefinition(), GetThresholds(), Perpetuum.Robots.EquipmentSets, Init()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, return(), if(), GetByLevel(), BuildConstructionAmmoLoot()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, PerpetuumException(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, Perpetuum, return(), CombineHashCodes()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Build(), IBuilder, Perpetuum.Builders

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, Load(), AutoActivatedTypesModule, Perpetuum.Bootstrapper.Modules

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, ToDictionary(), Perpetuum.Groups.Alliances, AllianceDescription

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, ChannelJoin(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, foreach(), NotOfTypeHolder(), if(), GetEnumerator()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, HandleRequest(), TradeCancel(), Perpetuum.RequestHandlers.Trades

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, HandleRequest(), ChannelBan(), Perpetuum.RequestHandlers.Channels

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, HandleRequest(), GetStandingForDefaultCorporations(), Perpetuum.RequestHandlers.Standings

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinDetails()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, CreateAndAddFlock(), DoStrictDefinitionFlocks(), if(), DoSelectNpcsFromPool()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, CreateSapAttackersSpawn(), ISapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, SendMail(), if(), MailEventReport(), SendWelcomeMail()

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, ProductionSetInsurance, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, Perpetuum.Services.ProductionEngine, ProductionDecalibration(), DistortionMultiplier()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, if(), foreach(), GetCalibrationDefault(), GetResearchLevel()

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetCredit

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterGetZoneInfo

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, HandleRequest(), CharacterRemoveFromCache, Perpetuum.RequestHandlers.Characters

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterListNpcDeath

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, HandleRequest(), CharacterSetHomeBase, Perpetuum.RequestHandlers.Characters

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, HandleRequest(), ChannelTalk(), Perpetuum.RequestHandlers.Channels

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, ChangeApplier(), Perpetuum.AdminTool.Editing, ExecuteAsync()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, ChannelSetPassword(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, HandleRequest(), ChannelMyList(), Perpetuum.RequestHandlers.Channels

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NotImplementedException(), for(), GetNextPresence(), NpcReinforcements()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, GetUnitInfo(), Perpetuum.Zones.CombatLogs, CombatLogHelper()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, Perpetuum.Services.Relay, ConfigOnlyAllowAdmins(), if(), SendStateToClient()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Perpetuum, IFinder, Find()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, HandleRequest(), TeleportQueryWorldChannels, Perpetuum.RequestHandlers.Zone

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, TriggerMissionStructure, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, Perpetuum.RequestHandlers, HandleRequest(), GoodiePackList()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, if(), foreach(), DrawEntriesOnBitmap(), DrawAllTargetsOnZone()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionRepairQuery()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentContainerInfo, HandleRequest()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionPrototypeQuery()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionLineList()

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Perpetuum.RequestHandlers, Quit, HandleRequest()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, if(), GetPrimaryLockedTileOrThrow(), TryGetPlayer(), GetPlayerByCharacterId()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, MailList, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Markets, PerpetuumException()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetMyItems()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Perpetuum.Zones.Beams, BeamPacketBuilder(), Build()

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, PBSEgg(), SetStartCore(), DoSummon(), if()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, HandleRequest(), ZoneCreateGarder, Perpetuum.RequestHandlers.Zone

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, HandleRequest(), ExtensionGetAvailablePoints(), Perpetuum.RequestHandlers.Extensions

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, HandleRequest(), ExtensionGetAll(), Perpetuum.RequestHandlers.Extensions

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest_old(), HandleRequest()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetPointParameters()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute(), if(), Perpetuum.Tests.Integration.Infrastructure

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, HandleRequest(), TransportAssignmentLog, Perpetuum.RequestHandlers.TransportAssignments

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, HandleRequest(), ProductionFacilityInfo(), Perpetuum.RequestHandlers.Production

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSetPlantsMode

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, ToBytes(), Perpetuum, IMessage

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionFacilityDescription()

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentList

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneRemoveObject()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, Perpetuum.RequestHandlers, ProximityProbeGetRegistrationInfo(), HandleRequest()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, HandleRequest(), CorporationHangarClose(), Perpetuum.RequestHandlers.Corporations

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, BuildCommand(), Perpetuum.Accounting, EpForActivityLogger

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesDelete()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, TeleportList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLineQuery()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationNameHistory

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, TransportAssignmentListContent, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.40
Nodes (5): IndustrialRemoteControllerModule.cs, SetupEffect(), if(), CreateAndConfigureRcu(), Perpetuum.Modules

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.40
Nodes (5): EngineeringRemoteControllerModule.cs, SetupEffect(), if(), Perpetuum.Modules.RemoteControl, CreateAndConfigureRcu()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, CorporationVoteList, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, ChannelKick(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, Perpetuum.Services.TechTree, ToDictionary(), TechTreeGroupInfo

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, ChannelGetBannedMembers(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, foreach(), using(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.40
Nodes (5): Chat.cs, if(), HandleRequest(), Perpetuum.RequestHandlers, catch()

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, ToDictionary(), EpForActivityLogEvent(), Perpetuum.Accounting

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, Perpetuum.Collections, GetRandom(), Add(), WeightedCollection

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, if(), OnCommited(), catch(), Perpetuum.Data

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, ToDictionary(), StandingLogEntry, Perpetuum.Services.Standing

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneListPresences

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, ToDictionary(), Perpetuum.Services.TechTree, Points()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, Perpetuum.EntityFramework, Clear(), IDynamicProperty

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionSetPauseTime

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, using(), GenerateHeat(), OnGathererMaterial(), foreach()

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinList()

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Perpetuum.Log.Loggers, NullLogger, Log()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.40
Nodes (5): Issue041DeadSocketTeardownTests.cs, static(), Receiving_on_a_dead_socket_raises_disconnected(), A_peer_reset_raises_disconnected(), Perpetuum.Tests.Regression

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, Perpetuum.Services.Sparks.Teleports, SparkTeleport, ToDictionary()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Perpetuum.Items, Activate(), Paint()

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, if(), GetCapacityInfo(), ToDictionary(), IsEnoughCapacity()

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, return(), Perpetuum, for()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, GetAllRewards(), Perpetuum.Zones.Training.Reward, ITrainingRewardRepository

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, HandleRequest(), ProductionForceEnd(), Perpetuum.RequestHandlers.Production

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, HandleRequest(), Perpetuum.RequestHandlers, GetMyHighScores()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, SparkTeleportList(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, ItemCount(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Remove(), LazyDictionary(), GetEnumerator(), Add()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketTaxLogList

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, GetIntrusionLog(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, IntrusionGetPauseTime, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService, Perpetuum.Services.ExtensionService, Update()

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), BaseGetOwnershipInfo

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionPublicLog, HandleRequest()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, HandleRequest(), GetStabilityBonusThresholds, Perpetuum.RequestHandlers.Intrusion

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Upsert(), IDiscordPinStateRepository, Perpetuum.Services.EventServices

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, Perpetuum.Services.Sparks, ToDictionary(), SparkExtension

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, Perpetuum.Items.Templates, OnBuild(), if(), foreach()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Get(), Contains(), Perpetuum.Services.Sessions, ISessionManager

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, WriteMiningLogToSql(), if(), MiningLogHandler(), foreach()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionQueryLineNextRound()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, ZoneSelfDestruct(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, if(), ConsumeAmmo(), OnAction(), Perpetuum.Zones.PBS

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ToDictionary(), Perpetuum.Services.ProductionEngine, ItemResearchLevel

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, Perpetuum.Tests.Regression, Both_statements_run_and_in_order(), The_cache_reload_runs_outside_any_transaction(), The_recalculation_runs_inside_a_transaction()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneUpdateStructure, HandleRequest()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.40
Nodes (5): Hostile.cs, AddThreat(), CompareTo(), Perpetuum.Zones.NpcSystem.ThreatManaging, return()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneGetBuildings

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, Perpetuum.Zones.NpcSystem.Presences, IRandomFlockSelector, SelectRandomFlockByPresence()

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, IIDGenerator

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Perpetuum.Host.Requests, Request, ZoneRequest()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, AddIndustrialValue(), CompareTo(), return(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, ToSql(), IPendingChange, Perpetuum.AdminTool.Editing

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, ContainsZone(), if(), GetZone(), foreach()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, SendPackets(), Perpetuum.Zones, foreach()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, AccountTransactionLogEvent(), Perpetuum.Accounting, ToDictionary()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, IFlockConfigurationRepository, GetAllByPresence(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, AddDebugInfoToDictionary(), Perpetuum.Zones.NpcSystem.Flocks, ISmartCreatureGroup

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.40
Nodes (5): IntRange.cs, if(), return(), GetHashCode(), Perpetuum

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDown()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, OnApplyingEffect(), if(), EffectModule(), SetupEffect()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, GetNominalExtensionPoints(), ExtensionPoints, Perpetuum.Services.ExtensionService

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, InformAffectedCharacters(), GiveExtensionPointsToAccounts(), foreach(), if()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, WriteLog(), if(), ReturnToHomePosition(), AttackCombatDroneAI()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, catch(), if(), OnIsLoadingChanged(), foreach()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, PerpetuumException(), using(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, HandleRequest(), ProductionRefineQuery(), Perpetuum.RequestHandlers.Production

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView(), Perpetuum.AdminTool.Views, OnAddItemClick()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDownCancel()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, GetByPresence(), Perpetuum.Zones.NpcSystem.Presences, IRandomFlockReader

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnCompleted(), OnNext(), OnDispose(), Create()

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, SetWithAbsoluteExpiration(), Set(), return(), if()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsCommandBotPrimaryLock(), IsHostile(), CombatDrone(), if()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, ToDictionary(), Perpetuum.Groups.Corporations, CorporationMember

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, Perpetuum.RequestHandlers.Corporations, CorporationApply(), HandleRequest()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, CorporationAlias(), ToDictionary(), Perpetuum.Groups.Corporations

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, ToDictionary(), ConvertTo(), CorporationApplication(), GetAllByCorporation()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetCharacter(), Perpetuum.Accounting.Characters, SetInvolvedCharacter()

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, ZoneNpcFlockNew(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, ConsoleLogger(), Perpetuum.Log.Loggers, Log()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterList, HandleRequest()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, HandleRequest(), CharacterForceDisconnect(), Perpetuum.RequestHandlers.Characters

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterForceDeselect()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, Perpetuum.Services.HighScores, HighScore(), ToDictionary()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterGetMyProfile

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, HandleRequest(), CorporationDocumentList, Perpetuum.RequestHandlers.Corporations

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, Perpetuum.RequestHandlers, AllianceGetDefaults(), HandleRequest()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelGlobalMute

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, return(), Perpetuum, if()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelSetMemberRole()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, CharacterCorporationHistory

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, IEquipmentSetBonusCalculator, Compute()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, Perpetuum.Services.Sparks, Get(), foreach(), CreateSparkFromRecord()

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, ILoggerCache, LoggerCache(), Perpetuum

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, ZoneEntityChangeState, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, Perpetuum.RequestHandlers.Missions, MissionReloadCache(), HandleRequest()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentRunning, HandleRequest()

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, AlarmStart, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSetPlantSpeed

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.40
Nodes (5): ConnectionActivity.cs, Touch(), ConnectionActivity(), IsSilentForLongerThan(), Perpetuum.Network

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, Perpetuum.Services.Daytime, OnNext(), GameTimeObserver()

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, catch(), Perpetuum.AdminTool.Data, return()

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), LockingTimeProperty()

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.40
Nodes (5): Turret.cs, Turret(), if(), IsHostile(), LockHostile()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDownState()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, Visit(), ContainerAccessChecker(), if(), CheckAccess()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, CreateNewCharacter(), HandleRequest(), Perpetuum.RequestHandlers.Characters, _characterFactory()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, HandleRequest(), if(), using(), Perpetuum.RequestHandlers

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterClearHomeBase

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): PathFindInfo.cs, PathFindInfo.cs, Perpetuum.Services.PathFind, PathFindInfo(), HomePathFindInfo()

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, IArtifactLootGenerator, GenerateLoot()

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, HandleRequest(), ProductionResearchQuery(), Perpetuum.RequestHandlers.Production

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, GenerateLoot(), foreach(), ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, Perpetuum.Services.ProductionEngine, ToDictionary(), ProductionItemInfo()

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, IArtifactGenerator, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, DeselectCharacter(), HasFreeSlot(), Perpetuum.Services.Sessions

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, ServerMessage, Perpetuum.RequestHandlers, HandleRequest()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorHarvestingAmountProperty()

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, WriteHarvestLogToSql(), if(), HarvestLogHandler(), foreach()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningCycleTimeModifierProperty(), MiningAmmo(), if(), MiningAmmoModifier()

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, IRobotTemplateRepository, DeleteByID(), Perpetuum.Items.Templates

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, for(), Perpetuum.Network, OnProcessOutputPacketData(), OnProcessReceivedRawData()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, Perpetuum.Services.Social, FilterWhoBlockedMe(), SendOnlineStateToFriends()

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, HandlePBSEvent(), Perpetuum.Zones.PBS, IPBSEventHandler

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.40
Nodes (5): Effect.cs, OnRemoved(), if(), Effect(), foreach()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, foreach(), GetArtifacts(), switch()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, GetArtifacts(), MissionArtifactReader(), Perpetuum.Zones.Artifacts.Repositories

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, GeoScannerAmmo(), AddProperty(), CalculateValue()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, if(), Perpetuum.Data, foreach()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, SystemInfo

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, MissionListAgents(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, Perpetuum.AdminTool.NewRobot, StripPartRefKeys(), Build(), RawSqlChange()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetItem(), SetContainer(), SetCorporation(), SetInvolvedCorporation()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarRentPrice

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, HandleRequest(), CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, HandleRequest(), CorporationInfo, Perpetuum.RequestHandlers.Corporations

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, Perpetuum.RequestHandlers.Production, ProductionGetInsurance, HandleRequest()

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, SignInRequestHandler(), Perpetuum.RequestHandlers, LoadAccount(), HandleRequest()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, Perpetuum.Deployers, ItemDeployerHelper(), GetDeployerItemDefinition()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, Perpetuum.RequestHandlers.Standings, StandingHistory(), HandleRequest()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, Perpetuum.RequestHandlers, HandleRequest(), SetMaxUserCount()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, catch(), FreeRoamingPathFinder(), if(), Node()

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, Perpetuum.Zones.PBS.EffectNodes, FeedWithItems(), PBSMiningTower

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, AnonymousObservable(), Perpetuum.Reactive, _onSubscribe()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, HandleRequest(), CorporationRoleHistory(), Perpetuum.RequestHandlers.Corporations

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesGet()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, Perpetuum.RequestHandlers.Zone, ZoneSwitchDegrade, HandleRequest()

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationTransactionHistory

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.40
Nodes (5): FakeAccountRepository.cs, GetAll(), GetAccessLevel(), Delete(), Get()

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, HandleRequest(), ZoneGetPlantsMode, Perpetuum.RequestHandlers.Zone

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Perpetuum.Host, if(), Update(), Stop()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, AddRobotTemplateMergeAsync(), AddChassisBonusAsync(), foreach(), if()

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationData(), LoadFromClone(), Perpetuum.AdminTool.NewRobot

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, AddProperty(), if(), ExplosionRadiusProperty(), MissileWeaponModule()

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, Perpetuum.Zones.PBS, TransferToConnections(), ICorePumpHandler, AddToDictionary()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetQueueLength

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentRent

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Perpetuum.Zones.Movements, Update(), Start(), foreach()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorRetreatProperty()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, Perpetuum.Modules, Init(), GetModifiers(), if()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationMemberRoleHistory(), HandleRequest()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorMiningAmountProperty()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture(), Dispose(), Perpetuum.Tests.Infrastructure

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, CalculateValue(), RemoteCommandTranslatorRemoteRepairAmountProperty(), Perpetuum.Modules.ModuleProperties

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, ISparkExtensionsReader, Perpetuum.Services.Sparks, GetAllBySparkID()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, if(), OnAction(), switch(), OnRepair()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, Perpetuum.Zones.ProximityProbes, CreateDeployableItem(), ProximityProbeDeployer()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, GetZoneEffects(), IZoneEffectRepository, Perpetuum.Zones.Effects.ZoneEffects

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, Perpetuum.RequestHandlers.Markets, MarketGlobalAveragePrices(), HandleRequest()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, Convert(), IConverter

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, if(), CreateAndConfigureRcu(), Perpetuum.Modules, SetupEffect()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, GetProbability(), OnTargetScanned(), OnAction(), if()

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, LiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, Perpetuum.RequestHandlers.Corporations, CorporationAcceptApplication, HandleRequest()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, CorporationBulletinDelete(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, ToString(), Perpetuum.Collections.Spatial, Cell()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, CorporationBulletinStart(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, Perpetuum.Zones.Effects, ToDictionary(), EffectInfo()

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, Perpetuum.RequestHandlers.AdminTools, ServerInfoGet(), HandleRequest()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, ChangeSessionPassword(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Load(), Perpetuum.Bootstrapper.Modules, ZoneRequestHandlersModule

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, ContainsOrEquals(), Perpetuum.AdminTool.Entities, ParentOf(), CategoryFlagsNode

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, foreach(), NotifyClient(), if(), SetPauseInFacility()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, MarketGetState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, HandleRequest(), GetHighScores(), Perpetuum.RequestHandlers

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, MarketSetState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, IArgument, Check(), Perpetuum

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Perpetuum.Bootstrapper.Modules, MissionsModule, Load()

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, HandleRequest(), TeleportToZoneObject, Perpetuum.RequestHandlers.Zone

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, IndustrialValue(), ToString(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, OnIsLoadingChanged(), foreach(), TotalOut(), OnPropertyChanged()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, PbsModule

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, AccountCreditHandler(), ProcessCreditPayments(), ProcessCreditQueue(), if()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, SetStatus(), foreach(), catch(), if()

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, MineralDistance(), for(), MineralExtractor(), if()

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, public(), Perpetuum.AdminTool.NewItem, CloneExtendedData

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, using(), NewItemRepository(), if(), while()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, Perpetuum, while(), if()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnValidate(), OnBuild(), if(), ItemTemplate()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, TechTreeInfo(), HandleRequest(), Perpetuum.RequestHandlers.TechTree

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, using(), foreach(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, Perpetuum.RequestHandlers.TechTree, SendInfoToCorporation(), HandleRequest()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.40
Nodes (5): Behavior.cs, Behavior(), RemoteControlledDroneBehavior(), PassiveBehavior(), NeutralBehavior()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AllianceRoleHistory

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), MtProductsModule

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, NextRoundProduction(), Perpetuum.Services.ProductionEngine, DoNextRound()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Update(), Stop(), Perpetuum.Zones.Terrains, Factory()

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.40
Nodes (5): Mill.cs, return(), EndMassProduction(), if(), foreach()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, ConvertTo(), IConvertible, Perpetuum.Converters

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, SendUpdateToOwner(), CheckParentRobotAndThrowIfFailed(), CheckParentRobot(), if()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.40
Nodes (5): IState.cs, Exit(), Enter(), AnonymousState(), Update()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, Perpetuum.Services.MarketEngine, WriteRobotPrices(), IMarketRobotPriceWriter

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, Perpetuum.Services.MissionEngine.MissionTargets, IsDefinitionMatching(), MissionEventInfo()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, Perpetuum.RequestHandlers.Mails, MailNewCount, HandleRequest()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, MassMailList, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, MailSend, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, Perpetuum.RequestHandlers.Mails, MassMailNewCount, HandleRequest()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, ProductionReprocessQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): IPathFindService.cs, IPathFindService.cs, IPathFindService, Perpetuum.Services.PathFind, EnqueuePathFinding()

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, BlobEmitterUnit, Perpetuum.Zones.Blobs.BlobEmitters, OnUpdate()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, GetCommandByText(), Commands(), Perpetuum

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, CreateInstanceCore(), Perpetuum.AdminTool.Common, BindingProxy

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneMoveUnit()

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, BufferedLogger(), Log(), Dispose(), Perpetuum.Log.Loggers

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, ZoneNpcFlockKill, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, QuadTreeItem(), Perpetuum.Collections.Spatial, Remove()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, HandleRequest(), ExtensionPrerequireList(), Perpetuum.RequestHandlers.Extensions

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, IntIDGenerator(), Perpetuum.IDGenerators, GetNextID()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Beam.cs, CreateBeam(), CreateBeams(), if(), CreateDebugBeam()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, ZoneDebugLOS, Perpetuum.RequestHandlers, HandleRequest()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, if(), for(), Perpetuum.Zones.Terrains, OnUpdating()

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Format(), ILogEventFormatter, Perpetuum.Log

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, InitSelector(), Update(), Perpetuum.Zones.NpcSystem.AI, SetPrimaryDwellTime()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, Perpetuum.RequestHandlers.Corporations, CorporationInfoFlushCache, HandleRequest()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketListFacilities()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketItemList()

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, HandleRequest(), ProductionInsuranceList, Perpetuum.RequestHandlers.Production

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, GetEnums, Perpetuum.RequestHandlers, HandleRequest()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldReactorStabilizerEffectGeneratorDeployer()

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Update(), IRiftManager, Perpetuum.Services.RiftSystem

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCharacterInvite()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionData()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, HandleRequest(), ZoneCancelEnterQueue, Perpetuum.RequestHandlers.Zone

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCleanObstacleBlocking

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.40
Nodes (5): Trade.cs, if(), Trade(), foreach(), TransferCredit()

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, GetResearchLevels(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, GetEffects(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, foreach(), Perpetuum.RequestHandlers.Sparks, using(), HandleRequest()

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, ExtensionLearntList, HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity, Perpetuum.AdminTool.Templates, EntityAttributeFlags()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, HandleRequest(), CorporationLogHistory, Perpetuum.RequestHandlers.Corporations

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, HandleRequest(), GetAccountsWithCharacters(), Perpetuum.RequestHandlers.AdminTools

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarListOnBase

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, CorporationListApplications, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, CorporationListMyApplications, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.40
Nodes (5): Terrain.cs, GetLayerByType(), GetMaterialLayer(), Terrain, Perpetuum.Zones.Terrains

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, Perpetuum.RequestHandlers.Zone, ZonePBSTest, HandleRequest()

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, HandleRequest(), NewsCategory(), Perpetuum.RequestHandlers

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, MtProductPriceList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, LoadAccount(), Perpetuum.RequestHandlers, SignIn()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, PBSGetLog, HandleRequest(), Perpetuum.RequestHandlers

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetMyInfo

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, IZoneUnitReader, GetAll()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, CorporationHangarLogList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, CorporationGetReputation(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, using(), EconomyRepository(), if(), return()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ToDictionary(), SafeSpawnPoint

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, HandleRequest(), ChannelList(), Perpetuum.RequestHandlers.Channels

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Combine(), Perpetuum.Items.Extensions, PropertyModifierCollection()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AccountGetTransactionHistory()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountList()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, Perpetuum.RequestHandlers, AccountEpForActivityHistory(), HandleRequest()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Perpetuum.Items, EPBoost, Activate()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, foreach(), CountPlants(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Load(), RequestHandlersModule, Perpetuum.Bootstrapper.Modules

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, Perpetuum.Items, InfoProperty(), CalculateValue()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, ICoreRecharger, Perpetuum.Units, RechargeCore()

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, EntityEnvironmentDescription(), Perpetuum.Zones.Environments, LoadEnvironmentSql(), ConvertTilesToList()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, OnAction(), Perpetuum.Modules, SiegeHackModule()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, PBSEventArgs(), Perpetuum.Zones.PBS, NodeAttackedEventArgs()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, Perpetuum.RequestHandlers.AdminTools, ServerInfoSet(), HandleRequest()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, Update(), IsPresenceInSpawningState(), GetSpawnPosition()

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, Perpetuum.Services.Insurance, ToDictionary(), InsurancePrice

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, Perpetuum.Zones.PunchBags, ToDictionary(), PunchBag

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, CreateUpdatePacket(), Perpetuum.Services.Weather, Update(), getWeatherState()

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Position(), ToArea(), Contains(), Diagonal()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Perpetuum.Zones.Artifacts.Scanners, IArtifactScanner, Scan()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, GetTradeInfo(), ToDictionary(), ItemTradeInfoBuilder, Perpetuum.Services.Trading

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, SendHighScoreToPlayer(), CreateHighScoreFromRecord(), if(), HighScore()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Build(), Create(), foreach(), Perpetuum.Zones.Scanning.Results

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent(), ToDictionary(), Perpetuum.Services.MarketEngine

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, GetNonPersistentArtifactIds(), foreach()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder(), Perpetuum.Units, Build()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, GetNextID(), LongIDGenerator, Perpetuum.IDGenerators

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): StaleOnlineFlags.cs, StaleOnlineFlags.cs, ClearForAccount(), if(), Perpetuum.Services.Sessions

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, ToInactiveAI(), Exit(), AttackHostile(), WriteLog()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ToString(), Perpetuum.Services.ProductionEngine, ProductionRefreshInfo

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, HandleRequest(), Perpetuum.RequestHandlers, RelayClose()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, GetNext(), Perpetuum.Selectors, ModuloBasedSelector()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, ToString(), Perpetuum.Zones.NpcSystem.Flocks, FlockConfiguration()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, foreach(), if(), LookUpContainerForMissionDeliverItems(), DeliverMissionByTargetList()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, Perpetuum.Modules, if(), CreateAndConfigureRcu(), SetupEffect()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, Perpetuum.Services.ProductionEngine, GetDecalibration(), IProductionDataAccess

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, foreach(), GetDecalibration(), ProductionDataAccess(), if()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, GetNext(), Perpetuum.Selectors, ISelector

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, PropertyOnPropertyChanged(), UnitOptionalProperty(), Perpetuum.Units

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, UpdatePoints(), GetAvailablePoints(), Perpetuum.Services.TechTree, AddAvailablePointsToDictionary()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, foreach(), Perpetuum.Zones, GetAlliedTurretsByPlayers(), GetGangMembersByGangId()

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ChannelTypesModule

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, foreach(), CleanExpiredThreats(), lock(), PseudoThreatManager()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Load(), SeasonModule, Perpetuum.Bootstrapper.Modules

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, HandleRequest(), ZoneGetQueueInfo, Perpetuum.RequestHandlers.Zone

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, if(), return(), Perpetuum

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, Perpetuum.Host.Requests, IZoneRequest, IRequest

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, RefreshAsync(), CanRefresh(), Perpetuum.AdminTool.ViewModels, EconomyMoneySupplyViewModel()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, Perpetuum.RequestHandlers.Socials, HandleRequest(), CreateMessageToClient()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, foreach(), HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, Perpetuum.RequestHandlers.Socials, HandleRequest(), SocialGetMyList

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, Perpetuum.RequestHandlers, HandleRequest(), EPBonusEvent()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, Perpetuum.RequestHandlers.Sparks, SparkList(), HandleRequest()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, ReloadStandingForCharacter()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, Get(), CreateRobotFittingPresetFromRecord(), DeleteById(), GetAll()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, OnRemoved(), SelfDestructCountdownEffect, Perpetuum.Zones.Effects

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, Perpetuum.Robots.Fitting, DeleteById(), IFittingPresetRepository

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.40
Nodes (5): FakeSessionManager.cs, Perpetuum.Tests.Fakes.Sessions, Contains(), Add(), Get()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, IfNotExistsInsert(), DeclareIdVar(), Perpetuum.AdminTool.Export

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), MaxTargetingRangeProperty()

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Visit(), IEntityVisitor, Perpetuum.EntityFramework

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, ILoginQueueService, Perpetuum.Services.Relay, EnqueueAccount()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Build(), ProxyBuilder(), Perpetuum.Builders

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, LoadChassisBonusesAsync(), RobotTemplateRelationData(), Perpetuum.AdminTool.NewRobot, if()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, InitializeComponent(), AutoMarketRawMaterialsView(), Perpetuum.AdminTool.Views

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, Extension(), using(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, GetSuppliedItem(), if(), ItemSupply(), foreach()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, IUnitVisibility, Perpetuum.Units, GetLineOfSight()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, LoadAllPackagesAsync(), LoadPackageItemsAsync(), LoadSeasonUsageAsync(), Perpetuum.AdminTool.Packages

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, HandleRequest(), CorporationCancelLeave(), Perpetuum.RequestHandlers.Corporations

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, CorporationBulletinEntry(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, Perpetuum.Accounting, AccountTransactionLogger, BuildCommand()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, Perpetuum.Zones.Terrains.Materials, GetName(), ToMaterialType()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, ToHomeAI(), Enter(), Perpetuum.Zones.NpcSystem.AI, Update()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, Perpetuum.Accounting.Characters, ICharacterProfileRepository, GetAllByAccount()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, Perpetuum, GetCallStack(), if()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, ToSql(), Perpetuum.AdminTool.Editing, RawSqlChange()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll(), IInterzonePresenceConfigurationReader

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, RelayOpen(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, Perpetuum, if(), foreach()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.40
Nodes (5): Creature.cs, if(), SelectOptimalLockIndustrialTargetFor(), OnUnitTileChanged(), UpdateVisibility()

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, ToString(), SAPInfo(), Perpetuum.Zones.Intrusion

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitLock(), Perpetuum.Zones.Locking, VisitUnitLock(), BuildPacket()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, HandleRequest(), CharacterDeselect(), Perpetuum.RequestHandlers.Characters

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterCorrectNick()

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, TestOne(), catch(), for(), Perpetuum.Services.MissionEngine

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, HarvestPlant(), IPlantHarvester, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, Perpetuum.Items.Ammos, CalculateValue(), AmmoProperty()

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), foreach()

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, if(), OnSelectedPickItemChanged(), Perpetuum.AdminTool.Packages

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, Perpetuum.Zones.Effects, GetTargets(), NoxEffect

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, using(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, CharactersOnline(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, AllianceGetMyInfo, Perpetuum.RequestHandlers, HandleRequest()

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, if(), IsMember(), Perpetuum.Groups.Gangs

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Create(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGeneratorFactory

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, Perpetuum.Units, TagHelper, if()

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, ILogger, Perpetuum.Log, Log()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Perpetuum.Log.Formatters, Format(), switch(), DefaultLogEventFormatter

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, ProductionFacilityOnOff(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, Perpetuum.RequestHandlers.Production, ProductionCPRGInfo(), HandleRequest()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, GetDistances, HandleRequest(), Perpetuum.RequestHandlers

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, GetCommands, HandleRequest(), Perpetuum.RequestHandlers

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentMonitor

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, VolunteerCEORepository(), if(), PerpetuumException(), GetAll()

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, HandleRequest(), ChannelRemoveBan(), Perpetuum.RequestHandlers.Channels

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, Perpetuum.RequestHandlers.Channels, ChannelSetTopic(), HandleRequest()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelListAll()

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneServerMessage

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, if(), Perpetuum.Zones.NpcSystem, GetEpForNpc()

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, Perpetuum.Accounting.Characters, CharacterProfile, ToDictionary()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, PBSDeployer(), Perpetuum.Zones.PBS, CreateDeployableItem()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentRegisterSet

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetAveragePrices

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, OnPropertyChanging(), if(), Clear(), Perpetuum.EntityFramework

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, HandleRequest(), CorporationDocumentUnmonitor, Perpetuum.RequestHandlers.Corporations

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, StringEqualsNullSafe(), Perpetuum.AdminTool.Editing, ComputeDeleteChanges(), ComputeChanges()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Perpetuum.Network, Post(), using()

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, ProductionInsuranceQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, PinToString(), Roll(), Perpetuum.Services.Looting

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, return(), Node(), if(), NormalRoamingPathFinder()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, if(), Perpetuum.Timers, Reset(), Update()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Execute(), ILayerAction, Perpetuum.Zones.Terrains

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, AnonymousDisposable(), _dispose(), Perpetuum.Threading

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Load(), IntrusionsModule, Perpetuum.Bootstrapper.Modules

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionComponentsList()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, EventMessageSimple(), Perpetuum.Services.EventServices.EventMessages, GetMessage()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.40
Nodes (5): SupportRemoteControllerModule.cs, CreateAndConfigureRcu(), SetupEffect(), if(), Perpetuum.Modules

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, HandleRequest(), ZoneCreateIsland, Perpetuum.RequestHandlers.Zone

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, Perpetuum.RequestHandlers.Channels, ChannelGetMutedCharacters, HandleRequest()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDecorAdd()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, DecorCategoryList, HandleRequest(), Perpetuum.RequestHandlers

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGenerator, Generate()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, SaveMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, DeleteMineralNode(), Execute()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, GetFromStructure(), ContainerHelper(), GetWithItems(), if()

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, Create(), OnBuild(), Perpetuum.Items.Templates, OnValidate()

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, StartRetreatPath(), FleeAI(), foreach(), if()

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, FieldEccmEffectGeneratorDeployer(), CreateDeployableItem()

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, catch(), OnPropertyChanged(), if(), TryAdd()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals, OreLayer()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, Perpetuum.Data, DataRecordStepper(), IDataRecordStepper

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, _onRollback(), Create(), _onCompleted(), AnonymousEnlistmentNotification()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, IGameTimeService, Perpetuum.Services.Daytime, GetCurrentDayTime()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, for(), DrawRamp(), if(), foreach()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, Perpetuum.Units.UnitProperties, CalculateValue(), DetectionStrengthProperty()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, ArmorMaxProperty(), OnAfterPropertyChanging(), Perpetuum.Units.UnitProperties

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, OnPropertyChanging(), CalculateArmorByPercentage(), Perpetuum.Units.UnitProperties, CalculateValue()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), EffectsModule

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, Perpetuum.AdminTool.Entities, if(), BuildRoots(), while()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DisplaySpots(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawResultOnBitmap()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, Remove(), Perpetuum, ToInsertString(), return()

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetNote

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentConfig()

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, if(), SendProgressToPlayer(), SiegeItem(), SpecimenProcessingSAP()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, if(), SendVolunteerStatusToMembers(), VolunteerCEOService(), GetExpiredVolunteers()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, NullArtifactGenerator, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Collect(), Factory(), if(), Perpetuum.Services.ProductionEngine

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneDisplayMissionSpots(), HandleRequest()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, Perpetuum.RequestHandlers, FreshNewsCount, HandleRequest()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, Perpetuum.Zones.RemoteControl, if(), AcceptVisitor()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Perpetuum.Zones.NpcSystem.AI, Update(), SupportModuleActivator()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Equals(), RemoteChannelEventHandler(), Perpetuum.Zones.RemoteControl

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetSpawnPosition(), GetHomePosition(), Perpetuum.Zones.NpcSystem.Flocks

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, PointTypePickItem(), Perpetuum.AdminTool.NewItem

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfiguration

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockInfo

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, ModuleTemplate(), if(), Create()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, MiningIndustrialTurretAI()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, GetStandingServerEntityToPlayerHierarchy(), if(), SendStandingToDefaultCorps()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, CalibrationDefault(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): SessionID.cs, New(), SessionID(), Equals()

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, if(), OnEffectRemoved(), GetTargetsByPosition()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, TradeItem(), AddItemTradeInfo(), Visit()

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, BarrierInfo(), TerraformableAltitude(), CalculateBarrier()

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, PerpetuumException(), ExtensionResetCharacter(), if()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, GetLastOnline(), Perpetuum.Host

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitOreLayer(), VisitMineralLayer(), VisitLayer()

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, CheckDeploymentAndThrow(), if(), MobileStrongholdTeleport()

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.50
Nodes (4): GZip.cs, Decompress(), fixed(), Perpetuum

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, Perpetuum.Zones.Terrains.Materials, IMaterialLayer

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.50
Nodes (4): ContentInvariantTests.cs, EXISTS(), COUNT(), new()

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, IHostStateService, Perpetuum.Host

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, foreach(), if(), CorePumpHandler()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, OreNpcSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledDroneBehavior()

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged, Perpetuum.Units

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, IOptionalProperty, Perpetuum.Units

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.50
Nodes (4): Wallet.cs, SetBalance(), if(), OnBalanceUpdating()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnPickAttributeClick(), OnRemoveStatClick(), if()

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, RetreatIndustrialDroneAI(), if(), WriteLog()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketStatisticsView()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, GetSpawnPosition(), IsPresenceInSpawningState(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, WeatherEventMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, OnSpawned(), IsInRange(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): SentryTurretRetreatAI.cs, Perpetuum.Zones.NpcSystem.AI, Update(), Enter()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): NewItemDialog.xaml.cs, PickPrototypeAttribute_Click(), if(), PickCalibrationAttribute_Click()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, Perpetuum.Services.MarketEngine, MarketInfoService()

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IRandomStaticPresence

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, Perpetuum.Log, ILogEvent

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, ItemInfo(), if(), Equals()

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem, Perpetuum.AdminTool.AutoMarket

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, if(), PersistentArtifactGenerator(), ArtifactSpawnRate()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, Flush(), if(), OnFlushing()

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, EnvironmentalEffectHandler(), if(), OnStateChange()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, BaseReown(), if(), ReownDefaultStructure()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, Perpetuum.Bootstrapper, TeleportStrategyFactories

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, RobotTemplateServices, Perpetuum.Bootstrapper

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, Perpetuum.EntityFramework, IEntityFactory, IEntityServices

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, if(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, WriteLog(), EscortIndustrialDroneAI(), if()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, OnPropertyChanged(), QueueSave(), if()

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, for(), foreach(), if()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, if(), OnPropertyChanged(), catch()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, foreach(), if(), ActiveAI()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, AddProperty(), if(), ConfirmRetreat()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, EconomySinkRow, Perpetuum.AdminTool.Economy

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, Perpetuum.Groups.Corporations, IVolunteerCEORepository

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogEvent

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, PBSControlTower, Perpetuum.Zones.PBS.ControlTower

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): IntRange.cs, Equals(), ToString(), IntRange()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, OnAction(), Perpetuum.Modules, AcceptVisitor()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, Perpetuum.RequestHandlers, GetItemSummary, HandleRequest()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, CreateAndJoinChannel(), GetChannelMemberRoleByCorporationRole(), Perpetuum.Services.Channels

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, AddProperty(), OnApplyingEffect(), SensorBoosterModule()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.50
Nodes (4): Lock.cs, Equals(), OnChanged(), if()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, Perpetuum.AdminTool.Economy, EconomyMarketData

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, EconomyPriceIndexRow, Perpetuum.AdminTool.Economy

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, FlockRepository(), LoadPresencePicksAsync(), while()

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitTerrainLock(), VisitUnitLock(), Perpetuum.Zones.Locking

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, OnDebugLOS(), IsInLineOfSight(), if()

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, if(), ApplyEffectToTargets(), SetupEffect()

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, Clear(), if(), while()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddNpcLootRowViewModel()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, if(), Equals(), DateTimeRange()

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, ScorcherModule(), if(), GetAffectedTargetsRecursively()

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, PBSReactor(), if(), AddReactorInfo()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, if(), Add(), QuadTree()

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, if(), WebberModule(), OnError()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, foreach(), if(), RefreshDerivedAsync()

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, while(), ChassisBonusRow(), NewRobotRepository()

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, HybridRobotBuilder(), return(), if()

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, if(), foreach(), MissionFilter()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.50
Nodes (4): SentryTurret.cs, SentryTurret(), if(), IsHostile()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView(), Perpetuum.AdminTool.Views

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, Visit(), if(), ContainerFinder()

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, OnIsLoadingChanged(), foreach(), catch()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMarketHealthView()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, ToDictionary(), DynamicCalibrationProgram(), if()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerModule(), if(), SensorJammerEventArgs()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, AbortMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveLog(), SaveToDb()

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Generate(), MissionStructureNameGenerator, Perpetuum.Services.MissionEngine.MissionStructures

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendNewPlayerTutorialMessage(), Perpetuum.Services.Channels, SendWelcomeMessageExitTutorial()

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, ForceGrowWall(), WallBuilderModule(), if()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, Perpetuum.AdminTool.NewItem, ExtensionPickItem()

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyWealthRow

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, Equals(), TechTreeNode(), if()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, PerpetuumException(), ItemShopEntry(), if()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, ZoneFixPBS, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, RobotChassis(), Perpetuum.Robots

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, AddProperty(), if(), SensorDampenerModule()

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, DiscordPinnableMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, RandomWalkableAroundPositionFinder(), if(), for()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, if(), EscortCombatDroneAI(), WriteLog()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, WriteToStream(), Perpetuum.Units, TryGetOptionalPropertiesForLooting()

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, ZoneMissionInProgress(), if(), switch()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, GuardCombatDroneAI(), if(), ToAttackCombatDroneAI()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, if(), CheckDeploymentAndThrow(), MobileWorldTeleport()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, if(), CreateNewSteamAccount(), SteamListAccounts()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, StrongHoldZone(), Perpetuum.Zones

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.50
Nodes (4): NewRobotDialog.xaml.cs, PickAttributeLeg_Click(), PickAttributeInventory_Click(), if()

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, for(), if(), MineralScanResultBuilder()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection, Perpetuum.Tests.Infrastructure

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, Deploy(), ItemDeployer(), LogTransaction()

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, IAccountWallet, Perpetuum.Accounting

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, MtProduct, Perpetuum.Accounting

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, TryGetPropertyModifier(), Perpetuum.Items, GetPropertyModifier()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.50
Nodes (4): FakeSessionManager.cs, GetByAccount(), IsOnline(), GetByCharacter()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, if(), CorporationData(), Select()

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, TrySetPrimaryLock(), TargetMostHated(), if()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, BuildInsert(), RawSqlChange(), if()

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, SparkTeleportDevice, Perpetuum.Items

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, Perpetuum.AdminTool.Economy, EconomySinkData

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, CorporationDescription, Perpetuum.Groups.Corporations, ToDictionary()

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, YellowPagesSearch, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, Perpetuum.Accounting.Characters, CharacterWalletFactory()

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, using()

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, if(), ApplyEffectModifiers(), ModuleProperty()

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, ICharacterTransactionLogger, Perpetuum.Accounting.Characters

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, Perpetuum.AdminTool.Entities, AggregateFieldInfo

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, EconomyMoneySupplyData, Perpetuum.AdminTool.Economy

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, if(), PassableMapBuilder(), foreach()

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, foreach(), while(), if()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.50
Nodes (4): HunterRemoteControllerModule.cs, CreateAndConfigureRcu(), Perpetuum.Modules, SetupEffect()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, SaveLayer(), IntervalLayerSaver(), if()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Fix(), RandomIDGenerator, Perpetuum.EntityFramework

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddTemplateRelationRowViewModel()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, PerpetuumException(), RobotTemplateUpdate(), if()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, AddScannedItem(), Visit(), UnitScanner()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, Perpetuum.AdminTool.ViewModels, ConfirmSqlViewModel()

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, foreach(), if(), ProductionDescription()

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, if(), foreach(), AppendPartStats()

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, Perpetuum.AdminTool.Settings, AppSettings

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): Issue041DeadSocketTeardownTests.cs, using(), Issue041DeadSocketTeardownTests(), return()

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, DatabaseCollection, Perpetuum.Tests.Integration.Infrastructure

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceFactory()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, GetByName(), Perpetuum.Items.Templates

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, Perpetuum.AdminTool.Common, PresencePickItem

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, Perpetuum.AdminTool.Seasons, MaterialPickItem()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, Perpetuum, GlobalConfiguration

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, ZoneCheckRoaming, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, EntitiesSnapshot, Perpetuum.AdminTool.Entities

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, ZoneCreateTeleportColumn, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSGetNetwork, HandleRequest()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, while(), for(), if()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, CellCoord(), Equals(), if()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, OnPropertyChanged(), DynamicProperty(), ToString()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, Perpetuum.AdminTool.Entities, StatRow()

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, AddDynamicPresenceToPosition(), Perpetuum.Zones

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, ProductionComponentCollector(), CollectProductionComponents(), Visit()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, IndustrialTarget(), OnIndustrialValueUpdated(), if()

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, Perpetuum.Zones, ZoneEnterInfo()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, GetGangMembers(), if(), SendPacketToGang()

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, foreach(), Perpetuum.Robots, Build()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, Perpetuum.Zones.PunchBags, PunchBagDeployer()

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), if()

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.50
Nodes (4): Transactional.cs, if(), InDoubt(), Enlist()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RiftsModule

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, ReloadAsync(), catch(), if()

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, CorporationConfiguration, Perpetuum

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, catch(), if(), foreach()

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, ToString(), if(), WeatherInfo()

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, if(), foreach(), RebuildAvailableFields()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, Perpetuum.Services.Sparks, ISparkRepository

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, Perpetuum.Units, CoreRecharger, NullCoreRecharger

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, GetAll(), if(), SparkRepository()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, AggregateFieldPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, Perpetuum.Collections, WeightedEntry()

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, Perpetuum.Zones, PvpZone()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, AccountWalletFactory(), Perpetuum.Accounting

### Community 2439 - "Entity (Community 2439)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, if(), CharacterSelect(), PerpetuumException()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, CharacterCreate(), if(), PerpetuumException()

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.50
Nodes (4): Chat.cs, GetChatLogger(), _chatLoggerFactory(), Chat()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), ApplyEffectModifiers()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers()

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, EnlistVolatile(), OnCompleted(), action()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, return(), if(), foreach()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, Perpetuum.Units, ReadOnlyOptionalProperty()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, SendStateToAll(), CreateStateMessageBuilder(), RelayStateService()

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.83
Nodes (4): IPathFindInfo.cs, IPathFindInfo.cs, Perpetuum.Services.PathFind, IPathFindInfo

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, ExpiringLosHolder(), Perpetuum.Units

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, IsPassed(), action(), ShiftedConsumerTimer()

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, Multiply(), ToHumanTimeString(), if()

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, GuardIndustrialDroneAI(), if(), ToGatheringIndustrialDroneAI()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView(), Perpetuum.AdminTool.Views

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitter()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, foreach(), Build(), Perpetuum.AdminTool.Editing

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, LoadAllAsync(), while(), Perpetuum.AdminTool.Templates

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapAttackersSpawnMessage()

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, RebuildAmmoPicks(), if(), foreach()

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, Perpetuum.AdminTool.Economy, EconomyVelocityRow

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetOnline

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, EquipmentSetMemberRow, Perpetuum.AdminTool.EquipmentSets

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, LockPacketBuilder(), AppendTo(), VisitTerrainLock()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, LabelMeta(), Perpetuum.AdminTool.AutoMarket

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): ConnectionActivity.cs, if(), while(), SilentFor()

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, NPCCheckCondition, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CanDeploy(), CreateDeployableItem(), Perpetuum.Zones.LandMines

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSCheckDeployment

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, PerpetuumException(), if(), GetRobotInfo()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Perpetuum.Comparers, Equals(), GetHashCode()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, if(), foreach(), ExtensionRemoveLevel()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationSetInfo

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, catch(), if(), Perpetuum.RequestHandlers

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, using()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, CreateItem(), ItemHelper(), return()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Build(), Perpetuum.Groups.Gangs, foreach()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Dispose(), AddError(), Perpetuum.Items

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, GetMostHatedHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.50
Nodes (4): Hostile.cs, Hostile(), if(), OnThreatUpdated()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow, Perpetuum.AdminTool.Economy

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, Perpetuum.AdminTool.Economy, EconomyNicFlowRow

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, Perpetuum.AdminTool.Economy, EconomySnapshotRow

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, SetGroundTypeWithCircle(), for(), if()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Perpetuum.Zones.Movements, Update(), Start()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets, Perpetuum.AdminTool.Economy

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Perpetuum.Services.TechTree, Kernel

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, Perpetuum.AdminTool.Economy, InsurancePriceRow

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, PassiveBehavior()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, ProcessDecorator(), TimedProcess(), Update()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, TimeRange(), if(), Equals()

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow(), Perpetuum.AdminTool.Seasons

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, if(), ArgumentOutOfRangeException(), CorporationHandler()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceConfiguration

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, RetreatCombatDroneAI(), if(), WriteLog()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, RepathToTarget(), if(), HunterApproachAI()

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, HomingAI(), if(), ToAggressorAI()

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, Perpetuum.Zones.Teleporting, CreateDeployableItem(), if()

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, RandomWalkMineralNodeGenerator(), NullGenerator, Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, if(), SetAmmo(), SendAmmoUpdatePacketToPlayer()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, if(), foreach(), PackageItemPickItem()

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, Perpetuum.AdminTool.Economy, OnParamValueChanged()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, OnNameChanged(), Perpetuum.AdminTool.NewRobot

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): Logger.cs, Warning(), Log(), Info()

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderRow

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Update(), while(), Perpetuum.Players

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, EquipmentSetBonusResult(), Perpetuum.Robots.EquipmentSets

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, Perpetuum.Robots, RobotHead()

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, GetPresenceOrThrow(), Perpetuum.Zones.NpcSystem.Presences

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, Perpetuum.Zones.Blobs, IBlobableUnit

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByAccount(), IsOnline(), GetByCharacter()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, Perpetuum.Tests.Integration.Infrastructure, catch(), TryLoad()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, StrongholdRiftManager(), SpawnAll(), SpawnRift()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, CreateAccountFromRecord(), Get(), if()

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Standings

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, Perpetuum.Services.Seasons, ActivityEvent()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, catch(), UpdateStatus(), if()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, if(), GetOrAdd(), OnUpdated()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, Perpetuum.AdminTool.NewItem, NewItemLookups

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, InitStateMachine(), RandomSpawningExpiringPresence(), ResetDynamicDespawnTimer()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, StationaryIdleAI(), if(), ToAggressorAI()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, OnValidate(), Create(), RobotInventoryTemplate()

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, if(), foreach(), RobotTemplate()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, IBlobEmitter

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, INotifyPresenceExpired, Perpetuum.Zones.NpcSystem.Presences

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): SocketExtensions.cs, catch(), if(), Perpetuum.Network

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, CreateBeam(), ConstructionModule(), DoConstruct()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, TechTreeGroupPickItem(), Perpetuum.AdminTool.NewItem

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, Perpetuum.AdminTool, AppSession

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, if(), RefreshAvailableMaterials(), OnPropertyChanged()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketRawMaterialRow

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, AddEffectModifier(), HarvestingAmountModifierProperty(), if()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, foreach(), if(), ReprocessSessionMember()

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, ExcavatorModule(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, while(), PackageRepository(), PackageUsageRow()

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, Perpetuum.AdminTool.EquipmentSets, SetMemberPickItem

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, Perpetuum.Zones.Effects.ZoneEffects, if(), GetHashCode()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, while(), Find(), Perpetuum.Zones.Finders.PositionFinders

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, if(), SeasonRepository(), SendMessageToAll()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, Perpetuum.Items.Templates, IRobotTemplateRelation

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, Perpetuum.Items.Templates, IRobotTemplateServices

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, Perpetuum.Accounting, GetProductInfos(), GetByAccountTransactionType()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, CreateMessageToClient(), using(), PerpetuumException()

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, TechTreeUnlock(), PerpetuumException(), if()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, IMtProductRepository, Perpetuum.Accounting

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): Coin.cs, Coin(), CreateUniversalCoin(), CreateICSCoin()

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, foreach(), Perpetuum.Services.ExtensionService, if()

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Sparks

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, EntityAggregateServices, Perpetuum.Bootstrapper

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, WriteEnvironmentToSql(), if(), ConvertFromString()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, ItemPropertyModifier(), if(), InterlockedAddWithOverflowCheck()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, if(), TranslationStore(), foreach()

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), NpcStateAnnouncer(), if()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): ServerWideEpBonusRepository.cs, ClearExpired(), Read(), if()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketNicFlowRow

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, CheckForBrokenLinks(), RandomMission(), if()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, Perpetuum.Wallets, IWallet

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, if(), Perpetuum

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, Perpetuum.Services.EventServices.EventMessages, GameTimeMessage()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, OnUnitVisibilityUpdated(), UpdateUnitVisibility(), if()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, RefreshCurrentDayTime(), SendDayTimeNotification(), GameTimeService()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, Perpetuum.Zones.Artifacts.Scanners, if(), CreateArtifactScanner()

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, StationaryCombatAI(), FindHostiles(), if()

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, Perpetuum.Zones.Artifacts.Scanners, ArtifactScanResult

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, if(), foreach(), RobotComponentTemplate()

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, Perpetuum.AdminTool.Common, TemplatePickItem

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow, Perpetuum.AdminTool.AutoMarket

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, Perpetuum.AdminTool.Common, EntityPickItem

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, GenxyString(), if(), Equals()

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, CharacterSocial(), LoadFromDb(), if()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, AutoMarketGatherRow, Perpetuum.AdminTool.AutoMarket

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.AutoMarket

### Community 2674 - "Entity (Community 2674)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, SlotFlags.cs, Perpetuum.Modules

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, ChannelCommand.cs, Perpetuum.Services.Channels

### Community 2685 - "Entity (Community 2685)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, CorporationRemoveMember(), if()

### Community 2678 - "Entity (Community 2678)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AggregateFormula.cs, AggregateFormula.cs

### Community 2670 - "Entity (Community 2670)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2671 - "Entity (Community 2671)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, ConnectColumns(), TeleportConnectColumns()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, ExtensionBuyForPoints(), if()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 0.67
Nodes (3): SocketExtensions.cs, checked(), SetKeepAlive()

### Community 2686 - "Entity (Community 2686)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, CategoryFlags.cs, CategoryFlags.cs

### Community 2673 - "Entity (Community 2673)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2676 - "Entity (Community 2676)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, MarketCancelItem(), if()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (3): PlantScannerMode.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs

### Community 2672 - "Entity (Community 2672)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, SetStanding(), if()

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, ExtensionGive(), if()

### Community 2669 - "Entity (Community 2669)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, ArtifactType.cs, Perpetuum.ExportedTypes

### Community 2675 - "Entity (Community 2675)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, if(), MarketCreateBuyOrder()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, ZoneCommand.cs, Perpetuum.Zones

### Community 2680 - "Entity (Community 2680)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, if(), GangInviteReply()

### Community 2683 - "Entity (Community 2683)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, RobotComponentType.cs, Perpetuum.Robots

### Community 2687 - "Entity (Community 2687)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, Perpetuum.ExportedTypes, AttributeFlags.cs

### Community 2679 - "Entity (Community 2679)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, foreach(), if()

### Community 2509 - "Entity (Community 2509)"
Cohesion: 0.67
Nodes (3): GZip.cs, using(), Compress()

### Community 2520 - "Entity (Community 2520)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs, TechTreePlacementRow.cs

### Community 2510 - "Entity (Community 2510)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, PBSResearchKitForgeEnablerNode, GetFacilityType()

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 2506 - "Entity (Community 2506)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host.Requests, RequestHandlerFactory.cs, RequestHandlerFactory.cs

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, Perpetuum.Accounting, AccountTransactionType.cs

### Community 2519 - "Entity (Community 2519)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2515 - "Entity (Community 2515)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2516 - "Entity (Community 2516)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, AccessLevel.cs, Perpetuum

### Community 2517 - "Entity (Community 2517)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, ZoneSaveLayer(), SaveZoneLayers()

### Community 2512 - "Entity (Community 2512)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, PBSProductionFacilityNodeHelper(), if()

### Community 2518 - "Entity (Community 2518)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs, PBSConnectionType.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, Perpetuum.Accounting.Characters, CharacterConstants.cs

### Community 2511 - "Entity (Community 2511)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, OnRemoveClick(), if()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host, HostState.cs, HostState.cs

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, UnitStateFlags.cs, Perpetuum.Units

### Community 2576 - "Entity (Community 2576)"
Cohesion: 1.00
Nodes (3): MessageConstants.cs, Perpetuum, MessageConstants.cs

### Community 2578 - "Entity (Community 2578)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, ClosestWalkablePositionFinder(), if()

### Community 2580 - "Entity (Community 2580)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, UnitDataType.cs, Perpetuum.Units

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, Position(), if()

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Artifacts.Repositories, ArtifactReadMode.cs, ArtifactReadMode.cs

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, ArtifactLootGenerator(), if()

### Community 2583 - "Entity (Community 2583)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, if(), NonPersistentArtifactGenerator()

### Community 2573 - "Entity (Community 2573)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, UpdatePacketControl.cs, Perpetuum.Units

### Community 2574 - "Entity (Community 2574)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, ChannelNotify.cs, Perpetuum.Services.Channels

### Community 2575 - "Entity (Community 2575)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, MissionPayOutLogEntry(), foreach()

### Community 2571 - "Entity (Community 2571)"
Cohesion: 1.00
Nodes (3): LockType.cs, LockType.cs, Perpetuum.Zones.Locking

### Community 2570 - "Entity (Community 2570)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockState.cs, LockState.cs

### Community 2577 - "Entity (Community 2577)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs, EquipmentSetRow.cs

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, ChannelType.cs, Perpetuum.Services.Channels

### Community 2572 - "Entity (Community 2572)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, FixIDGenerator(), GetNextID()

### Community 2715 - "Entity (Community 2715)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, MiningProbeRangeProperty(), if()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (3): GangRole.cs, Perpetuum.Groups.Gangs, GangRole.cs

### Community 2705 - "Entity (Community 2705)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, CheckRoamingConditions(), if()

### Community 2695 - "Entity (Community 2695)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, if(), ItemErrorNotifier()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, if(), PropertyModifierCollection()

### Community 2712 - "Entity (Community 2712)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, AccountUpdate(), if()

### Community 2697 - "Entity (Community 2697)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, if(), GangUpdatePacketBuilder()

### Community 2707 - "Entity (Community 2707)"
Cohesion: 0.67
Nodes (3): StackTo.cs, if(), using()

### Community 2708 - "Entity (Community 2708)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers

### Community 2700 - "Entity (Community 2700)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, Perpetuum.Groups.Corporations, CorporationRole.cs

### Community 2703 - "Entity (Community 2703)"
Cohesion: 1.00
Nodes (3): LogType.cs, Perpetuum.Services.TechTree, LogType.cs

### Community 2693 - "Entity (Community 2693)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2702 - "Entity (Community 2702)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, AllianceRole.cs, Perpetuum.Groups.Alliances

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2714 - "Entity (Community 2714)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, MobileTeleportDeployer(), return()

### Community 2701 - "Entity (Community 2701)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs

### Community 2704 - "Entity (Community 2704)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, if(), using()

### Community 2696 - "Entity (Community 2696)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, Create(), MineralNodeGeneratorFactory()

### Community 2709 - "Entity (Community 2709)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, if(), MarketRemoveItems()

### Community 2711 - "Entity (Community 2711)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, using(), if()

### Community 2706 - "Entity (Community 2706)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, foreach(), if()

### Community 2713 - "Entity (Community 2713)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs

### Community 2710 - "Entity (Community 2710)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2692 - "Entity (Community 2692)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, if(), SetIntrusionSiteMessage()

### Community 2560 - "Entity (Community 2560)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, if(), FalloffProperty()

### Community 2561 - "Entity (Community 2561)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, SendMessage(), using()

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, IntrusionEvents.cs, IntrusionEvents.cs

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, AddEffectModifier(), MiningAmountModifierProperty()

### Community 2562 - "Entity (Community 2562)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, CycleTimeProperty(), if()

### Community 2563 - "Entity (Community 2563)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, Perpetuum.Zones.Intrusion, StabilityBonusType.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, foreach(), ModulePropertyModifiersReader()

### Community 2556 - "Entity (Community 2556)"
Cohesion: 0.67
Nodes (3): EngineeringRemoteControllerModule.cs, EngineeringRemoteControllerModule(), AddProperty()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2564 - "Entity (Community 2564)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2568 - "Entity (Community 2568)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, if(), PerpetuumException()

### Community 2555 - "Entity (Community 2555)"
Cohesion: 0.67
Nodes (3): IndustrialRemoteControllerModule.cs, AddProperty(), IndustrialRemoteControllerModule()

### Community 2554 - "Entity (Community 2554)"
Cohesion: 0.67
Nodes (3): SupportRemoteControllerModule.cs, SupportRemoteControllerModule(), AddProperty()

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, TerraformDirection.cs, Perpetuum.Zones.Locking.Locks

### Community 2553 - "Entity (Community 2553)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, SetMemberRole(), JoinChannel()

### Community 2566 - "Entity (Community 2566)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, TeleportGetChannelList(), if()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2480 - "Entity (Community 2480)"
Cohesion: 1.00
Nodes (3): EntityDbState.cs, Perpetuum.EntityFramework, EntityDbState.cs

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, if(), foreach()

### Community 2489 - "Entity (Community 2489)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, AltitudeLayer(), GetAltitudeAsDouble()

### Community 2482 - "Entity (Community 2482)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, ConverterExtensions.cs, Perpetuum.Converters

### Community 2479 - "Entity (Community 2479)"
Cohesion: 1.00
Nodes (3): Perpetuum, EpForActivityType.cs, EpForActivityType.cs

### Community 2488 - "Entity (Community 2488)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, MaterialType.cs, Perpetuum.Zones.Terrains.Materials

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): Perpetuum.Collections.Spatial, GridDistricts.cs, GridDistricts.cs

### Community 2478 - "Entity (Community 2478)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, Perpetuum.GenXY, GenxyToken.cs

### Community 2477 - "Entity (Community 2477)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, if(), Get()

### Community 2486 - "Entity (Community 2486)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs, MineralExtractionType.cs

### Community 2484 - "Entity (Community 2484)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneEnterType.cs, ZoneEnterType.cs

### Community 2490 - "Entity (Community 2490)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers

### Community 2498 - "Entity (Community 2498)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2502 - "Entity (Community 2502)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, Perpetuum.AdminTool.NewItem, BasicPanelMode.cs

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem

### Community 2493 - "Entity (Community 2493)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2500 - "Entity (Community 2500)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2497 - "Entity (Community 2497)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, Perpetuum.Services.Seasons, SeasonActivityType.cs

### Community 2501 - "Entity (Community 2501)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, EnergyTransfererModule(), if()

### Community 2495 - "Entity (Community 2495)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcTemplateType.cs, NpcTemplateType.cs

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, Perpetuum.Zones.NpcSystem, NpcSpecialType.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs

### Community 2492 - "Entity (Community 2492)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, PresetCorporationRoles.cs, Perpetuum.Groups.Corporations

### Community 2503 - "Entity (Community 2503)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Keywords.cs, Perpetuum

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, Perpetuum.Reactive, ObservableExtensions.cs

### Community 2447 - "Entity (Community 2447)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, Perpetuum, AccessRoles.cs

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, if(), SelfDestructModule()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, CreateWithRandomEID(), Create()

### Community 2551 - "Entity (Community 2551)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments, TransportAssignmentEvent.cs

### Community 2537 - "Entity (Community 2537)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2538 - "Entity (Community 2538)"
Cohesion: 1.00
Nodes (3): Faction.cs, Perpetuum.Zones.NpcSystem, Faction.cs

### Community 2543 - "Entity (Community 2543)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, PresetChannelRoles.cs, Perpetuum.Services.Channels

### Community 2542 - "Entity (Community 2542)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine, MissionEnums.cs, MissionEnums.cs

### Community 2540 - "Entity (Community 2540)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, Perpetuum, foreach()

### Community 2545 - "Entity (Community 2545)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, if(), EnergyVampireModule()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, Perpetuum.Accounting, AccountExtensionPenaltyType.cs

### Community 2549 - "Entity (Community 2549)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, if(), NormalizeDirection()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelMemberRole.cs, ChannelMemberRole.cs

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, RelayState.cs, RelayState.cs

### Community 2725 - "Entity (Community 2725)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, SeasonScoringMode.cs, Perpetuum.Services.Seasons

### Community 2729 - "Entity (Community 2729)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2722 - "Entity (Community 2722)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, SeasonServiceLocator.cs, Perpetuum.Services.Seasons

### Community 2727 - "Entity (Community 2727)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, AppendRobotProperties(), RobotInfoPacketBuilder()

### Community 2726 - "Entity (Community 2726)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2721 - "Entity (Community 2721)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 2723 - "Entity (Community 2723)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, TechTreePointType.cs, Perpetuum.ExportedTypes

### Community 2728 - "Entity (Community 2728)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, if(), PlayerMovement()

### Community 2724 - "Entity (Community 2724)"
Cohesion: 1.00
Nodes (3): TierType.cs, TierType.cs, Perpetuum.ExportedTypes

### Community 2719 - "Entity (Community 2719)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreeGroup.cs, TechTreeGroup.cs

### Community 2720 - "Entity (Community 2720)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, PBSEventType.cs, Perpetuum.Zones.PBS

### Community 2718 - "Entity (Community 2718)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, MarketPriceCollector(), if()

### Community 2717 - "Entity (Community 2717)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, RemoteChannel(), if()

### Community 2716 - "Entity (Community 2716)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2465 - "File (Community 2465)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2469 - "Entity (Community 2469)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, if(), foreach()

### Community 2468 - "Entity (Community 2468)"
Cohesion: 0.67
Nodes (3): HunterRemoteControllerModule.cs, AddProperty(), HunterRemoteControllerModule()

### Community 2473 - "Entity (Community 2473)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): StaleOnlineFlagCensusTests.cs, StaleOnlineFlagCensus(), StaleOnlineFlagCensusTests()

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AssaultRemoteControllerModule(), AddProperty()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, if(), EnergyNeutralizerModule()

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, CombatLogType.cs, CombatLogType.cs

### Community 2467 - "Entity (Community 2467)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, foreach(), if()

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, ZonePositionFinder(), Perpetuum.Zones.Finders

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, AddProperty(), TacticalRemoteControllerModule()

### Community 2475 - "Entity (Community 2475)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, if(), return()

### Community 2464 - "Entity (Community 2464)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, ServerMessageRecipient.cs, Perpetuum.Services.Relay

### Community 2470 - "Entity (Community 2470)"
Cohesion: 1.00
Nodes (3): Perpetuum, ErrorCodes.cs, ErrorCodes.cs

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, BuildDeleteLeaderboardReward(), RawSqlChange()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, if(), StaticExpiringFlock()

### Community 2643 - "Entity (Community 2643)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, Perpetuum.Zones.Scanning, MaterialProbeType.cs

### Community 2628 - "Entity (Community 2628)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, ExtensionNames.cs, Perpetuum.ExportedTypes

### Community 2629 - "Entity (Community 2629)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, if(), AggressorAI()

### Community 2646 - "Entity (Community 2646)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, ResearchCostRow.cs, ResearchCostRow.cs

### Community 2644 - "Entity (Community 2644)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, Perpetuum.Zones.Terrains, TerrainControlFlags.cs

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, ZoneType.cs, Perpetuum.Zones

### Community 2642 - "Entity (Community 2642)"
Cohesion: 0.67
Nodes (3): Scanner.Npc.cs, SendNpcScanDoodle(), if()

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, BlockingFlags.cs, Perpetuum.Zones.Terrains

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, LayerType.cs, LayerType.cs

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): ITerraformHandler.cs, ITerraformHandler.cs, Perpetuum.Zones.Terrains.Terraforming

### Community 2630 - "Entity (Community 2630)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs

### Community 2626 - "Entity (Community 2626)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2639 - "Entity (Community 2639)"
Cohesion: 1.00
Nodes (3): GroundType.cs, Perpetuum.Zones.Terrains, GroundType.cs

### Community 2631 - "Entity (Community 2631)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, OnPropertyChanged(), if()

### Community 2627 - "Entity (Community 2627)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, if(), BaseSetDockingRights()

### Community 2637 - "Entity (Community 2637)"
Cohesion: 0.67
Nodes (3): SentryTurretRetreatAI.cs, SentryTurretRetreatAI(), if()

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (3): TerrainCondition.cs, Perpetuum.Zones.Terrains, TerrainCondition.cs

### Community 2641 - "Entity (Community 2641)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): ZoneExitType.cs, ZoneExitType.cs, Perpetuum.Zones

### Community 2645 - "Entity (Community 2645)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, OnPropertyChanged(), if()

### Community 2653 - "Entity (Community 2653)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, foreach(), if()

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2651 - "Entity (Community 2651)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, if(), foreach()

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): PinSlot.cs, Perpetuum.Services.EventServices.EventMessages, PinSlot.cs

### Community 2659 - "Entity (Community 2659)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, if(), PortalSpawner()

### Community 2666 - "Entity (Community 2666)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs, DefinitionConfigRow.cs

### Community 2652 - "Entity (Community 2652)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs, NewEntityViewModel.cs

### Community 2665 - "Entity (Community 2665)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs

### Community 2663 - "Entity (Community 2663)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, AggregateField.cs, Perpetuum.ExportedTypes

### Community 2661 - "Entity (Community 2661)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs

### Community 2658 - "Entity (Community 2658)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2667 - "Entity (Community 2667)"
Cohesion: 1.00
Nodes (3): PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs

### Community 2662 - "Entity (Community 2662)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, if(), foreach()

### Community 2657 - "Entity (Community 2657)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, Perpetuum.AdminTool.NewRobot, NewBonusRow.cs

### Community 2654 - "Entity (Community 2654)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, Perpetuum.AdminTool.Translations, NameOf()

### Community 2650 - "Entity (Community 2650)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, if(), foreach()

### Community 2656 - "Entity (Community 2656)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, NpcState.cs, NpcState.cs

### Community 2668 - "Entity (Community 2668)"
Cohesion: 0.67
Nodes (3): LoggersModule.cs, if(), return()

### Community 2649 - "Entity (Community 2649)"
Cohesion: 1.00
Nodes (3): SapState.cs, Perpetuum.Services.EventServices.EventMessages, SapState.cs

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, ApplyMode.cs, Perpetuum.AdminTool.Settings

### Community 2660 - "Entity (Community 2660)"
Cohesion: 1.00
Nodes (3): EventType.cs, Perpetuum.Services.EventServices, EventType.cs

### Community 2647 - "Entity (Community 2647)"
Cohesion: 1.00
Nodes (3): EffectType.cs, EffectType.cs, Perpetuum.ExportedTypes

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, PathMovement(), if()

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs

### Community 2614 - "Entity (Community 2614)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, SortChildren(), foreach()

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, RebuildColumns(), if()

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules.Weapons, DamageType.cs, DamageType.cs

### Community 2617 - "Entity (Community 2617)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs, EnablerExtensionRow.cs

### Community 2607 - "Entity (Community 2607)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, CharacterDefaultExtensionHelper(), IsStartingExtension()

### Community 2609 - "Entity (Community 2609)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, if(), StaticSpawnState()

### Community 2622 - "Entity (Community 2622)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, Perpetuum.Zones.PBS, CoreAcceptHandler.cs

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): Perpetuum.PathFinders, PathFinderNodeType.cs, PathFinderNodeType.cs

### Community 2623 - "Entity (Community 2623)"
Cohesion: 1.00
Nodes (3): TurretType.cs, TurretType.cs, Perpetuum.Zones.RemoteControl

### Community 2621 - "Entity (Community 2621)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, CorporationSetMemberRole(), if()

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): BeamType.cs, BeamType.cs, Perpetuum.ExportedTypes

### Community 2618 - "Entity (Community 2618)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, Perpetuum.AdminTool.NewItem, NewComponentRow.cs

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, Perpetuum.ExportedTypes, EffectCategory.cs

### Community 2624 - "Entity (Community 2624)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, Perpetuum.AdminTool.NewItem, NewStatRow.cs

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2611 - "Entity (Community 2611)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, Issue039InsuranceTransactionTests(), InvokeRefresh()

### Community 2451 - "Entity (Community 2451)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Perpetuum, Stubs.cs

### Community 2459 - "Entity (Community 2459)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageType.cs, ServerMessageType.cs

### Community 2460 - "Entity (Community 2460)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, GenxyVersion.cs, Perpetuum.Common

### Community 2455 - "Entity (Community 2455)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, CorporationDocumentType.cs, Perpetuum.Groups.Corporations

### Community 2453 - "Entity (Community 2453)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, Perpetuum, CopyToPointer()

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, Visit(), PackItem()

### Community 2454 - "Entity (Community 2454)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relics.Relics, Relic.cs, Relic.cs

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): AccountState.cs, Perpetuum.Accounting, AccountState.cs

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, Perpetuum.Zones.CombatLogs, CombatEventHandler.cs

### Community 2452 - "Entity (Community 2452)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, Perpetuum.Services.ProductionEngine, ProductionEnums.cs

### Community 2456 - "Entity (Community 2456)"
Cohesion: 1.00
Nodes (3): Perpetuum.Containers, ContainerAccess.cs, ContainerAccess.cs

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): TransactionType.cs, Perpetuum.Common.Loggers.Transaction, TransactionType.cs

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2593 - "Entity (Community 2593)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, TechTreePointsHandler(), if()

### Community 2590 - "Entity (Community 2590)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, CharacterSocialExtensions.cs, CharacterSocialExtensions.cs

### Community 2601 - "Entity (Community 2601)"
Cohesion: 1.00
Nodes (3): MailType.cs, MailType.cs, Perpetuum.Services.Mail

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs

### Community 2603 - "Entity (Community 2603)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, LootContainerType.cs, Perpetuum.Services.Looting

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): BeamState.cs, Perpetuum.Zones.Beams, BeamState.cs

### Community 2599 - "Entity (Community 2599)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, if(), CorporationLeave()

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, RechargeCore(), if()

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Trading, TradeState.cs, TradeState.cs

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, PreMadeMailNames.cs, Perpetuum.Services.Mail

### Community 2591 - "Entity (Community 2591)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, ArtifactScannerFactory(), foreach()

### Community 2598 - "Entity (Community 2598)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, if(), MarketCreateSellOrder()

### Community 2605 - "Entity (Community 2605)"
Cohesion: 1.00
Nodes (3): InsuranceType.cs, Perpetuum.Services.Insurance, InsuranceType.cs

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, Perpetuum.Units, UnitUpdateTypes.cs

### Community 2588 - "Entity (Community 2588)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2597 - "Entity (Community 2597)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2602 - "Entity (Community 2602)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailFolder.cs, MailFolder.cs

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs, IndustrialValueType.cs

### Community 2526 - "Entity (Community 2526)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs

### Community 2524 - "Entity (Community 2524)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, HunterRetreatAI(), if()

### Community 2536 - "Entity (Community 2536)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs

### Community 2532 - "Entity (Community 2532)"
Cohesion: 1.00
Nodes (3): Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs

### Community 2531 - "Entity (Community 2531)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, if(), SparkRemove()

### Community 2528 - "Entity (Community 2528)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, GetAllProducts(), MtProductHelper()

### Community 2530 - "Entity (Community 2530)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2535 - "Entity (Community 2535)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, DefinitionNames.cs, Perpetuum.ExportedTypes

### Community 2534 - "Entity (Community 2534)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEnergyState.cs, PBSEnergyState.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, SparkUnlock(), if()

### Community 2533 - "Entity (Community 2533)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, Perpetuum.Zones.PBS, PBSLogType.cs

### Community 2525 - "Entity (Community 2525)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, RoamingFlock(), if()

### Community 2739 - "Entity (Community 2739)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2742 - "Entity (Community 2742)"
Cohesion: 1.00
Nodes (2): StreamExtensions.cs, if()

### Community 2731 - "Entity (Community 2731)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2736 - "Entity (Community 2736)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2730 - "Entity (Community 2730)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2733 - "Entity (Community 2733)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2738 - "Entity (Community 2738)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2735 - "Entity (Community 2735)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2741 - "Entity (Community 2741)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2744 - "Entity (Community 2744)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2734 - "Entity (Community 2734)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2745 - "Entity (Community 2745)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2746 - "Entity (Community 2746)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2737 - "Entity (Community 2737)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2740 - "Entity (Community 2740)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2743 - "Entity (Community 2743)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2732 - "File (Community 2732)"
Cohesion: 1.00
Nodes (2): LogType.cs, Perpetuum.Log

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

