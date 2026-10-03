# Graph Report - src  (2026-10-03)

## Summary
- 20731 nodes · 35017 edges · 2736 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `ILootItemRepository` - 3 edges
2. `RelocateItems` - 3 edges
3. `EquipmentSetRepository` - 3 edges
4. `LootItemRepository` - 3 edges
5. `UnstackAmount` - 3 edges
6. `PackItems` - 3 edges
7. `ListContainer` - 3 edges
8. `IWeatherService` - 3 edges
9. `UnpackItems` - 3 edges
10. `Perpetuum.Zones.LootContainers` - 2 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (75): AdminCommandHandlers.cs, RenameCorp(), RemoveFromChannel(), ZoneSetPlantSpeed(), ZoneSetPlantMode(), ZoneSetLayerWithBitMap(), ZoneDisableDegrade(), ZoneDeleteDecor() (+67 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, WriteRobotComponent(), Visit(), using(), SendRefreshUnitPacket(), RemoveFromZone(), return() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, ForceAddParticipant(), FilterUnwantedComponents(), FilterParticipants(), CollectTargetsWithDefinitionsToDeliverInCurrentState(), CollectTargetsByType(), CollectRewardByTargets(), CollectCompletedTargets() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, CorporationWallet(), CompareTo(), GetHomeBaseOrCurrentBase(), GetHashCode(), GetFullProfile(), GetExtensionLevelSummaryByName(), GetExtensionLevel() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, EnlistTransaction(), EnableSelfTeleport(), OnTileChanged(), OnRemovedFromZone(), UpdateVisibilityOf(), WriteFQLog(), OnUnitVisibilityUpdated() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, TryCopyQuantityFromPrimaryLink(), ToDictionary(), TryCopyDefinitionFromPrimaryLinkedTarget(), SetSecondaryDefinitionFromMissionItemsPool(), ScanMineralRandomTarget(), SetLockedNpcEids() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, GetMaxmemberByCharacter(), GetMaximumRegisteredProbesAmount(), GetMembersByRole(), GetMemberRole(), GetInfoDictionaryForMember(), GetHangar() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, ResetOwner(), SendLootListToPlayer(), SendPacketToLooters(), SetPinCode(), SetOwner() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, ScanMaterialZoneTarget(), ScanMaterialEventInfo(), GetRange(), GetPosition(), CanHandleMissionEvent(), AlarmSwitchZoneTarget() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, ParseEscapedString(), if(), ParseArea(), Decode(), Area(), DateTime() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, return(), Perpetuum.Accounting, PerpetuumException(), AddExtensionPoints(), AccountTransactionLogEvent(), CalculateBoostedExtensionPoint() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, OnDispose(), OnDisconnected(), HandleModuleUse(), HandleLockUnit(), HandleGetMyRobotInfo(), HandleGetModuleInfo(), EnqueueLayerUpdates() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, CreateTargetFromConfigRecord(), ArgumentOutOfRangeException(), RandomPointMissionTarget(), PrototypeMissionTarget(), SubmitItemMissionTarget(), SpawnItemRandomTarget() (+37 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, LookUpPrimaryDefinitionOrSelectNpcDefinition(), LookUpPrimaryDefinitionOrSelectMineralDefinition(), CheckMineralAsPrimaryDefinition(), CheckIfLinksAreScaled(), AcceptVisitor(), GetSourceTargetForPrimaryAndSolve(), GetRandomNpcMinimum() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.05
Nodes (44): Outpost.cs, GetSAPInfoDictionary(), GetOwnershipInfo(), GetOwnershipPrivateInfo(), OnSAPTakeOver(), OnEnterZone(), SelectNextIntrusionStartTime(), SAPInfo() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, DoResearchKitMerge(), CreateWithRandomEID(), GetFacilityInfo(), GetAdditiveComponentForPoints(), GetAdditiveComponentForTime(), GetPointExtensionBonus() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, ContainsInvite(), catch(), CleanUpCharacterLeave(), IsInJoinOrLeave(), InformCorporationMemberTransferred(), InviteCycle() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, CheckSlopeInRadiusWithBeams(), catch(), GetNearestPosition(), GetFullLootFromBase(), GetMinimalDistance(), GetLootFromCapsule(), IsUnitOrEggOwnedByCorp() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, ActivityEvent(), AbortProductionsForOneCharacter(), EnqueueNextRoundProduction(), CalculateEp(), CheckTargetDefinitionAndThrowIfFailed(), GenerateReturningRandomComponentsResult(), ForceEndAllProduction() (+36 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, AdvanceTarget_MassProduce(), AdvanceTarget_LootItem(), AdvanceTarget_LockUnit(), AdvanceTarget_KillDefinition_IncreaseOnly(), WriteSuccessInfo(), ToString(), WriteMissionTargetToSql() (+35 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, CalculateReinforceEnd(), AddToDictionary(), catch(), Enter(), default(), DoReinforceEndCheck() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, GetBonusMultiplierDictionary(), GetCorporationPostFixByMissionCategory(), GetCompleteMissionLine(), GetMissionCategoryByType(), GetLocationByEid(), GetMaximumPeriod(), GetLocationById() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionTarget_dock_in(), Visit_MissionTarget_find_artifact(), Visit_MissionTarget_fetch_item(), Visit_MissionTarget_drill_mineral(), Visit_MissionTarget_loot_item(), Visit_MissionTarget_kill_definition() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, ClearVendorItems(), CreateBuyOrder(), AutoProcessSellorders(), foreach(), for(), CreateSellOrder(), CreateWithRandomEID() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, TrashMe(), ToDictionary(), TakeOver(), switch(), SetDeconstructionRight(), SetOnlineStatus() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.05
Nodes (37): Position.cs, ToCellCoord(), SqrDistance3D(), RotateCWWithTurns(), RotateAroundOrigo(), Rotate90CW(), Rotate90CCW(), Perpetuum.Zones (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, using(), UnloadAmmo(), switch(), SwitchTo(), SendModuleStateToPlayer(), ResetTimer() (+29 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, ComputeParticipantBonusMultiplier(), CollectComponentsForCPRG(), CollectIncompleteTargetsByType(), CleanUpAllTargets(), WriteSuccessLogToSqlAllTargets(), WriteFailure(), WriteParticipant() (+28 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): Robot.cs, VisitRobotInventory(), UseItem(), VisitRobotComponents(), VisitModules(), UpdateVisibilityOf(), Perpetuum.Robots, Robot() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, Start(), using(), SignIn(), SessionConnection(), SessionEventHandler(), Session() (+26 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, Read(), NextResult(), Perpetuum.Tests.Fakes.Data, IsDBNull(), if(), IndexOutOfRangeException() (+25 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, WriteLog(), ToDictionary(), Visit(), SendEventToNetwork(), RemoveConnectedObject(), return() (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreateWallMap(), CreateSlopeBitmap(), CreateStructuresMap(), CreatePlayersMap(), CreateNPCMap(), CreatePlantsMap(), CreateNewFlagsMap() (+24 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, IsTargetNameTaken(), GetClone(), InsertMissionTargetSpot(), InsertMissionTargetForStructure(), UpdatePositionById(), while(), UpdatePositionByStructureEid() (+24 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, Perpetuum.Services.Seasons, ProcessSeasonEnd(), RecordActivity(), NotifySeasonStarted(), OnCharacterLogin(), if() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): SeasonRepository.cs, AddObjective(), AddActivityRate(), AddLeaderboardReward(), TryMarkAnnouncementMailSent(), season_tier_claims(), SetSeasonActive(), MarkObjectiveBonusAwarded() (+24 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): Mill.cs, CalculateFinalTimeMultiplier(), CalculateFinalProductionTimeSeconds(), CalculateFinalMaterialMultiplier(), RemoveStorage(), TryNextRound(), using(), QueryMaterialAndTime() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, Perpetuum.Services.ProductionEngine, LoadById(), LoadByIdAndCharacterAndFacility(), IsDeletable(), GetTimePoints(), IsAtZero(), GetMaterialAmountMultiplier() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, TryJoinChannel(), ToDictionary(), OnDeleteFromDb(), Perpetuum.Units.DockingBases, JoinChannel(), IsInRangeOf3D() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, AddAssistThreat(), AcceptVisitor(), CanAddThreatTo(), CalculateCombatRange(), CalculateMaxCombatRange(), HasFriendsNeedingSupport(), GetSupportCandidates() (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, SetConfig(), RiftActivator, Rift(), RiftNpcGroupInfo, TryActivate(), UseItem() (+23 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, AtEnd(), AppendUtf8String(), AppendUInt64Array(), AppendUShort(), Skip(), ReadToEnd(), ReadUShort() (+22 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): Outpost.cs, WriteNextIntrusionStartTimeToDb(), values(), SetProductionPoints(), using(), SetDockingControlDetails(), RefreshEffectBonus(), SendSiteInfoToOnlineCharacters() (+22 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, TryCollectCoreConsumption(), SetProductionFacilityNodeHelper(), SendMessageToProductionEngineOnConnection(), ToDictionary(), RefreshInfo(), Perpetuum.Zones.PBS.ProductionNodes (+21 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, SendFacilityInfo(), SetConnected(), ReturnReservedItems(), RemoveStorage(), Perpetuum.Services.ProductionEngine.Facilities, RealMaxSlotsPerCharacter(), ProductionFacility() (+21 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, GetPrimaryLock(), GetLockByPosition(), GetLockByUnit(), GetLockByPositionString(), foreach(), CancelLock() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, MissionTargetProduction(), MassproduceMissionTarget(), MissionTargetRunsOnZone(), UseItemsupplyMissionTarget(), SummonNpcEggMissionTarget(), TeleportMissionTarget() (+20 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, PerpetuumException(), Perpetuum.Services.MissionEngine.TransportAssignments, GetTransportStorageEid(), ManualDeliverTransportAssignment(), GetRunningTransportAssignmentWrapperEids(), GetRunningTransportAssignments(), GetRunningTransportAssignmentsByBaseEid() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, UpdatePrice(), Update(), Perpetuum.Services.MarketEngine, NotImplementedException(), Insert(), MarketOrderRepository() (+20 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, GetProbeRegistrationInfo(), GetAllPossibleMembersToInfom(), GetDespawnHelper(), GetNoticedUnits(), return(), Perpetuum.Zones.ProximityProbes, OnUpdateToDb() (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, OnMemberRemoved(), GetVotes(), IsMember(), Leave(), SetVoteTopic(), StartVote(), Transfer() (+19 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, dictionaryBuilder(), catch(), AdvanceBonusInGang(), AddToFinishedMissions(), ProcessOneAdvancedTarget(), ProcessAdvamcementForOneTarget() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, catch(), CancelLogout(), BeamsMonitor(), WritePacketLog(), ZoneSession(), HandleClosingSocket(), HandleAuth() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, Perpetuum.Zones.PBS, return(), SendNodeDead(), IPBSUsesCore, IsFullyConstructed(), IsReinforced() (+19 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.08
Nodes (26): Character.cs, GetPlayerRobotFromZone(), GetExtensionsBonusSummary(), GetExtensionBonusWithPrerequiredExtensions(), GetExtensions(), GetCacheKey(), Get(), Equals() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): Zone.cs, GetUnit(), GetPlayer(), GetSessionByCharacter(), Zone(), ToString(), Stop(), Update() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, GetNewBulletinEntries(), GetEntryOwner(), GetBulletinList(), GetBulletinEntries(), select(), return() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): Container.cs, RemoveItemByDefinition(), RemoveItemFromTree(), SelectDamagedItems(), CheckAccess(), AcceptVisitor(), AddChild(), RebuildTree() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, CancelProduction(), CalculateMaterialMultiplier(), CalculatePrototypeTimeSeconds(), CalculatePrototypePrice(), foreach(), EndProduction() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, foreach(), DeleteViewerByDocumentId(), CorporationDocumentViewer, CheckRegisteredAccess(), OnDocumentTransfer(), if() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertExpandoObject(), ConvertDictionary(), ConvertDecimalArray(), ConvertDecimal(), ConvertColor(), ConvertDateTime(), ConvertByteArray() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, UnBan(), Talk(), SetTopic(), SetPassword(), OnSessionAdded(), LeaveAllChannels(), KickOrBan() (+18 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, cast(), CalculateDurationSeconds(), WriteLog(), Perpetuum.Services.ProductionEngine, InsertProductionInProgess(), IProductionInProgressRepository, LoadReservedItems() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, TryParseHHmm(), AddTierRow(), ApplyTimeText(), Back(), BuildSeasonScript(), RemoveObjectiveRow(), RawSqlChange() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): SAP.cs, AddToZone(), AcceptVisitor(), GetCorporationTopScores(), BuildSAPInfoPacket(), AppendPlayerTopScoresToPacket(), GetCorporationScores(), IntrusionCorporationScore() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (25): Entity.cs, RemoveChild(), OnUpdateToDb(), RebuildTree(), Perpetuum.EntityFramework, OnDynamicPropertiesUpdated(), LoadParentEntity(), OnDeleteFromDb() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, TryCopyDefinitionFromPrimaryLinkedTarget(), SetPrimaryDefinitionFromItemPools(), SetSecondaryDefinitionFromMissionItemsPool(), SetTargetPosition_RandomTarget(), while(), ScalePlantFruitAmount(), ProcessMyQuantity() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, return(), PublishMessage(), Perpetuum.Zones.NpcSystem, SpawnPortal(), OnSafeDespawn(), OnDeath() (+17 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, return(), SeasonDetailViewModel(), SaveGeneral(), LoadAsync(), ExportAsync(), Deactivate(), CanExport() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, ThrowIfNotType_returns_the_cast_value_and_rejects_the_wrong_type(), ThrowIfLess_throws_only_when_strictly_less(), ThrowIfLessOrEqual_throws_at_and_below_the_comparer(), ThrowIfNotNull_invokes_the_exception_action_before_throwing(), ThrowIfNotNull_throws_when_the_value_is_present(), ThrowIfError_invokes_the_exception_action_before_throwing() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, OnOnlineStatusChanged(), OnDead(), OnInsertToDb(), OnEnterZone(), SetReinforceHandler(), SendNodeUpdate() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, ResetState(), ScanZone(), SetSpeedLow(), SetSpeedHigh(), while(), Stop() (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, for(), DecreaseBonus(), FindMissionInProgressByMissionId(), Factory(), FindMissionInProgressByMissionGuid(), MissionBonus(), MissionInProgressCollector() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, while(), UpdateIndustrialTarget(), ToRetreatIndustrialDroneAI(), UpdatePrimaryTarget(), Update(), SetPrimaryDwellTime() (+16 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, values(), Vote(), UpdateTopic(), ToDictionary(), VoteHandler, Perpetuum.Groups.Corporations (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, AccuracyInfo, GenerateMissionSpots(), FillEllipseOnPoint(), foreach(), for(), DrawEllipseOnPoint() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, LeaveChannel(), Perpetuum.Services.Channels, PinnedAnnouncement(), LeaveAllChannels(), GetChannelsByMember(), IChannelManager (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, AddProperty(), AcceptVisitor(), DoAction(), DoDamageToPosition(), GenerateHeat(), GetCleanDamages() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, UpdateAllProperties(), RobotComponent(), ToDictionary(), Update(), MakeSlotFree(), IsUsedSlot(), IsValidSlotTo() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, WriteLog(), UpdateHostile(), SetPrimaryDwellTime(), TryMakeFreeLockSlotFor(), Update(), SelectPrimaryTarget(), IsValidAttackPosition() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, OnSpawned(), OnExit(), OnEnter(), IsInRange(), NullRoamingState() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, while(), MissionUpdateOnTileChange(), ResetMissionHandler(), Perpetuum.Services.MissionEngine, MissionNew(), CurrentTargetsByType(), Factory() (+15 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.18
Nodes (22): FileSystem.cs, FileSystem.cs, WriteAllBytesAndMD5(), using(), WriteAllBytes(), while(), WriteAllLines(), if() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, ToDictionary(), SendAmmoUpdatePacketToPlayer(), Perpetuum.Modules, switch(), UpdateAllProperties(), Update(), UpdateRelatedProperties() (+14 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, StartResearch(), ReturnReservedItems(), ResearchLab, RealMaxSlotsPerCharacter(), Perpetuum.Services.ProductionEngine.Facilities, RemoveStorage(), MoveItemsToStorage() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, ToDictionary(), PostCoreSubtract(), Perpetuum.Zones.PBS.EffectNodes, return(), OnEnterZone(), GetTargetUnits(), GetDebugInfo() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, RemoveAll(), select(), SendEmptyCorporationInsuranceList(), CheckInsuranceOnDeath(), AddInsurance(), GetConditions(), foreach() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, catch(), AddItem(), AddLogEntry(), AcceptVisitor(), ReloadItems(), Perpetuum.Groups.Corporations, OnInsertToDb() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, InitProductionDescriptions(), IsProducible(), PerpetuumException(), LoadProductionsInProgress(), RemoveFacilityFromCache(), RemoveFromRunningProductions(), InitLoadFacilities() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, TileUpdateInfo(), UnsubscribeLayerUpdatedEvents(), TerrainUpdateMonitor(), switch(), TerrainUpdateInfo(), Perpetuum.Zones.Terrains (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): Player.cs, using(), UpdateCombat(), UpdateVisibility(), switch(), SendError(), ResurrectAndLoseCargo(), SaveCombatLog() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, catch(), select(), Perpetuum.Services.MarketEngine, TryGetDockingBaseEidForMarketEid(), MarketHandler(), if() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals, OnDecrease(), OnExpired(), OnUpdated(), MineralNode(), HasValue() (+14 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, var(), while(), return(), AddTiersAsync(), AddSeasonMergeAsync(), AddPackageItemsMergeAsync() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Perpetuum.Services.MissionEngine.MissionTargets, Init(), GetRewardMultiplierByLevel(), CalculateReward(), Visit_MissionTarget_RND_find_artifact(), Visit_MissionTarget(), PerpetuumException() (+13 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, PerpetuumException(), MissionDataCache(), InitPossibleMinerals(), InitMissionResolveInfos(), CheckSuccessAndFailMissions(), ChechBranchingMissionTargets(), GetAmountPerCycleByMineralDefinition() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): Item.cs, return(), OnPropertyChanged(), PropertyModifierCollectionFactory(), Perpetuum.Items, UpdateRelatedProperties(), ToDictionary(), StackToOrThrow() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, catch(), AddNewMissionInProgress(), AdministrateNewMission(), CacheRunningMissions(), UpdateExpiredMissions(), UpdateExpiredBonus(), SpawnStartItemsForConfigMissions() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, WarmUpRawCoreState(), WarmUpCoreUserNodeState(), Init(), ICoreUseHandler, IEnergyStateFactory, IEnergyState, CreateActiveEnergyState() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, LogTransaction(), IAccountManager, InsertExtensionRemoveLog(), InsertPenaltyPoint(), UnlockEpAndReset(), Perpetuum.Accounting (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, GetTransmitRadius(), IsPlaceableOutsideOfDockingbaseRange(), IsPlayer(), IsCoreFull(), GetTransferEfficiency(), GetMiniDebugInfo(), GetItemWorkRangeOrDefault() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, RemoveFromZone(), TakeOver(), using(), Perpetuum.Zones.PBS, OnUpdate(), _pbsUnit_Dead(), PBSObjectHelper() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, updater(), UpdateNatureCube(), UpdateAreaFromPacket(), PutPlant(), Perpetuum.Zones.Terrains, GetRandomPassablePosition(), GetRandomIslandPosition() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, EquipmentSetRepository(), foreach(), Logout(), InitializeLookupsAsync(), EconomyRepository(), EconomyInsuranceRepository(), EconomyMarketHealthRepository() (+13 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): Channel.cs, SetPassword(), SetAdmin(), SetId(), SetMember(), CheckRoleAndThrowIfFailed(), CheckPasswordAndThrowIfMismatch(), IsOnline() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, WriteLog(), ToRetreatCombatDroneAI(), ToAttackCombatDroneAI(), ToGuardCombatDroneAI(), ToEscortCombatDroneAI(), Enter(), GetPrimaryUnitLock() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, UpdateMissionStructure(), RenumberDisplayOrders(), using(), MissionHelper, Perpetuum.Services.MissionEngine, MissionAdvanceDockInTarget(), PlaceRandomPoint() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, InsertToDb(), GetContainer(), GiveUpAssignment(), GiveToVolunteer(), UpdateToDb(), ToPrivateDictionary(), ToString() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, AcceptVisitor(), SetOnlineStatus(), OnUpdateToDb(), SendNodeUpdate(), Perpetuum.Zones.PBS.Turrets, GetCoreMinimumFromModules(), CreateWarmUpEnergyState() (+12 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, SetPrimaryLock(), SubscribeLockEvents(), UnsubscribeLockEvents(), GetLockByUnit(), GetLocks(), GetPrimaryLock() (+12 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.11
Nodes (19): Mission.cs, CheckConsistency(), AcceptVisitor(), GetMissionAverageSeconds(), GetPossibleSuccessorMissionIds(), GetHitMitigationBonus(), GenerateMyDictionary(), ToString() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, while(), ProcessNewChannels(), ProcessReleasedChannels(), Update(), ReleaseRemoteChannel(), Perpetuum.Zones.RemoteControl (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, Unpack(), UnpackMany(), using(), SendErrorMessageToOwner(), PackMany(), Perpetuum.Items (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, SteamEncryptedAppTicket_GetTicketSteamID(), SteamEncryptedAppTicket_GetUserVariableData(), SteamManager(), UnixTimeStampToDateTime(), Perpetuum.Services.Steam, HasSteamApp() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, while(), using(), return(), WaitForLootGenerator(), PushPlayersFromPosition(), if(), LogDockingBaseLoot() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, return(), action(), Clone(), CubeAction(), CorrectOnly(), Commit(), GetNewPlantRule() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, while(), SendToOnlineCharacters(), SendToCharacter(), SendToCharacters(), SendToClient(), SendToAll() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, TryCollectCoreConsumption(), ToDictionary(), return(), Perpetuum.Zones.PBS.HighwayNode, OnOnlineStatusChanged(), OnUpdate(), PBSActiveObjectAction() (+11 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, AddProperty(), AcceptVisitor(), UpdateProperty(), OnGathererMaterial(), Perpetuum.Modules, switch() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, SendLootListToLooters(), PinCodePacketBuilder(), PutLoots(), lock(), HasAccess() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, ToDictionary(), RemoveMember(), Perpetuum.Groups.Gangs, SetMember(), GetMembers(), HasRole() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, MarketHelper(), InsertGammaPlasmaOrders(), Perpetuum.Services.MarketEngine, LoadDefaultMarketsToDictionary(), CreatePlasmaBuyOrdersOnExistingGammaBases(), CheckSellOrderCounts() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, using(), SendClientMessageOnComplete(), OnCompleted(), GetPlayer(), GetContainer(), HandleRequest() (+11 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, if(), Equals(), GetHealthRatio(), HealPlant(), Clear(), Check() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, IsEmpty(), ILootItemRepository, GetAll(), Get(), GetByDefinition() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, SaveAsync(), SeedTranslations(), OnCloneSourceChanged(), OnCloneLegChanged(), OnCloneInventoryChanged(), OnCloneHeadChanged(), OnCloneChassisChanged() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, ToInt(), unchecked(), while(), ToByte(), SplitIntoChunks(), ToBool(), RotateRight() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, UpdatePresence(), ToString(), ResetSpawnTimer(), SpawnRandom(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, IsSpawned() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.11
Nodes (18): Npc.cs, HandleNpcDead(), HandleNpcDeadAsync(), IsHostileFor(), OnDead(), foreach(), AcceptVisitor(), for() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, AddAggregateValuesAsync(), AddComponentsAsync(), AddDefinitionConfigAsync(), AddBeamAssignmentAsync(), while(), VarName() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, WrapToResult(), WithException(), WithEmpty(), WithOk(), ToClient(), ToAll(), ToAccount() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, Update(), Perpetuum.Zones.Terrains.Materials.Minerals, OnNodeExpired(), OnNodeDecrease(), OnNodeUpdated(), MineralLayer(), IsNPCSpawningOre() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, SendReportToMissionEngine(), Perpetuum.Services.MissionEngine.MissionTargets, SpawnNpcOnSuccess(), OnPresenceExpired(), IZoneMissionTarget, IsZoneOrPositionValid(), Log() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.22
Nodes (18): IFileSystem.cs, IFileSystem.cs, WriteAllBytesAndMD5(), ReadAllLines(), WriteAllBytes(), ReadAllText(), Perpetuum.IO, IFileSystem (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.11
Nodes (18): NewRobotDialog.xaml.cs, PickPrototypeAttribute_Click(), PickPrototypeCategory_Click(), PickCategoryLeg_Click(), PickCategoryChassis_Click(), PickCategoryHead_Click(), PickCategoryInventory_Click(), PickCalibrationAttribute_Click() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, ToHomeAI(), Update(), WriteLog(), ToEscortIndustrialDroneAI(), return(), RunModules() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, if(), DoDespawnAction(), ApplyDespawn(), OnPlayerExitZone(), IStrongholdPlayerStateManager, OnPlayerEnterZone() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, AddParticipant(), WithWinnerCorp(), WithPoints(), WithSapEntityID(), WithSapDefinition(), GetWinnerCorporation() (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, Timeout(), ToString(), ToDictionary(), SaveToDb(), MissionBonus(), return() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, UpdateState(), SapStateAnnouncer(), switch(), Strip(), IsUpdatable(), GetStateMessage() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, UnitDespawnStrategy(), Update(), UnitDespawnerCanApplyEffect(), RemoveDespawnEffect(), TryReApplyDespawnEffect(), ToString() (+10 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, CreateAndConfigureRcu(), HasFreeBandwidthFor(), GetSpawnPosition(), ConsumeAmmo(), UseRemoteChannel(), AddProperty() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, GetKickStartCoreRatio(), OnActiveCycle(), if(), GetCoreDemand(), ActiveCycleWork(), DelayedStartState(), CoreUseHandler() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, while(), VisitLevelTerraformingOperation(), VisitBlurTerraformingOperation(), VisitSingleTileTerraformingOperation(), tileAction(), TerraformingOperation(), ProduceDirection() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, Perpetuum.PathFinders, if(), OnPathFinderDebug(), Node(), GetNeighbors(), FindPath() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, GetRepairPrice(), Perpetuum.Services.ProductionEngine.Facilities, if(), GetRepairRatio(), GetDockingBase(), catch() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, ProductionLogInsert(), LoadStorageEid(), ProcessComponentRequirement(), Perpetuum.Services.ProductionEngine, InsertProductionComponentsForRobotComponent(), GetComponentAmountFromSql(), InsertComponentToSql() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, foreach(), CanExport(), EntitiesViewModel(), ExportEntityAsync(), OnSelectedRowChanged(), OnSelectedCategoryNodeChanged(), OnIsLoadingChanged() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, HandleCalibrationTemplateItem(), HandleRequest(), HandleEPBoost(), HandleLottery(), HandlePaint(), LogActivation() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, CalculateAllRewards(), Perpetuum.Services.MissionEngine.Missions, Init(), MissionStandingChangeCalculator(), MissionRewardItemSelector(), MissionRewardCalculator() (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, Update(), LootItemRepository, IsEmpty(), GetByDefinition(), GetAll() (+9 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.12
Nodes (17): Container.cs, RemoveItemOrThrow(), RelocateItems(), RelocateItem(), RemoveItem(), if(), foreach(), GetItems() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, LoadRawTree(), Perpetuum.EntityFramework, LoadByOwner(), LoadTree(), Insert(), GetName() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.12
Nodes (17): Market.cs, MarketTaxHelper(), InsertVendorSellOrder(), Market(), IsPlayerControlledMarketTax(), GetTaxChangeLogger(), FiniteVendorBuyOrderTakesTheItem(), GetDockingBase() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, ToHomeAI(), ToAggressorAI(), Update(), SnapshotFriendlyPositions(), RunModules(), SelectSupportTarget(), ScoreCandidate() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, NotifyPropertyChangedInvocatorAttribute(), HtmlElementAttributesAttribute(), MeansImplicitUseAttribute(), LocalizationRequiredAttribute(), ContractAnnotationAttribute(), AspMvcAreaAttribute() (+9 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, OnCreateTerraformProject(), IsRegistered(), GetRegisteredMembers(), OnCreate(), Delete(), CreateNewToSql(), UpdateValidUntil() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, ResetDynamicDespawnTimer(), Perpetuum.Zones.NpcSystem.Presences, OnPresenceExpired(), OnFlockRemoved(), OnUpdate(), OnFlockAllMembersDead() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, PlayerTimeout(), Perpetuum.Zones, if(), GetHashCode(), DoUpdate(), CleanValidSessions() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, if(), MarketOrder(), IsAffectsAverage(), IsModifyTimeValid(), GetMarket(), Factory() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, OnGathererMaterial(), Extract(), GenerateHeat(), OnAction(), AcceptVisitor(), DrillMineralEventInfo(), catch() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.12
Nodes (16): Flock.cs, switch(), SpawnAllMembers(), RemoveAllMembersFromZone(), SpawnOriginSelector(), Update(), foreach(), FlockFactory() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, DrawNpcFlocksOnGraphic(), CreatePlantMap(), CreateMissionMapByLevels(), CreateTeleportDecorMaps(), for(), DrawPixels(), DrawPassableInGreen() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, FindRelicPosition(), DoGetRelicListDictionary(), Update(), RollNextSpawnTime(), RefreshBeam(), Start() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, Enter(), CollectCoreConsumption(), CleanUpState(), EmitState(), WriteLog(), Perpetuum.Zones.PBS.EffectNodes (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, CheckState(), CheckMessage(), CheckReinforcements(), GetActiveReinforcments(), ExpireWave(), foreach() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, ToDictionary(), SetRandomName(), VolumeWrapperContainer, SetAllowDelete(), OnDeleteFromDb(), Perpetuum.Containers, PerpetuumException() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, CreateBeam(), CheckEnablerEffect(), catch(), Perpetuum.Modules, if(), OnGathererMaterial() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, NextString(), NextFloat(), NextLong(), NextInt(), NextBytes(), for() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, SetPlantInfo(), NatureCube(), SetBlockInfo(), RenewMaterial(), CleanPlantOnTile(), Check(), GrowPlants() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, using(), EjectCargo(), catch(), IsHostileFor(), foreach(), IndustrialDrone() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_find_artifact(), Visit_MissionTarget_RND_kill_definition() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, LootItem(), Build(), if(), Create(), SetHealth() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, LootGeneratorItemInfo(), Perpetuum.Services.Looting, LootService, LoadIntrusionLootInfos(), Init(), LoadFlockLootInfosFromDb() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, SetSelectableSpotAmount(), SetFindRadius(), LoadByZoneId(), Save(), Perpetuum.Services.MissionEngine, GetTerminalSpotsFromZone(), GetAmountByType() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, ServerAddsParticipant(), Start(), SendRunningMissionListAsync(), Update(), RunningMissionList(), MissionStartFromFieldTerminal() (+8 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, OnEnterZone(), if(), GetTargetsByPosition(), GetTargetUnits(), foreach(), FieldStealthEffectGenerator() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), OnSelectedRowChanged(), ReloadAsync(), RobotTemplatesViewModel(), Save(), ValidateGenxy() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, while(), Stop(), Start(), Update(), GetFacilityAndCheckDocking(), PBSFacilityConnected() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, GetByEid(), GetAll(), Init(), GetEnablerAndRequiredExtensions(), Get(), EntityDefaultReader() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, RemoveSelected(), Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged(), ReloadAsync(), TryAddNew(), SaveAll(), ResolvePresenceName() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadParticipantCountAsync(), LoadObjectiveCompletionAsync(), LoadLeaderboardRewardsAsync(), LoadObjectivesAsync(), LoadAllSeasonsAsync(), LoadEquipmentSetsAsync(), LoadActivityRatesAsync() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, WeatherService(), Update(), Subscribe(), WeatherInfo(), SendWeatherUpdate(), OnSubscribe() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.13
Nodes (15): Gate.cs, IsHostileFor(), GetDebugInfo(), AcceptVisitor(), GetUnitsWithinRange2D(), UseItem(), Rename(), ToDictionary() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, Clamp(), AllowAscii(), AllowExtras(), return(), RemoveComment(), RemoveSpecialCharacters() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, OnSaveClick(), OnDiscardClick(), OnNewClick(), OnReloadClick(), InitializeComponent(), catch() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, for(), Abbreviate(), BuildChatAnnouncement(), BuildTopicFromState(), Strip(), UpdateState(), switch() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, sizeof(), PutInt(), Send(), Reset(), Packet(), CombatLogPacket() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, Perpetuum.Zones.NpcSystem.Presences, OnFlockAdded(), OnUpdate(), OnFlockAllMembersDead(), Update(), RandomPresence() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, FlushInsertList(), EnqueSuccesLogInfo(), catch(), LoadTerminalPositions(), if(), InsertChunk() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, ToString(), writeAction(), Dispose(), Perpetuum.GenXY, WriteInteger(), WriteEscapedString(), WriteDecimal() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, Every_rejected_keyword_is_reported_in_one_pass(), Keyword_matching_ignores_case(), ConnectionStringSupportTests, Keywords_that_still_carry_meaning_are_reported_too(), A_string_the_driver_accepts_reports_nothing(), A_keyword_no_list_could_have_predicted_is_reported() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, ToDictionary(), SetDespawnTime(), SetCooldownInterval(), Perpetuum.Zones.Teleporting, CheckDeploymentAndThrow(), AcceptVisitor() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, ToDebugDictionary(), UpdatePlayerVisibility(), OnUpdate(), IsAlive(), isLifeSpanExpired(), OnRemovedFromZone(), AbstractRelic (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, AddProperty(), BlobEmissionModulatorModule(), BlobEmissionProperty(), BlobEmissionRadiusProperty(), switch(), UpdateProperty() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, CleanupAllAttackers(), CheckMessage(), CheckState(), CheckReinforcements(), GetHomePos(), FindSpawnPosition() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, foreach(), CreateSparkTeleport(), DeleteAndInform(), DeleteAllSparkTeleports(), GetCostFromSparkTeleports(), GetAllSparkTeleports() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, UpdateDefaultUnit(), ZoneUnitServiceFactory(), ZoneUnitService, GetAll(), AddDefaultUnit(), AddUserUnit() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, WithTargetSelector(), WithToken(), WithRadius(), WithCorporationEid(), WithPropertyModifiers(), WithDurationModifier(), EnableModifiers() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, using(), ZoneTerraformTest, while(), foreach(), CheckOneTileBySlope(), for(), AreaTestProgramCodeSourceMethod() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, GetActiveSparkId(), ActivateSpark(), DeactivateSpark(), ConvertCharacterWizardSparkIdToSpark(), SendSparksList(), UnlockedSpark(), switch() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, SetMany(), while(), ToString(), Set(), LayerTypeFlags(), return() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, foreach(), EntityRepository(), if(), Perpetuum.AdminTool.Entities, LoadStatsAsync(), while() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, RemoveEffectsByCategory(), RemoveEffectByToken(), RemoveEffectsByType(), GetEffectsByType(), ProcessExpiredEffects(), GetEffectsByCategory(), Perpetuum.Zones.Effects (+7 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildUpdate(), BuildInsertObjective(), BuildInsertTier(), BuildInsertLeaderboardReward(), Perpetuum.AdminTool.Seasons, BuildUpdateTier(), BuildUpsertActivityRate() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), LoadAsync(), OnIsRecalculatingChanged(), foreach(), catch() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, Stop(), Update(), RollNextSpawnTime(), IsValidPos(), Perpetuum.Services.Relics, MakeRelic(), GetRelicListDictionary() (+7 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, TerraformMultiModule(), OnAction(), Perpetuum.Modules.Terraforming, PerpetuumException(), SimpleTileTerraformingOperation(), LevelTerraformingOperation() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, InitializeComponent(), OnAddKeyClick(), foreach(), TranslationsView(), while(), OnSaveClick(), OnLanguagesChanged() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, StandingInfo(), StandingRepository, Perpetuum.Services.Standing, Delete(), CreateStandingInfoFromRecord(), InsertOrUpdate() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.14
Nodes (14): Area.cs, AddBorder(), ContainsInInnerCircle(), GetRandomPosition(), GetPositions(), GetOffset(), GetHashCode(), FromRectangle() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, DynamicPoolPresence(), GetSummonerPlayer(), foreach(), for(), if(), CreatePortalState() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, WarmUpEnergyState(), RemoveCurrentEffect(), SaveToDb(), if(), OnEffectChanged(), Init(), Enter() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, if(), GetAll(), GravelRepository(), GravelLayer(), GravelConfiguration(), Insert() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, SaveAll(), RemoveSelected(), RobotTemplateRelationsViewModel(), ResolveEntityName(), ResolveTemplateName(), OnSelectedRowChanged(), MatchesFilter() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, Factory(), Build(), SetListable(), SetLandingSpot(), UseTimeout(), SetSourceRange(), SetTargetRange() (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, SpreadDecorDelete(), Perpetuum.Zones.Decors, SpreadDecorChanges(), SampleDecorEnvironment(), SetDecor(), IDecorHandler (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, EscalatingFlocksReader, EscalatingPresenceFlockSelector(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, Init(), IEscalatingFlocksReader, GetByPresence() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, LoadUnitOrThrow(), GetPublicCorporationHangarStorage(), LoadUnit(), GetTrainingDockingBase(), GetStationService(), GetPublicContainer(), GetDockingBase() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, GetPropertyModifier(), AddProperty(), CalculateCleanDamages(), GetCleanDamages(), GetExplosionRadius(), WeaponAmmo (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, IsValidCoverPosition(), FindNewCoverPositionAsync(), IsAtScreenTarget(), FindScreenPath(), FindCoverPosition(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, IGrowingPresence, if(), CreateAndAddFlock(), for(), GrowingPresence(), foreach() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, UseItem(), ToDictionary(), FieldTerminal(), AcceptVisitor(), catch(), if() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, RemoveThreshold(), ReloadAsync(), RenameSet(), RemoveMember(), EquipmentSetsViewModel(), Perpetuum.AdminTool.ViewModels, OnThresholdPropertyChanged() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, ToDictionary(), Perpetuum.EntityFramework, TryGet(), ToString(), CalculateVolume(), GetByName() (+6 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, TryGetStanding(), ToDictionary(), WriteStandingLog(), StandingInfo(), ReloadStandingForCharacter(), Perpetuum.Services.Standing, Remove() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, Delete(), ChannelMember(), ChannelMemberRepository, Update(), Perpetuum.Services.Channels, IsMember() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, var(), SeasonRedeliverLeaderboard(), SeasonForceEnd(), SeasonDeactivate(), SeasonInfo(), SeasonCreate(), SeasonAddTier() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.27
Nodes (14): AStarFinderReusable.cs, AStarFinderReusable.cs, for(), Backtrace(), AStarFinderReusable, Perpetuum.PathFinders, GetNeighbors(), Node() (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, values(), Factory(), CreateFromRecord(), DeleteById(), DeleteAll(), MoveToFolderById() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, Perpetuum.Services.Relics, ToDictionary(), RelicInfo(), GetPosition(), SetPosition(), GetLevel() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, Start(), InvalidOperationException(), PerpetuumBootstrapper, Init(), Perpetuum.Bootstrapper, using(), switch() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, IsCorporationMember(), if(), GetByCorporation(), GetOrThrow(), GetCharacterMembers(), Create() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, NormalizeNoise(), while(), switch(), FindStartPosition(), CreateMineralNode(), IsValid() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, if(), SeasonRepository(), using(), INSERT(), for(), while(), WITH() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, return(), IsFreelancerCorporation(), GetFreelancerCorporation(), Perpetuum.Groups.Corporations, if(), AddMember() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, GetMyRedeemableItems(), Activate(), CreateItems(), GetGoodiePacks(), GetAll(), RedeemPackBySelection(), Perpetuum.Services.Relay (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, FindPathAsync(), FindPath(), RegisterDebugHandler(), ToString(), return(), OnProcessNode() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, AddEffect(), ZoneEffectHandler(), OnZoneEffectAdded(), Perpetuum.Zones.Effects.ZoneEffects, RemoveEffect(), OnZoneEffectRemoved() (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.14
Nodes (14): SessionManager.cs, Contains(), catch(), Get(), OnSessionDisconnected(), OnConnectionAccepted(), foreach(), IsOnline() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, Execute_returns_one_record_per_row(), DbQueryTests(), Db_Query_with_command_text_is_the_same_as_setting_it_afterwards(), A_null_parameter_value_is_sent_as_DBNull(), Execute_on_no_rows_returns_an_empty_list(), The_default_timeout_is_thirty_seconds() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, GetPosition(), GetAll(), CreateRelicSpawnInfoFromRecord(), RelicSpawnInfoReader(), RelicSpawnInfo(), RelicSpawnInfoRepository() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.14
Nodes (14): Egg.cs, UseItem(), Validate(), SendBeamToPlayer(), StartProgressBar(), RemoveFromZone(), EndProgressBar(), Perpetuum.Zones.Eggs (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, OnHeadDefinitionChanged(), for(), CategoryFlagsMask(), ModuleData, OnChassisDefinitionChanged(), ToInt(), SerializeSlots() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, catch(), ReloadAsync(), OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged(), OnRowPropertyChanged(), TryAddNew() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, DisbandGang(), ChangeLeader(), CreateGang(), Perpetuum.Groups.Gangs, GangManager(), OnGangMemberRemoved() (+6 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, AddBasketItem(), Perpetuum.AdminTool.ViewModels, foreach(), OnIsLoadingChanged(), if(), EconomyMarketHealthViewModel() (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, TrainingExitStrategy(), switch(), Perpetuum.Zones.Teleporting.Strategies, HardcodedLookUp(), Factory(), DoTeleport() (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Create(), foreach(), Observable, if(), OnCompleted(), OnSubscribe() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, switch(), return(), Perpetuum.Groups.Alliances, if(), GetAllianceInfo(), GetAllianceEidByFractionString() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, SampleDecorEnvironment(), Initialize(), foreach(), Perpetuum.Zones.Decors, InsertDecorSql(), DeleteDecorSql(), DecorObjectsToDictionary() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, if(), CheckZoneId(), CheckRequiredArgLength(), HandleLocalRequest(), foreach(), catch(), SendMessageToAll() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, Perpetuum.Zones.Terrains, foreach(), if(), GetVisibleArea(), ForceUpdateGrids(), DequeueNewUpdates() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, GetPosition(), CreateArea(), FixZ(), GetPassablePositionFromDb(), Position(), IsWalkable() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, Start(), Perpetuum.Zones.Terrains.Materials.Minerals, ProcessLayerActions(), RunAction(), lock(), Update() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, Perpetuum.Services.Mail, ListFolder(), NewMassMailCount(), OpenMail(), if(), DeleteMail() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, SetupEffect(), if(), AcceptVisitor(), foreach(), AddProperty(), Perpetuum.Modules.RemoteControl (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, TryAddNew(), RemoveSelected(), ResolveSpawnName(), SaveAll(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, MatchesFilter() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, ArgumentOutOfRangeException(), switch(), Start(), Update(), Perpetuum.Services.MissionEngine, DoBeams() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): Guard.cs, Guard.cs, ThrowIfTrue(), ThrowIfZero(), ThrowIfNullOrEmpty(), ThrowIfFalse(), Perpetuum, return() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, NofRunningMissions(), AnyMissionOfCategotryRunning(), MissionInProgressCollector, IsMissionCurrentlyRunning(), GetMissionsInProgress(), AnyMissionFromTheListRunning() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.15
Nodes (13): Position.cs, while(), GetRandomPositionInRange2D(), DirectionTo(), for(), Equals(), TotalDistance2D(), Position() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.15
Nodes (13): CombatDrone.cs, UpdateVisibility(), OnUnitLockStateChanged(), Perpetuum.Zones.RemoteControl, OnUpdate(), UpdateUnitVisibility(), IsDetected(), AddThreat() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, LoadRawTree(), Update(), Perpetuum.EntityFramework, LoadTree(), Insert(), GetFirstLevelChildrenByCategoryflags(), GetName() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, OverheatHandler(), Increase(), lock(), ItemPropertyModifier(), if(), ProcessOverheat() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, IsAlive(), GetPosition(), GetRelicInfo(), IRelic, Init(), ToDebugDictionary() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): ConnectionActivityTests.cs, ConnectionActivityTests.cs, The_longest_gap_is_the_widest_interval_between_two_receives(), The_gap_still_in_progress_does_not_count_towards_the_longest(), The_longest_gap_survives_shorter_gaps_that_follow_it(), A_new_connection_has_not_been_silent(), A_connection_that_never_received_anything_reports_no_longest_gap(), Silence_is_reported_against_a_threshold() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, switch(), StartSending(), ReceiveCallback(), OnDisconnected(), OnProcessOutputPacketData(), Perpetuum.Network, OnProcessOutputRawData() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, UpdateCorporation(), IsValidPosition(), ToWorldPosition(), Perpetuum.Zones, IsTerrainConditionsMatchInRange(), using(), FindPassablePointInRadius() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, UpdateProperty(), OnAction(), switch(), Perpetuum.Zones.Scanning.Modules, MiningProbeAccuracy(), ConsumeAmmo() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, RefreshNowAsync(), switch(), Perpetuum.AdminTool.AutoMarket, LoadPricingTraceAsync(), LoadGatherBreakdownAsync(), LoadOrdersAsync(), LoadNicFlowAsync() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, return(), IsCategoryExists(), Perpetuum, IsUniqueCategoryFlags(), IsCategory(), GetCategoryFlagsTree() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, RemoveAt(), FakeDbCommand(), Prepare(), Perpetuum.Tests.Fakes.Data, IndexOf(), ExecuteNonQuery() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, return(), LookingForHostiles(), RemovePseudoThreat(), RecalculateOptimalCombatRange(), RecalculateMaxCombatRange(), CallingForHelp(), AddBodyPullThreat() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, OnCloneSourceChanged(), InitializeAsync(), NewItemDialogViewModel(), LoadCloneAsync(), nameof(), SaveAsync(), SeedTranslations() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.15
Nodes (13): Area.cs, Clamp(), Area(), Slice(), Union(), SqrDistance(), if(), Distance() (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.29
Nodes (13): FakeSession.cs, FakeSession.cs, Start(), SendMessage(), SignOut(), SelectCharacter(), SignIn(), Perpetuum.Tests.Fakes.Sessions (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, ToString(), SearchForAvailableComponents(), ToDictionary(), ProcessComponentRequirement(), SpawnRequiredComponentsAdmin(), ScaleComponents(), UpdateUsedComponents() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, GetCorporationName(), GetAllianceName(), GetByAlliance(), GetAllianceEidByCorporationEid(), Perpetuum.Groups.Corporations, LoadCorporationInfo(), IsAllianceDefault() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, IsBetterThanOther(), CalibrationProgram(), if(), CheckTargetForForgeAndThrowIfFailed(), AcceptVisitor(), SetTargetFromConfig() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, while(), PlayerItemProgress, UpdateOrDeleteItem(), SubmitItem(), UpdateProgess(), IsInRangeOf3D(), AppendTopScoresToPacket() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, SaveNewPackage(), OnSelectedPackageChanged(), OnFilterTextChanged(), PackagesViewModel(), Perpetuum.AdminTool.ViewModels, RemoveItem(), NewPackage() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, CheckPvpState(), CheckContainerType(), CheckCombatState(), CheckFieldTerminalRange(), CheckActiveModules(), if() (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, StopShutDown(), Shutdown(), StateToDictionary(), StartShutdown(), SendToAll(), Perpetuum.Host (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, using(), NullMineralNodeRepository, Update(), Perpetuum.Zones.Terrains.Materials.Minerals, MineralNodeRepository(), GetAll() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, LoadAgeBucketsAsync(), if(), EconomyMarketHealthRepository(), var(), LoadPriceIndexAsync(), return() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, foreach(), CheckState(), CheckMessage(), CleanupAllAttackers(), FindSpawnPosition(), NpcSpawnEventHandler(), HandleMessage() (+5 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, return(), Unit, SetFlag(), Perpetuum.Units, ToString(), HasFlag() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, ITargetSelectionValidator, Perpetuum.Services.MissionEngine.MissionDataCacheObjects, TargetSelectionValidator(), TwoPointIslandValidator(), LoadAllValidators(), if() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, Update(), Perpetuum.Modules.EffectModules, SetRenewRequired(), OnApplyingEffect(), SetupEffect(), RemoveEffect() (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, FindNextRoamingPosition(), CalculateCost(), CompareTo(), Distance(), ToString(), GetHashCode(), for() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, Initialize(), catch(), CheckDefinitionRelatedConditionsOrThrow(), GetConstructionRadius(), PerpetuumException(), OnEnterZone(), OnRemovedFromZone() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, switch(), FeedbackTypeSelector, Factory(), Point(), Perpetuum.Zones.Terrains.Terraforming, VisitTerraformingOperation(), using() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, GetUnitOrThrow(), GetStaticUnits(), GetBuildingsDictionaryForCharacter(), GetTeleportColumns(), Perpetuum.Zones, IsAnyConstructibleWithinRadius2D(), GetUnitsWithinRange2D() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, DrawOneCategory(), FromRecord(), ArgumentOutOfRangeException(), DrawEllipseOnPoint(), DrawMissionTargetLog(), while(), SendBitmapFinished() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, GetNextPresence(), for(), GetAllActivePresences(), GetActivePresence(), SapAttackers(), if() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithSlot(), WithBulletTime(), Build(), Perpetuum.Zones.Beams, IBeamBuilder, Beam(), WithVisibility() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, SendWelcomeMailExitTutorial(), OpenMail(), NewMailCount(), Perpetuum.Services.Mail, SendWelcomeMailBeginTutorial(), DeleteMail(), MoveToFolder() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, IsAllProbesVisible(), GetMaxRegisteredCount(), GetProbeInfo(), if(), GetRegisteredCharacters(), SetDespawnTime(), ReloadRegistration() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.17
Nodes (12): Presence.cs, Update(), ToDictionary(), ToString(), RemoveFlock(), Perpetuum.Zones.NpcSystem.Presences, ClearFlocks(), CreateFlock() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, SpawnNextWave(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, NextWaveReady(), SetSpawnDelay(), RunTask(), IsLocalRadiusClearForBase(), CheckTimer() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, RelocateItems, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, Refinery, RealMaxSlotsPerCharacter(), Perpetuum.Services.ProductionEngine.Facilities, RefineQuery(), Refine(), GetMaterialExtensionBonus() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, ToString(), ToDictionary(), Perpetuum.Items, ToDebugString(), ToPropertyModifier(), IsRelated(), AppendToPacket() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, if(), AddToDictionary(), DockingBaseMapVisibility(), SetNetworkVisibleOnTerritoryMap(), OnSave(), Perpetuum.Zones.PBS (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, ToDictionary(), if(), Init(), Perpetuum.Services.MissionEngine.Missions, MissionAgent(), GetConfigMissionsByCategoryAndLevel() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, UpdateVisibilityOf(), UpdateVisibility(), IsVisible(), IsInRangeOf3D(), Perpetuum.Units, UpdatePlayerVisibility(), foreach() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, Update(), IsInAlarmSwitchRange(), OnUpdate(), Use(), Perpetuum.Services.MissionEngine.MissionStructures, GetUseResult(), CreateSuccessBeam() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, ToString(), MissionStandingChange(), ToDictionary(), Perpetuum.Services.MissionEngine.Missions, MissionStandingRequirement(), MissionProgressUpdate (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, SetIdExpr(), BuildRenameSet(), BuildUpsertThreshold(), Perpetuum.AdminTool.EquipmentSets, RawSqlChange(), BuildInsertSet() (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, Update(), Push(), Pop(), StackFSM, Perpetuum.StateMachines, if() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, Perpetuum.Zones.PlantTools, OnEnterZone(), Kill(), OnUpdate(), IsMedicineLeft(), HealWallsInRadius(), CreateDeployableItem() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, values(), Perpetuum.Groups.Corporations, GetProximityProbeEids(), return(), GetOrThrow(), Get() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, Perpetuum.EntityFramework, GetDefinitionsByCategoryFlag(), GetByName(), IEntityDefaultReader, GetByEid(), GetAll() (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, UnstackAmount, if(), HandleRequest(), using(), Perpetuum.RequestHandlers (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, valueFactory(), RecordToDictionary(), RecordsToDictionary(), ToInsertString(), Perpetuum.Data, IsDBNull(), DataRecordStepper() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToClient(), SendToCharacter(), SendToAll(), SendToCharacters(), SendToAccount(), Perpetuum (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, LoadIdleNicAsync(), LoadAllBalancesAsync(), EconomyMoneySupplyRepository(), LoadAsync(), Perpetuum.AdminTool.Economy, LoadTop10CorpAsync() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, CheckContainerType(), CheckCombatState(), CheckActiveModules(), using(), HandleRequest(), UnequipAmmo (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, GetGang(), DisbandGang(), CreateGang(), ChangeLeader(), SetRole(), JoinMember() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, Perpetuum.Zones, CancelLogout(), NullZoneSession, EnqueueLayerUpdates(), Stop(), SendPacket() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, ServerInfo, PostCurrentServerInfoToWebService(), SaveServerInfoToDb(), Serialize(), Perpetuum.Services.Relay, IServerInfoManager (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.17
Nodes (12): SentryTurret.cs, IsHostilePlayer(), AcceptVisitor(), IsFriendly(), IsHostileFor(), UpdateUnitVisibility(), OnUnitLockStateChanged(), OnUpdate() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, ToString(), MineralConfiguration, Perpetuum.Zones.Terrains.Materials.Minerals, ReadAll(), return(), MineralConfigurationReader (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, foreach(), catch(), EnqueuePlayer(), Factory(), ProcessQueue(), QueueItem, ProcessQueueAsync() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, GetParentModule(), AcceptVisitor(), Ammo, GetOrLoadParentEntity(), ModifyCycleTime(), ModifyFalloff() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, GetDebugInfo(), AcceptVisitor(), CreateActiveEnergyState(), CreateWarmUpEnergyState(), TryCollectCoreConsumption(), IsContributing(), ToDictionary() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, CancelLogout(), EnqueueLayerUpdates(), IZoneSession, Stop(), SendBeam(), SendPacket() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, ToDictionary(), ResumeProduction(), ProductionInProgress(), PauseProduction(), ProductionInProgressRepository(), switch(), GetAllByFacility() (+4 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, using(), if(), ChangeAmmo(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, Clear(), AddOrUpdateIndustrialTargetWithValue(), Contains(), GetMostValuableTarget(), if(), Remove() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, SendHandshakeAsync(), Send(), Perpetuum.Network, SendAsync(), SendHandshake(), if() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, SetLogging(), Perpetuum.Groups.Corporations, ReloadItems(), return(), OnLoadFromDb(), if() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, UpdateWeightToSql(), return(), ToString(), ToDictionary(), Perpetuum.Zones.PBS.Connections, GetAsUnit(), DebugDictionary() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, InitContainer(), catch(), foreach(), if(), TypedParameter(), Map(), Stop() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, if(), GetRelatedTemplate(), GetRelatedTemplateOrDefault(), GetStarterMaster(), GetRandomIndustrialNpc(), GetRandomByMissionLevelAndRaceID() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, IsExcluded(), TrySpawnRift(), ToString(), Perpetuum.Services.RiftSystem, GetDestination(), GetPosition(), foreach() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage(), Perpetuum.Containers, if(), PerpetuumException(), GetParentDockingBase(), AcceptVisitor() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, OnAddClick(), if(), InitializeComponent(), while(), OnSaveClick(), PresencesView() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, Init(), EconomySnapshotService, catch(), if(), Update(), Stop() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, ToVector2(), OffsetInDirection(), Perpetuum, return(), IsInRange(), GetNearestPoint(), DirectionTo() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, GetCell(), foreach(), for(), FloodFill(), Perpetuum.Collections.Spatial, GetCells() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, AddEntityInfo(), AddItemInfo(), catch(), Build(), GetEntityDefaults(), if() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetExtensionIDsByName(), GetExtensionByName(), Extension(), GetExtensionIDByName(), GetExtensionByID(), GetExtensionPrerequireTree(), GetPrerequiredExtensionsOf() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, InsurancePriceRefreshService, catch(), if(), Update(), RefreshAsync(), Refresh() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.17
Nodes (12): Damage.cs, DamageBuilder, CalculatePlantDamages(), Build(), Damage(), CalculateDamages(), WithDamages(), Perpetuum.Modules.Weapons (+4 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.18
Nodes (11): Module.cs, AcceptVisitor(), GetPropertyModifier(), GetPropertyModifiers(), BuildModuleInfoPacket(), UpdateProperty(), ToDictionary(), Perpetuum.Modules (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, GetZoneConfig(), CreateRelicZoneConfigFromRecord(), GetTimeSpan(), GetMax(), Perpetuum.Services.Relics, RelicZoneConfig() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, InitializeComponent(), EntityDetailView(), FindParentEntitiesVm(), OnSaveClick(), OnDeleteEntityClick(), OnPickCategoryClick(), OnAddStatClick() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, while(), ToAsync(), ToCompositeProcess(), Perpetuum.Threading.Process, CompositeProcess(), AsyncProcess() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI(), Update(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ReturnToHomePosition(), ToRetreatIndustrialDroneAI(), ToAggressorAI() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, RollNextSpawnTime(), RefreshBeam(), OutpostRelicManager(), GetNextRelicType(), if(), MakeRelic() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, HasMembers(), Delete(), Get(), GetAllByCharacter(), Perpetuum.Services.Channels, Insert() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.18
Nodes (11): CombatAI.cs, CombatAI(), BuildPath(), SetLockForHostile(), TryPriorityStrategy(), ProcessHostiles(), if(), SetPrimaryUpdateDelay() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, ToString(), TierInfo(), ToDictionary(), return(), Equals(), Perpetuum.EntityFramework (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, ContainerScannerModule, ContainerScanner(), BuildScanResultPacket(), OnTargetScanned(), Visit(), ScanItems() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, Perpetuum.AdminTool.Packages, RawSqlChange(), foreach(), BuildUpdatePackage(), BuildDeletePackageItem(), BuildInsertPackageWithItems() (+3 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.18
Nodes (11): Egg.cs, Exit(), foreach(), AddSummoner(), Enter(), BeginSummonState(), Summoner(), Update() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, Log(), MemberJoin(), ChannelLoggerFactory(), IChannelLogger, ChannelLogger(), if() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, OptionalPropertyChangeEventHandler(), if(), OnPropertyChanged(), GetUpdatedProperties(), GetEnumerator(), Add() (+3 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, AccountRepository, return(), GetBySteamId(), PerpetuumException(), Insert(), GetAll(), Perpetuum.Accounting (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Expired(), CombatLogger(), catch(), Save(), if(), Update() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, SetupEffect(), AddProperty(), AcceptVisitor(), OnError(), ConsumePlasma(), NoxModule() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, Record(), Perpetuum.Tests.Fakes.Data, lock(), Install(), if(), foreach() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, GetGangIDByMember(), DeleteMember(), Get(), Delete(), GetAll(), UpdateLeader(), Update() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, foreach(), Deploy(), catch(), CountNonDiagonalPlants(), while(), return(), using() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, switch(), if(), foreach(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, GetColorBySpotType(), DrawWorstSpotsMap() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, SelectById(), GetEnumerator(), if(), Perpetuum.Services.ExtensionService, GetLevel(), foreach() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, _updater(), Update(), Start(), foreach(), CompositeProcess(), Perpetuum.Threading.Process (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, Perpetuum.Groups.Corporations, SetRole(), IsAnyRole(), HasAllRoles(), GetHighestContainerAccess(), ClearRole(), GetRelatedRemoveAccess() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, ZoneMissionTarget(), ToDictionary(), ProgressCounter(), OnHandleMissionEvent(), ToString(), HandleMissionEvent(), AttachToUnit() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, PerpetuumException(), GetHarvestedAmountPerCycle(), if(), HarvestPlant(), switch() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): FileSystemExtensions.cs, FileSystemExtensions.cs, CreateLayerPath(), if(), CreatePath(), ReadLayerAsByteArray(), while(), WriteLayerAndMD5() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, ActiveModule(), GetLineOfSight(), AddProperty(), CreateBeam(), SendModuleStateToPlayer(), IsInRange(), if() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, Contains(), Clear(), ToDebugString(), if(), ThreatManager, Remove() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetWithinOptimal(), TargetPropagatedPrimary(), TargetMostHatedOrClosest(), TargetRandom(), TargetClosest(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatTargetSelectionStrategy() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, TryGetStanding(), WriteStandingLog(), SetStanding(), ReloadStandingForCharacter(), GetStandingLogs(), IStandingHandler (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, BoundingArea(), Start(), HighwaySegmentInfo, IsPointWithinRange(), Perpetuum.Zones.PBS, GetLiveHighwaySegments(), using() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, ZoneRiftConfig(), ZoneRiftConfigRepository(), ZoneRiftConfigReader(), GetMaxRifts(), GetZoneConfig(), CreateZoneRiftConfigFromRecord() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, IsDetected(), HunterDrone(), if(), GetVisibleUnits(), Perpetuum.Zones.RemoteControl, IsQualifyingTarget() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, FindNextRoamingPosition(), CompareTo(), while(), TryGetMaxHomeRange(), GetHashCode(), ToString(), Perpetuum.Zones.NpcSystem.Presences.PathFinders (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, OnRemoveFromGame(), InitConnected(), return(), GetStorage(), foreach(), GetDockingBase(), GetPricePerSecond() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, catch(), AddOwnerIncome(), using(), foreach(), IntrusionHelper, Perpetuum.Zones.Intrusion (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.35
Nodes (11): RoamingState.cs, RoamingState.cs, Update(), foreach(), FindNextRoamingPosition(), RunTask(), IsAllNotIdle(), if() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, ContainsEffect(), if(), foreach(), EffectHandler(), OnEffectChanged(), Remove(), Update() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, InitializeComponent(), catch(), ConnectionSettingsWindow(), if(), Perpetuum.AdminTool.Views, PwdBox_PasswordChanged() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, if(), Add(), BeamService(), foreach(), Clear(), Remove() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, ToString(), ToDictionary(), ResetToDefaultValue(), NormalizeExtensionBonus(), AppendToPacket(), ArgumentOutOfRangeException(), Multiply() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, Perpetuum.Services.MissionEngine.MissionStructures, Insert(), Init(), switch(), ToDictionary(), ContainerLocator, FromRecord() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, LoadFromClone(), HasDuplicateIngredients(), if(), Initialize(), foreach(), UpdateCategory() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, Position(), ToDictionary(), ToPosition(), Tile, SampleEnvironment(), Perpetuum.Zones.Environments, CollectEnvironmentData() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, ConvertFloat(), converter(), ConvertEnumerableStringObject(), switch(), foreach(), ConvertLong(), if() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, Extension(), FromDbDataRecord(), GetHashCode(), Equals(), ToDictionary(), return() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, ComputeDistrict(), Area(), while(), ToString(), Perpetuum.Collections.Spatial, FromXY(), GetHashCode() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, AddIfChanged(), BuildInsertEntityWithStats(), BuildStatChanges(), ComputeChanges(), RawSqlChange(), ComputeDeleteChanges() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): StaleLoginReportingTests.cs, StaleLoginReportingTests.cs, TestSignInHandler(), return(), LoadAccount(), An_ordinary_login_reports_no_ghost_at_all(), private(), Perpetuum.Tests.Unit (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, TryCollectCoreConsumption(), PostCoreSubtract(), ToDictionary(), Perpetuum.Zones.PBS.ArmorRepairers, GetDebugInfo(), OnUpdate(), OnEnterZone() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.18
Nodes (11): Presence.cs, OnFlockRemoved(), OnUpdate(), Presence(), if(), AddFlock(), CreateAndAddFlock(), CreateAndAddFlocks() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, Perpetuum.Services.Looting, LootGenerator(), SplittableLootGenerator(), if(), GetInfos(), for() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, Perpetuum.Services.Standing, GetStandingLogs(), InsertOrUpdate(), IStandingRepository, InsertStandingLog(), GetAll() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, WriteLog(), ToHomeAI(), Update(), ShouldStopFleeing(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), Enter() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.18
Nodes (11): SAP.cs, if(), BroadcastSAPInfoPacket(), AppendTopScoresToPacket(), foreach(), ExtendTimerOnce(), SendSAPPlayerInfoPacketToPlayer(), SAPPlayerInfo() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, RobotTemplateFactory(), Perpetuum.Items.Templates, ToDictionary(), OnValidate(), OnBuild(), ItemScoreSum(), ModulesFromDictionary() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, Update(), while(), ToDictionary(), Insert(), CalculateHashCode(), if() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, PrivateCorporation(), PerpetuumException(), LogTransaction(), GetMemberRole(), if(), return(), CancelAllCorporationOrders() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, RemoveFirstProcess(), IProcessManager, if(), Perpetuum.Threading.Process, foreach(), Stop() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, StopServer(), ServerStart(), PerpetuumServerService2(), StartServer(), Perpetuum.ServerService2, if() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), Perpetuum.Log, GetLogEventRecords(), LogEventBase(), CorporationTechTreeLogger() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, AcceptVisitor(), ToDictionary(), OnEnterZone(), OnRemovedFromZone(), TeleportColumn(), if() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, for(), Every_documented_function_exists(), Every_documented_stored_procedure_exists(), DocumentedNames(), StoredProcedureConformanceTests, ProcedureNameFromDocumentedFileName() (+3 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, if(), EconomySinkRepository(), while(), LoadInsuranceCoverageAsync(), Perpetuum.AdminTool.Economy, LoadRawmatLast30Async() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, while(), OnReloadClick(), Perpetuum.AdminTool.Views, OnRemoveClick(), OnSaveClick(), FlocksView() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, BlobHandler(), ApplyBlobPenalty(), BlobEffectProperty(), UpdateBlobLevel(), Perpetuum.Zones.Blobs, UpdateBlob() (+3 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, Open(), FakeDbConnection(), Perpetuum.Tests.Fakes.Data, Dispose(), CreateCommand(), ChangeDatabase() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, foreach(), if(), MarketModifyOrder(), HandleRequest(), catch(), BackgroundProcess() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, CheckCpuForModule(), CamouflageUpdate(), BuildPropertiesDictionary(), CheckPowerGridForModule(), CamouflageBonus(), InitProperties(), UpdateRelatedProperties() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, GetAll(), Delete(), Get(), IReadOnlyRepository, Perpetuum, IRepository (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, Perpetuum.AdminTool.Views, OnLogoutClick(), InitializeComponent(), catch(), Close(), OnCommitClick() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, Perpetuum.AdminTool.NewRobot, RemoveRow(), LoadFromClone(), Initialize(), AddRow(), HasDuplicates() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RobotTemplateSnapshot, OnPropertyChanged(), RobotTemplateRow(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Templates, OnIsQueuedChanged() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Perpetuum.AdminTool.Entities, Set(), foreach(), AttributeFlagsCatalog(), Bit(), Describe() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, AffectedTile(), DequeueTerraformingOperations(), while(), EnqueueTerraformingOperation(), foreach(), if(), ProcessAffectedPositions() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, OnCommited(), AccountWallet(), OnBalanceUpdating(), if(), GetBalance(), PerpetuumException() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, SetRounds(), CalculateDecalibrationPenalty(), IsActive(), LoadByProductionId(), return(), ProductionLine(), if() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, AcceptVisitor(), GetDamageBuilder(), foreach(), AddProperty(), OnError(), UnitVisibility(), Perpetuum.Modules (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, AddBonus(), ActiveBonuses(), GetBonusWithConditions(), RemoveBonus(), Perpetuum.Services.MissionEngine.MissionBonusObjects, MissionBonusCollector (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, switch(), ShieldGeneratorModule(), UpdateProperty(), SetupEffect(), AcceptVisitor(), Perpetuum.Modules.EffectModules (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, RemoveRow(), Save(), TryAddKey(), TryAddLanguage(), Perpetuum.AdminTool.Translations, Load(), while() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, OnNewEntityClick(), OnReloadClick(), while(), OnShowAllCategoriesClick(), Perpetuum.AdminTool.Views, OnCategoryTreeSelectedItemChanged(), OnApplyCategoryClick() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonTier, SeasonPackageItem, SeasonLeaderboardReward, SeasonCharacterPoints, Season, SeasonActivityRate (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, SetGang(), RemoveUnit(), IZone, GetPlayer(), GetUnit(), AddUnit() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Update(), Perpetuum.Services.Sparks.Teleports, GetAllByDockingBase(), GetAllByCharacter(), Insert(), GetCommon(), Get() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, OnSummonSuccess(), Perpetuum.Zones.Eggs, Initialize(), AcceptVisitor(), AreaBomb, if() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, ToDictionary(), if(), Perpetuum.Services.Relay, RelayInfoBuilder(), ConfigOnlyAllowAdmins(), RelayInfo (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetFacilityInfo(), GetTimeExtensionBonus(), InsuranceQuery(), GetFeeExtensionBonus(), GetSlotExtensionBonus(), GetInsuranceDays(), RealMaxSlotsPerCharacter() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants, if(), GetSpreadingBasedWinnerPlantType(), GetWinnerPlantTypeBasedOnFertility(), foreach(), for() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, Sender(), HandleRequest(), GetFittingPresetRepository(), Perpetuum.RequestHandlers.FittingPreset, if(), SendAllPresetsToCharacter() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, GetNodes(), if(), for(), GetItems(), QuadTreeNode(), TryAdd() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, ExpireWave(), GetActiveReinforcments(), GetNextWave(), FindSpawnPosition(), OnSpawning(), CheckReinforcements() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, ReturnToLocalPublicContainer(), TransportAssignment(), WriteLog(), PaybackCollateral(), DeleteFromDb(), GetLocalPublicContainer(), if() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Crypt(), Rc4InitializeByte(), Encrypt(), Rc4(), Perpetuum, lock() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, TcpConnection(), while(), Receive(), OnReceived(), OnProcessReceivedRawData(), Disconnect(), catch() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, foreach(), PickClosestMissionLocation(), GenerateFakeInfoForArtifact(), if(), GenerateFakeInfoForFetch(), GenerateFakeInfoWithSearchOriginAndRandom(), MissionTargetSuccessInfoGenerator() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Stop(), Update(), while(), Start(), OnMessageReceived(), foreach(), Log() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, Enter(), IsHostileCorporation(), if(), IsHostile(), OnUpdate(), PBSTurret(), ActiveCoreState() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, IsPrototypeDefinition(), GetPrototypePair(), GetResultingDefinitionFromCalibrationDefinition(), IsItemResearchable(), GetProductionPriceModifier(), GetProductionDuration(), GetOriginalDefinitionFromPrototype() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, Perpetuum.Services.MarketEngine, catch(), MarketCleanUpService(), CleanUp(), foreach(), if() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, CreateFromProgressUpdate(), foreach(), GetRunningMissionsSql(), CreateFromRecord(), Init(), ToString(), Perpetuum.Services.MissionEngine.Missions (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, SparkActivator(), Perpetuum.Services.MarketEngine, CreditActivator(), Ice(), Activate(), if() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, GetTargets(), OnRemoved(), Perpetuum.Zones.Effects, OnTick(), CorporationEffect, if() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, Stop(), Start(), ProcessQueue(), EnqueueMove(), foreach(), Perpetuum.Players, IsUpdateValid() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, VisitAmmo(), InitAmmo(), ConsumeAmmo(), UnequipAmmoToContainer(), GetAmmo(), Perpetuum.Modules, CheckLoadableAmmo() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, OnUpdate(), OnFlockAdded(), OnSpawned(), OnFlockAllMembersDead(), foreach(), ToString(), RemoveFlock() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.20
Nodes (10): NewItemDialog.xaml.cs, PickPrototypeCategory_Click(), PickCategoryMain_Click(), PickCalibrationCategory_Click(), NewItemDialog(), PickAttributeMain_Click(), Perpetuum.AdminTool.Views, OnPreviewKeyDown() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, CleanEnvironmentByUnit(), BlockingInfo(), CleanBlockingByDefinition(), ZoneExtensions, DrawEnvironmentByUnit(), DrawBlockingByDefinition(), Perpetuum.Zones (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, using(), return(), ExecuteNonQuery(), DbConnectionFactory(), Perpetuum.Data, CommandText(), ExecuteSingleRow() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, IVolunteerCEOService, AddVolunteer(), GetExpiredVolunteers(), GetVolunteer(), ClearVolunteer(), TakeOverCeoRole() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Perpetuum.Items.Templates, Get(), GetAll(), Insert(), Delete() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, if(), Perpetuum, return(), for(), Profiler, ExecutionTimeOf() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, ToString(), IZoneConfigurationReader, GetAll(), ToDictionary(), Perpetuum.Zones, GetStorage() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, PlaceConcreteOrThrow(), PlantSeedDeployer(), PutPlantOrThrow(), IsWallConditionsMatch(), IsPositionValidForPlantingOrThrow(), CheckNonConcreteAndThrow(), if() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, OnConstructionLevelChanged(), if(), ForceDeconstruct(), SendNodeUpdate(), SetToDeconstruct(), OnOrphanedStateChanged(), SendAttackAlert() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, ToString(), GetEnablerExtension(), GetHashCode(), ToDictionary(), Extension(), Perpetuum.Services.TechTree, while() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, OnBeforeRemovedFromZone(), catch(), IsHostileFor(), foreach(), Save(), Perpetuum.Zones.RemoteControl, using() (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, if(), OnApplyingEffect(), CanApplyEffect(), AddProperty(), OnError(), SetupEffect() (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, FinishedMissionsClearCache(), AddToFinishedMissions(), if(), ResetFinishedMissionsOnServer(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetFinishedPeriodicMissions() (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, if(), HandleRequest(), CreateMessageToClient(), switch(), using(), PerpetuumException() (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit, foreach(), SetRadiusOnTeleports(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, RemoveAggModRow(), AddModPropertyRow(), Perpetuum.AdminTool.NewItem, Initialize(), LoadFromClone(), foreach() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, OnPropertyChanged(), Perpetuum.AdminTool.Entities, RefreshOriginalFromCurrent(), ApplySnapshot(), CreateNew(), EntityDefaultRow() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, foreach(), Insert(), if(), GetAll(), Delete() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, Load(), if(), foreach(), WeatherEventListener(), WeatherService(), ZonesModule (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, Perpetuum.AdminTool.NewItem, HasDuplicateConfigColumns(), LoadFromClone(), Initialize(), if(), foreach() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, CalculateTime(), BuildReinforcePacket(), BuildIntrusionPacket(), Perpetuum.Zones.Scanning.Scanners, Visit(), if() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, OnReloadClick(), InitializeComponent(), OnAddThresholdClick(), OnFirstLoaded(), if(), OnAddMemberClick() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, switch(), IsPublic(), if(), return(), Perpetuum, GetFormula() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): FakeRelayServices.cs, FakeRelayServices.cs, FakeRequest(), EnqueueAccount(), ConfigOnlyAllowAdmins(), SendStateToClient(), Update(), Perpetuum.Tests.Fakes.Sessions (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, Perpetuum.Log.Loggers, while(), catch(), Factory(), Flush(), FileLogger() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, using(), PackItems, HandleRequest(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, using(), SetItemName(), HandleRequest(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, Perpetuum.Zones.PBS.EnergyWell, ToDictionary(), SetOnlineStatus(), OnLoadFromDb(), ExtractWithinRange(), GetDebugInfo(), OnInsertToDb() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, SpawnRelic(), AddRelicToZone(), RefreshBeam(), if(), foreach(), DoGetRelicListDictionary(), using() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.20
Nodes (10): Entity.cs, foreach(), Entity(), BaseInfoToDictionary(), OnSaveToDb(), OnEnlistTransaction(), if(), OnPropertyChanged() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): Flock.cs, if(), CreateMemberInZone(), Flock(), Log(), LootGenerator(), AddMember(), RemoveMember() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, GetWallet(), AddToWallet(), CharacterWalletHelper(), Perpetuum.Accounting.Characters, TransferCredit(), SubtractFromWallet() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, DbQueryFactory(), action(), CreateTransactionAsync(), CreateTransaction(), TransactionScope(), using() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, ZoneSectorList(), ZoneSector, HandleRequest(), LoadAll(), ToDictionary(), Perpetuum.RequestHandlers (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, LoadRobotOrThrow(), RobotHelper(), LoadRobot(), Perpetuum.Robots, IsSelected(), if() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.20
Nodes (10): Layer.cs, GetValue(), fixed(), CopyAreaToByteArray(), CopyFromStreamToArea(), GetArea(), SetArea(), SetValue() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, AppendInt(), for(), BinaryStream(), AppendLong(), if(), ReadBytes(), AppendByteArray() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, CreateAndEncryptFor(), if(), ZoneTicket(), TryDecrypt(), Perpetuum.Zones, using() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.20
Nodes (10): RemoteControlledCreature.cs, Perpetuum.Zones.RemoteControl, IsHostilePlayer(), OnUpdate(), OnBeforeRemovedFromZone(), Scoop(), SetBandwidthUsage(), SetCommandRobot() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, LoadAllAsync(), if(), RobotTemplateEditorRepository(), while(), ToIntArray(), ToLong() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, NewBuilder(), BeamBuilder(), BeamExpiredCallback(), Dispose(), Beam(), if() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, AuthorizedCorpOfficers(), IsDeconstructAllowed(), foreach(), OnUpdate(), Perpetuum.Zones.PBS.DockingBases, OnEnterZone(), Kill() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), GetArtifacts(), DeleteArtifact(), GetArtifactInfo(), GetArtifactLoots() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, Perpetuum.RequestHandlers.Trades, if(), using(), lock(), TradeAccept(), CheckTradersAndThrowIfFailed() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, Write(), if(), ReadLock(), TimeoutException(), Perpetuum.Threading, Read() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, ToPosition(), Position(), Point(), SqrDistance(), GetNeighbours(), if(), foreach() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, HandleRequest(), using(), UnpackItems, Perpetuum.RequestHandlers.Zone.Containers, Perpetuum.RequestHandlers (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, catch(), BuildMaterialLists(), ActivityTypeOption(), ScoringModeOption(), if(), foreach(), ObjectiveFilterOption() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, in(), UpdateActive(), Insert(), TeleportDescriptionRepository(), Perpetuum.Zones.Teleporting, CreateTeleportDescriptionFromRecord() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.20
Nodes (10): Item.cs, StackTo(), Unstack(), UpdateAllProperties(), if(), GetBasePropertyModifier(), CheckOwnerOnlyCharacterAndThrowIfFailed(), AddPropertiesToDictionary() (+2 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, HandleRequest(), CheckExtensionLevelAndThrowIfFailed(), Perpetuum.RequestHandlers.Sparks, SparkTeleportUse(), PerpetuumException(), using() (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, PublicContainer, Perpetuum.Containers, return(), CreateWithRandomEID(), GetOrThrow(), AcceptVisitor() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, RefreshNow(), CanRefreshNow(), OnIsRefreshingChanged(), catch(), LoadAsync(), Perpetuum.AdminTool.ViewModels (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, GenerateLoot(), foreach(), CreateRelicLootFromRecord(), IRelicLoot, HasValidLoots(), RelicLootReader, Perpetuum.Services.Relics (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, ToDictionary(), Perpetuum.Groups.Corporations.Applications, DeleteAll(), GetApplications(), foreach(), GetApplicationsByCharacter() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, GetHashCode(), FromObject(), FromDictionary(), ToDictionary(), string(), Perpetuum.GenXY, ToString() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, Perpetuum.Services.EventServices.EventProcessors, OnError(), HandleMessage(), OnCompleted(), IEventProcessor, NotImplementedException() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, ToDictionary(), IsSkipped(), ProductionLiveComponent, ProductionComponent(), EffectiveAmount(), switch() (+1 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, SetData(), if(), Perpetuum, Create(), PerpetuumException(), foreach() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, AcceptVisitor(), ProcessAreaHelper(), Prepare(), return(), if(), FillBufferWithCurrentAltitude(), VisitTerraformingOperation() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, ComputeBulkChanges(), BuildInsert(), BuildDelete(), Perpetuum.AdminTool.Editing, RawSqlChange(), if() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, WriteSessionToSql(), Perpetuum.Services.ProductionEngine, AddMember(), Factory(), GetQueryDictionary(), foreach() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, SeasonRow(), if(), CreateNew(), RefreshOriginalFromCurrent(), ApplySnapshot(), Perpetuum.AdminTool.Seasons (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneMiningAmount(), ModifyDroneHarvestingAmount(), Perpetuum.Items.Ammos, ModifyDroneDamage(), ModifyDroneRemoteRepairAmount(), Initialize(), AcceptVisitor() (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.22
Nodes (9): ContentInvariantTests.cs, The_shape_these_invariants_use_really_does_detect_a_dangling_reference(), if(), FROM(), Perpetuum.Tests.Integration.Content, Every_documented_content_invariant_holds(), Invariant(), foreach() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel(), CanRefresh(), catch(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), OnIsLoadingChanged() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, UpdateLeader(), UpdateMemberRole(), InsertMember(), DeleteMember(), GetGangIDByMember(), IGangRepository (+1 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, SetFriendSocialState(), GetFriendSocialState(), RemoveFriend(), Perpetuum.Services.Social, ICharacterSocial, GetFriends() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, CreateTeleportStrategy(), Perpetuum.RequestHandlers.Zone, HandleRequest(), VisitMobileWorldTeleport(), using(), VisitMobileStrongholdTeleport(), GetTeleport() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, foreach(), CreateFromDbDataRecord(), if(), Perpetuum.Zones.Terrains.Materials, GenerateRareMaterials(), RareMaterialHandler() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Editing, ComputeBulkChanges(), BuildDelete(), BuildInsert(), if() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, EntityDynamicProperties, Clear(), Contains(), return(), Remove(), Perpetuum.EntityFramework, ToGenxyString() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, using(), Perpetuum.RequestHandlers, foreach(), ContainerFinder(), ContainerMover, if() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, foreach(), catch(), if(), Perpetuum.RequestHandlers.Zone, using(), ZonePBSFixOrphaned (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, Perpetuum.Services.ProductionEngine.ResearchKits, ResearchKit(), IsMatchingWithItem(), GetCalibrationDefaults(), GetResearchLevelByDefinition(), GetResearchLevel() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, GetBonus(), EndEvent(), Start(), Update(), SetEvent(), Stop(), GetTimeRemained() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, if(), Perpetuum.Services.MissionEngine.MissionStructures, Use(), SimpleSwitch, CreateSuccessBeam(), CanUseAndCheckError() (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, ToString(), IHaveStandingLimit, PBSStandingController(), AddStandingInfoToDictonary(), if(), IStandingController (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Insert(), Update(), Perpetuum.Services.Channels, GetAll(), ChannelRepository(), Channel() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, while(), foreach(), PruneInactiveHostiles(), if(), CoveringAI(), UpdateMovement(), WriteLog() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, EnqueueDelete(), AddStat(), Discard(), Save(), RemoveSelectedStat(), Perpetuum.AdminTool.ViewModels, OnRowChanged() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, OnPropertyChanging(), SetValue(), Update(), OnAfterPropertyChanging(), CalculateValue(), if(), NullProperty() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, Visit(), if(), ItemEnablerExtensionChecker(), Perpetuum.Items, CheckExtensions(), CheckItemEnablerExtensions() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, ToDictionary(), Perpetuum.Zones.CombatLogs, switch(), if(), HandleCombatEvent(), CombatSummary() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, GetIndustrialCorpByAlliance(), GetAllDefaultCorporationEid(), GetAllianceEidByRace(), GetAllianceEidByPostFix(), SelectOpposingAlliance(), LoadAllianceInfo(), IsCorporationDefault() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.22
Nodes (9): LandMine.cs, UpdateUnitVisibility(), IsInRangeOf3D(), LandMine, OnUnitsFound(), AcceptVisitor(), OnUpdate(), GetNoticedUnits() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, Perpetuum.Services.MissionEngine, IsMissionRunningWithThisCategoryAndLevel(), IsCollectorAvailable(), CheckTutorialMissions(), IsMissionRunningWithThisCategory(), GetConfigMissionsByCategoryAndLevel(), IsConfigMissionAvailable() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, foreach(), if(), HandleRequest(), catch(), using(), PBSMakeConnection (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.22
Nodes (9): Gate.cs, if(), DeleteAndCleanUp(), Gate(), HasAccess(), for(), UseGateWithCharacter(), using() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, UpdateProperty(), Perpetuum.Modules.Weapons, ApplyEffectModifiers(), CalculateValue(), GetDamageBuilder(), AcceptVisitor(), CheckAccuracy() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, EffectToken(), ToString(), NewToken(), if(), GetHashCode(), Equals() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, if(), Perpetuum.AdminTool.NewItem, FormatConfigValue(), RawSqlChange(), foreach(), AppendEntityInsert() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, IChannelBanRepository, Ban(), GetBannedCharacters(), UnBanAll(), UnBan(), Perpetuum.Services.Channels (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, AuthenticateAsync(), if(), Authenticator(), catch(), Perpetuum.AdminTool.Data, AuthOutcome (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, Perpetuum.Services.EventServices, ChatEcho(), DirectMessenger(), if(), NpcChatEcho(), HandleMessage() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, foreach(), EnsureLock(), BuildPath(), RunSupportModules(), if(), SupportAI(), UpdateMovement() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, Vector2(), TensionedEaseInEaseOut(), Perpetuum, DistanceFalloff(), DirectionToVector(), DistanceFromLineSegment(), DirectionTo() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, SaveToDb(), Get(), if(), Perpetuum.Zones.Intrusion, IntrusionSiteInfo(), ToDictionary() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, Perpetuum.Zones.Artifacts, ArtifactInfo(), DynamicArtifactInfo(), if(), NonPersistentArtifactInfo(), GenerateArtifactInfo() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, CreateFrom(), ModuleInfo(), Perpetuum.Robots.Fitting, ToGenxyString(), if(), ToDictionary() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, WarmUpEnergyState(), RefreshAll(), PBSHighwayNode(), foreach(), ActiveEnergyState(), Enter(), EnergyStateFactory() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), RandomizeDirection(), if(), Visit(), BuildPacket() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, SendReplyCommand(), LoadPlayerAndSendReply(), IZoneEnterQueueService, RemovePlayer(), GetQueueInfoDictionary(), Perpetuum.Zones (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.22
Nodes (9): Mission.cs, InitIssuer(), ArgumentOutOfRangeException(), GenerateMissionFromRecord(), if(), GetSlimInfo(), Mission(), switch() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, AcceptVisitor(), IsExistingIndex(), ToString(), Perpetuum.Services.MissionEngine.Missions, LoadIssuer(), foreach(), CheckConsistency() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, Perpetuum.Bootstrapper.Modules, switch(), TerrainsModule, Load(), foreach(), ArgumentOutOfRangeException() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository(), GetAllByAccount(), GetAll(), Get(), Perpetuum.Accounting.Characters, Remove() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, switch(), SetBalance(), Perpetuum.Accounting.Characters, CharacterWallet(), OnCommited(), OnBalanceUpdating() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, Perpetuum.Modules.EffectModules, EccmModule(), OnAction(), GetProperties(), if(), CreateEffect() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, OnRemoved(), GetTargets(), EffectTargetSelector(), foreach(), AuraEffect, OnTick(), ToString() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, Perpetuum.Zones.PBS.CoreTransmitters, GetDebugInfo(), PBSCoreTransmitter(), if(), PBSActiveObjectAction(), AcceptVisitor() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, CreateSuccessBeam(), if(), Perpetuum.Services.MissionEngine.MissionStructures, IsBeamPublic(), MissionStructure(), CreateInteractionBeam() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, SetActivePresence(), SapAttackerPresence(), ToString(), IsActivePresence(), DeactivatePresence(), ReferenceEquals() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetCreditChange(), SetTransactionType(), TransactionLogEventBuilder, SetInvolvedCharacter(), Perpetuum.Common.Loggers.Transaction, Build(), SetCreditBalance() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, Perpetuum.Items.Templates, Init(), CreateRobotTemplateRelationFromRecord(), Get(), foreach(), GetAll() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, if(), HunterPatrolAI(), Enter(), ToHunterApproachAI(), Update() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, foreach(), using(), OnMineralScanned(), if(), Visit(), Perpetuum.Zones.Scanning.Scanners (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, foreach(), Buy(), EntriesToDictionary(), CreateItemShopEntryFromRecord(), Perpetuum.Services.ItemShop, IsInOperationRange(), ItemShopEntry() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, TradeService, lock(), ClearTrade(), if(), GetTrade(), AddTrade() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, Equals(), return(), HasFlags(), SetFlags(), TerrainControlInfo, Perpetuum.Zones.Terrains (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, if(), HandleRequest(), foreach(), CalculateBufferOffset(), ZoneSmooth, return() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, SpawnNpcs(), CreateLoots(), foreach(), if(), Scan(), Perpetuum.Zones.Artifacts.Scanners (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, Update(), IntervalTimer(), if(), Perpetuum.Timers, IsPassed(), Reset() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, Update(), Stop(), while(), if(), AsyncProcess(), catch() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), if(), OnOkClick(), OnCancelClick(), CategoryFlagsPickerWindow() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, ToCharacters(), WithError(), ToCorporation(), SetupMessageSender(), SetData(), if(), MessageBuilder() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI, if(), IdleAI(), ToAggressorAI(), ToHomeAI() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectDefaultModifiersDictionary(), Perpetuum.Zones.Effects, GetEffectInfosDictionary(), GetEffectInfo(), GetEffectDefaultModifiers(), foreach() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSCalibrationProgramForgeEnablerNode, PBSResearchLabEnablerNode, PBSRefineryEnablerNode, PBSMillEnablerNode, PBSReprocessEnablerNode, PBSRepairEnablerNode, PBSPrototyperEnablerNode (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, if(), SaveParticipantsToDb(), Perpetuum.Zones.CombatLogs, Save(), CreateReportData(), CombatLogSaver() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, CreateLogEventFromRecord(), WriteLog(), if(), GetAll(), values(), Perpetuum.Services.TechTree (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, SetStanding(), StandingHandler(), StandingsHolder(), if(), foreach(), GetOrAddStandingHolder(), SendStandingDataChangedToHosts() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, Perpetuum.Zones.Terrains, action(), ClearPlantsCircle(), foreach(), CreateGarden(), ClearConcreteCircle(), SetConcreteCircle() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, NpcDeathLogEvent, WriteLogEventToDb(), PlayerDeathLogger(), Perpetuum.Players, Write(), if() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnUnitScaleChanged(), if(), OnPropertyChanged(), OnPointsPerUnitChanged(), OnActivityTypeChanged(), GetEffectiveRateLabel() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, ToDictionary(), ToScanResult(), return(), MineralScanResultItem(), Create(), if() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, if(), BuildDelete(), ComputeBulkChanges(), foreach(), BuildInsert(), RawSqlChange() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, Initialize(), HasDuplicateFields(), LoadFromClone(), Perpetuum.AdminTool.NewItem, RemoveRow(), AddRow() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, using(), Perpetuum.RequestHandlers, CreateItemRequestHandler(), GetTargetContainer(), CreateItem(), if() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, Perpetuum.Zones, CreatePassableBitmap(), Bitmap(), if(), CreateBitmap(), SaveBitmapHelper() (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, if(), AddNode(), foreach(), GenerateNewNode(), GetNodesByArea(), WriteLog(), TryGetNode() (+1 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, Perpetuum.Zones.NpcSystem.Flocks, SpawnAllMembers(), MembersCount(), GetFlockOrThrow(), GetFlock(), foreach() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.22
Nodes (9): Lock.cs, switch(), Lock(), Cancel(), LockEventHandler(), Perpetuum.Zones.Locking.Locks, Start(), Update() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, LoadAsync(), Perpetuum.AdminTool.ViewModels, QueueSave(), if(), catch(), AutoMarketConfigViewModel() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, PBSRegGetEidsByRegisteredCharacter(), foreach(), GetRegisteredMembers(), ClearMembersFromSql(), DeleteRegisteredMembers(), WriteRegistersToDb() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, OnAction(), if(), AcceptVisitor(), Perpetuum.Modules, OnRepair(), RemoteArmorRepairModule() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, GetTargetUnits(), ApplyEffect(), CheckDeploymentAndThrow(), foreach(), SetDespawnTime(), Perpetuum.Zones.FieldEffectGenerators, OnUpdate() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, SimulateFitting(), PowerGridProperty(), if(), DecayChanceProperty(), foreach(), AddProperty(), CpuProperty() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, OnUpdate(), Perpetuum.Zones.FieldEffectGenerators, SetDespawnTime(), OnEnterZone(), foreach(), ApplyEffect(), CheckDeploymentAndThrow() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, RefreshAllAsync(), foreach(), Perpetuum.AdminTool.Common, LookupCache, RefreshTemplatesAsync(), while() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, ToString(), NpcReinforcementWave(), SetActivePresence(), ReferenceEquals(), Perpetuum.Zones.NpcSystem.Reinforcements, IsActivePresence() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, BackToList(), if(), SeasonsViewModel(), ShowSeasons(), OnShowPackagesChanged(), OnIsInDetailChanged(), Perpetuum.AdminTool.ViewModels (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, ForceSpawnRelicAt(), IRelicManager, GetRelicListDictionary(), Update(), Start(), Stop() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.22
Nodes (9): Creature.cs, UpdatePlayerVisibility(), OnUnitVisibilityUpdated(), Perpetuum.Zones.NpcSystem, switch(), OnUnitLockStateChanged(), SelectOptimalLockTargetFor(), UpdateUnitVisibility() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, EnqueueAccount(), catch(), RefreshQueue(), Stop(), Update(), Perpetuum.Services.Relay, Start() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, for(), foreach(), RedeemableItemInfo(), Redeem(), if(), GoodiePackHandler(), CreateFromRecord() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, OnLoaded(), InitializeComponent(), if(), RequestBack(), SeasonsView(), Perpetuum.AdminTool.Views (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, Perpetuum.Services.MarketEngine, MarketAutoOrdersManager, ConsolidateStatistics(), ConsolidateStatisticsAsync(), Stop(), RecalculatePricesAndRenewOrdersAsync(), Start() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetExtensions(), foreach(), GetAllCorporationExtensions(), GetAllSchoolExtensions(), GetAllMajorExtensions(), GetAllSparkExtensions(), Perpetuum.Services.ExtensionService (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, if(), PrepareDeliverOneAssignment(), SendCommandWithTransportAssignmentsAndContainer(), using(), TransportAssignment(), catch(), AdministerDelivery() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, RawSqlChange(), ComputeBulkChanges(), BuildInsert(), Perpetuum.AdminTool.Editing, foreach(), if() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, if(), foreach(), HandleRequest(), switch(), Perpetuum.RequestHandlers.Markets, using() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, Ban(), IsBanned(), Perpetuum.Services.Channels, UnBanAll(), GetBannedCharacters(), UnBan() (+1 more)

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, SAPRelic, PopRelic(), SetOutpost(), Perpetuum.Services.Relics, if(), BuildAndAddToZone()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, LoadZoneSpawnPicksAsync(), LoadAllAsync(), while(), PresenceLoad, PresenceRepository(), Perpetuum.AdminTool.Npc

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, catch(), AcceptSocketCallback(), Start(), Perpetuum.Network, if(), ListenerHelper()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, NPCBaseSpawnState(), NPCBaseGrowthState(), OnSpawned(), GrowthState(), for(), GrowSpawnState(), if()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterApproachAI(), HunterDroneAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterSelfDestructAI(), ToHunterRetreatAI(), ToHunterPatrolAI()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, WeightInfo(), PickRandomItem(), LotteryItem(), AcceptVisitor(), if(), Perpetuum.Items

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, PerpetuumException(), using(), if(), CorporationRentHangar(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, CharacterCleaner(), CleanUp(), if(), ProductionAbort(), MissionForceAbort(), Perpetuum.Accounting.Characters

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, GetGenerators(), Generate(), ISplittableLootGenerator, Perpetuum.Services.Looting, GetInfos(), ILootGenerator

### Community 696 - "Entity (Community 696)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TryInvokeStrategy(), TargetRandomTile(), TargetRichestTile(), Perpetuum.Zones.NpcSystem.TargettingStrategies, GetStrategy(), IndustrialTargetSelectionStrategy(), TargetPoorestTile()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, foreach(), CheckArguments(), Command(), ToString(), if(), Perpetuum

### Community 663 - "Entity (Community 663)"
Cohesion: 0.25
Nodes (8): Robot.cs, StopAllModules(), InitComponents(), ResetTimer(), GetRobotComponent(), foreach(), CheckEnergySystemAndThrowIfFailed(), if()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, SendUpdateToOwnerAsync(), RelocateItem(), RobotInventory, ReloadItems(), AddItem(), AcceptVisitor(), Perpetuum.Robots

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, AddProperty(), AcceptVisitor(), TargetBlinderModule(), SetupEffect(), if(), Perpetuum.Modules.EffectModules

### Community 841 - "Entity (Community 841)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, AddSafeSpawnPoint(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, if(), HandleRequest(), Sender(), SendSafeSpawnPoints()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, Perpetuum.Zones.Terrains.Terraforming.Operations, if(), AcceptVisitor(), return(), SimpleTileTerraformingOperation(), ProduceDirection()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, WriteRobotPrices(), Perpetuum.Services.MarketEngine, Update(), if(), foreach(), MarketRobotPriceWriter()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, Undock, PerpetuumException(), Perpetuum.RequestHandlers, CheckUndockConditionsAndThrowIfFailed(), HandleRequest(), if()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, InsuranceDescription, if(), PayOut(), Perpetuum.Services.Insurance, ToString(), InsurancePayOut()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, GetAll(), Delete(), Perpetuum.Zones.Terrains.Materials.Minerals, Update(), IMineralNodeRepository, Insert()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, TimeKeeper(), Start(), Update(), SetStart(), Reset(), Perpetuum.Timers

### Community 661 - "Entity (Community 661)"
Cohesion: 0.25
Nodes (8): Coin.cs, PerpetuumException(), RemoveFromContainer(), Perpetuum.Services.ItemShop, if(), CreateASICoin(), AddInfoToDictionary(), CreateTMCoin()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, GetByCharacter(), GetByAccount(), Add(), Stop(), OnSessionAdded(), SessionManager(), if()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, ClearVolunteer(), AddVolunteer(), catch(), TakeOverCeoRole(), using(), GetVolunteer(), Perpetuum.Groups.Corporations

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, if(), ConvertBack(), Perpetuum.AdminTool.Common, Convert(), CategoryFlagsDescriptionConverter, AttributeFlagsDescriptionConverter

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, ExpiringLosHolder(), ResetLineOfSight(), UnitVisibility(), Perpetuum.Units, GetLineOfSight(), if()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, ToDictionary(), Perpetuum.Zones.Decors, GetServerPosition(), DecorDescription, GetHomogeneousPosition(), FindQuaternionRotationAndMirror(), FindQuaternionRotation()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, PartRef(), ParsePartIds(), ExportAsync(), while(), return(), var(), Perpetuum.AdminTool.Export

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, using(), MarketInsertAverageForCF(), Perpetuum.RequestHandlers.Markets, if(), foreach(), HandleRequest()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, FromTime(), FromCurrentTime(), GetDayState(), Perpetuum.Services.Daytime, if(), GameTimeInfo()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, SetFriendSocialState(), ToDictionary(), Perpetuum.Services.Social, GetFriends(), GetFriendSocialState(), foreach(), RemoveFriend()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, foreach(), AddPresenceRowWindow(), OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent(), OnAddClick()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, Perpetuum.Bootstrapper.Modules, NamedParameter(), InitItems(), foreach(), EntitiesModule, Load()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, TryPriorityStrategy(), Update(), SentryTurretCombatAI(), InitSelector(), if(), Perpetuum.Zones.NpcSystem.AI

### Community 758 - "Entity (Community 758)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, DeleteAndInform(), DeleteInsurance(), if(), return(), SendInsuranceListToCharacter(), IsInsured(), InsuranceHelper()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, CheckFieldTerminalRange(), CheckContainerType(), StackItems, using(), Perpetuum.RequestHandlers.Zone.Containers, HandleRequest()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, HandleRequest(), foreach(), RedeemableItemRedeem(), using(), Perpetuum.RequestHandlers, if()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, foreach(), EnqueueMissionEventInfo(), CollectTargetsFromAllGangMembers(), EnqueueMissionEventInfoLocally(), if(), SignalParticipationAsync(), MissionHandler()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, Cancel(), LoginAsync(), LoginViewModel(), Perpetuum.AdminTool.ViewModels, switch(), OpenSettings()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, CorporationLogger(), Factory(), Perpetuum.Groups.Corporations.Loggers, GetHistory(), WriteLogEventToDb(), SetMemberRole()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, GetAll(), Delete(), Add(), NpcSafeSpawnPointsRepository()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, Perpetuum.Zones.PBS.EffectNodes, PBSEffectEmitter, GetTargetUnits(), CollectCoreConsumption(), foreach(), OnPropertyChanged(), OnApplyEffect()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, MatchesFilter(), foreach(), AddSetThresholdViewModel(), if(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, using(), Perpetuum.Accounting, Start(), catch(), foreach(), Update(), Stop()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), using(), ZoneDecorDelete, PerpetuumException()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, ValidatePlayer(), VisitTeleport(), VisitMobileTeleport(), TeleportPlayerValidator(), switch(), if(), TeleportUse()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): StaleOnlineFlagCensus.cs, StaleOnlineFlagCensus.cs, Report(), Perpetuum.Services.Sessions, Update(), Stop(), Start(), StaleOnlineFlagCensus()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), if(), Perpetuum.Server, DisplayException(), catch(), foreach()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, AppendToPacket(), ToString(), LootItem(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, using(), MineralScanResultMove, Perpetuum.RequestHandlers, if(), HandleRequest(), foreach()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Perpetuum.Zones.Movements, if(), Start(), SelectRandomDirection(), Update(), RandomMovement()

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Upsert(), return(), Perpetuum.Services.EventServices, if(), DiscordPinStateRepository, public()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, Max_returns_the_higher_of_the_two(), Clamp_int_bounds_the_value(), Perpetuum.Tests.Unit, ToBool_is_true_only_above_zero(), ValueTypeExtensionsTests, Min_returns_the_lower_of_the_two()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, while(), SignInInfo(), SendQueueInfoToWaitingClients(), LoginQueueService(), lock(), DequeueAccountInfo(), if()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, if(), HandleRequest(), GangKick(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs

### Community 681 - "Entity (Community 681)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, ZoneEnterQueueService(), while(), lock(), if(), LoadPlayerAndSendReply(), SendReplyCommand(), OnQueueChanged()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, in(), and(), ClearLog(), ContainerLogEntry, Perpetuum.Containers, SaveToDb(), LogsToDictionary()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, ToDictionary(), Spark, SetRelatedExtensions(), DeleteRelatedExtensions(), foreach(), Perpetuum.Services.Sparks

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, CreateNew(), ApplySnapshot(), RobotTemplateRelationRow(), RobotTemplateRelationSnapshot, RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Templates

### Community 694 - "Entity (Community 694)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, RemovePlayerInfo(), OnUpdate(), Perpetuum.Zones.Intrusion, IncrementPlayerScore(), AppendPlayerTopScoresToPacket(), GetPlayersInSAPRange(), AppendTopScoresToPacket()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, CreatePresenceConfigurationFromRecord(), CreateIZGroupFromRecord(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceConfigReader, GetAll(), foreach()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Update(), Stop(), Start(), foreach(), InterzonePresenceManager(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences

### Community 623 - "Entity (Community 623)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, foreach(), AcceptVisitor(), BlurTerraformingOperation(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection(), if()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, Perpetuum.Bootstrapper.Modules, typeof(), GetCommands(), foreach(), CommandsModule, Load()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, LoadAllConfig(), Insert(), foreach(), Get(), PerpetuumException(), Update(), Perpetuum.Zones.NpcSystem.Flocks

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, PerpetuumException(), Perpetuum.RequestHandlers.Gangs, using(), if(), GangDelete(), HandleRequest()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, GetAllActivePresences(), GetActivePresence(), INpcPresences, Perpetuum.Zones.NpcSystem, GetNextPresence(), HasActivePresence()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, InitializeComponent(), if(), AddAutoMarketItemWindow(), Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.25
Nodes (8): ZoneExtensions.Beam.cs, Perpetuum.Zones, foreach(), SendBeamsToPlayer(), CreateSingleBeamToPositions(), CreateAlignedDebugBeam(), builderAction(), for()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, DoHarvesting(), AcceptVisitor(), Perpetuum.Modules, RemoteControlledHarvesterModule(), if(), OnAction()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, while(), Perpetuum.AdminTool.Views, OnSaveClick(), NpcLootView(), InitializeComponent(), OnAddClick(), OnReloadClick()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, GetValue(), GetArea(), Perpetuum.Zones.Terrains, SetArea(), SetValue(), ILayer

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, if(), Close(), SeasonWizardWindow(), OnFinishOrNextClick(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, Perpetuum.AdminTool.Views, OnOkClick(), RobotTemplateEditorWindow(), if(), InitializeComponent(), OnCancelClick()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayQuantityAndReward(), Log(), if(), MissionTargetRewardCalculator(), PayAsArtifact(), PayAsMineral(), PayReward()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, Trashcan, return(), MoveToTrash(), Perpetuum.Containers.SystemContainers, IsItemTrashed(), Get()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, if(), AcceptVisitor(), GetTrainingCorporation(), TrainingDockingBase(), return(), Perpetuum.Zones.Training

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, Perpetuum.RequestHandlers.Trades, TradeSetOffer(), lock(), HandleRequest(), CheckTradersAndThrowIfFailed(), catch()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Log(), GetHistory(), Format(), Perpetuum.Services.MarketEngine, MarketTaxChangeLogger(), LogEventFormatter()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, ZonePutPlant, using(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), PerpetuumException()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, ICentralBank, AddAmount(), CentralBank, SubAmount(), Update(), Perpetuum.Common

### Community 648 - "Entity (Community 648)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, OnIsLoadingChanged(), foreach(), catch(), CanRefresh(), AutoMarketRawMaterialsViewModel(), RefreshAsync(), Perpetuum.AdminTool.ViewModels

### Community 647 - "Entity (Community 647)"
Cohesion: 0.25
Nodes (8): PathFindService.cs, Update(), Stop(), ProcessPathFindingQueue(), for(), Perpetuum.Services.PathFind, EnqueuePathFinding(), Start()

### Community 658 - "Entity (Community 658)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, OnAltitudeUpdated(), OnAltitudeAreaUpdated(), if(), CalculateSlope(), return(), SetValue(), Perpetuum.Zones.Terrains

### Community 657 - "Entity (Community 657)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, var(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, EconomyNicFlowViewModel(), catch(), CanRefresh(), TotalIn()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, HandleRequest(), if(), using(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateAdd()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, GenerateMineralNode(), Execute(), VisitGravelLayer(), VisitMineralLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, if()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, LineTo(), IsInRange(), Perpetuum, GetAngle(), for(), if()

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, EnqueueProgressInfo(), AddKeys(), DeliveryHelper(), Perpetuum.Services.MissionEngine.MissionTargets, if(), Factory()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, while(), Perpetuum.AdminTool.Packages, return(), BuildFilteredList(), GetTierLabel(), CategoryFlagsMask(), MatchesAnyRoot()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, NotImplementedException(), Update(), Perpetuum.Groups.Corporations, Get(), Delete(), CreateVolunteerCEOFromRecord(), Insert()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, using(), if(), ExtensionRevert, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Extensions

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, CreateWithRandom(), _action(), TimerAction(), Update(), Perpetuum.Timers, if()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Transactional, Rollback(), SetValue(), Prepare(), GetValue(), Commit(), Perpetuum.Data

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, using(), if(), CreateCorporationHangarStorage(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, ChatLoggerFactory(), ChatLogFormatter, ChatLogEvent(), Perpetuum.Common.Loggers, Format(), LogMessage()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, Unequip(), while(), SetupEffect(), RegisterDamage(), Perpetuum.Modules.AdaptiveAlloy, SetRenewRequired(), switch()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, IsApproximatelyEqual(), if(), Clamp(), return(), IsZero(), Mix(), IsInRange()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent(), AddSetMemberWindow(), if(), OnAddClick()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, if(), AcceptVisitor(), DoExtractMinerals(), RemoteControlledDrillerModule(), OnAction(), Perpetuum.Modules

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, if(), DoDecay(), OutpostDecay(), ResetDecayTimer(), Perpetuum.Zones.Intrusion, OnUpdate()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithPropertyModifier(), WithOwner(), WithDuration(), if(), EffectBuilder(), Build(), foreach()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, AdminMissionStartByRequest(), MissionStartForRequest(), using(), while(), StartMission(), StartAsync()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Update(), Perpetuum.Zones.NpcSystem.Presences, _presenceFactory(), LoadAll(), Factory(), GetPresences(), OnPresenceExpired()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, AddProperty(), AcceptVisitor(), TargetPainterModule(), SetupEffect(), Perpetuum.Modules.EffectModules, if()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, Perpetuum.Zones.Intrusion, OnModuleUse(), IncrementPlayerScore(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), ActiveHackingSAP()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnEnterZone(), AddLock(), AcceptVisitor(), Perpetuum.Zones.NpcSystem, OnUnitTileChanged(), OnUpdate(), OnUnitEffectChanged()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, using(), Perpetuum.RequestHandlers, foreach(), DockAll(), catch(), HandleRequest()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, switch(), IsAdminOrGm(), IsAnyPrivilegeSet(), IsAny(), return(), Perpetuum

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, ProductionCost, ProductionCostReader(), Perpetuum.Services.ProductionEngine, GetProductionCostModByED(), GetProductionCostByED(), IProductionCostReader

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, if(), EnergyDispersionModule(), AddProperty(), EnergyDispersionEventArgs(), Perpetuum.Modules, ModifyValueByReactorRadiation()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, Perpetuum.Zones.Teleporting.Strategies, TeleportWithinZone(), DoTeleportAsync(), catch(), if(), Factory()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, LoadPlantRulesWithOverrides(), if(), foreach(), Perpetuum.Zones.Terrains.Materials.Plants, PlantRuleLoader(), LoadRuleByName()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, Perpetuum.RequestHandlers.Markets, using(), if(), ActivityEvent(), HandleRequest(), MarketBuyItem()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, Perpetuum.Containers, return(), Create(), AcceptVisitor(), InfiniteBoxContainer, if()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.25
Nodes (8): Effect.cs, EffectFactory(), AppendToStream(), ApplyTo(), EffectEventHandler(), Update(), Perpetuum.Zones.Effects, OnTick()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, Perpetuum.AdminTool.NewItem, var(), LoadFromClone(), AddTechTreeRow(), AddEnablerExtension(), AddResearchCost(), Initialize()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, CreateOreNPCSpawn(), CreateFromRecord(), CreateNpcBossAddSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcementsRepository, NpcReinforcements()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, if(), AcceptVisitor(), AddProperty(), MineDetectorModule()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, GetArtifacts(), GetArtifactLoots(), GetArtifactInfo(), CreateArtifactFromRecord(), Perpetuum.Zones.Artifacts.Repositories, if()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), KioskSubmitItem

### Community 741 - "Entity (Community 741)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, AddItem(), AutoMarketTradeListViewModel(), catch(), LoadAsync(), Remove(), Perpetuum.AdminTool.ViewModels, QueueSave()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers, ReturnCorporationOwnderItems(), using(), if()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, Perpetuum.Zones.DamageProcessors, SensorDampenerEventArgs, DemobilizerEventArgs, DamageTakenEventArgs, CombatEventArgs, KillingBlowEventArgs

### Community 744 - "Entity (Community 744)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, InitializeComponent(), OnAddClick(), OnReloadClick(), Perpetuum.AdminTool.Views, RobotTemplateRelationsView(), while(), OnSaveClick()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.25
Nodes (8): Npc.cs, Npc(), SetEP(), SearchForMissionOwnerAndSubmitKill(), IsHostile(), EnqueueKill(), if(), IsWalkable()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, foreach(), FittingPresetApply(), using(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), if()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, foreach(), HandleRequest(), MineralScanResultDelete, Perpetuum.RequestHandlers, using(), if()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, while(), TakeDamage(), ProcessFirstDamage(), CalculateAbsorbedDamage(), Perpetuum.Zones.DamageProcessors, foreach(), CalculateKersValue()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, TeleportDescription, ToDictionary(), Perpetuum.Zones.Teleporting, IsValid(), GetRandomTargetPosition(), if()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, Perpetuum.AdminTool.ViewModels, ConnectionSettingsViewModel(), BuildSnapshot(), var(), TestAsync(), Save()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, RemoveSelected(), Load(), Perpetuum.AdminTool.ViewModels, TryAddLanguage(), TranslationsViewModel(), TryAddKey(), Save()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, RepathToTarget(), HunterSelfDestructAI(), Enter(), if()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, ZoneUnitReader(), if(), CreateUnit(), catch(), GetAll()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, ITcpConnection, Disconnect(), TcpConnectionEventHandler(), Receive(), Send(), Perpetuum.Network

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, HandleRequest(), GateSetName, if()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, Perpetuum.RequestHandlers.Corporations, CorporationVolunteerForCeo(), if(), HandleRequest(), using(), PerpetuumException()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Extend(), Perpetuum.Timers, ToString(), Update(), Reset(), TimeTracker()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, while(), RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, if(), foreach(), GenerateNoise()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetCharacterDefaultExtensions(), GetEnablerExtensions(), Perpetuum.Services.ExtensionService, IExtensionReader, GetExtensions(), GetRobotComponentExtensionBonus()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, while(), ToDictionary(), PlantPhase, Perpetuum.Zones.Terrains.Materials.Plants, if(), GetNextState(), IsBlocking()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, ListContainer, HandleRequest(), CheckFieldTerminalRange(), CheckContainerType(), using(), Perpetuum.RequestHandlers.Zone.Containers

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Npc, RefreshOriginalFromCurrent(), FlockRow(), FlockSnapshot

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): SessionDiagnosticsTests.cs, SessionDiagnosticsTests.cs, Perpetuum.Tests.Unit, A_stale_login_with_no_session_left_is_reported_as_a_flag_nobody_cleared(), SessionDiagnosticsTests, A_closing_session_is_reported_with_everything_needed_to_stitch_the_other_lines(), A_census_reports_the_flags_that_have_nobody_connected_behind_them(), A_stale_login_that_still_holds_a_session_reports_how_long_it_has_been_silent()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb(), CollectComponentsFromIndustrialMissions(), ToDictionary(), ToString(), SetComponentsFromRunningTargets(), SetTargetDefinition()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception(), PresenceWithNoFlocks(), TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), Invoke(), Issue033EmptyFlockTests(), Perpetuum.Tests.Regression

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, foreach(), BitItem(), ComposeValue(), AttributeFlagsPickerViewModel(), Perpetuum.AdminTool.ViewModels, if()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, AddAutoMarketItemViewModel(), foreach(), if(), MatchesFilter()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, catch(), OnCategoryFilterChanged(), AutoMarketOrdersViewModel(), OnIsLoadingChanged(), RefreshAsync(), Translate(), Perpetuum.AdminTool.ViewModels

### Community 805 - "Entity (Community 805)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, CheckTargetConsistency(), if(), Log(), ResetMyDictionary(), SetTargetPosition_ConfigTarget(), switch(), PerpetuumException()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, SetBalance(), Perpetuum.Groups.Corporations, OnCommited(), CorporationWallet(), GetBalance(), OnBalanceUpdating()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, if(), for(), HandleRequest(), ZonePlaceWall, using(), Perpetuum.RequestHandlers.Zone

### Community 779 - "Entity (Community 779)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, Perpetuum.Services.MissionEngine.MissionStructures, using(), OnPeriodOver(), CreateSuccessBeam(), CreateInteractionBeam(), AcceptVisitor(), catch()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, if(), HandleRequest(), GetMissionLog(), Perpetuum.RequestHandlers.Missions, RecordToMissionHistory(), MissionLogList

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, Perpetuum.Containers.SystemContainers, return(), SystemContainer(), GetByName(), AcceptVisitor(), if()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, DoTeleportAsync(), DoTeleport(), Perpetuum.Zones.Teleporting.Strategies, if(), TeleportToAnotherZone(), Factory()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, Perpetuum.AdminTool.NewItem, OnDefinitionNameChanged(), OnCategoryFlagsChanged(), LoadFromClone(), BasicPanelViewModel(), SuggestName(), SuggestDescriptionToken()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, Perpetuum.Zones.Teleporting, MobileTeleportZoneMapCache(), GetAll(), foreach(), IMobileTeleportToZoneMap, GetDestinationZones()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, Perpetuum.Services.Channels, ChannelMember(), HasRole(), WithRole(), ToDictionary(), ToString()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, Perpetuum.RequestHandlers, PerpetuumException(), using(), if(), HandleRequest(), ItemShopBuy

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Create(), AnonymousProcess(), Start(), Stop(), Update(), Perpetuum.Threading.Process

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, ForceUpdate(), DeleteTree(), DeleteTreeButNotRoot(), Perpetuum.EntityFramework, LoadOrThrow(), foreach()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithOptimalRange(), WithFalloff(), WithSourcePosition(), WithDamage(), WithAttacker(), if(), WithExplosionRadius()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, while(), return(), Perpetuum, for(), default(), action(), IsNullOrEmpty()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, HandleRequest(), GangSetLeader(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, if()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Loot, NpcLootSnapshot, NpcLootRow()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, GetTargets(), GangEffect, OnTick(), Perpetuum.Zones.Effects, OnRemoved(), if()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, IPseudoThreatManager, AwardPseudoThreats(), AddOrRefreshExisting(), Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, Update()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, SetCurrentWeather(), IWeatherService, GetCurrentWeather(), Perpetuum.Zones, Perpetuum.Services.Weather

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, Perpetuum.Players.ExtensionMethods, foreach(), SendStartProgressBar(), SendPacket(), ToCharacters(), SendEndProgressBar()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, LoadCorporateInfo(), Get(), GetAnyInfoDictionary(), FlushCache(), RemoveFromCache(), ToDictionary(), Perpetuum.Groups.Corporations

### Community 655 - "Entity (Community 655)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, GetMaterialExtensionBonus(), GetFacilityInfo(), foreach(), GetAdditiveComponent(), Perpetuum.Services.ProductionEngine.Facilities, return(), GetMaterialMultiplier()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, if(), EndResearch(), CalculateFinalResearchTimeSeconds(), CalculateMaterialAndTimeEfficiency(), PerpetuumException(), return(), LoadItemAndResearchKit()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, SelectPrimaryTarget(), AttackHostile(), Perpetuum.Zones.NpcSystem.AI, Exit(), Enter(), ToActiveAI(), Update()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, if(), GetRaceSpecificCoinDefinition(), GetSolvableRandomMissionsAtLocation(), PerpetuumException(), Visit(), UpdatePositionById(), MissionLocation()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, while(), Stop(), UpdateLoop(), RemoveProcess(), AddProcess(), Perpetuum.Threading.Process, Start()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, Get(), CreatePresenceConfigurationFromRecord(), Perpetuum.Zones.NpcSystem.Presences, PresenceConfigurationReader, if(), GetAll()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, if(), EquipmentSetBonusResult(), Compute(), EquipmentSetBonusCalculator(), foreach()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, switch(), SpeedMaxProperty(), Perpetuum.Units.ItemProperties, IsRelated(), if(), CalculateValue()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, if(), Enqueue(), TryDequeue(), while(), PriorityQueue(), Perpetuum.Collections

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, Perpetuum.Items.Templates, if(), RobotTemplateReader, Get(), CreateRobotTemplateFromRecord(), GetAll()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Perpetuum, Remove(), NotImplementedException(), GetAll(), CachedReadOnlyRepository(), Get()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationVoteCast, HandleRequest(), PerpetuumException(), using()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, TechTreeDonate(), using(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.TechTree, if()

### Community 617 - "Entity (Community 617)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, GenerateArtifacts(), FindArtifactPosition(), foreach(), while(), Perpetuum.Zones.Artifacts.Generators, HasArtifacts(), GetNextArtifactType()

### Community 616 - "Entity (Community 616)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, if(), Perpetuum.AdminTool.Entities, Entry(), CategoryFlagsCatalog(), Describe(), foreach()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToString(), ToPacket(), ToItem(), ToDictionary(), Perpetuum.Zones.Scanning.Results, MineralScanResult()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, Perpetuum.Services.MissionEngine.MissionStructures, Use(), MissionSwitch(), CreateInteractionBeam(), CanUseAndCheckError(), CheckErrorAndOmitSwitchActive(), GetUseResult()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, Equals(), AcceptVisitor(), UnitLock(), ToString(), if(), Perpetuum.Zones.Locking.Locks

### Community 618 - "Entity (Community 618)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, UnitProperty(), Perpetuum.Units, foreach(), CalculateValue(), IsRelated(), if()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, Log(), IRoamingPresence, Perpetuum.Zones.NpcSystem.Presences, RoamingPresence(), OnSpawned(), OnUpdate()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, ScanItems(), UnitScannerModule, Perpetuum.Zones.Scanning.Modules, if(), BuildScanResultPacket(), foreach(), OnTargetScanned()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, using(), Visit(), Perpetuum.Zones.Scanning.Scanners, foreach(), BuildScanArtifactResultPacket(), CreateArtifactScanner()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, FindPositionWithinIsland(), Find(), while(), Perpetuum.Zones.Finders.PositionFinders, RandomPassablePositionFinder(), if()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, InitModules(), return(), IsRobotNotAllowed(), if(), ChangeModule(), EquipModule(), foreach()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, OnAddClick(), if(), AddLanguageWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, using(), Perpetuum.RequestHandlers.Sparks, SparkSetDefault(), HandleRequest(), foreach(), if()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, ArgumentException(), Empty(), foreach(), Perpetuum.Tests.Fakes.Data, FromRows(), if()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, MissionSpotStat(), if(), MissionSpot(), GetRandomPointSpotsFromTargets(), foreach(), GenerateMissionSpotsFromPositions(), GetTerminalPositionsFromZone()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent(), PresenceRow(), PresenceSnapshot, Perpetuum.AdminTool.Npc

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, using(), PerpetuumException(), GangLeave(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, if()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, HandleRequest(), GangSetRole(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs, if()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), foreach(), AddFlockRowWindow(), OnAddClick()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, LockVisitor, ILockVisitor, VisitTerrainLock(), VisitUnitLock(), VisitLock(), Perpetuum.Zones.Locking

### Community 836 - "Entity (Community 836)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, GetMaximalQuantity(), AcceptVisitor(), CheckCapacityAndThrowIfFailed(), AddItem(), Perpetuum.Containers, LimitedCapacityContainer, PerpetuumException()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, TryActiveModule(), Update(), Visit(), ModuleActivator(), if(), Perpetuum.Zones.NpcSystem.AI

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, GetAll(), Delete(), Perpetuum.Services.Channels, Update(), Insert(), IChannelRepository

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Delete(), Add(), Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ISafeSpawnPointsRepository, GetAll()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, ProcessStuff(), ProcessEnquedAreas(), PBSHighwayHandler(), if(), foreach(), for(), Init()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, if(), ApplySetEffect(), foreach(), Update(), Perpetuum.Robots.EquipmentSets, SetBonusEffectApplicator

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, Perpetuum.Modules.ModuleProperties, OptimalRangeProperty(), AddEffectModifier(), ApplyEffectModifiers(), if(), CalculateValue()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, Get(), CharacterProfileRepository, CreateCharacterProfileFromRecord(), GetAllByAccount(), Perpetuum.Accounting.Characters, GetAll()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, Perpetuum.Accounting, if(), MtProductRepository, GetAll(), Get(), CreateMtProductFromRecord()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Get(), Clear(), CharacterExtensions(), Perpetuum.Services.ExtensionService, Remove(), if()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, NpcsModule, Load(), if(), switch(), return(), Perpetuum.Bootstrapper.Modules

### Community 783 - "Entity (Community 783)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), MixValues(), using(), RampSample, ZoneDrawRamp, PerpetuumException()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, HandleRequest(), CheckTradersAndThrowIfFailed(), catch(), Perpetuum.RequestHandlers.Trades, TradeBegin(), if()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, SparkTeleportSet(), using(), Perpetuum.RequestHandlers.Sparks, if(), HandleRequest(), PerpetuumException()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, HasFlags(), BlockingInfo(), Equals(), SetFlags(), Perpetuum.Zones.Terrains, return()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, SessionCountWriter(), Perpetuum.Services.Sessions, WriteSessionCountToDb(), Update(), Stop(), Start()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, EconomyInsuranceRepository(), LoadPricesAsync(), LoadConfigAsync(), Perpetuum.AdminTool.Economy, while(), RecalculateAsync()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, OnAddClick(), AddSetThresholdWindow(), if(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, GetHashCode(), Equals(), ExtensionBonus(), Perpetuum.Services.ExtensionService, ToDictionary(), if()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, ToString(), ToDictionary(), Update(), OnMemberDead(), GetRespawnTime(), GetNextSpawnTime(), Perpetuum.Zones.NpcSystem.Flocks

### Community 772 - "Entity (Community 772)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, SetLock(), BuildPath(), if(), CombatDroneAI(), UpdatePrimaryTarget(), while(), SetPrimaryUpdateDelay()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, Perpetuum.Services.TechTree, NodeUnlocked(), TechTreeService(), GetInfo(), AddInfoToDictionary(), GetUnlockedNodes()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, _flockConfigurationBuilderFactory(), DirectPresence(), CreateFlockConfigurationBuilder(), Perpetuum.Zones.NpcSystem.Presences, LoadFlocks(), for()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, foreach(), RemoveTechTreeRow(), RemoveEnablerExtension(), RemoveResearchCost(), if(), HasDuplicatePointTypes()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, Perpetuum.RequestHandlers.Channels, if(), HandleRequest(), foreach(), ChannelCreateForTerminals()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, OfNullableInt(), OfNullableLong(), Of(), Identifier(), Perpetuum.AdminTool.Editing

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, if(), HandleRequest(), AccountConfirmEmail(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, Perpetuum.ExportedTypes, HasFlag(), return(), SetFlag(), EntityAttributeFlags()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, IIndustrialValueManager, Clear(), Contains(), Remove(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 843 - "Entity (Community 843)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, Perpetuum.Modules.EffectModules, OnError(), SetupEffect(), OnApplyingEffect(), AcceptVisitor(), CanApplyEffect()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, FlockConfigurationRepository(), cast(), Delete(), GetAllByPresence(), GetAll(), if()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters, using(), CharacterDelete()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, ProductionInsuranceBuy(), HandleRequest(), Perpetuum.RequestHandlers.Production, if(), using()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, KioskInfo, Perpetuum.RequestHandlers.Zone, if(), PerpetuumException(), HandleRequest()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, Perpetuum.Modules.EffectModules, CalculateCorePerTick(), StealthModule(), SetupEffect(), AddProperty()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, NotifyListeners(), lock(), if(), PublishMessage(), catch(), EventListenerService()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, ListEnvironmentDescriptions(), Perpetuum.Zones.Environments, IEnvironmentHandler, SampleEnvironment(), CollectEnvironmentFromPosition()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, if(), LoadSettingsFromFile(), Perpetuum.Common, foreach(), SettingsLoader()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, AddSafeSpawnPoint()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, HighScoreService, GetCharacterHighScores(), GetHighScores(), UpdateHighScore(), Perpetuum.Services.HighScores, where()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, IArtifactReader, GetArtifacts(), GetArtifactInfo(), GetArtifactLoots()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, CharactersRegisterHelper(), ReloadRegistration(), GetRegisteredCharacters(), Perpetuum.Zones.PBS, GetMaxRegisteredCount()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, if(), ProductionRemoveFacility(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), NewTemplateWindow(), OnCreateClick(), OnCancelClick()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, PerpetuumException(), Perpetuum.RequestHandlers, ItemShopList(), HandleRequest(), if()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, SendMailStatusAsync(), OnFirst(), using(), ExpiringPBSDockingBase(), BuildStatusMessage(), if()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint, AddSafeSpawnPoint(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 923 - "Entity (Community 923)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, Advance_SimpleTarget(), if(), MissionTargetInProgress(), WriteSuccessLog(), PerpetuumException(), AdvanceTarget_WithQuantity()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, DiscordIntegrationMessage(), UpdateChannel(), if(), LeaveChannel(), foreach(), ChannelManager()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, ITechTreeService, Perpetuum.Services.TechTree, NodeUnlocked(), GetUnlockedNodes(), AddInfoToDictionary()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, foreach(), PerpetuumException(), if(), Pack(), ItemPacker, Perpetuum.Items

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, ZoneNpcFlockSet(), if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 928 - "Entity (Community 928)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostResearchLab, Perpetuum.Services.ProductionEngine, OutpostRepair, OutpostMill, OutpostRefinery, OutpostPrototyper

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, if(), GetAll(), foreach(), DefaultZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, values(), Perpetuum.Groups.Corporations, if(), CorporationTransactionLogger, BuildCommand()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.29
Nodes (7): StaleOnlineFlagCensusTests.cs, The_census_takes_a_reading_as_soon_as_it_starts(), Two_flags_on_one_account_with_no_session_are_both_counted(), A_flag_whose_account_has_no_session_is_counted_as_orphaned(), Perpetuum.Tests.Unit, Nothing_is_orphaned_while_every_flag_has_a_session_behind_it(), The_census_reports_every_cycle_so_a_quiet_server_is_told_apart_from_a_dead_census()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, Perpetuum.Accounting, Get(), IAccountRepository, GetBySteamId(), GetAccessLevel()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, ToDictionary(), if(), Perpetuum.Services.Relay, for(), GoodiePack

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneRestoreOriginalGamma, for(), if()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, IsMatchingWithItem(), if(), GetCalibrationDefaults(), RandomResearchKit(), Perpetuum.Services.ProductionEngine.ResearchKits

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo(), Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException(), if()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, Update(), foreach(), Add(), Perpetuum.Timers, TimerList

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion, using(), IntrusionSetDefenseThreshold

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, ToBytes(), Message(), Perpetuum, Parse(), ToString()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, PerpetuumException(), HandleRequest(), if(), IntrusionSAPGetItemInfo, Perpetuum.RequestHandlers.Intrusion

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, HandleRequest(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations, CorporationSearch

### Community 979 - "Entity (Community 979)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, SetupEffect(), OnApplyingEffect(), CanApplyEffect(), AcceptVisitor(), AddProperty(), Perpetuum.Modules.EffectModules

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, Perpetuum.Zones, if(), GetEnumDictionary(), foreach(), DistanceConstants

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, Perpetuum.Zones.Effects, SetCorePerTick(), OnTick(), if(), CoTEffect

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, foreach(), catch(), ZoneDrawAllDecors, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 968 - "Entity (Community 968)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, GetAverageWorldPriceByComponents(), Perpetuum.Items, GetDefaultPrice(), GetAveragePrice(), LoadPrices(), Factory()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, GetInvites(), RemoveInvite(), Stop(), Perpetuum.Groups.Gangs, OnGangDisbanded(), foreach()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, if(), Perpetuum.Groups.Gangs, GetInvite(), RemoveInvitesByGang(), foreach()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Visit(), Repair(), ItemRepairer, foreach(), Perpetuum.Items

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, ColoredConsoleLogger(), lock(), Log(), switch(), Perpetuum.Log.Loggers

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnReloadClick(), if(), PackagesView()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, catch(), Perpetuum.Host, if(), OnStateChanged(), HostStateService

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Standings, ForceFactionStandings(), foreach()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, Perpetuum.Services.Trading, AddTrade(), ClearTrade(), ITradeService, GetTrade()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, Perpetuum.Accounting.Characters, ToCharacter(), if(), foreach(), GetCharacterIDs()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, Perpetuum.Services.MissionEngine.Missions, MissionResolveInfo, FromRecord(), InsertToDb(), if()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, foreach(), if(), Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionInProgressCorporation()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, MissionReset(), Perpetuum.RequestHandlers.Missions, if(), HandleRequest(), using()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Create(), Dispose(), AnonymousDisposable(), Perpetuum.Threading, if()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, while(), fixed(), if(), Update(), Perpetuum.Threading

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, using(), SparkTeleportDelete(), Perpetuum.RequestHandlers.Sparks, if(), HandleRequest()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, SelectRandomFlockByPresence(), RandomFlockSelector(), Perpetuum.Zones.NpcSystem.Presences, if(), foreach()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, Build(), CombatPrimaryLockSelectionStrategyBuilder(), WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategySelector()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, Perpetuum, Factory, if(), RegisterCreator(), TryCreate()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, IsAdminCommand(), TryParseAdminCommand(), IsAdmin(), Perpetuum.Services.Channels.ChatCommands, commandMethod(), CommandDelegate()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, ILootService, GetIntrusionLootInfos(), GetNpcLootInfos(), Perpetuum.Services.Looting, GetFlockLootInfos()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, Perpetuum.Modules.EffectModules, UpdateAllProperties(), ShieldHardenerModule(), CreateEffect(), GetProperties()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.29
Nodes (7): IState.cs, Perpetuum.StateMachines, IState, _onExit(), _onUpdate(), _onEnter(), Create()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, PerpetuumException(), InsertMember(), if(), GangRepository(), foreach(), NotImplementedException()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, NormalFlock(), Log(), if(), CreateMemberInZone(), ModifyRespawnMultiplier(), RespawnAllDeadNpcs()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceManager, CreatePresence(), AddPresence(), GetPresences()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, OpenConnection(), InvalidOperationException(), if(), DatabaseFixture(), Perpetuum.Tests.Integration.Infrastructure

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule(), CreateDeployableItem(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), using(), ZoneSetReinforceCounter

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, NodeUnlocked(), GetUnlockedNodes(), Perpetuum.Services.TechTree, AddInfoToDictionary(), CachedTechTreeService()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, HandleRequest(), GangInvite(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, if()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.FittingPreset, FittingPresetDelete, SendAllPresetsToCharacter()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, ZoneArtifactRepository(), values(), Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact(), InsertArtifact()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, HandleRequest(), NpcDeleteSafeSpawnPoint, SendSafeSpawnPoints(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, using(), ProductionLineStart(), Perpetuum.RequestHandlers.Production, if(), HandleRequest()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, CreateTerrainDataFilename(), if(), foreach(), for(), while(), LayerFileIO()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, GetNoticedUnits(), UpdatePlayerVisibility(), ProximityProbe, Perpetuum.Zones.ProximityProbes, OnUnitsFound(), AcceptVisitor()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, TerrainLock(), Perpetuum.Zones.Locking.Locks, if(), AcceptVisitor(), Equals()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, SetHomeRange(), WithIDGenerator(), Factory(), action(), Perpetuum.Zones.NpcSystem.Flocks, FromDictionary()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationSetMembersNeutral()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, EnqueueMiningLog(), Factory(), Perpetuum.Zones, while(), Update(), MiningLogEntry

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, Perpetuum.Modules, if(), catch(), DoHarvesting(), CreateBeam(), LargeHarvesterModule()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, OnCancelClick(), InitializeComponent(), ConfirmSqlWindow(), Perpetuum.AdminTool.Views, OnConfirmClick()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, ShowPackagesPanel(), OnPropertyChanged(), NewSeason(), NavigateToSeason(), LoadAsync(), catch()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, Perpetuum.PathFinders, _calculator(), Heuristic(), HeuristicCalculator(), Calculate()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, AddNewEntityName(), ChangeQueue, Clear(), Perpetuum.AdminTool.Editing, Add()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, Perpetuum.AdminTool.Packages, OnSeasonCountChanged(), OnItemCountChanged(), OnPropertyChanged(), OnNameChanged()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategySelector(), TryUseStrategy(), Create(), IndustrialPrimaryLockSelectionStrategyBuilder()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick(), AddTemplateRelationRowWindow(), InitializeComponent()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, AutoMarketView(), InitializeComponent(), OnFirstLoaded(), Perpetuum.AdminTool.Views, if()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.29
Nodes (7): LandMine.cs, GetThis(), CheckDeploymentAndThrow(), UpdateVisibility(), OnDead(), IsDetected(), if()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, Perpetuum.AdminTool.Common, EnumIntConverter, ConvertBack(), if(), Convert()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, using(), foreach(), if(), CleanEnvironmentWithMirrorAndTurns(), CleanEnvironmentFromLayers(), DrawEnvironmentWithMirrorAndTurns()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, OnCancelClick(), AttributeFlagsPickerWindow(), OnOkClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, if(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDrawBlockingByDefinition()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, if(), PerpetuumException(), SignInSteam(), Perpetuum.RequestHandlers, LoadAccount()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): StaleOnlineFlagsTests.cs, StaleOnlineFlagsTests.cs, Clearing_stale_flags_reports_how_many_it_cleared(), Perpetuum.Tests.Unit, Clearing_stale_flags_only_matches_rows_that_are_actually_set(), Clearing_stale_flags_says_nothing_when_none_were_set(), StaleOnlineFlagsTests()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, if(), AccountUnban(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, if(), Load(), Perpetuum.AdminTool.Settings, Save(), AppSettingsStore

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, GetHighScores(), GetCharacterHighScores(), UpdateHighScore(), Perpetuum.Services.HighScores, IHighScoreService

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, Perpetuum.IDGenerators, CreateIntIDGenerator(), CreateLongIDGenerator(), LongIDGenerator(), IntIDGenerator()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, HandleRequest(), FieldTerminalInfo, if(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, PerpetuumException(), Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterRename()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Delete(), Update(), Perpetuum.Zones.ZoneEntityRepositories, Insert(), IZoneUnitRepository

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, Perpetuum.RequestHandlers.Zone, foreach(), HandleRequest(), catch(), ZoneDrawDecorEnvByDef

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, PollAnswer, if(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, using(), Perpetuum.RequestHandlers.Zone, ProximityProbeRemove, HandleRequest(), if()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, DivideTicks(), Average(), Divide(), Perpetuum, Max(), Min()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, LevelTerraformingOperation(), Perpetuum.Zones.Terrains.Terraforming.Operations, AcceptVisitor(), if(), ProduceDirection()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, if(), Perpetuum.RequestHandlers.AdminTools, AccountOpenCreate(), PerpetuumException(), HandleRequest()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), PerpetuumException(), ZoneDecorSet

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, Perpetuum.RequestHandlers.TechTree, foreach(), using(), TechTreeResearch, HandleRequest()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, RemoveEffect(), Perpetuum.Zones.Effects.ZoneEffects, IZoneEffectHandler, OnEnterZone(), AddEffect()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, InsuranceBuy(), GetInsurancePrice(), foreach(), InsuraceFacility(), if(), return()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, Perpetuum.Zones.Teleporting, ITeleportDescriptionRepository, UpdateActive(), GetAll(), Insert()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, INpcPresence, DeactivatePresence(), Perpetuum.Zones.NpcSystem, IsActivePresence(), SetActivePresence()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, Update(), ToGuardCombatDroneAI(), ToRetreatCombatDroneAI(), ToAttackCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, AddProperty(), Perpetuum.Items, Activate(), Initialize(), ServerWideEpBooster

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, GetAllByDockingBase(), GetAllByCharacter(), ISparkTeleportRepository, GetCommon(), Perpetuum.Services.Sparks.Teleports

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, AnonymousObserver(), _onNext(), _onError(), Perpetuum.Reactive, _onCompleted()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, if(), Activate(), RespecToken, Perpetuum.Items, PerpetuumException()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, Perpetuum.Services.ProductionEngine, Factory(), Init(), for(), WriteToSql(), ToDictionary()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Perpetuum.Groups.Corporations.Applications, DeleteFromDb(), InsertToDb(), Converter, GetAllByCharacter(), Convert()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, if(), foreach(), ActivityTypeOption(), ValidateStep1(), ScoringModeOption(), OnPropertyChanged()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, NpcBossInfoBuilder(), if(), Perpetuum.Zones.NpcSystem, GetBossInfoByFlockID(), CreateBossInfoFromDB()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, for(), FindMyStructure(), if(), ReadMissionInProgressByRecord(), switch(), foreach()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetSourceZone(), SetTargetTeleport(), SetTargetZone(), TeleportDescriptionBuilder(), SetType(), SetSourceTeleport()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers, if(), BaseGetMyItems()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), using(), MissionFlush(), foreach()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, using(), HandleRequest(), MissionStart(), Perpetuum.RequestHandlers.Missions, if()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, ModifyCycleTime(), if(), AcceptVisitor(), IntrusionScannerAmmo()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, Perpetuum.AdminTool.ViewModels, catch(), foreach(), PresenceFlocksViewModel(), ReloadAsync()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, Perpetuum.RequestHandlers.Characters, foreach(), if(), HandleRequest(), CharacterGetProfiles()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, Perpetuum.RequestHandlers.Characters, if(), catch(), HandleRequest(), CharacterCheckNick()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, AddGenerator(), foreach(), GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, CompositeArtifactGenerator()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, CoreFromEnergyWell(), Perpetuum.Zones.PBS.Reactors, PBSActiveObjectAction(), ToDictionary(), FeedWithItems(), GetDebugInfo()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, if(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, AccountBan(), HandleRequest()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Socials, SocialBlockFriend, if()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, if(), using(), HandleRequest(), ProductionLineSetRounds(), Perpetuum.RequestHandlers.Production

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, Perpetuum.RequestHandlers.Socials, HandleRequest(), if(), using(), SocialDeleteFriend

### Community 960 - "Entity (Community 960)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, Perpetuum.RequestHandlers.Markets, using(), MarketFlush(), foreach(), HandleRequest()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, OnLoaded(), EconomyInsuranceView(), if(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, Perpetuum.Data, FindUnsupportedKeywords(), catch(), foreach(), if()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, Visit(), Perpetuum.Zones.NpcSystem.AI, BodyPullThreatHelper(), if(), ProcessNpcThreats()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, BaseListFacilities(), switch(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, if(), Perpetuum.RequestHandlers.Zone, ZoneItemShopList, HandleRequest(), PerpetuumException()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector(), CombatPrimaryLockSelectionStrategyBuilder(), TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Create()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSRenameNode

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, Perpetuum.EntityFramework, return(), ToGenxyString(), Position(), EntityDefaultOptions()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, CheckStanding(), PerpetuumException(), if(), UpdateGlobalPurchaseCount(), ItemShop(), GetAll()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, GetAllPublicDockingBases(), CreateUnit(), if(), DockingBaseHelper(), UnitHelper(), return()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, GetProfitingOwner(), if(), Perpetuum.Services.MarketEngine, Visit(), ProfitingOwnerSelector

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, ContainsKey(), CopyTo(), Perpetuum.Collections, TryGetValue(), Contains(), Clear()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Contains(), Clear(), IThreatManager, Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, using(), action(), for(), if(), Perpetuum

### Community 845 - "Entity (Community 845)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, The_insurance_prices_query_runs_and_returns_the_expected_columns(), InsuranceQueryTests, The_insurance_prices_columns_have_the_types_the_code_reads_them_as(), Perpetuum.Tests.Integration.Data, The_insurance_price_recalculation_procedure_exists()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, using(), PBSSetReimburseInfo, Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, if(), Perpetuum.Services.Looting, AddMany(), foreach(), AddWithStack()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, GetCurrentDayTime(), OnSubscribe(), Subscribe(), if(), Perpetuum.Services.Daytime, Update()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, if(), DamageToPlantOnArea(), for(), ClearPlantBlocking(), IsBlocked(), IsPassable()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, DoSpawning(), DoBeams(), CheckReinforcements(), if(), OnSpawning(), ExpireWave()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, PwdBox_PasswordChanged(), LoginWindow(), if(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Update(), if(), GangInviteInfo(), ForceRemove(), Perpetuum.Groups.Gangs

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, TransportAssignmentTake, Perpetuum.RequestHandlers.TransportAssignments, using(), TakeTransportAssignment(), HandleRequest()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, OnCreateClick(), NewEntityWindow(), Perpetuum.AdminTool.Views, InitializeComponent(), OnCancelClick()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, if(), WithPosition(), WithDuration(), BeamBuilder(), WithTargetPosition(), WithSourcePosition()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, if(), foreach(), CleanupAllAttackers(), SpreadAggro(), NpcReinforcementSpawner(), UpdateAggro()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, return(), HandleRequest(), GetDefinitionConfigUnits(), GetDefinitionConfigDict(), Perpetuum.RequestHandlers

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, GetMyKillReports, switch(), return(), Perpetuum.RequestHandlers, HandleRequest()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.29
Nodes (7): Logger.cs, Exception(), DebugInfo(), Error(), Perpetuum.Log, Logger(), DebugWarning()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, GetFinishedAndLastMissions(), SelectAndStartConfigMission(), PerpetuumException(), SelectAndStartRandomMission(), TriggeredMissionStart(), if()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, ConsumeAmmo(), Perpetuum.Modules, CoreBoosterModule(), if(), OnAction()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, AcceptVisitor(), ArmorRepairModule(), AddProperty(), Perpetuum.Modules, ArmorRepairerBaseModule(), UpdateProperty()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, CheckPlayersInRange(), CheckInactivePlayers(), UpdatePlayerScores(), if(), PassiveHackingSAP(), foreach()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, InitializeComponent(), OnFirstLoaded(), EconomyNicFlowView(), Perpetuum.AdminTool.Views, await()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.29
Nodes (7): Module.cs, OnUpdateProperty(), AddProperty(), if(), foreach(), ApplyRobotPropertyModifiers(), Module()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, Perpetuum.Modules, OnGathererMaterial(), GathererModule(), if(), CalculateEp()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, using(), Perpetuum.RequestHandlers.Zone, if(), ZoneForceDeconstruct, HandleRequest()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationHangarSetAccess

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategySelector(), IndustrialPrimaryLockSelectionStrategyBuilder(), WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Build()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): SessionDiagnostics.cs, SessionDiagnostics.cs, DescribeCensus(), Perpetuum.Services.Sessions, Seconds(), DescribeStaleLogin(), DescribeClosing()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, using(), PopRelic(), SetAlive(), SetLoots(), incrementLifeSpan(), if()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, using(), if(), HandleRequest(), PBSSetTerritoryVisibility, Perpetuum.RequestHandlers.Zone.PBS

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, using(), ExtensionBuyEpBoost(), if(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, using(), TryGetRobotFromZone(), switch(), Perpetuum.RequestHandlers, foreach(), HandleRequest()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, Insert(), Update(), DefaultZoneUnitRepository(), Delete()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, foreach(), IncrementPlayerScore(), OnDamageTaken(), Perpetuum.Zones.Intrusion, OnTakeOver(), IncrementNpcScore()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, Perpetuum.Zones.Teleporting, VisitMobileWorldTeleport(), VisitTeleport(), VisitMobileTeleport(), VisitMobileStrongholdTeleport()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackers(), CreateFromRecord(), Perpetuum.Zones.NpcSystem.SapAttackers, CreateSapAttackersSpawn(), SapAttackersRepository

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, Perpetuum.RequestHandlers.Markets, MarketGetInfo, HandleRequest(), catch(), foreach()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, OnAddClick(), AddKeyWindow(), InitializeComponent(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel(), LoadAsync(), Perpetuum.AdminTool.ViewModels, foreach(), Refresh()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, HandleRequest(), ProximityProbeRegisterSet(), using(), if(), Perpetuum.RequestHandlers

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, Writes_are_disabled_unless_explicitly_allowed(), EnvironmentDiscoveryTests, Perpetuum.Tests.Integration.Infrastructure, The_database_accepts_a_connection(), The_connection_string_comes_from_perpetuum_ini()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, HandleRequest(), RobotTemplateRequestHandler(), SendRobotTemplateListWhenTransactionCompleted(), SendRobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, foreach(), NeuralyzerModule(), Perpetuum.Modules, OnAction(), if()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, OnBackClick(), while(), SeasonDetailView(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetPlayerOrThrow(), SendMessageToPlayers(), Perpetuum.Zones, ToPlayerOrGetOwnerPlayer(), GetPlayer(), GetCharacters()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, Perpetuum.Services.TechTree, GetPrices(), GetGroupInfos(), GetNodes(), TechTreeInfoService

### Community 930 - "Entity (Community 930)"
Cohesion: 0.29
Nodes (7): Trade.cs, SetOffer(), GetItems(), Factory(), SendFinishCommand(), Perpetuum.Services.Trading, TransferItems()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, AddOrRefreshExisting(), if(), AwardPseudoThreats(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, Remove()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, IGangInviteService, AddInvite(), GetInvites(), RemoveInvite(), Perpetuum.Groups.Gangs

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, if(), HasValue(), Perpetuum.AdminTool.Translations, TranslationRow, OnPropertyChanged()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, Log(), Perpetuum.Common.Loggers, if(), PerpetuumException(), BuildCommand()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, PBSSetStandingLimit, if(), using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, HandleRequest(), SendSafeSpawnPoints(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcSetSafeSpawnPoint

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, HandleRequest(), AccountGet(), if(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, PerpetuumException(), if(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountDelete()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, HandleRequest(), CorporationInviteReply(), using(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, CorporationHangarPayRent, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, if()

### Community 881 - "Entity (Community 881)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, foreach(), OnSpawned(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, if(), OnPresenceExpired()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, RemoveAmmo(), HandleRequest(), if(), Perpetuum.RequestHandlers, using()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, AcceptVisitor(), ToDictionary(), if(), GetTeleportDescriptions(), Perpetuum.Zones.Teleporting

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, PopulateModulePicks(), RobotTemplateSlotViewModel(), OnModuleDefinitionChanged(), Perpetuum.AdminTool.ViewModels, CategoryFlagsMask(), while()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, MissionDeliver(), Perpetuum.RequestHandlers.Missions, HandleRequest(), using(), if()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, OnReloadClick(), OnCloseClick(), PresenceFlocksWindow()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick(), AddNpcLootRowWindow(), OnAddClick()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, if(), GetActivePresence(), HasActivePresence(), GetAllActivePresences(), ToString(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, HandleRequest(), ForceDock, ForceDockAdmin(), using(), Perpetuum.RequestHandlers

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, SendAllPresetsToCharacter(), HandleRequest(), Perpetuum.RequestHandlers.FittingPreset, using(), FittingPresetSave()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, DbQuery(), if(), ExecuteHelper(), foreach(), SetParameter(), Execute()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, Check(), Perpetuum, PerpetuumException(), if(), Argument()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper(), if(), foreach(), GetWorldTargets(), Perpetuum.Zones.Teleporting

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, if(), Perpetuum.Zones.Teleporting, foreach(), ToDictionary(), SelectMany()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, Perpetuum.AdminTool.Export, CopyToClipboard(), SaveAs(), if(), ExportScriptViewModel()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Rollback(), Perpetuum.Data, Commit(), Prepare(), InDoubt(), _onCommit()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, if(), CorporationDropRoles, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 879 - "Entity (Community 879)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, OnRiftRemovedFromZone(), if(), while(), Update(), RiftSpawnPositionFinder(), Perpetuum.Services.RiftSystem

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, LoadCwData(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterWizardData(), CreateCharacterWizardData()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, CorporationDocumentOpen, HandleRequest(), Perpetuum.RequestHandlers.Corporations, foreach(), if()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, if(), ArtifactLootItems(), GenerateLoot(), TrainingArtifactLootGenerator(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, SetupEffect(), ArmorHardenerModule, AcceptVisitor(), if(), Perpetuum.Modules.EffectModules

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, ZoneDrawBlockingByEid(), if()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Stop(), Update(), Start(), Perpetuum.Threading.Process, IProcess

### Community 940 - "Entity (Community 940)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckFieldTerminalRange(), CheckActiveModules(), CheckPvpState(), CheckContainerType(), CheckCombatState(), Perpetuum.RequestHandlers.Zone.Containers

### Community 963 - "Entity (Community 963)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, OnPropertyChanged(), catch(), if(), RebuildPickItems(), RefreshFilter(), foreach()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, CheckAccuracy(), AddProperty(), Perpetuum.Modules.Weapons, FirearmWeaponModule(), GetDamageBuilder()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, Perpetuum.Services.Looting, Generate(), foreach(), GetInfos(), CompositeLootGenerator()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, GetSetIdsForDefinition(), Init(), Perpetuum.Robots.EquipmentSets, IEquipmentSetRepository, GetThresholds()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, GetAll(), Get(), CharacterFittingPresetRepository(), Insert(), Perpetuum.Robots.Fitting

### Community 995 - "Entity (Community 995)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, WarmUpEnergyState(), if(), foreach(), PBSArmorRepairerNode(), EnergyStateFactory(), ActiveEnergyState()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, CreateCollector(), IsVisible(), InsertAveragePrice(), GetBaseEid(), GetAveragePriceByMarket(), Perpetuum.Services.MarketEngine

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly(), PlaceOneType(), SendDrawFunctionFinished(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, PerpetuumException(), MarketGetDefinitionAveragePrice(), if(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, GetHashCode(), FromDelta(), Perpetuum, return(), ToString(), IsBetween()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, Perpetuum.Zones, GetAltitude(), LineOfSight(), for(), CylinderIntersection(), LOSResult

### Community 967 - "Entity (Community 967)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, SetSparkState(), if(), CreateUnlockedSparkFromRecord(), UnlockSpark(), SparkHelper(), CreateSparksListMessage()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, Perpetuum.Zones, return(), GetNameByZoneId(), ZoneStorage, Get()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, if(), GetKioskInfo(), AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures, Kiosk()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, ToRetreatCombatDroneAI(), UpdateHostile(), Exit(), Update(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 921 - "Entity (Community 921)"
Cohesion: 0.29
Nodes (7): Zone.cs, UpdateUnits(), if(), MeasureUpdate(), UpdateSessions(), foreach(), UpdatePlayerPresence()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, VisitOreLayer(), CompareTo(), Perpetuum.Zones.Terrains.Materials.Minerals, VisitLiquidLayer(), VisitGravelLayer(), while()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, Perpetuum.Services.Relics.Relics, if(), ArenaRelic, SetAlive(), PopRelic()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, DisplaySlopesFromBuffer(), CalculateBufferOffset(), FillBufferWithCurrentAltitude(), return(), if(), ExecuteTerraforming()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateDelete(), using(), SendRobotTemplateListWhenTransactionCompleted(), HandleRequest()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, DeleteAllRegistered(), CorporationDocument(), ToDictionary(), CorporationDocumentConfig(), if(), foreach()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, OnError(), OnAction(), Perpetuum.Modules, AddProperty(), ModifyValueByReactorRadiation(), AcceptVisitor()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneSetLayerWithBitMap(), using()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, if(), Perpetuum.RequestHandlers.Zone, using(), ZoneSetRuntimeZoneEntityName, HandleRequest()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, OnTargetDefinitionIdChanged(), OnActivityTypeChanged(), OnSelectedEquipmentSetChanged(), InitializeMaterialLists(), OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, Prepare(), AcceptVisitor(), DoTerraform(), Perpetuum.Zones.Terrains.Terraforming, TerrainDegradeOperation()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, OnTick(), Perpetuum.Zones.Effects, OnRemoved(), InvulnerableEffect, if()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition(), foreach(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, ToHunterSelfDestructAI(), ToHunterPatrolAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), ToHunterRetreatAI(), Update()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, GetConstructionAmmoLootOnDead(), ComputeAmountOnDead(), ComputeAmountOnDeconstruct(), Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct(), GetByTargetDefinition()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, if(), CategoryFlagsPickerViewModel(), Perpetuum.AdminTool.ViewModels, MatchesFilter(), OnFilterChanged()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, Detonate(), IsArmed(), Perpetuum.Zones.Effects, Arm(), if()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, ModifyValueByReactorRadiation(), AddProperty(), OnAction(), OnError(), AcceptVisitor(), Perpetuum.Modules

### Community 987 - "Entity (Community 987)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, Update(), while(), Factory(), Perpetuum.Zones, EnqueueHarvestLog(), HarvestLogEntry

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneNpcFlockSetParameter

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, PresenceConfiguration(), DirectPresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences, ToString()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, using(), HandleRequest(), MineralScanResultUploadFromItem, Perpetuum.RequestHandlers

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Artifact(), GetArtifacts(), TrainingZoneArtifactReader, Perpetuum.Zones.Artifacts.Repositories

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, HandleRequest(), using(), TrashItems(), Perpetuum.RequestHandlers

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, ForceStanding(), Perpetuum.RequestHandlers.Standings, HandleRequest(), using()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, ToEscortIndustrialDroneAI(), Update(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, CreatePresence(), foreach(), if(), AddPresence(), PresenceManager()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), foreach(), CorporationHangarListAll()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, FromLength(), return(), ToString(), Perpetuum, GetHashCode()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterRetreatAI(), ToHunterPatrolAI(), Update(), Enter()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, Perpetuum.RequestHandlers.Extensions, GetExtensionHistory(), ExtensionHistory(), HandleRequest()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, HandleRequest(), CorporationTransfer, using(), Perpetuum.RequestHandlers.Corporations

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationVoteSetTopic

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.33
Nodes (6): FakeAccountRepository.cs, Perpetuum.Tests.Fakes.Sessions, Update(), Insert(), GetBySteamId(), FakeAccountRepository()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Visit(), Unpack(), Perpetuum.Items, ItemUnpacker

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, BuildConnectionString(), if(), Perpetuum.AdminTool.Settings, ConnectionSettings

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, CheckResult(), RandomWalkableOnCircle(), GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, using(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentSubmit, HandleRequest()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, Perpetuum.RequestHandlers.Trades, TradeRetractOffer(), lock(), HandleRequest()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, HandleRequest(), using(), JumpAnywhere(), Perpetuum.RequestHandlers.Zone

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), MissionSpotUpdate, using()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), GoodiePackRedeem()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, AlarmSwitch(), RegisteredPlayer(), if(), OnPeriodOver(), foreach()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionMySitesLog, if()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.33
Nodes (6): Channel.cs, SendToOne(), if(), SendToAll(), GetMember(), Channel()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, Perpetuum.Units.DockingBases, UndockSpawnPositionSelector, SelectSpawnPosition(), Visit()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, if(), ProcessCircleHardEdge(), UpdateControlInfoWithinRange(), for(), using()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Perpetuum.Services.ExtensionService, Get(), ICharacterExtensions, Remove()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToDetailedDictionary(), MassMail, Perpetuum.Services.Mail, ToSimpleDictionary()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, DirectionalScannerAmmo, if(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetEffect, using()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.33
Nodes (6): SessionID.cs, GetHashCode(), Perpetuum.Services.Sessions, ToString(), int(), if()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, TransactionLogEventBuilder(), TransactionLogEvent, Perpetuum.Common.Loggers.Transaction, Builder()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, using(), AddNews, Perpetuum.RequestHandlers, HandleRequest()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionTarget(), Visit_RandomMissionTarget(), Visit_MissionStructureTarget(), Visit_MissionTargetProduction(), Visit_MissionTargetRunsOnZone()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, randomQuantity(), GetHashCode(), Perpetuum.Items, ToDictionary(), ToString()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, Perpetuum.AdminTool, Shutdown(), if(), OnStartup()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, Load(), if(), RelicsModule, Perpetuum.Bootstrapper.Modules

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, DoExtractMinerals(), CheckEnablerEffect(), DrillerModule(), if(), foreach()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, MailOpen, using(), HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, Perpetuum.Modules, AcceptVisitor(), OnError(), OnAction(), AddProperty()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, ItemInfo(), Perpetuum.Zones.Terrains.Materials, ToItem(), MaterialInfo

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, Perpetuum.Services.TechTree, GetGroupInfos(), ITechTreeInfoService, GetNodes()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, Perpetuum.Modules.EffectModules, AcceptVisitor(), OnAction(), OnStateChanged(), CanApplyEffect()

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, Update(), DoGiveExtensionPointsToAccounts(), Perpetuum.Services.ExtensionService, GiveExtensionPointsService, WasExtensionPointsCheckToday()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, ArtifactScannerAmmo(), AcceptVisitor(), if(), Perpetuum.Zones.Scanning.Ammos

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), AddReader(), CompositeArtifactReader()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, HasAccess(), foreach(), CheckAllowedTypesForAddAndThrowIfFailed(), if(), return()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, ProductionHistory, Perpetuum.RequestHandlers.Production, if(), HandleRequest()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, TransportAssignmentCancel, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, using()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, Perpetuum.RequestHandlers.Zone, if(), ZoneDrawBeam, HandleRequest()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Deploy(), CheckBlockingAndThrow(), Perpetuum.Zones.Gates, GateDeployer()

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, BuildCommand(), CharacterTransactionLogger, Perpetuum.Accounting.Characters, if()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadAllSetsAsync(), LoadAggregateFieldsAsync(), Perpetuum.AdminTool.EquipmentSets, LoadMembersAsync(), LoadThresholdsAsync()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, NpcEgg, Perpetuum.Zones.NpcSystem, Initialize(), OnSummonSuccess()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, Find(), CheckResult(), FindClosestWalkable(), GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, while(), foreach(), for(), Perpetuum.Collections.Spatial, Query()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, Perpetuum.RequestHandlers.Missions, MissionResolveTest(), HandleRequest(), if()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, ToString(), return(), GetBlockingHeight(), PlantRule(), CheckConsistency()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, Perpetuum.Items.Templates, GetAll(), CachedRobotTemplateReader(), Init()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, Update(), Start(), AddInvite(), if(), GangInviteService()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, IUpdateableLayer, CopyAreaToByteArray(), CopyFromStreamToArea(), Perpetuum.Zones.Terrains

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, GrowingNPCBasePresence(), WithinRangeOfNPCBase(), InitStateMachine()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, if(), lock(), DamageProcessor(), OnRequipUnit(), ProcessDamage()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, GetAggregateFields(), Perpetuum.RequestHandlers, HandleRequest(), LoadAggregateInfos()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, TryGetWeatherMessage(), GetEffect(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, TryGetGameTimeMessage()

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, ToDictionary(), AcceptVisitor(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), Activate()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, _onNext(), WeatherEventListener(), WeatherMonitor(), Perpetuum.Services.Weather

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, IsNullOrEmpty(), if(), foreach(), Perpetuum

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Perpetuum.Zones.Movements, NullMovement, Start(), Update()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, HandleRequest(), GetMarketState(), Perpetuum.RequestHandlers.Markets, MarketStateRequestHandler()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), using(), MarketTaxChange

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarFolderSectionDelete()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactRepository, DeleteArtifact()

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, HandleCorporationCommand(), GetOrAddCorporation(), Perpetuum.Groups.Corporations, Factory(), switch()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, HandleRequest(), if(), BaseGetInfo(), Perpetuum.RequestHandlers

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, Perpetuum.RequestHandlers.Production, ProductionLineDelete(), HandleRequest(), using()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, HandleRequest(), RedeemableItemActivate(), using(), Perpetuum.RequestHandlers

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, using(), TransportAssignmentRetrieve, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), using(), TransportAssignmentGiveUp

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, LoadAllAsync(), while(), Perpetuum.AdminTool.Loot, NpcLootRepository()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, PlayerMoveChecker(), if(), Dispose(), PlayerMoveCheckQueue(), catch()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.60
Nodes (6): PlantRuleTests.cs, PlantRuleTests.cs, PlantRule_Devrinol_ConcreteLayer_Has50kEffectiveHealth(), PlantRule_Health_ClampedToByteRange(), PlantRuleTests, Perpetuum.Tests.Unit

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, foreach(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, if(), ValidateMissionObjectLocations()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, ZoneClearWalls, HandleRequest(), Perpetuum.RequestHandlers.Zone, if()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, LoadAutoMarketRowsAsync(), Perpetuum.AdminTool.Economy, var(), LoadCategoryRowsAsync(), while()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, HandleRequest(), CorporationVoteStart, using(), Perpetuum.RequestHandlers.Corporations

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.33
Nodes (6): PathFindService.cs, lock(), PathFindService(), catch(), if(), while()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, if(), YellowPagesSubmit(), HandleRequest()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.33
Nodes (6): Behavior.cs, switch(), AggressiveBehavior(), RemoteControlledTurretBehavior(), Create(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, Perpetuum.Zones.Teleporting, AcceptVisitor(), Activate(), GetTeleportDescriptions(), ToDictionary()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, SetRobotTint, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, using(), RequestStarterRobot, HandleRequest(), Perpetuum.RequestHandlers

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSearch

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, if(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, TileScannerAmmo()

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, switch(), GetValueByPlantType(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers(), CalculateValue()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, OneTileScannerAmmo, if(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, Update(), ToGatheringIndustrialDroneAI(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, AcceptVisitor(), LimitedBoxContainer, if(), Perpetuum.Containers

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, Perpetuum.RequestHandlers.Characters, if(), CharacterSetAvatar, HandleRequest()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, GetBeamByDefinition(), GetBeamDelay(), if(), Perpetuum.Zones.Beams

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Update(), if(), Delete(), Insert(), Perpetuum.Robots.Fitting

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Generate(), Build(), while(), Perpetuum.Zones.Terrains, IsPassable()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateRandomMissionOptions(), GetFinishedAndLastMissions(), GetOptionsByRequest(), GenerateConfigMissionOptions()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Enter(), Update(), ToRetreatCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToEscortCombatDroneAI()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, TrainingRewardBuilder(), Perpetuum.Zones.Training.Reward, Build(), if()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, Destination(), CustomRiftConfigReader(), CustomRiftConfig(), GetById(), if()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, AddProperty(), FieldEccmEffectGenerator(), if(), ApplyFieldEffect(), GetTargetsByPosition()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneClearLayer, switch()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, SetCredit(), ICharacterCreditService, GetCredit(), Perpetuum.Accounting.Characters

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, OnDead(), GetWinnerCorporationEid(), if(), AppendTopScoresToPacket(), DestructionSAP()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, return(), for(), if(), GetNames(), ToEnumerable()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Generate(), GetInfos(), NullLootGenerator, Perpetuum.Services.Looting

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, MissionSpotPlace, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, LoadItem(), if(), LoadItemOrThrow(), PerpetuumException(), Perpetuum.Items.Helpers

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, LoadAllAsync(), LoadByPresenceAsync(), Perpetuum.AdminTool.Npc, FlockSummary, FlockLoad

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, Perpetuum.RequestHandlers.Zone, UseItemVisitor(), if(), Visit()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, ZoneItemShopBuy

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, HandleRequest(), EnableSelfTeleport(), Perpetuum.RequestHandlers, if()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, ITeleportStrategy, ITeleportStrategyFactories, DoTeleport(), Perpetuum.Zones.Teleporting.Strategies

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, Perpetuum.Zones.Locking.UnitProperties, MaxLockedTargetsProperty(), CalculateValue(), if()

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingRewardRepository(), GetAllRewards(), Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, FindContainer(), Perpetuum.Zones, foreach(), FindContainerOrThrow(), ZoneExtensions

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, BaseSelect, Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, HandleRequest(), PBSGetReimburseInfo, SendReimburseInfo(), Perpetuum.RequestHandlers

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, SelectActiveRobot(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, using(), CorporationSetColor, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, HandleRequest(), LoadExtensionCategories(), Perpetuum.RequestHandlers.Extensions, ExtensionCategoryList()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, HandleRequest(), using(), ExtensionFreeLockedEp(), Perpetuum.RequestHandlers.Extensions

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, if(), HandleRequest(), SendReimburseInfo(), Perpetuum.RequestHandlers

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, EquipAmmo(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationPayOut

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, catch(), GetStaticZoneEffects(), CreateZoneEffectFromRecord(), Perpetuum.Zones.Effects.ZoneEffects

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSSetConnectionWeight, using(), HandleRequest()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, ProductionUnrepairItem, Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, if(), Perpetuum.RequestHandlers.TechTree, HandleRequest(), TechTreeGetLogs

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Validate(), Perpetuum.Items.Templates, Build(), Create(), ToDictionary()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, using(), RedeemableItemList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, HandleRequest(), GetNews, if(), Perpetuum.RequestHandlers

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, GangCreate(), using(), Perpetuum.RequestHandlers.Gangs, HandleRequest()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, CanUse(), PerpetuumException(), switch(), if(), GenxyException()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Convert(), _converter(), Perpetuum.Converters, DelegateConverter()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, Perpetuum.Zones.Intrusion, ToDictionary(), ToString(), StabilityBonusThreshold()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, Perpetuum.Zones.Terrains, ITerrain, GetMaterialLayer(), GetLayerByType()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationDocumentCreate

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDeleteMyApplication, if()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, Perpetuum.RequestHandlers.Production, ProductionRepair(), HandleRequest(), using()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), Ping

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, Build(), AnonymousBuilder(), Perpetuum.Builders, builder()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, if(), foreach(), RobotSetup(), Perpetuum.Robots

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, Perpetuum.RequestHandlers.Production, using(), ProductionScaleComponentsAmount(), HandleRequest()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Packet(), ErrorPacketBuilder(), Build(), Perpetuum.Players

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, foreach(), UnitPropertiesUpdatePacketBuilder(), Perpetuum.Units, Build()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Perpetuum.Log.Formatters, _formater(), DelegateLogEventFormatter(), Format()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, DateTimeOffset(), foreach(), Clear(), Perpetuum, HandleRemovedCacheItem()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, using(), Perpetuum.RequestHandlers.Missions, MissionAdminTake(), HandleRequest()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, ToEscortCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), Update(), ToRetreatCombatDroneAI()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, CharacterList(), Perpetuum.RequestHandlers.Characters, foreach(), HandleRequest()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners, Scanner(), Factory()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, for(), CheckSlope(), UpdateSlopeByArea(), UpdateSlope(), SlopeLayer()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, UpdateBlob(), IBlobHandler, ApplyBlobPenalty(), Perpetuum.Zones.Blobs

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, Perpetuum.Containers, GetOrThrow(), return(), Container, GetContainersWithItems()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, Perpetuum.RequestHandlers.Corporations, CorporationRename(), using(), HandleRequest()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetPlayerKiller(), GetMessage(), Perpetuum.Services.EventServices.EventMessages, NpcMessage()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarFolderSectionCreate()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, CharacterTransferCredit, Perpetuum.RequestHandlers.Characters, if(), HandleRequest()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationForceInfo

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, Perpetuum.Services.Sparks, if(), ToDictionary(), UnlockedSpark()

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, if(), CharacterSettingsGet, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, Perpetuum.RequestHandlers.TransportAssignments, using(), HandleRequest(), TransportAssignmentDeliver

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, DetectionModule(), AddProperty(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, if(), HandleRequest(), ProductionInsuranceDelete(), Perpetuum.RequestHandlers.Production

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, foreach(), ZoneRemoveByDefinition, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, Perpetuum.Zones.PBS, if(), PBSObjectSaver(), Update()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationVoteDelete

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Perpetuum.Units, Build(), GetWreckBeamType(), WreckBeamBuilder()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), using()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, ZoneCopyGroundType(), Perpetuum.RequestHandlers, for(), HandleRequest()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, using(), ProductionPrototypeStart(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, if(), AutoMarketRepository(), using(), new(), while()

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindNextRoamingPosition(), FindSpawnPosition(), IRoamingPathFinder

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, Perpetuum.Accounting.Characters, SetCredit(), GetCredit(), CharacterCreditService

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, GetThis(), GetVisibleUnits(), if(), CreateInfoDictionaryForProximityProbe(), UpdateVisibility()

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, NotImplementedException(), if(), CreateFromRecord(), SparkTeleportRepository(), PerpetuumException()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, GiftOpen(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, HandleRequest(), RequestHandlerProfiler(), Perpetuum.Host.Requests, IRequestHandler

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, Perpetuum.Zones.Terrains.Materials.Minerals, VisitGravelLayer(), VisitLiquidLayer(), MineralLayerVisitor, LayerVisitor

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, GenerateArtifacts(), if(), MissionArtifactGenerator(), Perpetuum.Zones.Artifacts.Generators

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, CreateNpcBossAddSpawn(), CreateOreNPCSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements, INpcReinforcementsRepository

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketInsertStats

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, if(), Init(), Dispose(), using(), EPBonusEventService()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, PBSNodeInfo, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, GetRifts, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Perpetuum.Threading.Process, Stop(), catch(), Start(), if()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, return(), HandleMessage(), TryGetValidPosition(), Perpetuum.Services.EventServices.EventProcessors, ValidateMessage()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, while(), return(), ToEnumerable(), Perpetuum.Data

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, Perpetuum.Services.EventServices.EventProcessors, AffectOutpostStability(), HandleMessage(), if()

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, if(), DiscordIntegrationHandler()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), foreach(), IsRelated(), AddEffectModifier()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Standings, StandingList()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, Perpetuum.Services.Seasons, ISeasonService, OnCharacterLogin(), RecordActivity()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, IsInAssignment(), PrintDebug(), if(), GetLootItems(), foreach()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, Update(), Perpetuum.Services.RiftSystem.StrongholdRifts, return(), foreach(), if()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, SendRobotTemplateList(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateList()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentDelete, if()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, if(), HandleRequest(), ZoneHealAllWalls, Perpetuum.RequestHandlers.Zone

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCreate(), foreach()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, CorporationDocumentTransfer, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, Perpetuum.Timers, GlobalTimer(), IsPassed(), if()

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, RemoteControlledUnit, Perpetuum.Zones.RemoteControl, AddProperty(), Initialize()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, ParseAdminCommand(), if(), WriteLogToDb(), TryInvokeCommand(), AdminCommandRouter()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, using()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, CompositeLogger(), Log(), foreach(), Perpetuum.Log.Loggers

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, Exit(), ReturnToHomePosition(), Update()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, MailUsedFolders, HandleRequest(), if(), Perpetuum.RequestHandlers.Mails

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, MassMailDelete, using(), Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, PerpetuumException(), GenerateDeliveryHelpers(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, DeliverMissionByRequest(), DeliverSingleMission()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionFreeAllLockedEpByCommand()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationHangarSetName

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, TrainingKillSwitch, if(), Perpetuum.Zones.Training, UseItem()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, Perpetuum.AdminTool.Common, InverseBoolConverter, ConvertBack(), Convert()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, return(), foreach(), if(), PBSEnergyWell(), SaveToDb()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, InitMedicine(), return(), WallHealerDeployer(), if(), DecreaseMedicineAmount()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, Perpetuum.RequestHandlers, MineralScanResultCreateItem, HandleRequest(), using()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, Perpetuum.Collections, LazyLookup(), GetEnumerator(), Contains()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, IntrusionEnabler(), Perpetuum.RequestHandlers.Intrusion, foreach(), HandleRequest()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, OnValidate(), OnBuild(), CreateFromDictionary(), Perpetuum.Items.Templates, ToDictionary()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, Create(), CheckDockedState(), switch(), IContainerAccessChecker, Perpetuum.Containers

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, Visit(), OnMineralScanned(), if(), Perpetuum.Zones.Scanning.Scanners

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, Perpetuum.AdminTool.Common, ConvertBack(), LongToForegroundConverter, Convert()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, HandleRequest(), using(), CorporationHangarLogSet, Perpetuum.RequestHandlers.Corporations

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneInfo(), HandleRequest(), Perpetuum.RequestHandlers, GetZoneConfigDictionary()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, CheckGlobalLimit(), ToDictionary(), RemoveFromContainer(), CreateTargetItem(), Perpetuum.Services.ItemShop

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), RobotTemplateBuild(), using()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), NpcListSafeSpawnPoint, SendSafeSpawnPoints()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, ToDictionary(), DefinitionConfig(), Perpetuum.EntityFramework, if()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, CachedRobotTemplateReader(), Perpetuum.Bootstrapper.Modules, Load(), RobotTemplatesModule

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, HandleRequest(), Perpetuum.RequestHandlers, TransferData(), if()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, if(), return(), catch(), SetDecor(), DecorHandler()

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, IBeamService, Add(), Perpetuum.Zones.Beams, Clear()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetCharacterDefaultExtensions(), GetEnablerExtensions(), GetAllRaceExtensions(), ExtensionReader(), if()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.33
Nodes (6): StackTo.cs, catch(), foreach(), Perpetuum.RequestHandlers, HandleRequest(), StackTo

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSampleEnvironment

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, GetPlayer(), Perpetuum.Zones, TryGetPlayer(), ZoneManager, IZoneManager

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Gift(), LootInfo(), Open(), Perpetuum.Items

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, Perpetuum.Items, GetByDefinition(), Init(), DefaultPropertyModifierReader

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, using(), RobotEmpty, Perpetuum.RequestHandlers, HandleRequest()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, using(), Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailOpen

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), UpdateNews

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, HandleRequest(), using(), ProximityProbeSetName(), Perpetuum.RequestHandlers

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Point(), Perpetuum, GetCenter(), Ground(), GetRandomPosition()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, SignOut

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), ZoneSOS()

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Get(), IPresenceConfigurationReader, GetAll(), Perpetuum.Zones.NpcSystem.Presences

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, foreach(), ApplyFilter(), CanRefresh(), OnOrderTypeFilterChanged(), if()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, GetPropertyModifier(), TryGetPropertyModifier(), Perpetuum.Items, IPropertyModifierCollection

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLoot(), RelicLootGenerator(), RelicLootItems(), GetLootItemBuilder(), if()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, using(), RemoveMissionStructure, HandleRequest()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, HandleRequest(), PBSFeedableInfo, if(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, for(), LoadAsync(), Perpetuum.AdminTool.NewItem, IN(), LoadCloneExtendedAsync()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment, HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, if(), Create(), ItemPropertyModifier(), Modify(), switch()

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Create(), EntityFactory(), if(), Perpetuum.EntityFramework

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, RecordingLoggerTests(), Exception_is_recorded_as_an_exception_event(), Perpetuum.Tests.Unit, Info_is_recorded()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, using(), Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionCPRGForge()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, ZoneKillNPlants, if(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, Perpetuum.Zones.Terrains.Materials, MaterialHelper(), GetMaterialInfo(), LoadMaterials()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, Perpetuum.RequestHandlers.Zone, PickRandom(), ZoneFillGroundTypeRandom, IsGroundTypeFilled(), HandleRequest()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, SetComponents(), RandomCalibrationProgram(), CollectComponentsFromMission(), foreach(), if()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Update(), ServerInfoService(), if(), Perpetuum.Services.Relay

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetReinforceOffset

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, CollectReprocessSession(), Reprocessor(), ReprocessQuery(), if(), RealMaxSlotsPerCharacter()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete(), HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, Perpetuum.RequestHandlers.Markets, MarketCleanUp(), foreach(), HandleRequest()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, SetKeepAlive(), Perpetuum.Network, fixed(), catch()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, RebuildSlots(), if(), LoadFromGenxy(), foreach(), PopulatePicks()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, OnAction(), Perpetuum.Modules.Terraforming, using(), ConsumeAmmo(), CreateBeam()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelCreate()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, DeleteArtifact(), InsertArtifact(), IArtifactRepository, Perpetuum.Zones.Artifacts.Repositories

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, LogExceptions(), if(), catch(), Perpetuum

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, PBSFacilityUpgradeNode(), if(), EnergyStateFactory(), WarmUpenergyState(), ActiveEnergyState()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, SendStandingToDefaultAlliances(), Perpetuum.Services.Standing, GetStandingForDefaultCorporations(), GetStandingForDefaultAlliances(), GetStanding()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionSAPSubmitItem, HandleRequest(), using()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, MissionStartFromZone()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Size(), Perpetuum.Collections.Spatial, CalculateGridSize(), Grid

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.33
Nodes (6): HomingAI.cs, ToHomeAI(), Enter(), Perpetuum.Zones.NpcSystem.AI, FillModuleActivators(), Update()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, return(), DefaultSystemContainer, Perpetuum.Containers.SystemContainers, Create()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, Perpetuum.RequestHandlers.Production, if(), HandleRequest(), ProductionInProgressHandler()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, HandleRequest(), CorporationDocumentUpdateBody, using(), Perpetuum.RequestHandlers.Corporations

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, Perpetuum.RequestHandlers.Mails, using(), MailDelete, HandleRequest()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, MailMoveToFolder, Perpetuum.RequestHandlers.Mails, using(), HandleRequest()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountCreate(), if()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, ChangeModule()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, Perpetuum.Services, DoRefresh(), Update(), ArtifactRefresher

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Perpetuum.Units, Tag(), ITaggable, GetTagger()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, while(), Perpetuum.RequestHandlers, using(), foreach(), HandleRequest()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), RequestInfiniteBox

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, Perpetuum.RequestHandlers.Missions, MissionGetOptions(), HandleRequest(), if()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, using(), ProductionRefine(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, EffectPacketBuilder(), Perpetuum.Zones.Effects, if(), Build()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, Perpetuum.Zones.Scanning.Modules, BuildScanResultPacket(), ItemScannerModule(), HandleOffensivePVPCheck(), ScanItems()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, Perpetuum.RequestHandlers.Production, ProductionResearch(), HandleRequest(), using()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, HandleRequest(), CharacterIsOnline(), Perpetuum.RequestHandlers.Characters, if()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, Install(), Perpetuum.Tests.Infrastructure, lock(), if()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, CharacterSetNote, HandleRequest(), Perpetuum.RequestHandlers.Characters, if()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, Update(), PseudoThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, RefreshThreat()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, Translate(), Perpetuum.AdminTool.ViewModels, CanRefresh(), AutoMarketStatisticsViewModel(), RefreshAsync()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinModerate(), if()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationCeoTakeOverStatus(), if()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, foreach()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, ToEscortIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update(), ToRetreatIndustrialDroneAI()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, using(), HandleRequest(), PBSFeedItemsHander, Perpetuum.RequestHandlers.Zone.PBS

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ForceConfirmEmail(), Account, ToDictionary(), Perpetuum.Accounting

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, MissionAbort(), Perpetuum.RequestHandlers.Missions, HandleRequest(), using()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, CorporationDeleteApplication, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, VolunteerCEO, ToDictionary(), Perpetuum.Groups.Corporations, ToString()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, GetStrongholdTargets(), StrongholdTeleportTargetHelper(), foreach(), Perpetuum.Zones.Teleporting

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, AdminCommandData, Perpetuum.Services.Channels.ChatCommands, CommandArgs(), Create()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, Update(), VolunteerCEOProcessor(), Perpetuum.Groups.Corporations, foreach()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, ItemCountOnZone(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, AddSetMemberViewModel(), Perpetuum.AdminTool.ViewModels, MatchesFilter(), OnFilterTextChanged(), foreach()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, ChangeState(), FiniteStateMachine, Update(), Perpetuum.StateMachines

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnCreateBuybackOrdersChanged(), OnCreateSellOrdersChanged(), Perpetuum.AdminTool.AutoMarket, OnAmountChanged()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, ExtensionTest(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, using()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, GetTargetsByPosition(), FieldReactorStabilizerEffectGenerator(), ApplyFieldEffect(), AddProperty(), if()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, FittingPresetList, Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), HandleRequest()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToString(), ToDictionary(), Perpetuum.Zones.Artifacts, Artifact()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, Clear(), Log(), Perpetuum.Tests.Fakes, lock()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.33
Nodes (6): Wallet.cs, OnCommited(), GetBalance(), ToString(), Perpetuum.Wallets, Wallet()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, if(), ChannelLeave(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, CalculateValue(), TryGetMiningAmmoModifier(), ApplyMiningAmountModifier(), Perpetuum.Modules, AddProperty()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using(), PBSBreakConnection

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, Perpetuum.Deployers, if(), CreateDeployableItem(), PerpetuumException(), CanDeploy()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, Perpetuum.Deployers, CanDeploy(), if(), AreaBombDeployer()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), Dock

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, using(), HandleRequest(), PBSSetBaseDeconstruct, Perpetuum.RequestHandlers.Zone.PBS

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, ToDictionary(), FriendInfo(), Perpetuum.Services.Social, ToString()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, SocialService, GetCharacterSocial(), if(), Perpetuum.Services.Social

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationHangarLogClear, HandleRequest()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, ToActiveAI(), TurretAI(), Perpetuum.Zones.NpcSystem.AI, Update(), Enter()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, foreach(), ItemPriceHelper(), Visit(), if(), PriceCalculator()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, SparkExtensionsReader, Perpetuum.Services.Sparks, GetAllBySparkID(), foreach()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, InterzoneRoamingPresence(), if(), OnPresenceExpired(), OnFlockRemoved(), InterzonePresence()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, ZoneDecorLock, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, return(), Perpetuum.Zones.Terrains, IAltitudeLayer, GetValue(), GetAltitude()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, LazyInitCycleTime(), Perpetuum.Zones.PBS, OnUpdate(), PBSActiveObjectAction(), PBSActiveObject()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, foreach(), if(), StopProcess(), ProcessManager(), catch()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, Perpetuum.Services.ExtensionService, ToString(), ExtensionInfo(), ToDictionary()

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, CharacterNickHistory, foreach(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, using(), OnPBSStartFacility(), OnPBSStopFacility(), Perpetuum.Services.ProductionEngine.Facilities, catch()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay, IRelayStateService, SendStateToClient()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, _logger(), DelegateLogger(), Log(), Perpetuum.Log.Loggers

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, PollGet, HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, GangInfo(), HandleRequest(), if(), Perpetuum.RequestHandlers.Gangs

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, PBSConnection(), GetHashCode(), if(), AddWeight(), WriteLog()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, if(), TryAdd(), foreach(), catch(), OnPropertyChanged()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, GetLootItemBuilder(), Perpetuum.Zones.Artifacts, ArtifactLoot(), IArtifactLoot

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, IndustrialTurret(), IsHostile(), Kill(), EjectCargo(), if()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, CompareTo(), GetHashCode(), Node(), Perpetuum.Zones.NpcSystem.AI

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, Init(), GetByPresence(), RandomFlockReader

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.33
Nodes (6): Observer.cs, Perpetuum.Reactive, OnError(), Dispose(), Observer, Subscribe()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckContainerType(), CheckFieldTerminalRange(), CheckCombatState(), Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, WriteLog(), AddLogEntry(), ContainerLogger(), foreach(), if()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.33
Nodes (6): Layer.cs, Layer(), for(), OnUpdating(), OnAreaUpdated(), OnUpdated()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ProductionDecalibration(), ProductionComponent(), ItemResearchLevelFilter(), Perpetuum.Services.ProductionEngine, Init()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, ToInactiveAI(), InactiveAI(), Perpetuum.Zones.NpcSystem.AI, Enter()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, SentryTurretIdleAI(), Perpetuum.Zones.NpcSystem.AI, if(), ToAggressorAI()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository(), LoadAllAsync(), Perpetuum.AdminTool.Templates, while()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, OnConnectionCreated(), Perpetuum.Zones.PBS.ProductionNodes, AddToDictionary(), Init(), OnSave()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, if(), Perpetuum.RequestHandlers.Corporations, CorporationGetDelegates, HandleRequest()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo, if(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockDelete()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, foreach(), ZoneMakeGotoXY()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, Perpetuum.RequestHandlers.Extensions, ExtensionReset, using(), HandleRequest()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers, EpForActivityDailyLog

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.33
Nodes (6): LoggersModule.cs, Load(), LoggersModule, ChannelLogger(), LoggerCache(), Perpetuum.Bootstrapper.Modules

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, MailDeleteFolder, using(), HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, HandleRequest(), MissionAdminListAll(), foreach(), Perpetuum.RequestHandlers.Missions

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, Perpetuum.Items, CalibrationCapsuleRecord(), CalibrationProgramCapsule(), Activate()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, IsDefinitionDynamic(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, GetDynamicTemplateDefinition(), CheckTargetForForgeAndThrowIfFailed(), OnInsertToDb()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, TrackedMail, Perpetuum.Services.Mail, if(), toDictionary()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, StackSelection, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, Perpetuum.Services.MarketEngine, LoadAveragePrice(), MarketAveragePriceEntry(), if()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, catch(), using(), if(), Init(), RecalculatePricesAndRenewOrders()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, PvpRiftSpawnPositionFinder(), FindSpawnPosition(), PveRiftSpawnPositionFinder(), SpawnRift(), RiftManager()

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Perpetuum.Robots.Fitting, GetAll(), CorporationFittingPresetRepository(), Get()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneUploadScanResult(), using()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSGetTerritories, foreach(), GenerateTerritoryDictionary()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), CorporationMyStandings()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, Perpetuum.Modules, SetupEffect(), GangModule(), AddProperty()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, CachedTechTreeInfoService(), GetGroupInfos(), Perpetuum.Services.TechTree, GetNodes()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, ProductionReprocess(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, HandleRequest(), using(), ProductionSpawnCPRG, Perpetuum.RequestHandlers.Production

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, IsValidPosition(), Perpetuum.Zones.Terrains, if(), for()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, MassMailSend, Perpetuum.RequestHandlers.Mails, HandleRequest(), using()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, Multiply(), ToString(), Threat()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, for(), WriteHexInteger(), WriteChar(), GenxyWriter(), if()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, ProductionLineCalibrate(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, InitializeComponent(), ExportScriptWindow(), Perpetuum.AdminTool.Views, OnCloseClick()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, INotifyLayerUpdated, LayerAreaUpdated(), LayerUpdated(), Perpetuum.Zones.Terrains

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, using(), ProductionCancel(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, FlockConfigurationBuilder(), SetID(), Build(), WithDefinition(), With()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, IFinder, Find(), Perpetuum

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnValidate(), if(), OnBuild(), ItemTemplate()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, Perpetuum.Items.Templates, OnValidate(), OnBuild(), Create()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, Perpetuum.Zones.PunchBags, ToDictionary(), PunchBag

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, DeleteByID(), IRobotTemplateRepository, Perpetuum.Items.Templates

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, MissionArtifactReader(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts()

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.40
Nodes (5): Trade.cs, if(), Trade(), foreach(), TransferCredit()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, GetAvailablePoints(), UpdatePoints(), Perpetuum.Services.TechTree, AddAvailablePointsToDictionary()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, Perpetuum.Zones.PBS, OnAction(), ConsumeAmmo(), if()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, Perpetuum.Units.UnitProperties, CalculateValue(), OnPropertyChanging(), CalculateArmorByPercentage()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot(), IArtifactLootGenerator

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Perpetuum.Items, Activate(), EPBoost

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, UseItem

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, Perpetuum, for(), return()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, ZoneCreateGarder, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Perpetuum.Items, Paint(), Activate()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, HandleRequest(), ZoneServerMessage, Perpetuum.RequestHandlers.Zone

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, HandleRequest(), TeleportToZoneObject, Perpetuum.RequestHandlers.Zone

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, Perpetuum.RequestHandlers, GetCommands, HandleRequest()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, GetNextPresence(), NpcReinforcements(), for(), NotImplementedException()

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarClose()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, HandleRequest(), GetDistances

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, using(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, ToDictionary(), Perpetuum.Groups.Alliances, AllianceDescription

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, Perpetuum.Tests.Infrastructure, PerpetuumStaticsFixture(), Dispose()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute(), Perpetuum.Tests.Integration.Infrastructure, if()

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorRemoteRepairAmountProperty(), CalculateValue()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Load(), Perpetuum.Bootstrapper.Modules, SeasonModule

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, AccountGetTransactionHistory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, ZoneRequestHandlersModule, Load()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, Perpetuum.Services.ProductionEngine, IProductionDataAccess, GetDecalibration()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, ToDictionary(), Perpetuum.Accounting, EpForActivityLogEvent()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, LoadChassisBonusesAsync(), if(), Perpetuum.AdminTool.NewRobot, RobotTemplateRelationData()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, CorporationApply(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, EntityAttributeFlags(), Perpetuum.AdminTool.Templates, RobotTemplateEditorEntity

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetMoodMessage

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSettingsSet

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGetMutedCharacters

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelGlobalMute

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, if(), AddRobotTemplateMergeAsync(), foreach(), AddChassisBonusAsync()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, NoxEffect, Perpetuum.Zones.Effects, GetTargets()

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, EntityEnvironmentDescription, Perpetuum.Zones.Environments, ToDictionary()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, FieldEccmEffectGeneratorDeployer(), CreateDeployableItem()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.40
Nodes (5): Effect.cs, Effect(), foreach(), OnRemoved(), if()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.40
Nodes (5): Behavior.cs, RemoteControlledDroneBehavior(), Behavior(), NeutralBehavior(), PassiveBehavior()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, Perpetuum.Zones.PBS.EffectNodes, FeedWithItems(), PBSMiningTower

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, PBSEventArgs(), NodeAttackedEventArgs(), Perpetuum.Zones.PBS

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, if(), IsCommandBotPrimaryLock(), CombatDrone(), IsHostile()

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, foreach(), Perpetuum.Zones.Scanning.Results, Build(), Create()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationData(), Perpetuum.AdminTool.NewRobot, LoadFromClone()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, GetAccountsWithCharacters(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, CorporationDocumentConfig(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, Perpetuum, GetDictionary(), catch(), ICustomDictionary

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, IDataRecordStepper, Perpetuum.Data, DataRecordStepper()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, Perpetuum.Items.Templates, if(), OnBuild(), foreach()

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, Perpetuum.Data, foreach(), if()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, AddProperty(), CalculateValue(), GeoScannerAmmo()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, if(), Perpetuum.AdminTool.Entities, BuildRoots(), while()

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetMyInfo

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, ZoneDebugLOS, Perpetuum.RequestHandlers, HandleRequest()

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, if(), SendMail(), MailEventReport(), SendWelcomeMail()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, ZoneNpcFlockKill, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, HandleRequest(), ZoneSetPlantsMode, Perpetuum.RequestHandlers.Zone

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockNew()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesGet()

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, ExtensionLearntList, HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, ExtensionGetAll(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Perpetuum.Log.Formatters, Format(), DefaultLogEventFormatter, switch()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinDetails()

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, CorporationCharacterInvite(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationCancelLeave()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, HandleRequest(), DecorCategoryList, Perpetuum.RequestHandlers

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelRemoveBan()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, Perpetuum.RequestHandlers.Characters, CharacterGetZoneInfo, HandleRequest()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, CharacterCorrectNick(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, HandleRequest(), GetJoinChannelData(), foreach(), Perpetuum.RequestHandlers.Characters

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, Perpetuum.RequestHandlers.Channels, ChannelSetTopic(), HandleRequest()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, OnGathererMaterial(), foreach(), GenerateHeat(), using()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, HandleRequest(), ChannelGetBannedMembers(), Perpetuum.RequestHandlers.Channels

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, using()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, OnAddItemClick(), Perpetuum.AdminTool.Views, AutoMarketTradeListView()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, Perpetuum.RequestHandlers, ServerShutDownCancel(), HandleRequest()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Terrain, Perpetuum.Zones.Terrains, GetMaterialLayer(), GetLayerByType()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionGetInsurance

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionPrerequireList()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers, SignInRequestHandler(), LoadAccount()

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, CloneExtendedData, public(), Perpetuum.AdminTool.NewItem

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, TransportAssignmentRunning, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, DeclareIdVar(), Perpetuum.AdminTool.Export, IfNotExistsInsert()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ToString(), Perpetuum.Services.ProductionEngine, ProductionRefreshInfo

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, Perpetuum.Zones.Effects.ZoneEffects, GetZoneEffects(), IZoneEffectRepository

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, ProductionServerInfo(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionResearchQuery()

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, Perpetuum.RequestHandlers.Production, ProductionCPRGForgeQuery(), HandleRequest()

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, HasFreeSlot(), DeselectCharacter(), Perpetuum.Services.Sessions

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, MissionData(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationNameHistory, HandleRequest()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, HandleRequest(), CorporationInfo, Perpetuum.RequestHandlers.Corporations

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationInfoFlushCache

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer(), CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, IRandomFlockReader, Perpetuum.Zones.NpcSystem.Presences, GetByPresence()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll(), IInterzonePresenceConfigurationReader

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, if(), FreeRoamingPathFinder(), catch(), Node()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, SelectRandomFlockByPresence(), Perpetuum.Zones.NpcSystem.Presences, IRandomFlockSelector

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, Perpetuum.RequestHandlers, HandleRequest(), GoodiePackList()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, Perpetuum.RequestHandlers, FreshNewsCount, HandleRequest()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, while(), if(), Perpetuum

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Perpetuum.Bootstrapper.Modules, PbsModule, Load()

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinStart()

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, ChannelTalk(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterRemoveFromCache

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, HandleRequest(), ZoneSetQueueLength, Perpetuum.RequestHandlers.Zone

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, GetAllByCorporation(), ToDictionary(), CorporationApplication(), ConvertTo()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, HandleRequest(), ZoneSwitchDegrade, Perpetuum.RequestHandlers.Zone

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, GetMessage(), Perpetuum.Services.EventServices.EventMessages, EventMessageSimple()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, Perpetuum.RequestHandlers.Production, ProductionComponentsList(), HandleRequest()

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, Perpetuum.Services.EventServices.EventMessages, SpawnPortalMessage(), ToString()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneListPresences

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, HandleRequest(), ZoneMoveUnit(), Perpetuum.RequestHandlers.Zone

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, ZoneGetQueueInfo, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DrawResultOnBitmap(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DisplaySpots()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, TransportAssignmentListContent, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, ItemCount(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, if(), Perpetuum.EntityFramework, OnPropertyChanging(), Clear()

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, catch(), Perpetuum.Data, if(), OnCommited()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, ToDictionary(), CorporationAlias(), Perpetuum.Groups.Corporations

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, CorporationMember, ToDictionary(), Perpetuum.Groups.Corporations

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, if(), foreach(), WriteMiningLogToSql(), MiningLogHandler()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, IArtifactGenerator, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetAveragePrices

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder(), Build(), Perpetuum.Units

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): PathFindInfo.cs, PathFindInfo.cs, Perpetuum.Services.PathFind, HomePathFindInfo(), PathFindInfo()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, ICharacterProfileRepository, Perpetuum.Accounting.Characters, GetAllByAccount()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, Perpetuum.RequestHandlers.AdminTools, ServerInfoGet(), HandleRequest()

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, HandleRequest(), ChannelMyList(), Perpetuum.RequestHandlers.Channels

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, HandleRequest(), CreateNewCharacter(), _characterFactory(), Perpetuum.RequestHandlers.Characters

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, HandleRequest(), CharacterForceDisconnect(), Perpetuum.RequestHandlers.Characters

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, if(), ReturnToHomePosition(), WriteLog(), AttackCombatDroneAI()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, Perpetuum.AdminTool.ViewModels, RefreshAsync(), CanRefresh(), EconomyMoneySupplyViewModel()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, if(), DoStrictDefinitionFlocks(), CreateAndAddFlock(), DoSelectNpcsFromPool()

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, TransferToConnections(), AddToDictionary(), Perpetuum.Zones.PBS, ICorePumpHandler

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, Perpetuum.Zones.ProximityProbes, ProximityProbeDeployer(), CreateDeployableItem()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, if(), foreach(), GetZone(), ContainsZone()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, Perpetuum.Services.Relay, if(), ConfigOnlyAllowAdmins(), SendStateToClient()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, Perpetuum.Zones, SendPackets(), foreach()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, CharactersOnline(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, StringEqualsNullSafe(), ComputeChanges(), ComputeDeleteChanges(), Perpetuum.AdminTool.Editing

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, ZoneCreateIsland, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, CalculateValue(), Perpetuum.Items.Ammos, AmmoProperty()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, HandleRequest(), CorporationDocumentRegisterList, Perpetuum.RequestHandlers.Corporations

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetNote

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentRent

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, Perpetuum.RequestHandlers.Socials, CreateMessageToClient(), HandleRequest()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, using(), Perpetuum.RequestHandlers.Extensions, Extension(), HandleRequest()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, Perpetuum.RequestHandlers, PBSGetLog, HandleRequest()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, GetSpawnPosition(), IsPresenceInSpawningState(), Update(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, Perpetuum.Services.Sparks, foreach(), Get(), CreateSparkFromRecord()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, if(), NotifyClient(), SetPauseInFacility(), foreach()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, EnqueueAccount(), ILoginQueueService, Perpetuum.Services.Relay

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, DetectionStrengthProperty(), CalculateValue(), Perpetuum.Units.UnitProperties

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, ArmorMaxProperty(), OnAfterPropertyChanging(), Perpetuum.Units.UnitProperties

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, PropertyOnPropertyChanged(), Perpetuum.Units, UnitOptionalProperty()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ChannelTypesModule

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Save(), Perpetuum.Zones.CombatLogs, ICombatLogSaver

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Scan(), IArtifactScanner, Perpetuum.Zones.Artifacts.Scanners

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, Load(), Perpetuum.Bootstrapper.Modules, AutoActivatedTypesModule

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SpecimenProcessingSAP(), SiegeItem(), if(), SendProgressToPlayer()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder(), Perpetuum.Zones.Locking.Locks, Build()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, UseItem(), Perpetuum.Zones, IUsableItem

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitLock(), Perpetuum.Zones.Locking, BuildPacket(), VisitUnitLock()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, foreach(), Perpetuum.RequestHandlers.TechTree, HandleRequest(), using()

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionRefineQuery()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, GetIntrusionLog(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelJoin()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, ChannelListAll(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, HandleRequest(), ChannelList(), Perpetuum.RequestHandlers.Channels

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, IMineralNodeGenerator, Generate(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Create(), IMineralNodeGeneratorFactory, Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, if(), MineralExtractor(), MineralDistance(), for()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, ChangeApplier(), ExecuteAsync(), Perpetuum.AdminTool.Editing

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, if(), foreach(), SetStatus(), catch()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, ISocialService, GetCharacterSocial(), Perpetuum.Services.Social

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, AlarmStart, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ToDictionary(), Perpetuum.Services.ProductionEngine, ItemResearchLevel

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, AccountList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, CreateAndConfigureRcu(), if(), SetupEffect(), Perpetuum.Modules

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Quit, HandleRequest(), Perpetuum.RequestHandlers

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSetInsurance

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, Perpetuum.RequestHandlers, ProximityProbeList(), HandleRequest()

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, SocialFriendRequest, switch(), HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.40
Nodes (5): Creature.cs, SelectOptimalLockIndustrialTargetFor(), if(), OnUnitTileChanged(), UpdateVisibility()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, Perpetuum.RequestHandlers.Mails, MassMailList, HandleRequest()

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, catch(), if(), OnPropertyChanged(), TryAdd()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, HandleRequest(), CorporationListMyApplications, Perpetuum.RequestHandlers.Corporations

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, HandleRequest(), ZonePBSTest, Perpetuum.RequestHandlers.Zone

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, foreach(), DrawRamp(), for(), if()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), StandingHistory()

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, ReloadStandingForCharacter(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetState()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Update(), Perpetuum.Zones.Movements, Start(), foreach()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, OnIsLoadingChanged(), foreach(), OnPropertyChanged(), TotalOut()

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, GetPlayerByCharacterId(), TryGetPlayer(), GetPrimaryLockedTileOrThrow(), if()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, Perpetuum.RequestHandlers, GetHighScores(), HandleRequest()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, MailNewCount, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetBlockTrades

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, PerpetuumException(), using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, HandleRequest(), MarketItemList(), Perpetuum.RequestHandlers.Markets

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGlobalAveragePrices()

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Markets

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, EffectModule(), if(), SetupEffect(), OnApplyingEffect()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, DoSummon(), if(), PBSEgg(), SetStartCore()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, ToDictionary(), HighScore(), Perpetuum.Services.HighScores

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, ToString(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValue()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, _onRollback(), AnonymousEnlistmentNotification(), _onCompleted(), Create()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, SparkExtension, Perpetuum.Services.Sparks, ToDictionary()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, HandleRequest(), CorporationRoleHistory(), Perpetuum.RequestHandlers.Corporations

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, CorporationTransactionHistory, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, CorporationBulletinList(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, ToDictionary(), CharacterProfile, Perpetuum.Accounting.Characters

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, HandleRequest(), CorporationDocumentMonitor, Perpetuum.RequestHandlers.Corporations

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, CorporationDocumentList, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, HandleRequest(), CharacterSetHomeBase, Perpetuum.RequestHandlers.Characters

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, HandleRequest(), ZoneEntityChangeState, Perpetuum.RequestHandlers.Zone

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDecorAdd()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, ProductionDataAccess(), if(), GetDecalibration(), foreach()

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, FilterWhoBlockedMe(), Perpetuum.Services.Social, SendOnlineStateToFriends()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, Perpetuum.Services.ProductionEngine, DistortionMultiplier(), ProductionDecalibration()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, StandingLogEntry, ToDictionary(), Perpetuum.Services.Standing

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, foreach(), GetCalibrationDefault(), GetResearchLevel(), if()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailNewCount

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), TriggerMissionStructure

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, HandleRequest(), MarketListFacilities(), Perpetuum.RequestHandlers.Markets

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Update(), IRiftManager, Perpetuum.Services.RiftSystem

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, HandleRequest(), ZoneDisplayMissionSpots(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, MissionGetSupply, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, ISessionManager, Get(), Perpetuum.Services.Sessions, Contains()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, IZoneRequest, IRequest, Perpetuum.Host.Requests

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, IArgument, Check(), Perpetuum

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, ZoneRequest(), Perpetuum.Host.Requests, Request

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, IIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, Perpetuum.RequestHandlers.Zone, ZoneGetBuildings, HandleRequest()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, Perpetuum.Services.MarketEngine, WriteRobotPrices(), IMarketRobotPriceWriter

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, PinToString(), Roll(), Perpetuum.Services.Looting

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, Perpetuum.RequestHandlers.Zone, ZoneGetPlantsMode, HandleRequest()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentUnmonitor, HandleRequest()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetCredit

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, HandleRequest(), ChannelSetPassword(), Perpetuum.RequestHandlers.Channels

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, HandleRequest(), CorporationLogHistory, Perpetuum.RequestHandlers.Corporations

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, if(), using(), NewItemRepository(), while()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationMemberRoleHistory(), HandleRequest()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, Perpetuum.AdminTool.Packages, LoadSeasonUsageAsync(), LoadAllPackagesAsync(), LoadPackageItemsAsync()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, Perpetuum.AdminTool.Packages, if(), OnSelectedPickItemChanged()

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, FlockConfiguration(), Perpetuum.Zones.NpcSystem.Flocks, ToString()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, ILayerAction, Execute()

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, LockingTimeProperty(), CalculateValue(), Perpetuum.Zones.Locking.UnitProperties

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, return(), if(), SetWithAbsoluteExpiration(), Set()

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, NotOfTypeHolder(), if(), GetEnumerator(), foreach()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, MaxTargetingRangeProperty(), CalculateValue()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, ToDictionary(), GetCapacityInfo(), IsEnoughCapacity(), if()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, ConvertTo(), IConvertible

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Convert(), IConverter, Perpetuum.Converters

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, if(), OnTargetScanned(), GetProbability(), OnAction()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, ToSql(), Perpetuum.AdminTool.Editing, IPendingChange

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationAcceptApplication

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, Perpetuum.RequestHandlers.AdminTools, ChangeSessionPassword(), HandleRequest()

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, AllianceGetMyInfo, HandleRequest(), Perpetuum.RequestHandlers

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, Exit(), AttackHostile(), WriteLog(), ToInactiveAI()

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, DeleteMineralNode(), Execute()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Factory(), Update(), Perpetuum.Zones.Terrains, Stop()

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, SaveMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesDelete()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, Perpetuum.RequestHandlers.Production, ProductionForceEnd(), HandleRequest()

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, HandleRequest(), SparkTeleportList(), Perpetuum.RequestHandlers.Sparks

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, EPBonusEvent(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterListNpcDeath

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, AccountCreditHandler(), if(), ProcessCreditPayments(), ProcessCreditQueue()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, ProductionCPRGInfo(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Upsert(), Perpetuum.Services.EventServices, IDiscordPinStateRepository

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, NewsCategory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneRemoveObject()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionSpawnComponents()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, Perpetuum.RequestHandlers, CharacterCorporationHistory, HandleRequest()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, HandleRequest(), CorporationHangarLogList, Perpetuum.RequestHandlers.Corporations

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Perpetuum.Builders, Build(), IBuilder

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Perpetuum.Builders, ProxyBuilder(), Build()

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.70
Nodes (5): IPathFindService.cs, IPathFindService.cs, EnqueuePathFinding(), Perpetuum.Services.PathFind, IPathFindService

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, ChannelSetMemberRole(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, return(), Perpetuum, if()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionGetAvailablePoints()

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterSet

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarRentPrice

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, ItemTradeInfoBuilder, Perpetuum.Services.Trading, ToDictionary(), GetTradeInfo()

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, Perpetuum.Services.TechTree, TechTreeGroupInfo, ToDictionary()

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AllianceRoleHistory

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, Update(), getWeatherState(), Perpetuum.Services.Weather, CreateUpdatePacket()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.40
Nodes (5): EngineeringRemoteControllerModule.cs, if(), CreateAndConfigureRcu(), SetupEffect(), Perpetuum.Modules.RemoteControl

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, Init(), Perpetuum.Modules, if(), GetModifiers()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorMiningAmountProperty()

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, HandlePBSEvent(), IPBSEventHandler, Perpetuum.Zones.PBS

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.PBS, PBSDeployer()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, SiegeHackModule(), OnAction(), Perpetuum.Modules

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinDelete()

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, CharacterTransactionHistory, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.40
Nodes (5): FakeAccountRepository.cs, GetAll(), Get(), GetAccessLevel(), Delete()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, InfoProperty(), Perpetuum.Items, CalculateValue()

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.40
Nodes (5): FakeSessionManager.cs, Add(), Get(), Contains(), Perpetuum.Tests.Fakes.Sessions

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, InitSelector(), Perpetuum.Zones.NpcSystem.AI, SetPrimaryDwellTime(), Update()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Cell(), Perpetuum.Collections.Spatial, ToString()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Remove(), Perpetuum.Collections.Spatial, QuadTreeItem()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Remove(), GetEnumerator(), Add(), LazyDictionary()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetInvolvedCorporation(), SetItem(), SetContainer(), SetCorporation()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, Add(), Perpetuum.Collections, WeightedCollection, GetRandom()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetInvolvedCharacter(), SetCharacter(), Perpetuum.Accounting.Characters

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, Perpetuum.Accounting, EpForActivityLogger, BuildCommand()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterClearHomeBase

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, HandleRequest(), CharacterForceDeselect(), Perpetuum.RequestHandlers.Characters

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, CorporationGetReputation(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, Perpetuum.RequestHandlers.Production, ProductionFacilityInfo(), HandleRequest()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, IUnitVisibility, GetLineOfSight(), Perpetuum.Units

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, ProductionFacilityDescription(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, AnonymousDisposable(), Perpetuum.Threading, _dispose()

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, Perpetuum.RequestHandlers.Corporations, CorporationVoteList, HandleRequest()

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, if(), Perpetuum.Zones.NpcSystem, GetEpForNpc()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailList

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, Perpetuum.AdminTool.Data, catch(), return()

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, CreateHighScoreFromRecord(), HighScore(), if(), SendHighScoreToPlayer()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, HandleRequest(), ProductionMergeResearchKitsMultiQuery(), Perpetuum.RequestHandlers.Production

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, GetSuppliedItem(), if(), foreach(), ItemSupply()

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, HandleRequest(), CorporationHangarListOnBase, Perpetuum.RequestHandlers.Corporations

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, Perpetuum.Zones.Terrains.Materials, GetName(), ToMaterialType()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, Perpetuum.RequestHandlers.AdminTools, ServerInfoSet(), HandleRequest()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningAmmoModifier(), if(), MiningAmmo(), MiningCycleTimeModifierProperty()

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AccountEpForActivityHistory()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Commands(), GetCommandByText(), Perpetuum

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Perpetuum.Bootstrapper.Modules, IntrusionsModule, Load()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, LookUpContainerForMissionDeliverItems(), DeliverMissionByTargetList(), if(), foreach()

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, Perpetuum, return(), if()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, IntrusionSetPauseTime, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, GetEffects(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, TradeCancel(), HandleRequest(), Perpetuum.RequestHandlers.Trades

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades, HandleRequest()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, HandleRequest(), ZoneUpdateStructure, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, AddDebugInfoToDictionary(), Perpetuum.Zones.NpcSystem.Flocks, ISmartCreatureGroup

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, RechargeCore(), Perpetuum.Units, ICoreRecharger

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, LiquidLayer(), AcceptVisitor()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, FleeAI(), foreach(), StartRetreatPath(), if()

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, IFlockConfigurationRepository, Perpetuum.Zones.NpcSystem.Flocks, GetAllByPresence()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Robot, Build(), Perpetuum.Robots, GetOrThrow()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, Get(), GetAll(), DeleteById(), CreateRobotFittingPresetFromRecord()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, Perpetuum.Robots.Fitting, DeleteById(), IFittingPresetRepository

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.40
Nodes (5): Hostile.cs, AddThreat(), CompareTo(), Perpetuum.Zones.NpcSystem.ThreatManaging, return()

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, lock(), PseudoThreatManager(), CleanExpiredThreats(), foreach()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, IEquipmentSetBonusCalculator, Compute()

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, ContainsOrEquals(), Perpetuum.AdminTool.Entities, ParentOf(), CategoryFlagsNode

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, SafeSpawnPoint, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ToDictionary()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, NormalRoamingPathFinder(), if(), Node(), return()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, if(), for(), ZoneEnvironmentHandler(), CollectEnvironmentFromPosition()

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, HandleRequest(), SendInfoToCorporation(), Perpetuum.RequestHandlers.TechTree

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, TechTreeInfo(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, Perpetuum.Services.MarketEngine, MarketTaxChangeLogEvent(), ToDictionary()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, Perpetuum.RequestHandlers.Standings, GetStandingForDefaultCorporations(), HandleRequest()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.40
Nodes (5): IndustrialRemoteControllerModule.cs, if(), CreateAndConfigureRcu(), SetupEffect(), Perpetuum.Modules

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, AccountTransactionLogEvent(), Perpetuum.Accounting, ToDictionary()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.40
Nodes (5): SupportRemoteControllerModule.cs, Perpetuum.Modules, SetupEffect(), if(), CreateAndConfigureRcu()

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, TestOne(), catch(), for(), Perpetuum.Services.MissionEngine

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using(), foreach()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, Perpetuum.RequestHandlers, TeleportList(), HandleRequest()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, ExtensionGetPointParameters(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, Perpetuum.RequestHandlers.Zone, ZoneEnvironmentDescriptionList, HandleRequest()

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionPrototypeQuery()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, Perpetuum, if(), GetCallStack()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, Perpetuum.RequestHandlers.Production, ProductionQueryLineNextRound(), HandleRequest()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCancelEnterQueue

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, GetByLevel(), return(), BuildConstructionAmmoLoot(), if()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawEntriesOnBitmap(), DrawAllTargetsOnZone(), foreach(), if()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, ChannelKick(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterDeselect()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelBan()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, Perpetuum.Groups.Gangs, if(), IsMember()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, BufferedLogger(), Perpetuum.Log.Loggers, Log(), Dispose()

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, if(), SendVolunteerStatusToMembers(), GetExpiredVolunteers(), VolunteerCEOService()

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Format(), ILogEventFormatter, Perpetuum.Log

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, EntityEnvironmentDescription(), LoadEnvironmentSql(), ConvertTilesToList(), Perpetuum.Zones.Environments

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, return(), CompareTo(), AddIndustrialValue()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.40
Nodes (5): Turret.cs, LockHostile(), Turret(), if(), IsHostile()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, GetAll(), Perpetuum.Zones.ZoneEntityRepositories, IZoneUnitReader

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, Perpetuum.Services.Insurance, InsurancePrice, ToDictionary()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentLog

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): StaleOnlineFlags.cs, StaleOnlineFlags.cs, ClearForAccount(), Perpetuum.Services.Sessions, if()

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Perpetuum.Timers, Reset(), if(), Update()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): Mill.cs, return(), if(), foreach(), EndMassProduction()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, Perpetuum.Services.ProductionEngine, NextRoundProduction(), DoNextRound()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ToDictionary(), ProductionItemInfo(), Perpetuum.Services.ProductionEngine

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, AccountTransactionLogger, Perpetuum.Accounting, BuildCommand()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, LongIDGenerator, Perpetuum.IDGenerators, GetNextID()

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, GetNextID(), IntIDGenerator(), Perpetuum.IDGenerators

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, HandleRequest(), MarketSetState(), Perpetuum.RequestHandlers.Markets

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, MineralScanResultList, Perpetuum.RequestHandlers, HandleRequest()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, HandleRequest(), MarketTaxLogList, Perpetuum.RequestHandlers.Markets

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, MissionListAgents(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, Perpetuum.Tests.Regression, Both_statements_run_and_in_order(), The_cache_reload_runs_outside_any_transaction(), The_recalculation_runs_inside_a_transaction()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.40
Nodes (5): Chat.cs, catch(), HandleRequest(), Perpetuum.RequestHandlers, if()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, ProductionReprocessQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, ServerShutDown(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerMessage

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, AutoMarketRawMaterialsView()

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest_old(), HandleRequest()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, HandleRequest(), ServerShutDownState(), Perpetuum.RequestHandlers

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, Perpetuum.RequestHandlers, HandleRequest(), GetEnums

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, Perpetuum.Modules, AddProperty(), OnAction(), AcceptVisitor()

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionPublicLog

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, RequestHandlersModule, Load()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.40
Nodes (5): IState.cs, Update(), Exit(), Enter(), AnonymousState()

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, SparkTeleport, Perpetuum.Services.Sparks.Teleports, ToDictionary()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Diagonal(), Contains(), Position(), ToArea()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, Points(), Perpetuum.Services.TechTree, ToDictionary()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, if(), OnRepair(), switch(), OnAction()

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, CalculateValue(), RemoteCommandTranslatorHarvestingAmountProperty(), Perpetuum.Modules.ModuleProperties

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, GetAll(), VolunteerCEORepository(), if(), PerpetuumException()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, RelayOpen(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, HandleRequest(), Perpetuum.RequestHandlers, RelayClose()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, ProductionInsuranceQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionLineList()

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, using(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), SendRobotTemplateListWhenTransactionCompleted()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinEntry(), HandleRequest()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, ToSql(), RawSqlChange(), Perpetuum.AdminTool.Editing

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, if(), using(), return(), EconomyRepository()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, ItemDeployerHelper(), GetDeployerItemDefinition(), Perpetuum.Deployers

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, Remove(), Perpetuum, return(), ToInsertString()

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, PropertyModifierCollection(), Combine(), Perpetuum.Items.Extensions

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, for(), OnUpdating(), if(), Perpetuum.Zones.Terrains

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Beam.cs, CreateDebugBeam(), CreateBeam(), CreateBeams(), if()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, Perpetuum.Zones.Training.Reward, ITrainingRewardRepository, GetAllRewards()

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, GetAlliedTurretsByPlayers(), foreach(), GetGangMembersByGangId(), Perpetuum.Zones

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, GetNominalExtensionPoints(), ExtensionPoints, Perpetuum.Services.ExtensionService

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, CombineHashCodes(), Perpetuum, return()

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, IEntityVisitor, Visit(), Perpetuum.EntityFramework

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, Perpetuum.EntityFramework, IDynamicProperty, Clear()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, GetUnitInfo(), CombatLogHelper(), Perpetuum.Zones.CombatLogs

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, if(), TagHelper, Perpetuum.Units

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, OnUpdate(), BlobEmitterUnit, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, Perpetuum.Services.Sparks, GetAllBySparkID(), ISparkExtensionsReader

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, CreateSapAttackersSpawn(), ISapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, IsDefinitionMatching(), MissionEventInfo(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, CreateInstanceCore(), BindingProxy, Perpetuum.AdminTool.Common

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Update(), Perpetuum.Services.ExtensionService, CleanUpPayingCustomersService

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionStabilityLog(), HandleRequest()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetStabilityBonusThresholds

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Perpetuum.Bootstrapper.Modules, MtProductsModule, Load()

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, Perpetuum.RequestHandlers, HandleRequest(), GetMyHighScores()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, using(), Post(), Perpetuum.Network

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, if(), SetupEffect(), AcceptVisitor(), Perpetuum.Modules.EffectModules

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.40
Nodes (5): ConnectionActivity.cs, ConnectionActivity(), Perpetuum.Network, IsSilentForLongerThan(), Touch()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, MissileWeaponModule(), if(), ExplosionRadiusProperty(), AddProperty()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Perpetuum.Bootstrapper.Modules, EffectsModule, Load()

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, ArtifactLootItems(), foreach(), GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, MissionsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Init(), GetSetIdsForDefinition(), GetThresholds(), Perpetuum.Robots.EquipmentSets

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, Perpetuum.Reactive, AnonymousObservable(), _onSubscribe()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, CheckParentRobot(), if(), CheckParentRobotAndThrowIfFailed(), SendUpdateToOwner()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.40
Nodes (5): Observer.cs, Create(), OnDispose(), OnNext(), OnCompleted()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, Perpetuum.Selectors, ISelector, GetNext()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionGetPauseTime

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, HandleRequest(), MarketGetMyItems(), Perpetuum.RequestHandlers.Markets

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, GetPropertyModifiers(), Perpetuum.Items, DefaultItemPropertyModifiers()

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, ToBytes(), Perpetuum, IMessage

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Perpetuum.Host, if(), Update(), Stop()

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, Perpetuum.RequestHandlers.Production, ProductionInsuranceList, HandleRequest()

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionFacilityOnOff()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, Perpetuum.RequestHandlers.Missions, MissionListRunning(), HandleRequest()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, HandleRequest(), MailSend, Perpetuum.RequestHandlers.Mails

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, CorporationListApplications, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, GetArtifacts(), switch(), Perpetuum.Zones.Artifacts.Repositories, foreach()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, GenerateArtifacts(), foreach(), Perpetuum.Zones.Artifacts.Generators, GetNonPersistentArtifactIds()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), NullArtifactGenerator

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, Perpetuum, if(), foreach()

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, OnNext(), Perpetuum.Services.Daytime, GameTimeObserver()

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, Perpetuum.Services.Daytime, GetCurrentDayTime(), IGameTimeService

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, InformAffectedCharacters(), foreach(), if(), GiveExtensionPointsToAccounts()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, ModuloBasedSelector(), Perpetuum.Selectors, GetNext()

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, ContainerHelper(), if(), GetFromStructure(), GetWithItems()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, CheckAccess(), Visit(), if(), ContainerAccessChecker()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Perpetuum.Services.ProductionEngine, Collect(), Factory(), if()

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, Log(), Perpetuum.Log.Loggers, ConsoleLogger()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, LoggerCache(), Perpetuum, ILoggerCache

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Log(), Perpetuum.Log.Loggers, NullLogger

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentList

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorArmorMaxProperty()

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorDamageProperty()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, OnProcessOutputPacketData(), for(), Perpetuum.Network, OnProcessReceivedRawData()

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, HandleRequest(), GetStandingForDefaultAlliances(), Perpetuum.RequestHandlers.Standings

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.40
Nodes (5): IntRange.cs, if(), GetHashCode(), return(), Perpetuum

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, CreateAndConfigureRcu(), Perpetuum.Modules, SetupEffect(), if()

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, ILogger, Perpetuum.Log, Log()

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, SparkList(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, Perpetuum.RequestHandlers.Socials, SocialGetMyList, HandleRequest()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, OreLayer(), AcceptVisitor()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, IPlantHarvester, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, HarvestPlant()

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, CountPlants(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, foreach()

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, Perpetuum.RequestHandlers, HandleRequest(), MtProductPriceList()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, Perpetuum.RequestHandlers.Missions, MissionReloadCache(), HandleRequest()

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, GetResearchLevels()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, ZoneSelfDestruct(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI, Update(), ToHomeAI()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, Perpetuum.RequestHandlers, foreach(), HandleRequest(), if()

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Build(), BeamPacketBuilder(), Perpetuum.Zones.Beams

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, OnRemoved(), Perpetuum.Zones.Effects, SelfDestructCountdownEffect

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, Build(), StripPartRefKeys(), RawSqlChange(), Perpetuum.AdminTool.NewRobot

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, Perpetuum.Zones.Effects, ToDictionary(), EffectInfo()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, HandleRequest(), using(), if(), Perpetuum.RequestHandlers

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, SystemInfo

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterGetMyProfile

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, AllianceGetDefaults(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, OnIsLoadingChanged(), catch(), foreach(), if()

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, ToString(), Perpetuum.Zones.Intrusion, SAPInfo()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, foreach(), HarvestLogHandler(), WriteHarvestLogToSql(), if()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldStealthEffectGeneratorDeployer()

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, Perpetuum.RequestHandlers, SignIn(), LoadAccount()

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionRepairQuery()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, SetMaxUserCount(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, GetStandingServerEntityToPlayerHierarchy(), SendStandingToDefaultCorps(), if()

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, IEventMessage, Perpetuum.Services.EventServices.EventMessages

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, Perpetuum.Services.EventServices.EventMessages, GameTimeMessage()

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapAttackersSpawnMessage()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, ProductionDescription(), foreach(), if()

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, Perpetuum.AdminTool.NewItem, NewItemLookups

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, NewRobotRepository(), ChassisBonusRow(), while()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, Perpetuum.AdminTool.Seasons, TodaysDailyObjectiveRow()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, Perpetuum.AdminTool.Templates, LoadAllAsync(), while()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, AddFlockRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, ZoneFixPBS, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets, Perpetuum.AdminTool.Economy

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, SetGroundTypeWithCircle(), if(), for()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming, HandleRequest()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, Perpetuum, CorporationConfiguration

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, ToAggressorAI(), HomingAI(), if()

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, HarvestingIndustrialTurretAI()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.50
Nodes (4): SessionID.cs, New(), Equals(), SessionID()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, TimeRange(), Equals(), if()

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): SentryTurretRetreatAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI, Enter()

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, Perpetuum.Zones.Finders, FindOrThrow()

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, AutoMarketGatherRow, Perpetuum.AdminTool.AutoMarket

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, if(), RepathToTarget(), HunterApproachAI()

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Perpetuum.EntityFramework, Fix(), RandomIDGenerator

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, RobotTemplateServices, Perpetuum.Bootstrapper

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, ExtensionPickItem(), Perpetuum.AdminTool.NewItem

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCreateTeleportColumn

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): ContentInvariantTests.cs, COUNT(), new(), EXISTS()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, OnEffectRemoved(), GetTargetsByPosition(), if()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, Perpetuum.Accounting, GetByAccountTransactionType(), GetProductInfos()

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, if(), Add(), QuadTree()

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, Clear(), if(), while()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, TryLoad(), catch(), Perpetuum.Tests.Integration.Infrastructure

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Equals(), GetHashCode(), Perpetuum.Comparers

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, Perpetuum.Common, AppendProperty()

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo(), Perpetuum.AdminTool.NewItem

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, foreach(), Perpetuum.AdminTool.Editing, Build()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, Perpetuum.AdminTool.Economy, EconomyMoneySupplyData

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, ICharacterTransactionLogger

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, if(), OnRemoveStatClick(), OnPickAttributeClick()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketStatisticsView()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.AutoMarket

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, UpdateStatus(), if(), catch()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, RebuildAmmoPicks(), foreach(), if()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, AggregateFieldPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, RiftsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, EquipmentSetMemberRow, Perpetuum.AdminTool.EquipmentSets

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, foreach(), if(), AppendPartStats()

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, MaterialPickItem(), Perpetuum.AdminTool.Seasons

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, AppSettings, Perpetuum.AdminTool.Settings

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, if(), foreach(), CustomDictionary()

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, AutoMarketOrderRow, Perpetuum.AdminTool.AutoMarket

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, OnPropertyChanged(), DynamicProperty(), ToString()

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow, Perpetuum.AdminTool.AutoMarket

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, if(), Select(), CorporationData()

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.50
Nodes (4): Transactional.cs, if(), InDoubt(), Enlist()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, Perpetuum.AdminTool.Common, PresencePickItem

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, CorporationDescription, Perpetuum.Groups.Corporations, ToDictionary()

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, action(), OnCompleted(), EnlistVolatile()

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow, Perpetuum.AdminTool.AutoMarket

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, AcceptVisitor(), Perpetuum.Zones.RemoteControl, if()

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, Perpetuum.AdminTool.Economy, OnParamValueChanged()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, Perpetuum.AdminTool.Views, EconomySinkEffectivenessView()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMoneySupplyView()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, if(), QueueSave(), OnPropertyChanged()

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, Perpetuum.AdminTool.EquipmentSets, SetMemberPickItem

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, Perpetuum.Zones.Finders, IPositionFinder

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, for(), RandomWalkableAroundPositionFinder(), if()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, ExpiringLosHolder(), Perpetuum.Units

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitMineralLayer(), VisitLayer(), VisitOreLayer()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, CoreRecharger, NullCoreRecharger, Perpetuum.Units

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, Perpetuum.Bootstrapper, EntityAggregateServices

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, UpdateUnitVisibility(), if(), OnUnitVisibilityUpdated()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, CreateMessageToClient(), using(), PerpetuumException()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, RobotTemplateUpdate(), if(), PerpetuumException()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Sparks

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, PerpetuumException(), ExtensionResetCharacter(), if()

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, PerpetuumException(), if(), GetRobotInfo()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, ToHumanTimeString(), Multiply(), if()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, IRobotTemplateRelation, Perpetuum.Items.Templates

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, Perpetuum.Items.Templates, IRobotTemplateServices

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, CollectProductionComponents(), ProductionComponentCollector(), Visit()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, SparkTeleportDevice, Perpetuum.Items

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, IRobotTemplateRelations, Perpetuum.Items.Templates

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, ModuleTemplate(), if(), Create()

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, RobotTemplate(), foreach(), if()

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), ExcavatorModule()

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, SupportModuleActivator(), Perpetuum.Zones.NpcSystem.AI, Update()

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, SensorDampenerModule(), AddProperty(), if()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, WriteLog(), if(), RetreatIndustrialDroneAI()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, if(), DynamicCalibrationProgram(), ToDictionary()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, RobotComponentTemplate(), if(), foreach()

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, OnAction(), Perpetuum.Modules, AcceptVisitor()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, Perpetuum.Modules.EffectModules, if(), SetupEffect()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, Perpetuum.Services.Seasons, ActivityEvent()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, SensorBoosterModule(), AddProperty(), OnApplyingEffect()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, Perpetuum.Services.Channels, GetChannelMemberRoleByCorporationRole(), CreateAndJoinChannel()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, if(), WriteLog(), EscortIndustrialDroneAI()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, catch(), if(), foreach()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, if(), RetreatCombatDroneAI(), WriteLog()

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfiguration

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks, GetHomePosition()

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.50
Nodes (4): IntRange.cs, ToString(), IntRange(), Equals()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, IVolunteerCEORepository, Perpetuum.Groups.Corporations

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, ItemShopEntry(), PerpetuumException(), if()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, AddProperty(), ConfirmRetreat(), if()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.50
Nodes (4): NewItemDialog.xaml.cs, PickCalibrationAttribute_Click(), if(), PickPrototypeAttribute_Click()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.50
Nodes (4): NewRobotDialog.xaml.cs, PickAttributeInventory_Click(), if(), PickAttributeLeg_Click()

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogEvent

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyWealthRow

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, TechTreeGroupPickItem(), Perpetuum.AdminTool.NewItem

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, Perpetuum.AdminTool.Economy, EconomySnapshotRow

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMarketHealthView()

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, EconomyVelocityRow, Perpetuum.AdminTool.Economy

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SetAmmo(), if(), SendAmmoUpdatePacketToPlayer()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, LabelMeta(), Perpetuum.AdminTool.AutoMarket

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, EconomySinkRow, Perpetuum.AdminTool.Economy

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, Perpetuum.AdminTool.Economy, EconomySinkData

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, EconomyNicFlowRow, Perpetuum.AdminTool.Economy

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyCorporationWealthRow

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, TrySetPrimaryLock(), if(), TargetMostHated()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, RawSqlChange(), BuildInsert(), if()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, Perpetuum.AdminTool.Entities, AggregateFieldInfo

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, RandomMission(), if(), CheckForBrokenLinks()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, Perpetuum.Services.MissionEngine.TransportAssignments, ToDictionary()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Perpetuum.Services.MissionEngine.MissionStructures, Generate(), MissionStructureNameGenerator

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, ISparkRepository, Perpetuum.Services.Sparks

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, PersistentArtifactGenerator(), if(), ArtifactSpawnRate()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.83
Nodes (4): IPathFindInfo.cs, IPathFindInfo.cs, Perpetuum.Services.PathFind, IPathFindInfo

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, IsOnline(), GetByAccount(), GetByCharacter()

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, Perpetuum.Zones.Blobs, IBlobableUnit

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, NpcStateAnnouncer(), if(), WriteNPCStateAnnouncerLog()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, WeatherEventMessage()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, GetGangMembersCached(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, EnvironmentalEffectHandler(), OnStateChange(), if()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, AbortMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveLog(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveToDb()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, foreach(), if(), for()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, if(), for(), MineralScanResultBuilder()

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, PassableMapBuilder(), foreach(), if()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, Perpetuum.Zones, StrongHoldZone()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem, Perpetuum.AdminTool.AutoMarket

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, catch(), if(), ReloadAsync()

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, CheckDeploymentAndThrow(), MobileStrongholdTeleport(), if()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, RandomWalkMineralNodeGenerator(), NullGenerator, Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, CharacterCreate(), PerpetuumException(), if()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, foreach(), ExtensionRemoveLevel(), if()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): ConnectionActivity.cs, while(), SilentFor(), if()

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, Update(), ProcessDecorator(), TimedProcess()

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, ReownDefaultStructure(), if(), BaseReown()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, catch(), Perpetuum.RequestHandlers, if()

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, HandleRequest(), Perpetuum.RequestHandlers, GetItemSummary

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers(), CalculateValue()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, WebberModule(), OnError(), if()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, Perpetuum.AdminTool.Economy, InsurancePriceRow

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, IndustrialTarget(), if(), OnIndustrialValueUpdated()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, PunchBagDeployer(), Perpetuum.Zones.PunchBags

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.50
Nodes (4): Logger.cs, Warning(), Info(), Log()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): Lock.cs, Equals(), if(), OnChanged()

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, AppendTo(), LockPacketBuilder(), VisitTerrainLock()

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, CalculateBarrier(), BarrierInfo(), TerraformableAltitude()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitUnitLock(), Perpetuum.Zones.Locking, VisitTerrainLock()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, Perpetuum.Zones, AddDynamicPresenceToPosition()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, SendPacketToGang(), if(), GetGangMembers()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, Visit(), if(), ContainerFinder()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, CalibrationDefault(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, if(), Perpetuum.Services.ExtensionService, foreach()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, if(), SeasonRepository(), SendMessageToAll()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, PointTypePickItem(), Perpetuum.AdminTool.NewItem

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, foreach(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationSetInfo, HandleRequest()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, PerpetuumException(), TechTreeUnlock(), if()

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, Perpetuum.Robots, RobotHead()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, SpawnAll(), StrongholdRiftManager(), SpawnRift()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, GetAll(), if(), SparkRepository()

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockInfo

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, GetPresenceOrThrow(), Perpetuum.Zones.NpcSystem.Presences

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, PresenceFactory(), Perpetuum.Zones.NpcSystem.Presences

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, foreach(), if(), CorePumpHandler()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, GuardIndustrialDroneAI(), if(), ToGatheringIndustrialDroneAI()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, EscortCombatDroneAI(), WriteLog(), if()

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, Perpetuum.Zones.PBS.ControlTower, PBSControlTower

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged, Perpetuum.Units

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, if(), Equals(), TechTreeNode()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, AddItemTradeInfo(), TradeItem(), Visit()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, WeatherInfo(), if(), ToString()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, if(), foreach(), return()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, OnIsLoadingChanged(), catch(), foreach()

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, RefreshAvailableMaterials(), if(), OnPropertyChanged()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketCoveredMaterialRow

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, foreach(), RefreshDerivedAsync(), if()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, TranslationStore(), if(), foreach()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, PveZone(), Perpetuum.Zones

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, foreach(), if(), PackageItemPickItem()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): Wallet.cs, SetBalance(), OnBalanceUpdating(), if()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, TryGetOptionalPropertiesForLooting(), Perpetuum.Units, WriteToStream()

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, IWallet, Perpetuum.Wallets

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, OnDebugLOS(), if(), IsInLineOfSight()

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, Perpetuum.Units, ReadOnlyOptionalProperty()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, Perpetuum.Zones.Artifacts.Scanners, if(), CreateArtifactScanner()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, RandomMissionItem, Perpetuum.Services.MissionEngine

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, Perpetuum.Zones, ZoneEnterInfo()

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): GZip.cs, Perpetuum, fixed(), Decompress()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, IHostStateService, Perpetuum.Host

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, if(), CellCoord(), Equals()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, MissionFilter(), foreach(), if()

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, StatRow(), Perpetuum.AdminTool.Entities

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, EntitiesSnapshot, Perpetuum.AdminTool.Entities

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, while(), for(), if()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, Perpetuum.AdminTool.Common, EntityPickItem

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Perpetuum.Zones.Movements, Start(), Update()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, Perpetuum.Collections, WeightedEntry()

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Perpetuum.Items, AddError(), Dispose()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, if(), CharacterSocial(), LoadFromDb()

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, if(), foreach(), ActiveAI()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerModule(), SensorJammerEventArgs(), if()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), ApplyEffectModifiers()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, if(), ItemPropertyModifier(), InterlockedAddWithOverflowCheck()

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, ILogEvent, Perpetuum.Log

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, if(), ForceGrowWall(), WallBuilderModule()

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, Perpetuum, if()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, HarvestingAmountModifierProperty(), AddEffectModifier(), if()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, Flush(), if(), OnFlushing()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): HunterRemoteControllerModule.cs, Perpetuum.Modules, CreateAndConfigureRcu(), SetupEffect()

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendWelcomeMessageExitTutorial(), Perpetuum.Services.Channels, SendNewPlayerTutorialMessage()

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Kernel, Perpetuum.Services.TechTree

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), using()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, if(), ZoneMissionInProgress(), switch()

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, foreach(), Build(), Perpetuum.Robots

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, RefreshCurrentDayTime(), SendDayTimeNotification(), GameTimeService()

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, MarketInfoService(), Perpetuum.Services.MarketEngine

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Sparks

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, DatabaseCollection, Perpetuum.Tests.Integration.Infrastructure

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, while(), Perpetuum.Players, Update()

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, Perpetuum.AdminTool.NewRobot, OnNameChanged()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ModuleProperty(), ApplyEffectModifiers(), if()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, Perpetuum.Modules.ModuleProperties, if(), CalculateValue()

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, foreach(), if(), RebuildAvailableFields()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, Perpetuum.Zones.Artifacts.Scanners, ArtifactScanResult

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, Perpetuum.Zones.LandMines, CreateDeployableItem(), CanDeploy()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, if(), ItemInfo(), Equals()

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, IBlobEmitter

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, while(), Perpetuum.Zones.Finders.PositionFinders, Find()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, GetLastOnline(), Perpetuum.Host

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, if(), ApplyEffectToTargets(), SetupEffect()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, IRandomStaticPresence, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, TrainingZone(), Perpetuum.Zones

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSGetNetwork, HandleRequest()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, PBSSetOnline, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, RobotLeg(), Perpetuum.Robots

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, RobotChassis(), Perpetuum.Robots

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, Perpetuum, if()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, CreateItem(), return(), ItemHelper()

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, SendStateToAll(), CreateStateMessageBuilder(), RelayStateService()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateICSCoin(), CreateUniversalCoin(), Coin()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, IEntityFactory, IEntityServices, Perpetuum.EntityFramework

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, if(), foreach(), ReprocessSessionMember()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView(), Perpetuum.AdminTool.Views

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, if(), catch(), OnPropertyChanged()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, NeutralBehavior()

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, IsPassed(), action(), ShiftedConsumerTimer()

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, GuardCombatDroneAI(), if(), ToAttackCombatDroneAI()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, if(), CreateNewSteamAccount(), SteamListAccounts()

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, ItemDeployer(), LogTransaction(), Deploy()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): FakeSessionManager.cs, IsOnline(), GetByAccount(), GetByCharacter()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, if(), foreach(), while()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, DateTimeRange(), if(), Equals()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, OnSpawned(), IsInRange()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, Perpetuum.RequestHandlers.Markets, using(), HandleRequest()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, IsPresenceInSpawningState(), GetSpawnPosition()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, ResetDynamicDespawnTimer(), RandomSpawningExpiringPresence(), InitStateMachine()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, if(), HybridRobotBuilder(), return()

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, PassiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceConfiguration

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, using()

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, ConvertFromString(), WriteEnvironmentToSql(), if()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, INotifyPresenceExpired, Perpetuum.Zones.NpcSystem.Presences

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, Perpetuum.Zones.Finders, IAreaFinder

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.50
Nodes (4): Chat.cs, GetChatLogger(), Chat(), _chatLoggerFactory()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, Perpetuum.Zones.Effects.ZoneEffects, GetHashCode(), if()

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, Perpetuum.Accounting, MtProduct

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, IMtProductRepository, Perpetuum.Accounting

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSCheckDeployment

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, Perpetuum.Accounting, IAccountWallet

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): Hostile.cs, if(), Hostile(), OnThreatUpdated()

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, NPCCheckCondition, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, TemplatePickItem, Perpetuum.AdminTool.Common

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, Create(), OnValidate(), RobotInventoryTemplate()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, foreach(), Build(), Perpetuum.Groups.Gangs

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, if(), ArgumentOutOfRangeException(), CorporationHandler()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, TryGetPropertyModifier(), GetPropertyModifier(), Perpetuum.Items

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesSearch

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, DirectMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, if(), Equals(), GenxyString()

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, GetOrAdd(), OnUpdated(), if()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, StationaryCombatAI(), FindHostiles(), if()

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, Perpetuum, GlobalConfiguration

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, Perpetuum.Tests.Infrastructure, PerpetuumStaticsCollection

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordPinnableMessage()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, ToAggressorAI(), StationaryIdleAI(), if()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, while(), PackageUsageRow(), PackageRepository()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, LoadPresencePicksAsync(), FlockRepository(), while()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexRow

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, GetAffectedTargetsRecursively(), ScorcherModule(), if()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, PvpZone(), Perpetuum.Zones

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, if(), CharacterSelect(), PerpetuumException()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, DoConstruct(), ConstructionModule(), CreateBeam()

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, GetMostHatedHostile()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, if(), Get(), CreateAccountFromRecord()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, IMaterialLayer, Perpetuum.Zones.Terrains.Materials

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, AddReactorInfo(), PBSReactor(), if()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, MobileWorldTeleport(), if(), CheckDeploymentAndThrow()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, IntervalLayerSaver(), if(), SaveLayer()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, RemoteChannelEventHandler(), Perpetuum.Zones.RemoteControl, Equals()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): SentryTurret.cs, if(), SentryTurret(), IsHostile()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, Visit(), UnitScanner(), AddScannedItem()

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, Perpetuum.Zones.Teleporting, if(), CreateDeployableItem()

### Community 2480 - "Entity (Community 2480)"
Cohesion: 1.00
Nodes (3): PathFinderNodeType.cs, Perpetuum.PathFinders, PathFinderNodeType.cs

### Community 2468 - "Entity (Community 2468)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, if(), CorporationDonate()

### Community 2473 - "Entity (Community 2473)"
Cohesion: 0.67
Nodes (3): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule(), AddProperty()

### Community 2471 - "Entity (Community 2471)"
Cohesion: 1.00
Nodes (3): Visibility.cs, Visibility.cs, Perpetuum.Zones

### Community 2470 - "Entity (Community 2470)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, ExtensionBuyForPoints(), if()

### Community 2469 - "Entity (Community 2469)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, if(), CycleTimeProperty()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, EnergyTransfererModule(), if()

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): HunterRemoteControllerModule.cs, HunterRemoteControllerModule(), AddProperty()

### Community 2474 - "Entity (Community 2474)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, Perpetuum.Groups.Corporations, CorporationDocumentType.cs

### Community 2477 - "Entity (Community 2477)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, ExtensionNames.cs, ExtensionNames.cs

### Community 2475 - "Entity (Community 2475)"
Cohesion: 0.67
Nodes (3): SupportRemoteControllerModule.cs, SupportRemoteControllerModule(), AddProperty()

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, AddProperty(), TacticalRemoteControllerModule()

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs

### Community 2478 - "Entity (Community 2478)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, Perpetuum.Modules, SlotFlags.cs

### Community 2479 - "Entity (Community 2479)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, EffectType.cs, EffectType.cs

### Community 2663 - "Entity (Community 2663)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, AltitudeLayer(), GetAltitudeAsDouble()

### Community 2666 - "Entity (Community 2666)"
Cohesion: 0.67
Nodes (3): Program.cs, Perpetuum.ServerService2, Program

### Community 2673 - "Entity (Community 2673)"
Cohesion: 0.67
Nodes (3): GZip.cs, using(), Compress()

### Community 2674 - "Entity (Community 2674)"
Cohesion: 1.00
Nodes (3): HostState.cs, Perpetuum.Host, HostState.cs

### Community 2667 - "File (Community 2667)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2659 - "Entity (Community 2659)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, TeleportConnectColumns(), ConnectColumns()

### Community 2660 - "Entity (Community 2660)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, CheckRoamingConditions(), if()

### Community 2671 - "Entity (Community 2671)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, GangInviteReply(), if()

### Community 2677 - "Entity (Community 2677)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, PresetCorporationRoles.cs, Perpetuum.Groups.Corporations

### Community 2675 - "Entity (Community 2675)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2662 - "Entity (Community 2662)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2665 - "Entity (Community 2665)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, using(), if()

### Community 2678 - "Entity (Community 2678)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations.Loggers, CorporationLogType.cs, CorporationLogType.cs

### Community 2661 - "Entity (Community 2661)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, if(), Get()

### Community 2670 - "Entity (Community 2670)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, ExtensionGive(), if()

### Community 2658 - "Entity (Community 2658)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, MovePlayer(), if()

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, Perpetuum, AccessLevel.cs

### Community 2680 - "Entity (Community 2680)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, if(), return()

### Community 2679 - "Entity (Community 2679)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, RequestHandlerFactory.cs, Perpetuum.Host.Requests

### Community 2669 - "Entity (Community 2669)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainCondition.cs, TerrainCondition.cs

### Community 2672 - "Entity (Community 2672)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, PackItem(), Visit()

### Community 2676 - "Entity (Community 2676)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, foreach(), if()

### Community 2668 - "Entity (Community 2668)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, Perpetuum.Zones.Terrains, TerrainControlFlags.cs

### Community 2622 - "Entity (Community 2622)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, CopyToPointer(), Perpetuum

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs

### Community 2617 - "Entity (Community 2617)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, ZonePositionFinder(), Perpetuum.Zones.Finders

### Community 2618 - "Entity (Community 2618)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs, IndustrialValueType.cs

### Community 2633 - "Entity (Community 2633)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2621 - "Entity (Community 2621)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, if(), RechargeCore()

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PresetChannelRoles.cs, PresetChannelRoles.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, RobotInfoPacketBuilder(), AppendRobotProperties()

### Community 2627 - "Entity (Community 2627)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, Perpetuum.Zones.CombatLogs, CombatEventHandler.cs

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, if(), RemoteControlledCreature()

### Community 2628 - "Entity (Community 2628)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, if(), foreach()

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, Perpetuum.Units, UnitDataType.cs

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEnergyState.cs, PBSEnergyState.cs

### Community 2626 - "Entity (Community 2626)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine.TransportAssignments, TransportAssignmentEvent.cs, TransportAssignmentEvent.cs

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, Perpetuum.Zones.Terrains.Materials, MaterialType.cs

### Community 2630 - "Entity (Community 2630)"
Cohesion: 1.00
Nodes (3): PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs, Perpetuum.Services.Channels

### Community 2623 - "Entity (Community 2623)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, PBSEventType.cs, Perpetuum.Zones.PBS

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): RelayState.cs, Perpetuum.Services.Relay, RelayState.cs

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): PlantType.cs, PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants

### Community 2653 - "Entity (Community 2653)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, TeleportGetChannelList(), if()

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneEnterType.cs, ZoneEnterType.cs

### Community 2637 - "Entity (Community 2637)"
Cohesion: 1.00
Nodes (3): ZoneExitType.cs, Perpetuum.Zones, ZoneExitType.cs

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): Perpetuum, EpForActivityType.cs, EpForActivityType.cs

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): Perpetuum, ErrorCodes.cs, ErrorCodes.cs

### Community 2641 - "Entity (Community 2641)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneCommand.cs, ZoneCommand.cs

### Community 2654 - "Entity (Community 2654)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, Perpetuum, AccessRoles.cs

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2650 - "Entity (Community 2650)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, LogReimbursement(), ReimburseItemRequestHandler()

### Community 2647 - "Entity (Community 2647)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository, while()

### Community 2656 - "Entity (Community 2656)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, if(), ItemErrorNotifier()

### Community 2651 - "Entity (Community 2651)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2646 - "Entity (Community 2646)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2643 - "Entity (Community 2643)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2639 - "Entity (Community 2639)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonActivityType.cs, SeasonActivityType.cs

### Community 2645 - "Entity (Community 2645)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Gangs, GangRole.cs, GangRole.cs

### Community 2657 - "Entity (Community 2657)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2638 - "Entity (Community 2638)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, GetAllInZone(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 2644 - "Entity (Community 2644)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, if(), GangUpdatePacketBuilder()

### Community 2649 - "Entity (Community 2649)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneType.cs, ZoneType.cs

### Community 2576 - "Entity (Community 2576)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, foreach(), if()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, foreach(), if()

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, Perpetuum.Services.Seasons, SeasonServiceLocator.cs

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): EngineeringRemoteControllerModule.cs, EngineeringRemoteControllerModule(), AddProperty()

### Community 2568 - "Entity (Community 2568)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, if(), return()

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, SelfDestructModule(), if()

### Community 2571 - "Entity (Community 2571)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules.Weapons, DamageType.cs, DamageType.cs

### Community 2575 - "Entity (Community 2575)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, MissionEnums.cs, Perpetuum.Services.MissionEngine

### Community 2572 - "Entity (Community 2572)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections

### Community 2562 - "Entity (Community 2562)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, PathMovement(), if()

### Community 2573 - "Entity (Community 2573)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2563 - "Entity (Community 2563)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs

### Community 2564 - "Entity (Community 2564)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, AccountTransactionType.cs, Perpetuum.Accounting

### Community 2560 - "Entity (Community 2560)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelMemberRole.cs, ChannelMemberRole.cs

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): StaleOnlineFlagCensusTests.cs, StaleOnlineFlagCensusTests(), StaleOnlineFlagCensus()

### Community 2566 - "Entity (Community 2566)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, if(), using()

### Community 2574 - "Entity (Community 2574)"
Cohesion: 1.00
Nodes (3): InsuranceType.cs, Perpetuum.Services.Insurance, InsuranceType.cs

### Community 2561 - "Entity (Community 2561)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, CharacterSocialExtensions.cs, CharacterSocialExtensions.cs

### Community 2454 - "Entity (Community 2454)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, Perpetuum.ExportedTypes, AggregateFormula.cs

### Community 2456 - "Entity (Community 2456)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, if(), MarketCreateBuyOrder()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountState.cs, AccountState.cs

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): MessageConstants.cs, MessageConstants.cs, Perpetuum

### Community 2451 - "Entity (Community 2451)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, RemoteChannel(), if()

### Community 2460 - "Entity (Community 2460)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewStatRow.cs, NewStatRow.cs

### Community 2464 - "Entity (Community 2464)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, if(), NormalizeDirection()

### Community 2455 - "Entity (Community 2455)"
Cohesion: 1.00
Nodes (3): Perpetuum.EntityFramework, EntityDbState.cs, EntityDbState.cs

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountExtensionPenaltyType.cs, AccountExtensionPenaltyType.cs

### Community 2459 - "Entity (Community 2459)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs

### Community 2452 - "Entity (Community 2452)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, ArtifactType.cs, ArtifactType.cs

### Community 2463 - "Entity (Community 2463)"
Cohesion: 1.00
Nodes (3): BeamType.cs, Perpetuum.ExportedTypes, BeamType.cs

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common.Loggers.Transaction, TransactionType.cs, TransactionType.cs

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, Perpetuum.Common, GenxyVersion.cs

### Community 2495 - "Entity (Community 2495)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, MarketAvailableItems(), if()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): ITerraformHandler.cs, ITerraformHandler.cs, Perpetuum.Zones.Terrains.Terraforming

### Community 2482 - "Entity (Community 2482)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, Perpetuum.ExportedTypes, CategoryFlags.cs

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2489 - "Entity (Community 2489)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, MissionPayOutLogEntry(), foreach()

### Community 2486 - "Entity (Community 2486)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs

### Community 2490 - "Entity (Community 2490)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, if(), MarketPriceCollector()

### Community 2484 - "Entity (Community 2484)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, ContainerAccess.cs, Perpetuum.Containers

### Community 2483 - "Entity (Community 2483)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, if(), foreach()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, if(), OnPropertyChanged()

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, Create(), CreateWithRandomEID()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs

### Community 2714 - "Entity (Community 2714)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, AccountUpdate(), if()

### Community 2718 - "Entity (Community 2718)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, Perpetuum.ExportedTypes, TechTreePointType.cs

### Community 2711 - "Entity (Community 2711)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, InvokeRefresh(), Issue039InsuranceTransactionTests()

### Community 2716 - "Entity (Community 2716)"
Cohesion: 1.00
Nodes (3): TierType.cs, TierType.cs, Perpetuum.ExportedTypes

### Community 2715 - "Entity (Community 2715)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, if(), CorporationRemoveMember()

### Community 2710 - "Entity (Community 2710)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2712 - "Entity (Community 2712)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, EnergyVampireModule(), if()

### Community 2717 - "Entity (Community 2717)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, FalloffProperty(), if()

### Community 2713 - "Entity (Community 2713)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, GetAllProducts(), MtProductHelper()

### Community 2708 - "Entity (Community 2708)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, if(), BaseSetDockingRights()

### Community 2709 - "Entity (Community 2709)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, CorporationLeave(), if()

### Community 2707 - "Entity (Community 2707)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, Perpetuum.ExportedTypes, AggregateField.cs

### Community 2706 - "Entity (Community 2706)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, MiningAmountModifierProperty(), AddEffectModifier()

### Community 2705 - "Entity (Community 2705)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, MiningProbeRangeProperty(), if()

### Community 2704 - "Entity (Community 2704)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, Perpetuum, foreach()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, if(), OnRemoveClick()

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers

### Community 2683 - "Entity (Community 2683)"
Cohesion: 1.00
Nodes (3): PlantScannerMode.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs

### Community 2701 - "Entity (Community 2701)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, if(), PlayerMovement()

### Community 2686 - "Entity (Community 2686)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, MarketCreateSellOrder(), if()

### Community 2696 - "Entity (Community 2696)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, TechTreeGroup.cs, Perpetuum.ExportedTypes

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, Perpetuum.Converters, ConverterExtensions.cs

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, Perpetuum.ExportedTypes, EffectCategory.cs

### Community 2692 - "Entity (Community 2692)"
Cohesion: 0.67
Nodes (3): LoggersModule.cs, if(), return()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, CharacterConstants.cs, Perpetuum.Accounting.Characters

### Community 2691 - "Entity (Community 2691)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AssaultRemoteControllerModule(), AddProperty()

### Community 2687 - "Entity (Community 2687)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2703 - "Entity (Community 2703)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs, CorporationBulletinEvent.cs

### Community 2690 - "Entity (Community 2690)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2693 - "Entity (Community 2693)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, if(), MarketItemsInRange()

### Community 2698 - "Entity (Community 2698)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, if(), OnPropertyChanged()

### Community 2700 - "Entity (Community 2700)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2695 - "Entity (Community 2695)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, EntityComparer(), if()

### Community 2702 - "Entity (Community 2702)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, Perpetuum.AdminTool.NewItem, ResearchCostRow.cs

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (3): TurretType.cs, TurretType.cs, Perpetuum.Zones.RemoteControl

### Community 2681 - "Entity (Community 2681)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationRole.cs, CorporationRole.cs

### Community 2441 - "Entity (Community 2441)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs, EnablerExtensionRow.cs

### Community 2439 - "Entity (Community 2439)"
Cohesion: 1.00
Nodes (3): Perpetuum.Collections.Spatial, GridDistricts.cs, GridDistricts.cs

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AttributeFlags.cs, AttributeFlags.cs

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, ZoneSaveLayer(), SaveZoneLayers()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewComponentRow.cs, NewComponentRow.cs

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, BuildDeleteLeaderboardReward(), RawSqlChange()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs

### Community 2437 - "Entity (Community 2437)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewRobot, NewBonusRow.cs, NewBonusRow.cs

### Community 2438 - "Entity (Community 2438)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs, DefinitionConfigRow.cs

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): SentryTurretRetreatAI.cs, SentryTurretRetreatAI(), if()

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, ClosestWalkablePositionFinder(), if()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, if(), HunterRetreatAI()

### Community 2542 - "Entity (Community 2542)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2536 - "Entity (Community 2536)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, SortChildren(), foreach()

### Community 2540 - "Entity (Community 2540)"
Cohesion: 1.00
Nodes (3): NpcState.cs, NpcState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2535 - "Entity (Community 2535)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs, TechTreePlacementRow.cs

### Community 2539 - "Entity (Community 2539)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, PBSResearchKitForgeEnablerNode, GetFacilityType()

### Community 2530 - "Entity (Community 2530)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, BasicPanelMode.cs, Perpetuum.AdminTool.NewItem

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine, ProductionEnums.cs, ProductionEnums.cs

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): BeamState.cs, Perpetuum.Zones.Beams, BeamState.cs

### Community 2532 - "Entity (Community 2532)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, if(), using()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, if(), foreach()

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitStateFlags.cs, UnitStateFlags.cs

### Community 2533 - "Entity (Community 2533)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, Perpetuum.Groups.Alliances, AllianceRole.cs

### Community 2534 - "Entity (Community 2534)"
Cohesion: 1.00
Nodes (3): EquipmentSetRow.cs, EquipmentSetRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2528 - "Entity (Community 2528)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, IntrusionEvents.cs, IntrusionEvents.cs

### Community 2538 - "Entity (Community 2538)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Settings, ApplyMode.cs, ApplyMode.cs

### Community 2541 - "Entity (Community 2541)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, if(), PBSProductionFacilityNodeHelper()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationProgramBase.cs

### Community 2614 - "Entity (Community 2614)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, LayerType.cs, LayerType.cs

### Community 2605 - "Entity (Community 2605)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, foreach(), if()

### Community 2603 - "Entity (Community 2603)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, Perpetuum.Zones.PBS, PBSLogType.cs

### Community 2604 - "Entity (Community 2604)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, if(), foreach()

### Community 2609 - "Entity (Community 2609)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, BlockingFlags.cs, BlockingFlags.cs

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, GetFacilityPoint(), OutpostReprocessor()

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, Perpetuum.Services.Channels, ChannelCommand.cs

### Community 2598 - "Entity (Community 2598)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, JoinChannel(), SetMemberRole()

### Community 2611 - "Entity (Community 2611)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs

### Community 2599 - "Entity (Community 2599)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2612 - "Entity (Community 2612)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects

### Community 2602 - "Entity (Community 2602)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2607 - "Entity (Community 2607)"
Cohesion: 1.00
Nodes (3): GroundType.cs, Perpetuum.Zones.Terrains, GroundType.cs

### Community 2601 - "Entity (Community 2601)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, NonPersistentArtifactGenerator(), if()

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, MaterialProbeType.cs, Perpetuum.Zones.Scanning

### Community 2608 - "Entity (Community 2608)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, if(), AggressorAI()

### Community 2597 - "Entity (Community 2597)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, Position(), if()

### Community 2600 - "Entity (Community 2600)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, if(), EnergyNeutralizerModule()

### Community 2498 - "Entity (Community 2498)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, MarketRemoveItems(), if()

### Community 2509 - "Entity (Community 2509)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, ChannelNotify.cs, Perpetuum.Services.Channels

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): Perpetuum.GenXY, GenxyToken.cs, GenxyToken.cs

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2510 - "Entity (Community 2510)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, foreach(), if()

### Community 2503 - "Entity (Community 2503)"
Cohesion: 1.00
Nodes (3): Perpetuum, Stubs.cs, Stubs.cs

### Community 2508 - "Entity (Community 2508)"
Cohesion: 1.00
Nodes (3): Faction.cs, Perpetuum.Zones.NpcSystem, Faction.cs

### Community 2504 - "Entity (Community 2504)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockState.cs, LockState.cs

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 2506 - "Entity (Community 2506)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, Perpetuum.Zones.Locking.Locks, TerraformDirection.cs

### Community 2501 - "Entity (Community 2501)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Trading, TradeState.cs, TradeState.cs

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, Perpetuum.Units, CombatLogType.cs

### Community 2502 - "Entity (Community 2502)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs, NewEntityViewModel.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, if(), foreach()

### Community 2497 - "Entity (Community 2497)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2549 - "Entity (Community 2549)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, OnPropertyChanged(), if()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, if(), PortalSpawner()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices, EventType.cs, EventType.cs

### Community 2552 - "Entity (Community 2552)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, OnRemoveClick(), if()

### Community 2546 - "Entity (Community 2546)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, CoreAcceptHandler.cs, CoreAcceptHandler.cs

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, SapState.cs, SapState.cs

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, Perpetuum.Zones.NpcSystem, NpcTemplateType.cs

### Community 2553 - "Entity (Community 2553)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Looting, LootContainerType.cs, LootContainerType.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, PreMadeMailNames.cs, Perpetuum.Services.Mail

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, NameOf(), Perpetuum.AdminTool.Translations

### Community 2543 - "Entity (Community 2543)"
Cohesion: 1.00
Nodes (3): PinSlot.cs, Perpetuum.Services.EventServices.EventMessages, PinSlot.cs

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcSpecialType.cs, NpcSpecialType.cs

### Community 2556 - "Entity (Community 2556)"
Cohesion: 1.00
Nodes (3): MailType.cs, MailType.cs, Perpetuum.Services.Mail

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailFolder.cs, MailFolder.cs

### Community 2595 - "Entity (Community 2595)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2582 - "Entity (Community 2582)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, Perpetuum.Robots, RobotComponentType.cs

### Community 2583 - "Entity (Community 2583)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, ObservableExtensions.cs, Perpetuum.Reactive

### Community 2590 - "Entity (Community 2590)"
Cohesion: 1.00
Nodes (3): IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 2593 - "Entity (Community 2593)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, AddProperty(), DreadnoughtModule()

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Keywords.cs, Perpetuum

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, Perpetuum.ExportedTypes, DefinitionNames.cs

### Community 2588 - "Entity (Community 2588)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs

### Community 2578 - "Entity (Community 2578)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, SetStanding(), if()

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, SparkUnlock(), if()

### Community 2589 - "Entity (Community 2589)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Log

### Community 2580 - "Entity (Community 2580)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, if(), PropertyModifierCollection()

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs

### Community 2585 - "Entity (Community 2585)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, ModulePropertyModifiersReader(), foreach()

### Community 2577 - "Entity (Community 2577)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, TechTreePointsHandler(), if()

### Community 2591 - "Entity (Community 2591)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs, ReinforcementType.cs

### Community 2512 - "Entity (Community 2512)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonScoringMode.cs, SeasonScoringMode.cs

### Community 2511 - "Entity (Community 2511)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelType.cs, ChannelType.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, using(), SendMessage()

### Community 2516 - "Entity (Community 2516)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, UnitUpdateTypes.cs, Perpetuum.Units

### Community 2525 - "Entity (Community 2525)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, StabilityBonusType.cs, StabilityBonusType.cs

### Community 2521 - "Entity (Community 2521)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, ArtifactLootGenerator(), if()

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, ServerMessageType.cs, Perpetuum.Services.Relay

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, Perpetuum.Units, UpdatePacketControl.cs

### Community 2519 - "Entity (Community 2519)"
Cohesion: 1.00
Nodes (3): Relic.cs, Perpetuum.Services.Relics.Relics, Relic.cs

### Community 2524 - "Entity (Community 2524)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageRecipient.cs, ServerMessageRecipient.cs

### Community 2518 - "Entity (Community 2518)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, MarketCancelItem(), if()

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories

### Community 2514 - "Entity (Community 2514)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2728 - "Entity (Community 2728)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2731 - "Entity (Community 2731)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2720 - "Entity (Community 2720)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2725 - "Entity (Community 2725)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2719 - "Entity (Community 2719)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2722 - "Entity (Community 2722)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2727 - "Entity (Community 2727)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2724 - "Entity (Community 2724)"
Cohesion: 1.00
Nodes (2): Perpetuum.Services.TechTree, LogType.cs

### Community 2730 - "Entity (Community 2730)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2733 - "Entity (Community 2733)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2723 - "Entity (Community 2723)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2734 - "Entity (Community 2734)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2735 - "Entity (Community 2735)"
Cohesion: 1.00
Nodes (2): StreamExtensions.cs, if()

### Community 2726 - "Entity (Community 2726)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2729 - "Entity (Community 2729)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2732 - "Entity (Community 2732)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2721 - "Entity (Community 2721)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

