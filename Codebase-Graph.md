# Graph Report - src  (2026-09-06)

## Summary
- 20926 nodes · 35331 edges · 2761 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `IWeatherService` - 3 edges
2. `SetItemName` - 3 edges
3. `UnpackItems` - 3 edges
4. `LootItemRepository` - 3 edges
5. `UnstackAmount` - 3 edges
6. `ILootItemRepository` - 3 edges
7. `SeasonRepository` - 3 edges
8. `EquipModule` - 3 edges
9. `RelocateItems` - 3 edges
10. `ListContainer` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, SaveLayers(), RenameCorp(), ZoneUnlockLayers(), ZoneUpdateSlope(), JumpTo(), IsDevModeEnabled(), GetLockedTileProperties() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, IsHostileFor(), IsHostile(), InitUnitProperties(), CreateUnitWithRandomEID(), CoreProperty(), Create() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, WriteAllTargetsToSql(), while(), TryAdvanceTargetGroup(), ToString(), SpawnRewardItems(), SetIssuerCorporationAndAllianceByLocation(), SetRewardDivider() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, SendItemErrorMessage(), SendErrorMessage(), return(), RemoveFromCache(), ReloadContainerOnZoneAsync(), ReferenceEquals(), Perpetuum.Accounting.Characters (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, FullArmorRepair(), EnlistTransaction(), CalculateTokensDrop(), ApplyTeleportSicknessEffect(), AcceptVisitor(), IsDetected(), HandlePlayerDeadAsync() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, ResolveGenericLocation(), ResearchRandomTarget(), RandomPointMissionTarget(), Perpetuum.Services.MissionEngine.MissionTargets, MissionStructureTarget(), LootRandomTarget() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, if(), HasRole(), HasAllRoles(), GetHangar(), GetEidByName(), GetBoardMembersCount() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, Increase(), HasAccess(), if(), Create(), CleanUpLooters() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, SummonNpcEggZoneTarget(), SubmitItemZoneTarget(), SummonEggEventInfo(), ScanUnitZoneTarget(), ScanUnitEventInfo(), ScanMaterialZoneTarget() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, ReadIntArray(), ReadFloatBytes(), ReadInt(), ReadArea(), Read(), Position() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, LogTransaction(), LogEpForActivity(), if(), GetTransactionHistory(), GetWallet(), GetLockedEpByCharacters() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, HandlePing(), HandleModuleUseByCategoryFlags(), HandleLockUnit(), HandleLockTerrain(), HandleGetMyRobotInfo(), HandleGetModuleInfo(), HandleGetLootList() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, PopNpcMissionTarget(), MassproduceRandomTarget(), Perpetuum.Services.MissionEngine.MissionTargets, KillDefinitionMissionTarget(), ItemSupplyRandomTarget(), HarvestPlantRandomTarget() (+37 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.05
Nodes (44): Outpost.cs, GetIntrusionCorporationLog(), GetInfoDictionary(), GetIntrusionStabilityPublicLog(), GetIntrusionStabilityLog(), ToDictionary(), SetSiteMessage(), OnUpdate() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, CalculateCPRGForgeTimeSeconds(), GetAdditiveComponent(), foreach(), return(), ProcessInfo(), RealMaxSlotsPerCharacter() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, RemoveFacility(), RefineQuery(), using(), Update(), Reprocess(), RemovePBSDockingBase(), Perpetuum.Services.ProductionEngine (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, TryMovePlayerOutOfRadius(), SendPBSDockingBaseCreatedToProduction(), SendPBSDockingBaseDeleteToProduction(), SendBaseDestroyed(), GetPBSLog(), GetPBSObjectDefinitionFromCapsule(), GetUpdateDictionary() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, SearchForPossibleSpots(), SelectRandomMissionStructure(), TryGetResearchableItemFromResearchTarget(), SearchForMinimalAmountOfSpots(), Scale(), ResolveLocation(), RandomMissionTarget() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, catch(), AddInvite(), AddLeaveEntry(), GetCorporationRoleHistory(), GetAllRoles(), GetCorporationNameByMember() (+36 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, ToVulnerable(), StartAsyncLog(), ToNormal(), ToReinforce(), AddToDictionary(), ActiveReinforceState() (+35 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, WriteSuccessInfo(), WriteMissionTargetToSql(), GetRewardFee(), ForceComplete(), Factory(), AdvanceTarget_Prototype(), AdvanceTarget_MineralHarvested() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, GetRewardByType(), GetRequiredStandings(), GetRequiredMissions(), GetMissionCategoryByType(), GetMaximumPeriod(), GetLocationById(), GetLocation() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_scan_unit(), Visit_MissionTarget_submit_item(), Visit_MissionTarget_spawn_item(), Visit_MissionTarget_RND_use_switch(), Visit_MissionTarget_RND_submit_item(), Visit_MissionTarget_RND_use_itemsupply(), Visit_MissionTarget_RND_scan_mineral() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, GetWeekStart(), InsertStatsForPeriod(), InsertVendorBuyOrder(), GetMaxBuyOrderCount(), GetMarketFeeRate(), GetMarketTaxRate(), FulfillBuyOrderInstantly() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, TrashMe(), Perpetuum.Zones.PBS.DockingBases, OnUpdate(), OnUpdateToDb(), PBSDockingBase(), ToDictionary() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.05
Nodes (37): Position.cs, IsInRangeOf3D(), GetWorldPosition(), IsEqual2D(), GetAngle(), CompareTo(), Clamp(), AddToZ() (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, ActiveState(), ActiveModule, SendModuleStateToPlayer(), ResetTimer(), return(), using() (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, CleanUpAllTargets(), AddStaticInfoDictionary(), ChooseNpcRace(), SpawnTargets(), SendZoneAdvanceGroupOrder(), SetSuccessToMissionLog(), SnapPopNpcTargetsToPreviousStructures() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): Robot.cs, VisitRobotComponents(), VisitRobotInventory(), Robot(), UpdateVisibilityOf(), ToDictionary(), OnEnterZone(), OnDeleteFromDb() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, if(), HandleRequest(), HandleRsaPacket(), OnDataReceived(), OnCharacterDeselected(), ISession (+26 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, RemoveAllConnections(), Perpetuum.Zones.PBS.Connections, ReadConnectionsFromSql(), CheckNewConnection(), AttachConnection(), BreakConnection() (+25 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, GetName(), GetOrdinal(), GetInt64(), Read(), Perpetuum.Tests.Fakes.Data, IsDBNull() (+25 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, while(), UpdatePositionById(), UpdatePositionByStructureEid(), CopyMySecondaryDefinitionToTarget(), AddParametersToArchive(), CopyMyPrimaryDefinitionToTarget(), AcceptVisitor() (+24 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, OnSessionAdded(), NotifyOnlinePlayersSeasonStarted(), OnCharacterLogin(), RedeliverLeaderboardRewards(), ProcessSeasonEnd(), RecordActivity() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreateNewFlagsMap(), CreateMineralsToNormalizedBitmap(), CreateMineralBitmaps(), CreateMissionTargetsMap(), CreateSlopeBitmap(), CreateNPCMap(), CreatePlayersMap() (+24 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, OnTileChanged(), OnPropertyChanged(), OnRemovedFromZone(), OnEnterZone(), switch(), Perpetuum.Zones.NpcSystem, OnUnitTileChanged() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, IsVisible(), IsOnGammaZone(), IsInRangeOf3D(), IsInDockingRange(), GetDockingBaseDetails(), GetCharacters() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): Mill.cs, GetMaterialExtensionBonus(), GetLinesList(), GetAdditiveComponentForTime(), GetFacilityInfo(), using(), TryNextRound(), catch() (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, AddLeaderboardReward(), AddPoints(), AddObjective(), DeactivateSeason(), CreateSeason(), CloneSeasonForNextIteration(), GetCurrentPoints() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, AcceptVisitor(), IsHostileFor(), IncrementUsage(), IsExcluded(), if(), RandomRiftPortal() (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, Factory(), ExtractCalibrationProgram(), DeleteAllByFacilityEid(), DeleteById(), IsDeletable(), IsAtZero(), GetTimePoints() (+23 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, AppendPoint(), AppendBool(), AppendDouble(), AppendObject(), ReadPosition(), ReadLong(), ReadInt() (+22 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): Outpost.cs, ProductionStabilityGain(), Outpost(), ProcessStabilityChange(), InsertProductionLog(), InsertIntrusionEffectLog(), InsertIntrusionLog(), InitStabilityListener() (+22 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, ToString(), SendFacilityInfo(), SetConnected(), ReturnReservedItems(), RealMaxSlotsPerCharacter(), RemoveStorage(), ProductionFacility() (+21 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, Enter(), DisableFacility(), EnergyStateFactory(), if(), GetFacilityLevelBase(), GetFacilityType() (+21 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, Insert(), GetOrdersToCleanup(), IMarketOrderRepository, if(), UpdatePrice(), UpdateQuantity() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, FetchItemMissionTarget(), FindArtifactMissionTarget(), HarvestPlantMissionTarget(), SummonNpcEggMissionTarget(), ScanUnitMissionTarget(), SubmitItemMissionTarget() (+20 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, TryDeliverPossibleTransportAssignments(), WHERE(), Get(), ContainerDestroyed(), DockingBaseKilled(), DeliverTransportAssignmentAsync(), ManualDeliverTransportAssignment() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, CancelLock(), AddLock(), if(), GetPrimaryLock(), GetLockByUnit(), GetSecondaryLocks() (+20 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, CanSetVoteTopic(), AddRecruitedMember(), CanDeleteVote(), GetInfoDictionaryForMember(), foreach(), Get(), DeleteVote() (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, not(), MissionTargetAdvanced(), MissionTargetAdvancedSingle(), MissionTargetAdvancedAsync(), MissionTargetAdvanceByType(), if() (+19 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, LogoutRequest(), LogGenxyException(), if(), HandleMoveForward(), Disconnect(), CancelLogout(), BeamsMonitor() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, IPBSAcceptsCore, if(), ICoreAcceptHandler, IPBSUsesCore, IPBSObject, IPBSReinforceHandler (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, return(), SendUpdateToAllPossibleMembers(), ProximityDeviceBase(), GetAllPossibleMembersToInfom(), AcceptVisitor(), CheckDeploymentAndThrow(), GetProximityBoard() (+19 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, StartPrototype(), return(), ReturnReservedItems(), RemoveStorage(), GetFacilityInfo(), GetAdditiveComponentForMaterial() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): Container.cs, RemoveItemFromTree(), RemoveChild(), RemoveItemByDefinition(), RebuildTree(), PerpetuumException(), OnDeleteFromDb(), Perpetuum.Containers (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): Zone.cs, GetUnit(), Enter(), GetPlayer(), GetSessionByCharacter(), OnConnectionAccepted(), LoadUnits(), OnCharacterDeselected() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, CreateBulletinDescriptionFromRecord(), CountEntries(), BulletinExists(), BulletinHandler, select(), PerpetuumException() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, GetSingleDocumentFromSql(), GetRegistered(), GetRegisteredCharactersFromDocument(), DeleteViewerByDocumentId(), CheckRegisteredAccess(), CorporationDocumentViewer (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertDecimalArray(), ConvertDecimal(), ConvertDateTime(), GenxyConverter(), Deserialize(), HasValue(), ConvertStringArray() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, GetPublicChannels(), GetChannelNameByDiscordId(), GetChannelsByMember(), Talk(), SetTopic(), SetPassword(), DiscordPayload (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): Character.cs, RemoveAccountIdFromCache(), PerpetuumException(), LogTransaction(), GetPlayerRobotFromZone(), GetExtensionBonusWithPrerequiredExtensions(), GetExtensionsBonusSummary(), GetExtensions() (+18 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, OnStartTimeTextChanged(), OnRecurrenceGapDaysChanged(), OnStartTimeChanged(), OnEndTimeTextChanged(), OnCurrentStepChanged(), OnEndTimeChanged(), RemoveLeaderboardRow() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, AnnouceRespawn(), AnnounceDisappearance(), Perpetuum.Zones.NpcSystem, OnSafeDespawn(), OnDeath(), OnRespawn() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, if(), GetCalibrationProgramFromPool(), GetDefinitionFromMissionItemsPool(), CopyZoneInfo(), SetTargetPosition_RandomTarget(), SetPrimaryDefinitionFromItemPools(), SetDefinitionAsPlantMineralFromPool() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, cast(), CalculateDurationSeconds(), Factory(), CreateProductionInProgressFromRecord(), SendProductionEventToCorporationMembersOnCommitted(), SendProductionEventToCorporationMembers(), return() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (25): SAP.cs, SAP(), RemovePlayerInfo(), SendSapInfoPacketToPlayers(), ToStabilityAffectingEvent(), Perpetuum.Zones.Intrusion, IsHostileFor(), OnUpdate() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): Entity.cs, OnCommitedTransaction(), GetOrLoadParentEntity(), IsCategory(), LoadParentEntity(), EnlistTransaction(), AddChild(), AddManyChild() (+17 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, ThrowIfType_rejects_the_named_type_and_passes_anything_else(), ThrowIfNull_throws_on_null_and_returns_the_value_otherwise(), ThrowIfNullOrEmpty_rejects_null_and_empty(), ThrowIfTrue_and_ThrowIfFalse_are_mirror_images(), Perpetuum.Tests.Unit, GuardTests (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, ResetMissionInProgressCollector(), PerpetuumException(), RemoveMissionInProgress(), Perpetuum.Services.MissionEngine.AdministratorObjects, GetMissionCountData(), FindMissionInProgressByMissionId(), for() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, GetInfoDictionary(), CorrectZone(), FullMapScan(), Factory(), ResetState(), PlantHandler() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, UpdateIndustrialTarget(), ToRetreatIndustrialDroneAI(), Update(), SetPrimaryUpdateDelay(), IsLockValidTarget(), foreach() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, OnInsertToDb(), OnDead(), OnConnectionDeleted(), OnEnterZone(), OnConnectionCreated(), GetDebugInfo() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, LoadAsync(), ExportAsync(), Deactivate(), CanExport(), AddTier(), OnSelectedTabIndexChanged(), OnIsExportingChanged() (+16 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, SubmitItemToKiosk(), Perpetuum.Services.MissionEngine, ResetMissionHandler(), SignalParticipationByLocking(), TryGetLinkedTargetOrderForContainer(), Update(), while() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, DealDamageToPosition(), AddProperty(), CheckAccuracy(), AcceptVisitor(), WeaponModule(), GetDamageBuilder() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, LeaveAllChannels(), KickOrBan(), JoinChannel(), LeaveChannel(), GetPublicChannels(), GetChannelByName() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, FillModuleActivators(), Enter(), FindNewAttackPositionAsync(), FindNewAttackPosition(), WriteLog(), return(), IsLockValidTarget() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, UpdateRelatedProperties(), Update(), ToDictionary(), UpdateAllProperties(), IsUsedSlot(), Initialize(), GetPropertyModifier() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, CreateVoteDescriptionFromRecord(), cast(), CastVote(), Vote(), UpdateTopic(), ToDictionary() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, if(), foreach(), for(), GenerateMissionSpots(), AccuracyInfo, CleanUpOneSpot() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, IsInRange(), if(), GetAllMembers(), IsDeadAndExiting(), OnSpawned(), OnEnter() (+15 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, Dispose(), foreach(), GetHashCode(), if(), AreaUpdateInfo(), AddUpdateInfo() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, SetValue(), Update(), InitValus(), HasValue(), if(), GetValue() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): Player.cs, Reload(), foreach(), OnCombatEvent(), if(), AddInCombatWith(), ResurrectAndLoseCargo(), SetCombatState() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, GetAllDefaultMarketsEids(), catch(), foreach(), Perpetuum.Services.MarketEngine, InsertAveragePrice(), Init() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, CancelProduction(), CalculateNominalResearchTimeSeconds(), GetCharacterNominalResearchTimeSecondsWithLevelDifference(), GetAdditiveComponent(), GetAdditiveComponentForTimeWithLevelDifference(), GetAdditiveComponentForTime(), GetSlotExtensionBonus() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, TryCollectCoreConsumption(), catch(), CollectCoreConsumption(), ApplyEffect(), CreateActiveEnergyState(), OnUpdateToDb(), OnOnlineStatusChanged() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, GetHangarStorage(), GetCorporation(), Create(), CorporateHangar, TryFindContainerRoot(), ToDictionary(), using() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, InitState(), GetLock(), InitAmmo(), Initialize(), UpdateRelatedProperties(), UpdateAllProperties(), OnUpdateProperty() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, RemoveFacilityFromCache(), PerpetuumException(), ProcessProductionsAsync(), ProductionProcessor(), IsProducible(), InitLoadFacilities(), if() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, GetInsuranceEndDates(), GetCorporationInsurances(), GetConditions(), GetInsurance(), IsItemInsuredByCharacter(), InsuranceInfoRecordToDictionary(), GetInsuranceState() (+14 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, DamageToPlant(), CountPlantsInArea(), BuildLayerUpdatePacket(), areaAction(), while(), UpdateAreaFromPacket(), updater() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, CommitAsync(), AutoMarketRepository(), AddStubChange(), ApplyPendingTranslationKeys(), ClearChanges(), EquipmentSetRepository(), foreach() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, IsPlayer(), GetTransmitRadius(), IsCoreFull(), IsPlaceableOutsideOfDockingbaseRange(), GetBlockingRadiusOrDefault(), AddDirectThreat(), AddEffectsDebugInfo() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, AddNewMissionInProgress(), AddMissionInProgress(), if(), GetOrCreateMissionInProgressCollector(), GetOrAddBonusCollector(), HasCharacterRunningMissions(), UpdateExpiredMissions() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, AddExtensionPointsSpent(), CalculateCurrentEp(), FreeLockedEp(), ExtensionSubscriptionStart(), PackageGenerateAll(), InsertPenaltyPoint() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, return(), foreach(), Perpetuum.AdminTool.Export, if(), AddEquipmentSetMembersAsync(), AddActivityRatesAsync() (+13 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, Perpetuum.Zones.PBS, IEnergyState, IEnergyStateFactory, Init(), ICoreUseHandler, ActiveRawCoreState(), ActiveCoreUserNodeState() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, CalculateReward(), GetRewardMultiplierByLevel(), Perpetuum.Services.MissionEngine.MissionTargets, Init(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget(), Visit_MissionTarget_RND_find_artifact() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, OnSave(), IsNodeOrphaned(), ModifyConstructionLevel(), lock(), Perpetuum.Zones.PBS, OnUpdate(), _pbsUnit_Dead() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, foreach(), CollectConfigMissionByLocation(), for(), CollectRandomMissionsByLocation(), MissionDataCache(), InitMissionConstants(), InitPossibleMinerals() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): Item.cs, UpdateRelatedProperties(), StackToOrThrow(), UnstackAll(), ToDictionary(), BuildPropertiesDictionary(), AcceptVisitor(), AddProperty() (+13 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, FillModuleActivators(), Enter(), UpdateHostile(), WriteLog(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, IsValidAttackPosition(), ReturnToHomePosition() (+12 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, UnsubscribeLockEvents(), SubscribeLockEvents(), ResetLocks(), IsInLockingRange(), Perpetuum.Robots, IsLocked() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, PlaceRandomPoint(), MissionHelper, Perpetuum.Services.MissionEngine, MissionAdvanceDockInTarget(), UpdateMissionStructure(), using(), InsertDynamicArtifacts() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, PerpetuumException(), PayCollateralToPrincipal(), PayOutReward(), Perpetuum.Services.MissionEngine.TransportAssignments, ToDictionary(), SendCommandWithTransportAssignmentsAndContainer(), TakeCollateral() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): Channel.cs, SetPassword(), SetAdmin(), SetId(), SetMember(), SendMessageToAll(), SendAddMemberToAll(), SendMemberOnlineStateToAll() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, ToDictionary(), TryCollectCoreConsumption(), OnDead(), HandlePBSEvent(), ModifyConstructionLevel(), LockHostile(), SendNodeUpdate() (+12 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, SetMember(), IsMember(), RemoveMember(), Perpetuum.Groups.Gangs, ToString(), HasRole() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, Perpetuum.RequestHandlers.Zone.Containers, GetPlayer(), HandleRequest(), OnCompleted(), CheckActiveModules(), CheckCombatState() (+11 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, SteamEncryptedAppTicket_GetUserVariableData(), SteamEncryptedAppTicket_BUserOwnsAppInTicket(), SteamEncryptedAppTicket_GetTicketAppID(), SteamEncryptedAppTicket_GetTicketIssueTime(), SteamEncryptedAppTicket_GetTicketSteamID(), if() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, IsCloserThan(), GetNewPlantRule(), GetPlantInfo(), GrowPlantOnTile(), GetPlantTypeCountFromRange(), Perpetuum.Zones.Terrains, ProcessAll() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, OnOnlineStatusChanged(), OnConnectionCreated(), OnConnectionDeleted(), OnEnterZone(), OnDead(), AcceptVisitor(), TryCollectCoreConsumption() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, Perpetuum, lock(), MessageInfo, MessageSender(), SendToOnlineCharacters(), SendToClient() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, while(), UpnpNatDevice(), UnregisterMapping(), switch(), Touch(), ToString() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, RemoveItemsByCategoryFlags(), MarketHelper(), RemoveAll(), Perpetuum.Services.MarketEngine, CashIn(), Init() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, UnpackMany(), using(), Unpack(), Repair(), Pack(), PackMany() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, BandwidthHandler(), AddDebugInfoToDictionary(), ProcessNewChannels(), Perpetuum.Zones.RemoteControl, OnRemoteChannelDeactivated(), if() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, CheckRangeToOtherBases(), if(), foreach(), HandleDockingBaseDead(), GetCapsuleDefinitionByPBSObjectDefinition(), DropLootToZoneFromBaseItems(), CheckZoneForDeployment() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.11
Nodes (19): Mission.cs, AcceptVisitor(), CheckConsistency(), CheckPeriodicMissions(), GenerateMyDictionary(), CollectMyTargets(), foreach(), Filter() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, SendPacketToLooters(), SendLootListToLooters(), PinCodePacketBuilder(), PutLoots(), lock() (+11 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, CalculateEp(), AddProperty(), AcceptVisitor(), OnAction(), if(), HarvesterModule() (+11 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.11
Nodes (18): NewRobotDialog.xaml.cs, PickPrototypeCategory_Click(), PickCategoryLeg_Click(), PickCategoryMain_Click(), PickPrototypeAttribute_Click(), PickCategoryHead_Click(), PickCalibrationCategory_Click(), PickCalibrationAttribute_Click() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, OnPresenceExpired(), InterzoneGroup(), IsSpawned(), Init(), if(), foreach() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), UpdateState(), HandleMessage(), foreach(), GetOutpostName(), GetStateMessage() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, WriteAllLines(), ReadAllText(), ToString(), WriteAllBytes(), ReadAllBytes(), if() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.11
Nodes (18): Npc.cs, GetDebugInfo(), AcceptVisitor(), foreach(), for(), UpdateUnitVisibility(), UpdateVisibility(), using() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, DespawnStrategy(), ApplyDespawnEffect(), Create(), Cancel(), CancellableDespawnHelper(), Update() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, ToAggressorAI(), ToGatheringIndustrialDroneAI(), ToHomeAI(), ToEscortIndustrialDroneAI(), foreach(), BaseAI() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, Factory(), extraInfoBuilder(), Perpetuum, FromRequest(), ToCharacter(), ToAccount(), ToAll() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, UnHealPlant(), SetPlant(), SetGroundType(), return(), Check(), Perpetuum.Zones.Terrains.Materials.Plants (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, SendRemovalMessage(), Perpetuum.Services.Strongholds, SendEntryMessage(), SendMessage(), if(), ApplyDespawn() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, InitializeAsync(), BuildSummary(), Cancel(), CanSave(), OnCloneLegChanged(), Perpetuum.AdminTool.ViewModels, SaveAsync() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, AddDirectPresenceToPosition(), SpawnNpcOnSuccess(), OnTargetComplete(), SendReportToMissionEngine(), Perpetuum.Services.MissionEngine.MissionTargets, Log(), IsInSameGang() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, LoadMineralNodes(), HasMineral(), GetNodesWithinRange(), IsNPCSpawningOre(), Update(), GetNearestNode(), CreateNode() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, GetByDefinition(), GetAll(), Get(), Update(), ILootItemRepository (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, GetBonusTimeMultiplier(), AdvanceBonus(), FromRecrod(), DecreaseBonus(), Timeout(), SaveToDb() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, AddParticipants(), AddParticipant(), Perpetuum.Services.EventServices.EventMessages, GetWinnerCorporation(), IsSystemGenerated(), if() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, Perpetuum.AdminTool.Export, while(), VarName(), foreach(), AddTechTreeAsync(), ExportAsync() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, unchecked(), while(), ToFixedFloat(), SplitIntoChunks(), ToByte(), ToBool(), RotateLeft() (+10 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, Perpetuum, MeansImplicitUseAttribute(), LocalizationRequiredAttribute(), PathReferenceAttribute(), NotifyPropertyChangedInvocatorAttribute(), HtmlElementAttributesAttribute() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, GetFacilityInfo(), GetAdditiveComponent(), foreach(), catch(), GetDockingBase(), return() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.12
Nodes (17): Market.cs, if(), GetTaxChangeLogger(), GetDockingBase(), ForceInsertAveragePrice(), SeasonActivityEvent(), return(), using() (+9 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, ToHomeAI(), SnapshotFriendlyPositions(), ToAggressorAI(), SelectSupportTarget(), Perpetuum.Zones.NpcSystem.AI, HasLineOfSight(), IsValidSupportPosition() (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, AcceptVisitor(), AddProperty(), ConsumeAmmo(), CloseAllChannels(), GetSpawnPosition(), CreateAndConfigureRcu() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (17): Container.cs, RelocateItem(), GetItems(), ReloadItems(), if(), GetItem(), foreach(), AddLogEntry() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, SearchForAvailableComponents(), ProductionLogInsert(), ProductionLogList(), ReserveComponents_noSQL(), InsertComponentToSql(), DeleteComponentFromSql(), GetComponentAmountFromSql() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, GetChildByDefinition(), Delete(), LoadTree(), Perpetuum.EntityFramework, Update(), GetFirstLevelChildrenByOwner() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, using(), Perpetuum.RequestHandlers, LogOpen(), LogRandomItemCreated(), LogActivation(), HandleSparkTeleportDevice() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, GetKickStartCoreRatio(), GetCoreDemand(), Enter(), if(), WriteLog(), WarmUpCycleWork(), ToActiveState() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, CalculateFinalReward(), CalculateAllRewards(), CalculateEstimation(), if(), Init(), foreach() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, tileAction(), TryDoOperationAndCheckAffectedBySlope(), VisitBlurTerraformingOperation(), TerraformingOperationVisitor, CheckOneTileForSlope(), CalculateBufferOffset(), CalculateSlopeByAltitude() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, Update(), LootItemRepository, IsEmpty(), GetAll(), GetByDefinition() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, TryAddNew(), Perpetuum.AdminTool.ViewModels, RemoveRow(), TranslatedName(), OpenNewItemDialogAsync(), OnIsLoadingChanged(), OnSelectedRowChanged() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, ToString(), Node(), Perpetuum.PathFinders, OnPathFinderDebug(), HasPath(), for() (+9 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, ToDictionary(), VolumeWrapperContainer, SetRandomName(), SetAllowDelete(), SetItemName(), PerpetuumException(), OnDeleteFromDb() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, ClearFlocks(), OnFlockRemoved(), OnUpdate(), OnPresenceExpired(), OnFlockAllMembersDead(), if() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, RollNextSpawnTime(), if(), MakeRelic(), Perpetuum.Services.Relics.RelicManagers, RefreshBeam(), FindRelicPosition() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, CleanUpState(), PBSEffectSupplier, OnConnectionDeleted(), OnUpdate(), OnEnterZone(), Exit() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, ToString(), ToDictionary(), Perpetuum.Services.MarketEngine, MarketOrder(), IsModifyTimeValid(), PayBackBuyOrder() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_fetch_item(), Visit_MissionTarget_RND_drill_mineral(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionStructureTarget(), GenerateFakeInfoUseMissionLocation(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_pop_npc() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, IsRegistered(), GetRegisteredMembers(), GetRegisteredDictionary(), CreateNewToSql(), Delete(), UpdateValidUntil(), SetBody() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, IsHostilePlayer(), OnAggression(), OnUnitLockStateChanged(), Kill(), IsHostileFor(), if() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, Init(), GetMissionSpotsFromUnitsOnZone(), GetStaticObjectsFromZone(), GetTerminalSpotsFromZone(), FromRecord(), CountSelectableByType(), CountSelectableSpots() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, CreateTeleportDecorMaps(), DrawNpcFlocksOnGraphic(), DrawNpcPresencesOnGraphic(), DrawPassableInGreen(), RegisterCreator(), if(), foreach() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, OnGathererMaterial(), Extract(), GenerateHeat(), OnAction(), AcceptVisitor(), UpdateProperty(), using() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, foreach(), LoadNpcLootInfosFromDb(), LoadFlockLootInfosFromDb(), LoadIntrusionLootInfos(), IntrusionLootInfo(), CreateNpcLootInfoFromRecord() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, using(), Perpetuum.Modules, if(), LargeDrillerModule(), OnGathererMaterial(), foreach() (+8 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.12
Nodes (16): Flock.cs, Update(), SpawnOriginSelector(), ToDictionary(), switch(), ToString(), RemoveAllMembersFromZone(), OnMemberDead() (+8 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, WhenAny(), Open.Nat.Utils, LogError(), LogWarn(), LogInfo(), GetXmlElementText(), CancelAfter() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, PlayerTimeout(), if(), GetHashCode(), Perpetuum.Zones, Update(), ReferenceEquals() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, SetTurretType(), Perpetuum.Zones.RemoteControl, OnUpdate(), Save(), foreach(), catch() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, if(), OreNpcSpawner(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, CleanupAllAttackers(), CheckMessage(), CheckState() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, NatureCube(), if(), GrowPlants(), KillOnDistance(), for(), CleanPlantOnTile(), Check() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, using(), return(), NextBytes(), if(), NextByte(), for() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, catch(), AbortMissionByRequest(), ServerAddsParticipant(), RunningMissionList(), SendRunningMissionList(), SendRunningMissionListAsync() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, SetDamaged(), LootItemBuilder(), LootItem(), SetHealth(), SetRepackaged() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, IFileSystem, Exists(), GetFiles(), CreatePath(), CreateDirectory(), AppendAllLines() (+8 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), OnRowPropertyChanged(), OnSelectedRowChanged(), FlocksViewModel(), catch(), SuggestNextPresenceId() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, Perpetuum.Zones, PutInt(), Reset(), Packet(), CombatLogPacket(), CreatePacketHeader() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildUpdateTier(), BuildUpdate(), BuildUpdateLeaderboardReward(), BuildUpdateObjective(), Perpetuum.AdminTool.Seasons, BuildDeleteObjective(), BuildDeactivate() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, LoadAll(), LoadDefinitionConfigs(), Init(), Perpetuum.EntityFramework, GetEnablerAndRequiredExtensions(), GetByEid() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, Abbreviate(), BuildChatAnnouncement(), BuildTopicFromState(), foreach(), GetNpcDef(), GetNpcName(), GetStateMessage() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, IZoneUnitService, GetAll(), AddUserUnit(), if(), AddDefaultUnit(), ZoneUnitServiceFactory() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadObjectiveCompletionAsync(), LoadAvgPointsPerDayAsync(), LoadEquipmentSetsAsync(), LoadLeaderboardRewardsAsync(), Perpetuum.AdminTool.Seasons, LoadTodaysDailyObjectivesAsync(), LoadParticipantCountAsync() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, CalculateSlopeByAltitude(), AreaTestProgramCodeSourceMethod(), ZoneTerraformTest, while(), lock(), TryDoOperationAndCheckAffectedBySlope(), Perpetuum.RequestHandlers.Zone (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, while(), Perpetuum.Services.MissionEngine, LoadTerminalPositions(), InsertChunk(), MissionResolveTester(), Init() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, ProductionManager(), if(), PBSFacilityConnected(), Perpetuum.Services.ProductionEngine, AddPBSBase(), while() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, GetLines(), IsAttributeName(), if(), Clamp(), RemoveComment(), IsNickAllowedForPlayers() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), ThrowIfTrue(), ThrowIfNullOrEmpty(), ThrowIfFalse(), ThrowIfError(), ThrowIfNotNull() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, Discard(), CanExport(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), OnSelectedRowChanged(), OnIsLoadingChanged(), ReloadAsync() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, GetTargetsByPosition(), CheckDeploymentAndThrow(), FieldStealthEffectGenerator(), foreach(), ApplyFieldEffect(), ApplyEffect() (+7 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, AddEffect(), ContainsOrPending(), Apply(), CanApplyEffect(), Perpetuum.Zones.Effects, GetEffectByToken(), GetEffectsByType() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, foreach(), if(), EntityRepository(), Load(), GetFirstLevelChildren_(), BuildTreeFromList() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, Update(), foreach(), for(), LoadFlocks(), if(), OnFlockAllMembersDead() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, ApplyEffect(), AcceptVisitor(), ToDictionary(), if(), CheckDeploymentAndThrow(), ApplyTeleportCooldownEffect() (+7 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.13
Nodes (15): Gate.cs, OnRemovedFromZone(), OnDamageTaken(), IsHostileFor(), IsVisible(), OnEnterZone(), GetUnitsWithinRange2D(), GetDebugInfo() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, ConvertCharacterWizardSparkIdToSpark(), DeactivateSpark(), ActivateSpark(), UnlockedSpark(), GetUnlockedSparkData(), GetActiveSparkId(), GetSpark() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, FindSpawnPosition(), ExpireWave(), CleanupAllAttackers(), CheckState(), GetNextWave(), if() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, isLifeSpanExpired(), GetRelicInfo(), Init(), IsAlive(), GetPosition(), AbstractRelic, GetLifeSpan() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, Update(), Start(), Stop(), RollNextSpawnTime(), IsValidPos(), GetRelicListDictionary(), GetRelicCount() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, OnIsLoadingChanged(), if(), foreach(), LoadAsync(), catch(), CanRecalculate() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, LayerTypeFlags(), HasFlag(), GetLayerTypes(), if(), ToString(), Set() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, for(), Perpetuum.Services.Weather, if(), GetRandomWeather(), GetNextWeather(), OnSubscribe() (+7 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, Perpetuum.Services.Sparks.Teleports, GetCostFromSparkTeleports(), GetMaxSparkTeleportCount(), GetSparkTeleportDescriptionInfos(), GetCostFromDescriptions(), GetAllSparkTeleports() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, catch(), OnNewClick(), OnDeleteClick(), InitializeComponent(), OnDiscardClick(), while() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, A_quoted_value_containing_the_separator_does_not_invent_a_keyword(), A_keyword_no_list_could_have_predicted_is_reported(), The_keyword_the_installer_writes_is_reported(), Keywords_that_still_carry_meaning_are_reported_too(), The_driver_really_does_reject_the_installer_string(), Perpetuum.Tests.Unit (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, ToString(), Dispose(), Perpetuum.GenXY, WriteULong(), WriteEscapedString(), writeAction(), WriteArray() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, AcceptVisitor(), AddProperty(), switch(), OnError(), OnAction(), Perpetuum.Modules (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, Perpetuum.Zones.Effects, EnableModifiers(), Factory(), WithTargetSelector(), WithPropertyModifiers(), WithRadius(), WithRadiusModifier() (+7 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, RelicSpawnInfoRepository(), RelicSpawnInfoReader(), Position(), HasPosition(), Perpetuum.Services.Relics, if() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.14
Nodes (14): SessionManager.cs, catch(), Contains(), Perpetuum.Services.Sessions, IsOnline(), OnConnectionAccepted(), OnSessionDisconnected(), OnSessionRsaKeyReceived() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, GetMyRedeemableItems(), CreateItems(), Activate(), GetGoodiePacks(), GetAll(), ToDictionary(), RedeemableItem() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, DbQueryTests(), Execute_on_no_rows_returns_an_empty_list(), Db_Query_with_command_text_is_the_same_as_setting_it_afterwards(), A_null_parameter_value_is_sent_as_DBNull(), Timeout_is_propagated_to_the_command(), The_command_type_is_inferred_from_whether_the_text_contains_a_space() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, while(), NormalizeNoise(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, switch(), MineralNodeGeneratorBase(), IsKeepOutMaterial(), Generate() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, ResolveName(), SaveAll(), TryAddNew(), SuggestNextDefinition(), OnRowPropertyChanged(), OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, Finish(), CreateGang(), DisbandGang(), ChangeLeader(), if(), JoinMember() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, RenameSet(), Perpetuum.AdminTool.ViewModels, RemoveMember(), RemoveThreshold(), ReloadAsync(), AddThreshold(), AddMember() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetLandingSpot(), SetSourceRange(), SetId(), SetListable(), SetTargetRange(), SetDescription(), Perpetuum.Zones.Teleporting (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, SetDecor(), SpreadDecorChanges(), UpdateDecorSql(), SpreadDecorDelete(), Perpetuum.Zones.Decors, DrawDecorEnvironment() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, Perpetuum.Services.Relics, GetID(), GetLevel(), GetPosition(), GetFaction(), GetByIDFromDB() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonActivate(), SeasonAddLeaderboard(), Perpetuum.Services.Channels.ChatCommands, SeasonAddObjective(), SeasonRedeliverLeaderboard(), SeasonCreate(), SeasonDeactivate() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, OnFilterTextChanged(), MatchesFilter(), catch(), SaveAll(), RobotTemplateRelationsViewModel(), ResolveTemplateName(), TryAddNew() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, GetExplosionRadius(), AddProperty(), CalculateCleanDamages(), GetCleanDamages(), WeaponAmmo, Perpetuum.Modules.Weapons (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, if(), GetDockingBaseEid(), Perpetuum.Groups.Corporations, GetFreelancerCorporation(), IsFreelancerCorporation(), AddMember() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, TerrainFactory(), PerpetuumBootstrapper, switch(), Start(), SteamManager(), using(), WaitForStop() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, OnEffectChanged(), Enter(), OnApplyEffect(), Init(), if(), ActiveWork(), ActiveEnergyState() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, GetAll(), DeleteAll(), Get(), DeleteById(), Factory(), Perpetuum.Zones.Scanning.Results (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, TryGetStanding(), StandingInfo(), Remove(), ToDictionary(), ReloadStandingForCharacter(), Init(), GetReputationFor() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.14
Nodes (14): Egg.cs, UseItem(), SendBeamToPlayer(), StartProgressBar(), RemoveFromZone(), Perpetuum.Zones.Eggs, RemoveSummoner(), Egg() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, TrySerialize(), ToInt(), ReadModules(), RobotTemplateEditorViewModel(), SerializeSlots(), Perpetuum.AdminTool.ViewModels, ModuleData (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, FindPathAsync(), FindPath(), RegisterDebugHandler(), return(), ToString(), Perpetuum.PathFinders (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, FieldTerminal(), GetPublicContainer(), GenerateName(), catch(), GetFieldTerminalInfo(), AcceptVisitor() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, SimpleTileTerraformingOperation(), TerraformMultiModule(), switch(), OnAction(), GetTerraformingOperation(), if() (+6 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, Perpetuum.Units.DockingBases, GetTrainingDockingBase(), GetStationService(), LoadUnitOrThrow(), LoadUnit(), GetDefaultDockingBases(), foreach() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, CreateAndAddFlock(), ClearFlocks(), OnPresenceExpired(), LoadFlocks(), OnWaveSpawn(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, ZoneEffectHandler(), RemoveEffect(), foreach(), AddEffect(), CanApplyEffect(), Perpetuum.Zones.Effects.ZoneEffects (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, PrivateAlliance, LoadCorporationsFromDb(), IsMember(), return(), Perpetuum.Groups.Alliances, Create() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, if(), GravelConfiguration(), GravelLayer(), GetAll(), GravelRepository(), Update() (+6 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, if(), Init(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IEscalatingPresenceFlockSelector, EscalatingFlocksReader, GetMaxLevelForPresence() (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, StandingInfo(), StandingRepository, Perpetuum.Services.Standing, CreateStandingInfoFromRecord(), GetStandingLogs(), DeleteNeutralStandings() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, USING(), SeasonRepository, if(), for(), LeaderboardEntryRow(), return(), public() (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, Update(), FindScreenPath(), Enter(), Exit(), FindCoverPosition(), FindNewCoverPositionAsync(), ToHomeAI() (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.14
Nodes (14): Area.cs, GetRandomPosition(), FromRectangle(), GetPositions(), GetHashCode(), GetOffset(), AddBorder(), ToString() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, ToString(), TryGet(), ToDictionary(), Perpetuum.EntityFramework, GetByName(), if() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, TranslationsView(), Perpetuum.AdminTool.Views, OnVmPropertyChanged(), while(), InitializeComponent(), foreach(), OnAddLanguageClick() (+6 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, Update(), Get(), ChannelMember(), Delete(), ChannelMemberRepository, Insert() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, foreach(), CreateWaveState(), DynamicPoolPresence(), for(), CreatePortalState(), SpawnFlock() (+6 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, Dispose(), CreatePacket(), ReceiveCallback(), OnProcessOutputPacketData(), OnDisconnected(), Perpetuum.Network, OnProcessOutputRawData() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, StopShutDown(), StateToDictionary(), StartShutdown(), Perpetuum.Host, Shutdown(), SendToAll() (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Unsubscribe(), OnSubscribe(), Perpetuum.Reactive, OnNext(), Subscribe(), OnCompleted() (+5 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, Perpetuum.Robots, Increase(), lock(), OverheatHandler(), ItemPropertyModifier(), switch() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, UpdateCorporation(), IsValidPosition(), IsTerrainConditionsMatchInRange(), Perpetuum.Zones, ToWorldPosition(), ILayerFileIO, DoAoeDamage() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, NullMineralNodeRepository, GetAll(), foreach(), Insert(), MineralNodeRepository(), DecompressNodeValues() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, CreateSingleBeamToPositions(), CreateBeam(), CreateAlignedDebugBeam(), CreateDebugBeam(), CreateBeams(), foreach() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, CheckTargetForForgeAndThrowIfFailed(), CalibrationProgram(), AcceptVisitor(), ToString(), SetTargetFromConfig(), OnInsertToDb() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, LoadMarketDataAsync(), LoadBasketAsync(), if(), EconomyMarketHealthRepository(), LoadAgeBucketsAsync(), var() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, DecorObjectsToDictionary(), UpdateDecorSql(), SampleDecorEnvironment(), Perpetuum.Zones.Decors, SpreadDecorDelete(), SpreadDecorChanges(), Initialize() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, Perpetuum.RequestHandlers.Zone.Containers, if(), HandleRequest(), InRange(), while(), CheckPvpState() (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, LoadCoveredMaterialsAsync(), LoadNicFlowAsync(), LoadGatherBreakdownAsync(), LoadConfigAsync(), LoadDerivedMaterialsAsync(), LoadTradeListAsync(), switch() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.15
Nodes (13): Position.cs, TotalDistance2D(), while(), Point(), Position(), DirectionTo(), IsInRangeOf2D(), for() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, GetName(), CreateEntityFromRecord(), GetFirstLevelChildrenByOwner(), GetFirstLevelChildrenByCategoryflags(), GetChildrenCount(), GetChildByDefinition(), Update() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.15
Nodes (13): Area.cs, Slice(), Union(), SqrDistance(), Intersect(), for(), Distance(), Clamp() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, Perpetuum.Groups.Alliances, IsAnyRole(), switch(), return(), GetAllRoles(), foreach() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, ExecuteNonQuery(), Cancel(), Dispose(), CreateParameter(), Contains(), FakeDbCommand() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, Search(), while(), Receive(), RaiseDeviceFound(), Discover(), if() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): FakeSession.cs, FakeSession.cs, ForceQuit(), CreateLocalRequest(), FakeSession(), DeselectCharacter(), SignIn(), HandleLocalRequest() (+5 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, SaveAsync(), SeedTranslations(), OnCloneSourceChanged(), Perpetuum.AdminTool.ViewModels, Cancel(), BuildSummary(), NewItemDialogViewModel() (+5 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, ToDictionary(), ScaleComponents(), SearchForAvailableComponents(), ProcessComponentRequirement(), SpawnRequiredComponentsAdmin(), GetPrototypeDefinition(), CreateRefineResult() (+5 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, switch(), TrainingExitStrategy(), GetCharacterWizardInfo(), foreach(), Factory(), HardcodedLookUp() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, CollectMissionSpots(), ArgumentOutOfRangeException(), Factory(), DisplayMissionSpotsProcess(), DoBeams(), Start() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), UpdateProgess(), UpdateOrDeleteItem(), while(), IncrementPlayerScore(), PlayerItemProgress (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, OnPresenceExpired(), HandleMessage(), foreach(), GetHomePos(), GetNextWave(), FindSpawnPosition() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, if(), foreach(), CheckRequiredArgLength(), CheckZoneId(), HandleLocalRequest(), SwitchZoneDegrade(), ZoneSetTilesControl() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, Perpetuum.Zones, Position(), SaveLayers(), GetZ(), GetPosition(), if() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, switch(), OnAction(), if(), Perpetuum.Zones.Scanning.Modules, MiningProbeAccuracy(), ConsumeAmmo() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, GetCategoryFlagsTree(), foreach(), GetCategoryFlagsMask(), CategoryFlagsExtensions(), return(), IsCategory() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, if(), CanRefresh(), catch(), EconomyMarketHealthViewModel(), foreach(), AddBasketItem() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, AddBodyPullThreat(), LookingForHostiles(), CallingForHelp(), AddThreat(), foreach(), if(), UpdatePseudoThreats() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, OnSelectedRowChanged(), MatchesFilter(), OnRowPropertyChanged(), catch(), OnFilterTextChanged(), TryAddNew(), ResolveSpawnName() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, AnyMissionOfCategotryRunning(), AddMissionInProgress(), AnyMissionOfCategotryAndLevelRunning(), AnyMissionFromTheListRunning(), Perpetuum.Services.MissionEngine.AdministratorObjects, GetMissionsInProgress() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, SaveNewPackage(), Perpetuum.AdminTool.ViewModels, RemoveItem(), PackagesViewModel(), OnFilterTextChanged(), OnSelectedPackageChanged(), NewPackage() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, ToDebugDictionary(), RemoveFromZone(), PopRelic(), SetAlive(), SetLoots(), Perpetuum.Services.Relics (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, AcceptVisitor(), OnApplyingEffect(), if(), OnAction(), ItemPropertyModifier(), foreach() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.29
Nodes (13): ConnectionActivityTests.cs, ConnectionActivityTests.cs, The_longest_gap_survives_shorter_gaps_that_follow_it(), The_gap_still_in_progress_does_not_count_towards_the_longest(), Receiving_data_resets_the_silence(), Silence_is_reported_against_a_threshold(), Silence_is_measured_from_the_last_received_data(), Perpetuum.Tests.Unit (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, WriteToOutbox(), Perpetuum.Services.Mail, return(), WriteMailToTargets(), OpenMail(), foreach() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, if(), ProcessLayerActions(), lock(), RunAction(), ActiveLayer() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, ReleaseSessionMappings(), ReleaseAll(), RenewMappings(), DiscoverAsync(), NatDiscoverer, if() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, foreach(), DequeueNewUpdates(), ForceUpdateGrids(), EnqueueNewUpdates(), UpdateHolderCell(), Perpetuum.Zones.Terrains (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, Perpetuum.Groups.Corporations, GetCorporationName(), GetAllianceEidByCorporationEid(), GetByAlliance(), GetAllianceName(), LoadAllianceRaces(), IsAllianceDefault() (+5 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, CalculateCost(), GetHashCode(), FindNextRoamingPosition(), for(), Distance(), FindSpawnPosition(), ToString() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, SendHandshakeAsync(), SendAsync(), SendHandshake(), Send(), Perpetuum.Network, if() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, HandleRequest(), using(), RelocateItems, if(), CheckContainerType() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, Perpetuum.Zones.RemoteControl, UpdateVisibility(), UpdateUnitVisibility(), OnUnitLockStateChanged(), IsHostileFor(), IsDetected(), IsHostilePlayer() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, AddToDictionary(), ToDictionary(), ToPropertyModifier(), ToString(), UpdateIfRelated(), IsRelated(), Perpetuum.Items (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, Perpetuum.Groups.Gangs, SetRole(), RemoveMember(), GetGangByMember(), DisbandGang(), CreateGang() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, PerpetuumException(), PublicCorporationHangarStorage(), ToDictionary(), Perpetuum.Containers, if(), AddItem() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, UpdateWeightToSql(), ToString(), ToDictionary(), DebugDictionary(), Perpetuum.Zones.PBS.Connections, Equals(), InsertToDb() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, HealWallsInRadius(), GetWallHealerCycleTime(), Initialize(), IsMedicineLeft(), GetWallHealerRadius(), OnUpdate(), Perpetuum.Zones.PlantTools (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, GetCells(), foreach(), GetCellCoordIndex(), GetCell(), for(), Perpetuum.Collections.Spatial (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, Stop(), TypedParameter(), return(), Map(), if(), InitRelayManager(), InitContainer() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, GetFacilityInfo(), Perpetuum.Services.ProductionEngine.Facilities, GetAdditiveComponent(), GetMaterialMultiplier(), GetMaterialExtensionBonus(), return() (+4 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, Perpetuum.Modules.EffectModules, CanApplyEffect(), OnApplyingEffect(), AcceptVisitor(), if(), ApplyEffect() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, SendDeviceCreated(), SendDeviceDead(), SetDespawnTime(), OnDeviceDead(), GetRegisteredCharacters(), GetProbeInfo(), IsAllProbesVisible() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithTarget(), WithType(), WithVisibility(), WithState(), WithBulletTime(), WithSource(), WithSlot() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.17
Nodes (12): Presence.cs, FlockFactory(), OnFlockNpcCreated(), CreateFlock(), ClearFlocks(), LoadFlocks(), AddDebugInfoToDictionary(), RemoveFlock() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, VisitLevelTerraformingOperation(), VisitTerraformingOperation(), VisitSingleTileTerraformingOperation(), VisitBlurTerraformingOperation(), Update(), FeedbackTypeSelector, switch() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, ReadAll(), ToString(), return(), MineralConfigurationReader, if(), MineralConfiguration (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToOnlineCharacters(), SendToCharacters(), SendToClient(), SendToCharacter(), SendToAccount(), IMessageSender (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, SendBitmapFinished(), DrawOneCategory(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, MissionTargetSuccessLogEntry, FromRecord(), while(), switch() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, AcceptVisitor(), IsInAlarmSwitchRange(), CreateInteractionBeam(), catch(), GetUseResult(), CreateSuccessBeam(), Update() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, Update(), TakeSnapshot(), TakeSnapshotAsync(), Stop(), Perpetuum.Services.Economy, Start() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, OnSaveClick(), OnReloadClick(), OnRemoveClick(), InitializeComponent(), OnAddClick(), if() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, Perpetuum.Zones, Factory(), EnqueuePlayer(), GetQueueInfoDictionary(), foreach(), RemovePlayer(), ProcessQueueAsync() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, HasFlag(), AppendToPacket(), if(), OnArmorChanged(), Perpetuum.Units, ToString() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, GetRandomIndustrialNpc(), FilterByMissionLevel(), FilterByRaceID(), GetRandomByMissionLevelAndRaceID(), GetRandomDummyDecoyOthers(), if() (+4 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, MissionReward(), FromRecord(), MissionIssuer(), MissionProgressUpdate, CheckStanding(), ToDictionary() (+4 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, Perpetuum.Units, UpdatePlayerVisibility(), UpdateVisibilityOf(), UpdateVisibility(), IsInRangeOf3D(), GetVisibleUnits(), GetVisibility() (+4 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, OpenMail(), ListMails(), NewMailCount(), MoveToFolder(), ListUsedFolders(), DeleteFolder(), SendWelcomeMailBeginTutorial() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, Extension(), Perpetuum.Services.ExtensionService, GetRequiredExtensions(), GetExtensionByName(), GetExtensionIDByName(), GetExtensionPrerequireTree(), GetExtensionName() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, SetSpawnDelay(), RunTask(), Update(), SpawnNextWave(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, NextWaveReady(), IsValidSpawnPosition() (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, if(), GetParentModule(), GetOrLoadParentEntity(), GetParentRobot(), Ammo, Perpetuum.Items.Ammos (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, Stop(), Update(), using(), Start(), Refresh(), catch() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, Perpetuum.Zones, IsUnitWithCategoryInRange(), UpdateUnitRelations(), IsOverlappingWithCategory(), GetUnitsWithinRange2D(), GetUnitOrThrow(), GetTeleportColumns() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, ResetLogoutTimer(), NullZoneSession, EnqueueLayerUpdates(), Perpetuum.Zones, CancelLogout(), Stop() (+4 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, GetByEid(), GetAll(), Get(), GetByCategoryFlags(), Exists(), GetDefinitionsByCategoryFlag() (+4 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, ToString(), ToDictionary(), Perpetuum.Services.MissionEngine.Missions, Init(), foreach(), if() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, GetAllMappingsAsync(), GetExternalIPAsync(), GetSpecificMappingAsync(), if(), Open.Nat, for(), ReleaseSessionMappings() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, DirectionTo(), OffsetInDirection(), FloodFill(), GetNearestPoint(), IsInRange(), GetNonDiagonalNeighbours(), return() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, using(), HandleRequest(), if(), ChangeAmmo(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, ServerInfo, Serialize(), ServerInfoManager(), SaveServerInfoToDb(), Perpetuum.Services.Relay, Deserialize() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, CheckPvpState(), CheckActiveModules(), CheckCombatState(), CheckContainerType(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, values(), return(), Perpetuum.Groups.Corporations, GetOrThrow(), GetLandMineEids(), Get() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, HandleRequest(), using(), UnstackAmount, if(), CheckContainerType() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, PerpetuumException(), Perpetuum.Zones.PBS, using(), OnSummonSuccess(), OnEnterZone(), Initialize(), GetConstructionRadius() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, SendBeam(), EnqueueLayerUpdates(), ResetLogoutTimer(), Perpetuum.Zones, IZoneSession, SendPacket() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, return(), SetLogging(), ReloadItems(), OnLoadFromDb(), CorporateHangarFolder, CreateCorporateHangarFolder() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, OnUpdate(), ToDictionary(), Perpetuum.Zones.PBS.ProductionNodes, TryCollectCoreConsumption(), OnEnterZone(), GetDebugInfo(), IsContributing() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, TargetSelectionValidator(), TwoPointIslandValidator(), ValidateSelectedPoints(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, ITargetSelectionValidator, CreateValidator() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, Perpetuum.Zones.PBS, SetNetworkVisibleOnTerritoryMap(), SetDockingBaseVisibleOnMap(), PBSTerritorialVisibilityHelper(), NetworkMapVisibility(), DockingBaseMapVisibility() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, RawSqlChange(), SetIdExpr(), Perpetuum.AdminTool.EquipmentSets, BuildUpsertThreshold(), BuildInsertMember(), BuildRenameSet() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, RecordsToDictionary(), GetValue(), Perpetuum.Data, IsDBNull(), GetStepper(), DataRecordStepper(), Contains() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, Remove(), ToDebugString(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, if(), Contains(), GetMostValuableTarget() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, Update(), while(), StackFSM, Pop(), if(), Perpetuum.StateMachines (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, TrySpawnRift(), ToString(), IsExcluded(), GetExclusionCategories(), IN(), ICustomRiftConfigReader, GetPosition() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, switch(), ToDictionary(), ResumeProduction(), ProductionInProgress(), GetAll(), PauseProduction(), if() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.17
Nodes (12): Damage.cs, CalculateDamages(), Build(), IDamageBuilder, Damage(), foreach(), DamageInfo(), DamageBuilder (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, HasActivePresence(), GetAllActivePresences(), GetActivePresence(), GetNextPresence(), for(), NotImplementedException() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, InfoBuilder(), Visit(), Perpetuum.RequestHandlers, HandleRequest(), AddItemInfo(), GetEntityDefaults() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, LoadTop10CorpAsync(), LoadAsync(), LoadIdleNicAsync(), LoadSnapshotsAsync(), LoadTop10Async(), LoadAllBalancesAsync() (+4 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, GetDockingBase(), foreach(), CreateSystemStorage(), CheckFacilitySlots(), return(), InitConnected(), if() (+3 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, PwdBox_PasswordChanged(), Perpetuum.AdminTool.Views, OnSaveClick(), ConnectionSettingsWindow(), InitializeComponent(), if() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.18
Nodes (11): Egg.cs, WaitForSummonersState(), OnSummonSuccess(), Update(), Summoner(), if(), Exit(), foreach() (+3 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, DocumentedNames(), RoutineNames(), Every_documented_stored_procedure_exists(), Every_documented_function_exists(), Perpetuum.Tests.Integration.Schema, for() (+3 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, ServerStart(), StopServer(), StartServer(), while(), PerpetuumServerService2(), Perpetuum.ServerService2 (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, Perpetuum.Zones.Environments, CollectBlockingHeight(), CollectEnvironmentData(), FromDictionary(), ListEnvironmentDescriptions(), ToPosition(), SampleEnvironment() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, switch(), ConvertEnumerableStringObject(), if(), ConvertInt(), ConvertLong(), ConvertFloat(), foreach() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, AddOwnerIncome(), catch(), IntrusionHelper, foreach(), GetMySitesLog(), DoSiegeCorporationSharePayOutAsync() (+3 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, CreateBeam(), ActiveModule(), AddProperty(), SendModuleErrorToPlayer(), if(), GetLineOfSight(), HandleOffensivePVPCheck() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, GetHighestContainerAccess(), CleanUpHangarAccess(), CleanUpCharacterPBSRoles(), ClearRole(), Perpetuum.Groups.Corporations, HasAllRoles(), HasRole() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Perpetuum.Zones.Beams, if(), foreach(), Clear(), OnSubscribe(), Add() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, SplittableLootGenerator(), LootGenerator(), Perpetuum.Services.Looting, GetInfos(), for(), foreach() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, TryGet(), Perpetuum.Services.ExtensionService, SelectById(), GetLevel(), if(), foreach() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, ToString(), switch(), Insert(), ToDictionary(), Perpetuum.Services.MissionEngine.MissionStructures, Init(), DeleteFromDb() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, ModulesFromDictionary(), CreateFromDictionary(), BuildComponents(), ItemScoreSum(), ItemsFromDictionary(), OnValidate(), Perpetuum.Items.Templates (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, IsPointWithinRange(), Factory(), GetLiveHighwaySegments(), BoundingArea(), HighwaySegmentInfo, SubmitMore(), Update() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, TeleportColumn(), ToDictionary(), OnRemovedFromZone(), GetSourceList(), OnEnterZone(), if() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, IsQualifyingTarget(), UpdateUnitVisibility(), UpdateVisibility(), Perpetuum.Zones.RemoteControl, IsDetected(), HunterDrone() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, TierInfo(), ToDictionary(), ToString(), Equals(), if(), Perpetuum.EntityFramework (+3 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, IsSearchAddress(), CreateSocketsAndAddGateways(), catch(), Discover(), foreach(), if() (+3 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, Perpetuum.Zones.PlantTools, return(), using(), PerpetuumException(), while(), catch(), Deploy() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.18
Nodes (11): SAP.cs, AppendTopScoresToPacket(), using(), OnTakeOver(), ExtendTimerOnce(), foreach(), OnRemove(), if() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, OptionalPropertyChangeEventHandler(), OptionalPropertyCollection, Perpetuum.Units, OnPropertyChanged(), GetEnumerator(), if() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, HasDuplicateIngredients(), if(), foreach(), AddComponent(), Perpetuum.AdminTool.NewItem, LoadFromClone() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, foreach(), if(), CalculateHashCode(), while(), InsertAndGetIdentity(), Perpetuum.Data (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): StaleLoginReportingTests.cs, StaleLoginReportingTests.cs, TestSignInHandler(), A_stale_login_still_holding_its_session_is_reported_with_its_silence(), return(), An_ordinary_login_reports_no_ghost_at_all(), private(), Perpetuum.Tests.Unit (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.18
Nodes (11): Presence.cs, Log(), OnFlockAdded(), CreateAndAddFlocks(), foreach(), if(), AddFlock(), Presence() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, InitializeComponent(), OnAddStatClick(), EntityDetailView(), OnDeleteEntityClick(), FindParentEntitiesVm(), while(), OnDiscardClick() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), ToDictionary(), Perpetuum.Services.TechTree, GetLogEventRecords(), Perpetuum.Log (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, UpdateBlobLevel(), BlobEffectProperty(), ApplyBlobPenalty(), CalculateValue(), Update(), if() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, ScanItems(), Visit(), OnTargetScanned(), foreach(), if(), ContainerScannerModule (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, Perpetuum, return(), ToString(), ToDictionary(), Extension(), Equals() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, OnHandleMissionEvent(), DropLootFromSecondaryDefinitionToZone(), foreach(), HandleMissionEvent(), if(), ToString(), ToDictionary() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, RemoveProcess(), Start(), RemoveFirstProcess(), Stop(), IProcessManager, foreach() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, if(), foreach(), Contains(), GetOrAddHostile(), Clear(), ToDebugString() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, Update(), WriteLog(), UpdateIndustrialTarget(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, GatheringIndustrialDroneAI() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, AddIfChanged(), RawSqlChange(), Perpetuum.AdminTool.Editing, BuildStatChanges(), foreach(), if() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, ContainsToken(), ContainsEffect(), RemoveEffects(), if(), OnEffectChanged(), Remove(), foreach() (+3 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, UpdateMemberRole(), UpdateLeader(), GetGangIDByMember(), Perpetuum.Groups.Gangs, Insert(), Update(), Delete() (+3 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, ZoneRiftConfig(), ZoneRiftConfigRepository(), ZoneRiftConfigReader(), GetZoneConfig(), Perpetuum.Services.RiftSystem, CreateZoneRiftConfigFromRecord() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, Area(), ComputeDistrict(), FromXY(), ToString(), IsNeighbouring(), GetNeighbours(), Perpetuum.Collections.Spatial (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, switch(), WriteReportByType(), if(), foreach(), DrawWorstSpotsMap(), GetColorBySpotType() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, CompareTo(), FindNextRoamingPosition(), FindSpawnPosition(), foreach(), GetHashCode(), TryGetMaxHomeRange(), ToString() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetPropagatedPrimary(), TargetRandom(), TryInvokeStrategy(), TargetWithinOptimal(), TargetClosest(), GetStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, ToDictionary(), NormalizeExtensionBonus(), Perpetuum.Items, ResetToDefaultValue(), Multiply(), AppendToPacket(), Add() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, SetStanding(), Perpetuum.Services.Standing, IStandingHandler, ReloadStandingForCharacter(), GetStandingsList(), GetStandingLogs() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Perpetuum.Zones.CombatLogs, Factory(), if(), Log(), Expired(), catch() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, RelicZoneConfig(), RelicZoneConfigReader(), Perpetuum.Services.Relics, RelicZoneConfigRepository(), GetZoneRelicConfiguration(), CreateRelicZoneConfigFromRecord() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, OnRemoveClick(), Perpetuum.AdminTool.Views, while(), OnSaveClick(), OnAddClick(), if() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, SetBandwidthUsage(), SetCommandRobot(), Scoop(), OnUpdate(), RemoveFromZone(), RemoteChannelDeactivated(), OnBeforeRemovedFromZone() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, CancelAllCorporationOrders(), AddMember(), return(), GetMemberRole(), PrivateCorporation(), PerpetuumException(), if() (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, IsValidClient(), CreateUdpClients(), for(), BuildUpnpNatDeviceInfo(), UpnpNatDeviceInfo(), lock(), switch() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, ConsumePlasma(), AddProperty(), AcceptVisitor(), Perpetuum.Modules, NoxModule(), OnAction() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, Perpetuum.AdminTool.Economy, LoadAsync(), LoadInsuranceCoverageAsync(), LoadRawmatLast30Async(), LoadNicOutLast30Async(), EconomySinkRepository() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, PostCoreSubtract(), ToDictionary(), TryCollectCoreConsumption(), OnUpdate(), Perpetuum.Zones.PBS.ArmorRepairers, GetDebugInfo(), CreateActiveEnergyState() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, switch(), return(), Factory(), PlantHarvester(), HarvestPlant(), PerpetuumException() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, RawSqlChange(), BuildInsertPackageWithItems(), BuildUpdatePackage(), foreach(), Perpetuum.AdminTool.Packages, BuildInsertPackage() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, for(), FindRelicPosition(), Perpetuum.Services.Relics, if(), GetNextRelicType(), MakeRelic() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, IChannelLogger, ChannelLogger(), ChannelLoggerFactory(), MemberLeft(), TopicChanged(), Perpetuum.Services.Channels (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, foreach(), AnonymousProcess(), AddProcess(), CompositeProcess(), Stop(), Start() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, AccountRepository, Perpetuum.Accounting, GetAll(), GetBySteamId(), Insert(), GetAccessLevel(), Update() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.18
Nodes (11): Module.cs, ToDictionary(), SimulateRobotPropertyModifiers(), UpdateProperty(), Unequip(), ParentIsPlayer(), GetPropertyModifier(), BuildModuleInfoPacket() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, DeleteNeutralStandings(), Delete(), GetStandingLogs(), InsertOrUpdate(), InsertStandingLog(), GetStandingForCharacter() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, Enter(), ComputeRetreatDestination(), ComputeRetreatDistance(), Update(), ShouldStopFleeing(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, CompositeProcess(), AsyncProcess(), AsTimed(), while(), ToAsync(), Perpetuum.Threading.Process (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, WhenNonQuery(), When(), if(), lock(), Perpetuum.Tests.Fakes.Data, Record() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, GetAllByCharacter(), Delete(), Get(), Update(), IChannelMemberRepository, Perpetuum.Services.Channels (+3 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Rc4InitializeByte(), Rc4(), Perpetuum, for(), Decrypt(), Encrypt() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, GetTargets(), CorporationEffect, OnTick(), OnRemoved(), SetupEffect(), Perpetuum.Zones.Effects (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, CorporationFittingPresetRepository(), CharacterFittingPresetRepository(), HandleRequest(), if(), SendAllPresetsToCharacter(), Sender() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, SetRounds(), return(), LoadByProductionId(), GetDecalibratedEfficiencies(), CalculateDecalibrationPenalty(), IsActive(), CreateFromRecord() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, AreaBomb, AcceptVisitor(), if(), Perpetuum.Zones.Eggs, Initialize(), OnSummonSuccess() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, OnPropertyChanged(), ScoringModeOption(), ObjectiveFilterOption(), if(), foreach(), catch(), BuildMaterialLists() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, EnqueueTerraformingOperation(), DequeueTerraformingOperations(), AffectedTile(), SendAffectedPositions(), ProcessAffectedPositions(), TerraformHandler(), if() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, while(), Start(), OnMessageReceived(), Perpetuum.Services.EventServices, AttachListener(), foreach(), Log() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, AppendGuid(), AppendByteArray(), AppendInt(), AppendByte(), for(), if(), ReadBytes() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, UnregisterMapping(), RegisterMapping(), GetExternalIPAsync(), Open.Nat.Pmp, GetAllMappingsAsync(), PmpNatDevice(), GetSpecificMappingAsync() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, SetItemName, using(), HandleRequest(), CheckContainerType(), CheckFieldTerminalRange() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, RobotHelper(), Perpetuum.Robots, GetRobot(), GetOrLoadRobotForCharacter(), if(), LoadRobot() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, AddProperty(), CanApplyEffect(), if(), Perpetuum.Modules.EffectModules, OnError(), OnApplyingEffect() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, ClearVolunteer(), AddVolunteer(), TakeOverCeoRole(), GetExpiredVolunteers(), IVolunteerCEOService, GetVolunteer() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, Perpetuum.Zones.Scanning.Scanners, if(), Visit(), foreach(), GetRandomModifier(), BuildReinforcePacket() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, Initialize(), LoadFromClone(), Perpetuum.AdminTool.NewItem, RemoveAggModRow(), foreach(), AddModPropertyRow() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, Season, Perpetuum.Services.Seasons, SeasonLeaderboardReward, SeasonObjective, SeasonPackageItem, SeasonTier (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, PerpetuumException(), SparkActivator(), Ice(), Activate(), CreditActivator(), ExtensionPointActivator() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, Dispose(), WriteLock(), ReadLock(), Perpetuum.Threading, Write(), Read() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, using(), SocialConfirmPendingFriendRequest, switch(), Perpetuum.RequestHandlers.Socials, if(), CreateMessageToClient() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnCompletedTransaction(), BaseInfoToDictionary(), Entity(), if(), foreach(), OnPropertyChanged(), OnSaveToDb() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, foreach(), Insert(), GetAll(), if(), Delete() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, Perpetuum.Zones.Teleporting, Insert(), UpdateActive(), in(), TeleportDescriptionRepository(), if() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Update(), Insert(), GetAll(), Get(), Perpetuum.Items.Templates (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, ToDictionary(), Perpetuum.Zones, GetAll(), foreach(), IZoneConfigurationReader, GetStorage() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, OnError(), Perpetuum.Modules, ModifyValueByReactorRadiation(), UnitVisibility(), OnAction(), AcceptVisitor(), foreach() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, if(), OnReceived(), Receive(), OnProcessReceivedRawData(), OnHandleSocketException(), Disconnect(), catch() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, TryAddLanguage(), Load(), RemoveRow(), Perpetuum.AdminTool.Translations, TryAddKey(), Save(), while() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, StopAndDispose(), Perpetuum.Players, ProcessQueue(), Start(), Stop(), IsUpdateValid(), foreach() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, if(), HandleRequest(), foreach(), ZoneSectorList(), Perpetuum.RequestHandlers, ZoneSector (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, TransactionScope(), DbQueryFactory(), CreateTransaction(), Query(), CreateTransactionAsync(), Perpetuum.Data (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, foreach(), if(), while(), Perpetuum.Log.Loggers, FileLogger(), Factory() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, foreach(), Update(), using(), MarketCleanUpService(), if(), Perpetuum.Services.MarketEngine (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, Build(), ToDictionary(), Factory(), RelayInfo, Perpetuum.Services.Relay, ConfigOnlyAllowAdmins() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, if(), Perpetuum.Bootstrapper.Modules, StrongholdPlayerStateManager(), foreach(), Load(), WeatherEventListener() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, RemoveUnit(), GetUnit(), Enter(), Perpetuum.Zones, IZone, GetPlayer() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, OnSpawned(), OnFlockAdded(), OnFlockAllMembersDead(), foreach(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, ToString(), RemoveFlock() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, UpdateProperty(), ShieldGeneratorModule(), AcceptVisitor(), AddProperty(), Perpetuum.Modules.EffectModules, if() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, InsertArtifact(), GetArtifacts(), GetArtifactLoots(), Perpetuum.Zones.Artifacts.Repositories, ArtifactRepository(), DeleteArtifact() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, Profiler, if(), return(), Perpetuum, for(), action() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, Perpetuum.Zones, CreateAndEncryptFor(), Encrypt(), GetCharacterFromEncryptedTicket(), if(), TryDecrypt() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, using(), HandleRequest(), PackItems(), CheckContainerType(), Perpetuum.RequestHandlers (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, while(), Perpetuum.AdminTool.Views, OnShowAllCategoriesClick(), OnReloadClick(), OnCategoryTreeSelectedItemChanged(), OnApplyCategoryClick(), InitializeComponent() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Perpetuum.AdminTool.Entities, foreach(), Bit(), Describe(), if(), IsSet() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, ExpireWave(), CheckMessage(), CheckState(), CheckReinforcements(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetNextWave(), OnSpawning() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, while(), SpawnRelic(), DoGetRelicListDictionary(), AddRelicToZone(), if(), RefreshBeam(), foreach() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, BeginTransaction(), Dispose(), FakeDbConnection(), Perpetuum.Tests.Fakes.Data, Open(), CreateCommand() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, DrawBlockingByDefinition(), CleanBlockingByDefinition(), CleanEnvironmentByUnit(), BlockingInfo(), ZoneExtensions, Perpetuum.Zones, DrawEnvironmentForDecor() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, if(), GetFinishedPeriodicMissions(), ResetFinishedMissionsOnServer(), GetSuccessfullyFinishedMissions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetFinishedAndLastMissions() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RobotTemplateSnapshot, RobotTemplateRow(), Perpetuum.AdminTool.Templates, ApplySnapshot(), OnIsQueuedChanged(), OnPropertyChanged() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): FakeRelayServices.cs, FakeRelayServices.cs, Perpetuum.Tests.Fakes.Sessions, SendStateToClient(), Stop(), Update(), Start(), FakeRequest() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, InitializeComponent(), if(), EquipmentSetsView(), OnFirstLoaded(), OnReloadClick(), OnAddMemberClick() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, switch(), GetDefaultValue(), GetFormula(), if(), AggregateFieldExtensions(), IsPublic() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, Start(), Dispose(), BeamExpiredCallback(), NewBuilder(), if(), Perpetuum.Zones.Beams (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, SetParameters(), return(), using(), Timeout(), ExecuteSingleRow(), CommandText(), ExecuteNonQuery() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.20
Nodes (10): Layer.cs, SetArea(), SetValue(), if(), CopyFromStreamToArea(), GetArea(), CopyAreaToByteArray(), GetValue() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, GetPlantInfoForClient(), foreach(), for(), GetSpreadingBasedWinnerPlantType(), if(), GetPlantRule() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, lock(), if(), Perpetuum.RequestHandlers.Trades, TradeAccept(), using(), CheckTradersAndThrowIfFailed() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, HandleRequest(), using(), UnpackItems, Perpetuum.RequestHandlers.Zone.Containers, Perpetuum.RequestHandlers (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, CheckPowerGridForModule(), InitProperties(), UpdateRelatedProperties(), Perpetuum.Robots, GetPropertyModifier(), CheckCpuForModule(), CamouflageBonus() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, UpdatePrimaryTarget(), SetPrimaryUpdateDelay(), while(), UpdateHostiles(), ProcessHostiles(), BuildPath(), CombatAI() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, using(), SetTurretType(), Perpetuum.Zones.RemoteControl, IsHostileFor(), catch(), OnUpdate(), foreach() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, CheckLoadableAmmo(), AddChild(), UnequipAmmoToContainer(), VisitAmmo(), Perpetuum.Modules, InitAmmo(), GetAmmo() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, for(), foreach(), Position(), ToPosition(), Vector2(), SqrDistance(), GetNeighbours() (+2 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, MainWindow(), catch(), InitializeComponent(), Close(), Perpetuum.AdminTool.Views, OnOpenSettingsClick() (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.20
Nodes (10): Item.cs, GetBasePropertyModifier(), AddPropertiesToDictionary(), CanStackTo(), foreach(), CheckOwnerOnlyCharacterAndThrowIfFailed(), StackTo(), Unstack() (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SetOnlineStatus(), OnOnlineStatusChanged(), OnOrphanedStateChanged(), SendNodeUpdate(), SendAttackAlert(), OnConstructionLevelChanged(), ForceDeconstruct() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, PutPlantOrThrow(), PlaceConcreteOrThrow(), if(), for(), IsPositionValidForPlantingOrThrow(), IsWallAmountMatch(), IsWallConditionsMatch() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, ToString(), while(), Traverse(), Perpetuum.Services.TechTree, ToDictionary(), GetEnablerExtension(), CreateFromDataRecord() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetInsuranceDays(), catch(), GetFeeExtensionBonus(), GetFacilityInfo(), Perpetuum.Services.ProductionEngine.Facilities, InsuranceQuery(), RealMaxSlotsPerCharacter() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, IsPrototypeDefinition(), GetPrototypePair(), IsItemResearchable(), GetResultingDefinitionFromCalibrationDefinition(), GetProductionDuration(), GetProductionPriceModifier(), GetOriginalDefinitionFromPrototype() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, LoadFromClone(), ExtensionPickItem(), Initialize(), HasDuplicates(), AddRow(), foreach() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, for(), Clear(), HandleRequest(), SetRadiusOnTeleports(), Perpetuum.RequestHandlers.Zone, ZoneCreateTerraformLimit (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, MissionTargetSuccessInfoGenerator(), GenerateFakeInfoForArtifact(), if(), GenerateFakeInfoWithSearchOriginAndRandom(), GenerateFakeInfoForFetch(), GenerateFakeInfoByChoosenPosition(), PickClosestTerminalForProduction() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, EntityDefaultSnapshot, EntityDefaultRow(), CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Entities (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, ToIntArray(), if(), LoadAllAsync(), ToInt(), Perpetuum.AdminTool.Templates, RobotTemplateEditorRepository() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, ActiveCoreState(), WarmUpCoreState(), if(), PBSTurret(), OnUpdate(), IsHostile(), IsHostileCorporation() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, LoadZoneTargets(), ToString(), Perpetuum.Services.MissionEngine.Missions, SetCurrentTargetOrder(), Init(), CreateFromProgressUpdate(), GetRunningMissionsSql() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, OnCommited(), GetBalance(), if(), OnBalanceUpdating(), AccountWallet(), SetBalance() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Delete(), Insert(), Perpetuum, Update(), GetAll(), IRepository (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, OnLoadFromDb(), ExtractWithinRange(), OnInsertToDb(), GetDebugInfo(), PBSActiveObjectAction(), Perpetuum.Zones.PBS.EnergyWell, ToDictionary() (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Update(), GetAllByDockingBase(), Insert(), GetCommon(), Get(), GetAll(), GetAllByCharacter() (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, catch(), BackgroundProcess(), HandleRequest(), Perpetuum.RequestHandlers.Markets, if(), MarketModifyOrder() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, SubtractFromWallet(), CharacterWalletHelper(), GetWallet(), Perpetuum.Accounting.Characters, AddToWallet(), if() (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, PaybackReward(), ReturnToLocalPublicContainer(), if(), PaybackCollateral(), GetLocalPublicContainer(), PaybackHalfCollateral(), WriteLog() (+2 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, AuthorizedCorpOfficers(), SetDeconstructionRight(), foreach(), OnEnterZone(), Kill(), JoinChannel(), IsDeconstructAllowed() (+2 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.20
Nodes (10): NewItemDialog.xaml.cs, PickCategoryMain_Click(), NewItemDialog(), PickCalibrationCategory_Click(), OnPreviewKeyDown(), PickAttributeMain_Click(), Perpetuum.AdminTool.Views, PickPrototypeCategory_Click() (+2 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, GetBonusWithConditions(), ActiveBonuses(), AddBonus(), foreach(), Perpetuum.Services.MissionEngine.MissionBonusObjects, MissionBonusCollector (+2 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, Perpetuum.AdminTool.NewItem, if(), foreach(), LoadFromClone(), Initialize(), HasDuplicateConfigColumns() (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, GetItems(), for(), Perpetuum.Collections.Spatial, TryAdd(), Remove(), QuadTreeNode() (+2 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.20
Nodes (10): Flock.cs, AddMember(), CreateMemberInZone(), Flock(), OnAllMembersDead(), OnNpcCreated(), LootGenerator(), RemoveMember() (+2 more)

### Community 619 - "Entity (Community 619)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, ChatEcho(), HandleMessage(), DirectMessenger(), NpcChatEcho(), using(), Perpetuum.Services.EventServices (+1 more)

### Community 618 - "Entity (Community 618)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, Perpetuum.Services.ExtensionService, GetRobotComponentExtensionBonus(), GetAllSchoolExtensions(), GetAllCorporationExtensions(), GetAllMajorExtensions(), foreach(), GetExtensions() (+1 more)

### Community 621 - "Entity (Community 621)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, EndEvent(), GetTimeRemained(), Perpetuum.Services.EventServices, Start(), SetEvent(), Update(), Stop() (+1 more)

### Community 620 - "Entity (Community 620)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, PlayerDeathLogger(), if(), WriteLogEventToDb(), Perpetuum.Players, Write(), NpcDeathLogEvent (+1 more)

### Community 624 - "Entity (Community 624)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, ToAggressorAI(), if(), Perpetuum.Zones.NpcSystem.AI, Enter(), IdleAI(), ToHomeAI() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, Perpetuum.Zones.NpcSystem.SapAttackers, ToString(), ReferenceEquals(), IsActivePresence(), SapAttackerPresence(), SetActivePresence() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, WriteSessionToSql(), ReprocessSession(), Perpetuum.Services.ProductionEngine, GetQueryDictionary(), Factory(), AddMember() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, Perpetuum.Zones, GetQueueInfoDictionary(), EnqueuePlayer(), LoadPlayerAndSendReply(), IZoneEnterQueueService, SendReplyCommand() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), using(), ContainerFinder(), foreach() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.22
Nodes (9): LandMine.cs, GetNoticedUnits(), AcceptVisitor(), OnUpdate(), OnUnitsFound(), Perpetuum.Zones.LandMines, LandMine, UpdateUnitVisibility() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.22
Nodes (9): Mission.cs, Mission(), LoadIssuer(), switch(), if(), ArgumentOutOfRangeException(), GetSlimInfo(), GenerateMissionFromRecord() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.22
Nodes (9): ContentInvariantTests.cs, Perpetuum.Tests.Integration.Content, Invariant(), if(), FROM(), The_shape_these_invariants_use_really_does_detect_a_dangling_reference(), Every_documented_content_invariant_holds(), ContentInvariantTests (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.22
Nodes (9): Lock.cs, Cancel(), AcceptVisitor(), Perpetuum.Zones.Locking.Locks, switch(), Update(), Start(), Lock() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, Perpetuum.Services.EventServices.EventProcessors, OnNext(), OnCompleted(), NotImplementedException(), IEventProcessor, HandleMessage() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, if(), Perpetuum.Containers, PublicContainer, return(), GetOrThrow(), CreateWithRandomEID() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, GetFlockOrThrow(), GetMembers(), MembersCount(), foreach(), Perpetuum.Zones.NpcSystem.Flocks, GetFlock() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, Perpetuum.AdminTool.Seasons, OnActivityTypeChanged(), OnPropertyChanged(), if(), OnUnitScaleChanged(), OnPointsPerUnitChanged() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, Perpetuum.Bootstrapper.Modules, switch(), if(), TerrainsModule, Load(), ArgumentOutOfRangeException() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, Perpetuum.EntityFramework, Set(), ToGenxyString(), Remove(), return(), Contains(), Clear() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, foreach(), CheckDeploymentAndThrow(), ApplyEffect(), OnEnterZone(), Perpetuum.Zones.FieldEffectGenerators, OnUpdate(), SetDespawnTime() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectInfosDictionary(), Perpetuum.Zones.Effects, GetEffectDefaultModifiersDictionary(), EffectHelper(), GetEffectDefaultModifiers(), foreach() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, ConsolidateStatistics(), ConsolidateStatisticsAsync(), Start(), RecalculatePricesAndRenewOrdersAsync(), Perpetuum.Services.MarketEngine, MarketAutoOrdersManager, Update() (+1 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, action(), if(), IntervalTimer(), Reset(), Perpetuum.Timers, IsPassed() (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.22
Nodes (9): Gate.cs, using(), if(), OpenOrClose(), Gate(), UseGateWithCharacter(), HasAccess(), DeleteAndCleanUp() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, LookupCache, foreach(), RefreshTemplatesAsync(), RefreshAllAsync(), while(), RefreshEntitiesAsync() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, values(), WriteLog(), Perpetuum.Services.TechTree, GetLogEventRecords(), GetAll(), if() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Delete(), Channel(), ChannelRepository(), Perpetuum.Services.Channels, Update(), Insert() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, switch(), Perpetuum.Accounting.Characters, CharacterWallet(), OnBalanceUpdating(), GetBalance(), OnCommited() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, foreach(), DeleteAll(), GetCorporationApplications(), Perpetuum.Groups.Corporations.Applications, GetApplicationsByCharacter(), ToDictionary() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, SparkTeleportUse(), HandleRequest(), if(), PerpetuumException(), CheckExtensionLevelAndThrowIfFailed(), Perpetuum.RequestHandlers.Sparks (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneDamage(), ModifyDroneArmorMax(), AcceptVisitor(), Initialize(), ModifyDroneRemoteRepairAmount(), ModifyDroneMiningAmount(), Perpetuum.Items.Ammos (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, Perpetuum.Zones.FieldEffectGenerators, foreach(), GetTargetUnits(), OnEnterZone(), CheckDeploymentAndThrow(), OnUpdate(), ApplyEffect() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, ToDictionary(), if(), Factory(), Perpetuum.Zones.CombatLogs, switch(), HandleCombatEvent() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, return(), Perpetuum.Zones.Scanning.Results, ToScanResult(), MineralScanResultItem(), ToDictionary(), Create() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, if(), CheckExtensions(), Check(), CheckItemEnablerExtensions(), Visit(), Perpetuum.Items (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.22
Nodes (9): Creature.cs, OnUnitLockStateChanged(), OnUnitEffectChanged(), switch(), SelectOptimalLockTargetFor(), UpdateUnitVisibility(), Perpetuum.Zones.NpcSystem, UpdatePlayerVisibility() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, ToDictionary(), SetOwner(), Perpetuum.Zones.Intrusion, SaveToDb(), IntrusionSiteInfo(), if() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, MissionStructure(), CreateInteractionBeam(), IsBeamPublic(), if(), AcceptVisitor(), CreateSuccessBeam() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, OnStandingUpdated(), StandingHandler(), SetStanding(), SendStandingDataChangedToHosts(), if(), GetOrAddStandingHolder(), StandingsHolder() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, HandleRequest(), GetTeleportDescription(), GetTeleport(), CreateTeleportStrategy(), VisitMobileWorldTeleport(), VisitMobileStrongholdTeleport(), using() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, SaveBitmapHelper(), SaveBitmap(), if(), Bitmap(), CreateBitmap(), CreatePassableBitmap() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, OnIsRefreshingChanged(), catch(), AutoMarketViewModel(), LoadAsync(), CanRefreshNow(), RefreshNow() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, EntityDetailViewModel(), OnRowChanged(), RemoveSelectedStat(), Save(), Perpetuum.AdminTool.ViewModels, EnqueueDelete(), Discard() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, string(), GetHashCode(), FromObject(), Perpetuum.GenXY, FromDictionary(), IsEmpty(), ToDictionary() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, CreateFromDbDataRecord(), Perpetuum.Zones.Terrains.Materials, RareMaterialInfo(), if(), RareMaterialHandler(), foreach() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), PBSMakeConnection, if(), HandleRequest(), foreach() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSRepairEnablerNode, PBSMillEnablerNode, PBSPrototyperEnablerNode, PBSRefineryEnablerNode, PBSCalibrationProgramForgeEnablerNode, Perpetuum.Zones.PBS.ProductionNodes, PBSReprocessEnablerNode (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, UnBanAll(), IChannelBanRepository, UnBan(), Perpetuum.Services.Channels, IsBanned(), GetBannedCharacters() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, NonPersistentArtifactInfo(), Perpetuum.Zones.Artifacts, ToString(), if(), DynamicArtifactInfo(), ArtifactInfo() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, foreach(), GenerateNewNode(), GetNodesByArea(), AddNode(), TryGetNode(), WriteLog(), RunAction() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, AddStandingInfoToDictonary(), PBSStandingController(), IStandingController, ToString(), IHaveStandingLimit, Perpetuum.Zones.PBS (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, SelectOpposingAlliance(), LoadAllianceInfo(), IsCorporationDefault(), GetIndustrialCorpByAlliance(), GetAllDefaultCorporationEid(), GetAllianceEidByRace(), GetAllianceEidByPostFix() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, SeasonsViewModel(), foreach(), OnShowPackagesChanged(), Perpetuum.AdminTool.ViewModels, if(), OnIsInDetailChanged(), BackToList() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, Perpetuum.AdminTool.Data, catch(), if(), ToSha1(), AuthOutcome, Authenticator() (+1 more)

### Community 623 - "Entity (Community 623)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, if(), BuildInsert(), foreach(), BuildDelete(), ComputeBulkChanges(), RawSqlChange() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, CheckTutorialMissions(), Perpetuum.Services.MissionEngine, IsConfigMissionAvailable(), IsRandomMissionAvailable(), IsMissionRunningWithThisCategoryAndLevel(), IsMissionRunningWithThisCategory(), IsCollectorAvailable() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, AcceptVisitor(), GetDamageBuilder(), UpdateProperty(), switch(), Perpetuum.Modules.Weapons, CheckAccuracy(), ApplyEffectModifiers() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, OnMineralScanned(), Visit(), Perpetuum.Zones.Scanning.Scanners, RandomizeDirection(), if(), foreach() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, PrepareDeliverOneAssignment(), AdministerDelivery(), catch(), if(), foreach(), using(), SendCommandWithTransportAssignmentsAndContainer() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, LoggerCache(), return(), Perpetuum.Bootstrapper.Modules, LoggersModule, ChannelLogger(), Load() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, UnicastAddresses(), IPAddresses(), Open.Nat.Utils, ipExtractor(), GatewayAddresses(), IPAddressesProvider (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, OnIsLoadingChanged(), CanRefresh(), foreach(), catch(), EconomySinkEffectivenessViewModel(), RefreshAsync() (+1 more)

### Community 617 - "Entity (Community 617)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, Get(), foreach(), CreateRobotTemplateRelationFromRecord(), Perpetuum.Items.Templates, RobotTemplateRelations(), Init() (+1 more)

### Community 616 - "Entity (Community 616)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Editing, foreach(), BuildDelete(), ComputeBulkChanges(), BuildInsert() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, IRelicManager, GetRelicListDictionary(), ForceSpawnRelicAt(), Stop(), Start(), Update() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel(), LoadAsync(), catch(), if(), Perpetuum.AdminTool.ViewModels, foreach() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, using(), Perpetuum.RequestHandlers.Markets, switch(), MarketAddCategory(), HandleRequest(), foreach() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, EffectToken(), NewToken(), Perpetuum.Zones.Effects, ToString(), GetHashCode(), if() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, if(), RunSupportModules(), SupportAI(), while(), UpdateMovement(), EnsureLock(), BuildPath() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, Perpetuum.Services.ProductionEngine, IsSkipped(), EffectiveAmount(), ToDictionary(), switch(), ProductionComponent() (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, OnPropertyChanged(), OnPropertyChanging(), SetValue(), Update(), OnAfterPropertyChanging(), NullProperty(), CalculateValue() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, GetAllByAccount(), Remove(), NotImplementedException(), Perpetuum.Accounting.Characters, GetAll(), CachedCharacterProfileRepository() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, Perpetuum.Services.Trading, lock(), TradeService, GetTrade(), AddTrade(), ClearTrade() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, WithError(), ToCharacters(), MessageBuilder(), if(), SetupMessageSender(), SetCommand(), SetData() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, ToHunterRetreatAI(), HunterPatrolAI(), if(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), ToHunterApproachAI() (+1 more)

### Community 622 - "Entity (Community 622)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, Perpetuum.Zones.ProximityProbes, DeleteRegisteredMembers(), PBSRegGetEidsByRegisteredCharacter(), GetRegisteredMembers(), foreach(), ClearMembersFromSql() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, Update(), catch(), Stop(), Perpetuum.Threading.Process, if(), AsyncProcess() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, foreach(), SaveParticipantsToDb(), if(), Perpetuum.Zones.CombatLogs, Save(), CombatLogSaver() (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, Perpetuum.RequestHandlers.Zone, foreach(), CalculateBufferOffset(), if(), HandleRequest(), ZoneSmooth (+1 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, if(), foreach(), BuildScanOneTileResultPacket(), using(), Perpetuum.Zones.Scanning.Scanners, Visit() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, UpdateLeader(), GetGangIDByMember(), DeleteMember(), InsertMember(), IGangRepository, Perpetuum.Groups.Gangs (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, IsInOperationRange(), GetEntry(), Perpetuum.Services.ItemShop, foreach(), ItemShopEntry(), EntriesToDictionary(), Buy() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, ToString(), if(), Perpetuum, PerpetuumException(), SetData(), foreach() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, DeletePortMapAsync(), NotSupportedException(), if(), while(), MappingException(), InternalCreatePortMapAsync(), CreatePortMapAsync() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, Perpetuum.Services.Social, RemoveFriend(), ToDictionary(), ICharacterSocial, SetFriendSocialState(), GetFriendSocialState() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, Perpetuum.Robots.Fitting, CreateFrom(), FittingPreset(), if(), ModuleInfo(), ToDictionary() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, GetTargets(), AuraEffect, EffectTargetSelector(), foreach(), Perpetuum.Zones.Effects, ToString(), OnRemoved() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, TransactionLogEventBuilder, SetTransactionType(), SetInvolvedCharacter(), Perpetuum.Common.Loggers.Transaction, SetCreditChange(), SetCreditBalance(), SetCharacter() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, ReferenceEquals(), DeactivatePresence(), IsActivePresence(), Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcementWave(), ToString() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, RefreshQueue(), Update(), Stop(), Perpetuum.Services.Relay, Start(), EnqueueAccount(), catch() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, Perpetuum.Modules, if(), OnRepair(), OnError(), OnAction(), AcceptVisitor() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, PruneInactiveHostiles(), foreach(), if(), CoveringAI(), BuildPath(), WriteLog(), while() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, foreach(), if(), SimulateFitting(), PowerGridProperty(), DecayChanceProperty(), CpuProperty(), CalculateValue() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, GetBannedCharacters(), ChannelBanRepository, Ban(), Perpetuum.Services.Channels, UnBanAll(), UnBan() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, RemoveRow(), Perpetuum.AdminTool.NewItem, AddRow(), foreach(), Initialize(), HasDuplicateFields() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, TerrainControlInfo, HasFlags(), return(), SetFlags(), Equals(), Perpetuum.Zones.Terrains (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, TensionedEaseInEaseOut(), DistanceFalloff(), ReverseTensionedEaseInEaseOut(), Perpetuum, DirectionToVector(), DistanceFromLineSegment(), Vector2() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, if(), using(), Perpetuum.RequestHandlers, HandleRequest(), CreateItemRequestHandler(), CreateItem() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetConcreteCircle(), SetTerrafomProtectionCircle(), foreach(), CreateGarden(), ClearConcreteCircle(), ClearPlantsCircle(), action() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, AcceptVisitor(), Use(), if(), CreateSuccessBeam(), SimpleSwitch, Perpetuum.Services.MissionEngine.MissionStructures (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, if(), BuildDelete(), BuildInsert(), ComputeBulkChanges(), foreach(), RawSqlChange() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, Scan(), SpawnNpcs(), if(), foreach(), ArtifactScanner(), CreateLoots() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, RawSqlChange(), FormatConfigValue(), foreach(), AppendEntityInsert(), Build(), Perpetuum.AdminTool.NewItem (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, Perpetuum.Services.Relics, foreach(), IRelicLoot, HasValidLoots(), GenerateLoot(), GetRelicLoots(), RelicLootReader (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, RefreshOriginalFromCurrent(), SeasonRow(), SeasonSnapshot, if(), CreateNew(), ApplySnapshot() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, for(), CreateFromRecord(), if(), RedeemDone(), RedeemableItemInfo(), Redeem(), foreach() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, CheckConsistency(), CoinQuantity(), AcceptVisitor(), LoadIssuer(), IsExistingIndex(), ToString(), Perpetuum.Services.MissionEngine.Missions (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, ToDictionary(), Perpetuum.Zones.PBS.CoreTransmitters, PBSActiveObjectAction(), AcceptVisitor(), GetDebugInfo(), if() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, WarmUpEnergyState(), PBSHighwayNode(), ActiveEnergyState(), EnergyStateFactory(), Enter(), if(), foreach() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, if(), RawSqlChange(), foreach(), Perpetuum.AdminTool.Editing, ComputeBulkChanges(), BuildDelete() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, OnAction(), CreateEffect(), GetProperties(), if(), EccmModule(), UpdateAllProperties() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, using(), Perpetuum.RequestHandlers.Zone, ZonePBSFixOrphaned, if(), HandleRequest(), catch() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, RequestBack(), SeasonsView(), OnReloadClick(), InitializeComponent(), if(), OnLoaded() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, OnOkClick(), CategoryFlagsPickerWindow(), OnDoubleClick(), OnCancelClick(), if(), InitializeComponent() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, return(), DoTerraform(), ProcessAreaHelper(), if(), Prepare(), FillBufferWithCurrentAltitude(), VisitTerraformingOperation() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, ResearchKit(), GetResearchLevel(), Perpetuum.Services.ProductionEngine.ResearchKits, if(), GetResearchLevelByDefinition(), IsMatchingWithItem() (+1 more)

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, SetStart(), Perpetuum.Timers, Reset(), Update(), Start(), TimeKeeper()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, using(), Perpetuum.RequestHandlers, MineralScanResultMove, if(), foreach(), HandleRequest()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, GetNextSpawnTime(), OnMemberDead(), GetRespawnTime(), ToString(), Update(), ToDictionary()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, while(), SignInInfo(), LoginQueueService(), DequeueAccountInfo(), if(), lock(), SendQueueInfoToWaitingClients()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, OnAltitudeUpdated(), CalculateSlope(), if(), OnAltitudeAreaUpdated(), return(), SetValue(), Perpetuum.Zones.Terrains

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, Update(), SubAmount(), ICentralBank, AddAmount(), CentralBank, Perpetuum.Common

### Community 797 - "Entity (Community 797)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, Log(), CheckTargetConsistency(), if(), switch(), PerpetuumException(), SetTargetPosition_ConfigTarget(), ResetMyDictionary()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, ZoneDecorDelete, using(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), PerpetuumException()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, OnSpawned(), NPCBaseSpawnState(), if(), GrowthState(), for(), GrowSpawnState(), NPCBaseGrowthState()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, CreateIZGroupFromRecord(), CreatePresenceConfigurationFromRecord(), foreach(), InterzonePresenceConfigReader, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, if(), _action(), CreateWithRandom(), TimerAction(), Update(), Perpetuum.Timers

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Update(), ToString(), Reset(), Extend(), Perpetuum.Timers, TimeTracker()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, LogEventFormatter(), GetHistory(), Format(), Log(), Perpetuum.Services.MarketEngine, MarketTaxChangeLogger()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Update(), ISafeSpawnPointsRepository, Delete(), GetAll(), Add(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, TeleportToAnotherZone(), Perpetuum.Zones.Teleporting.Strategies, Factory(), DoTeleport(), DoTeleportAsync(), if()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, GetAnyInfoDictionary(), Get(), LoadCorporateInfo(), Perpetuum.Groups.Corporations, FlushCache(), RemoveFromCache(), ToDictionary()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, Unequip(), switch(), SetupEffect(), RegisterDamage(), Perpetuum.Modules.AdaptiveAlloy, SetRenewRequired(), while()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.25
Nodes (8): Transactional.cs, SetValue(), Transactional, Rollback(), Commit(), Perpetuum.Data, GetValue(), Prepare()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, CalculateValue(), ApplyEffectModifiers(), AddEffectModifier(), Perpetuum.Modules.ModuleProperties, OptimalRangeProperty(), if()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, Translate(), RefreshAsync(), AutoMarketOrdersViewModel(), catch(), OnCategoryFilterChanged(), OnIsLoadingChanged(), Perpetuum.AdminTool.ViewModels

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, Cancel(), LoginAsync(), LoginViewModel(), switch(), Perpetuum.AdminTool.ViewModels, OpenSettings()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, GetCurrentWeather(), IWeatherService, SetCurrentWeather(), Perpetuum.Services.Weather, Perpetuum.Zones

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Upsert(), public(), DiscordPinStateRepository, Perpetuum.Services.EventServices, if(), return()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, Perpetuum.Zones.Decors, GetHomogeneousPosition(), FindQuaternionRotation(), FindQuaternionRotationAndMirror(), GetServerPosition(), DecorDescription, ToDictionary()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, Perpetuum.Modules, ModifyValueByReactorRadiation(), AddProperty(), if(), EnergyDispersionEventArgs(), EnergyDispersionModule()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToDictionary(), MineralScanResult(), Perpetuum.Zones.Scanning.Results, ToString(), ToPacket(), ToItem()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Remove(), NotImplementedException(), Get(), CachedReadOnlyRepository(), GetAll(), Perpetuum

### Community 801 - "Entity (Community 801)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, RenewMappings(), RenewMapping(), foreach(), DeletePortMapAsync(), CreatePortMapAsync(), catch(), ReleaseMapping()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, foreach(), BuildHttpWebRequest(), BuildMessageBody(), catch(), Open.Nat.Upnp, MappingException(), GetXmlDocument()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, if(), InitializeComponent(), OnAddClick(), AddAutoMarketItemWindow(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), InitializeComponent(), AddFlockRowWindow(), foreach(), OnCancelClick()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, PresenceWithNoFlocks(), Issue033EmptyFlockTests(), Invoke(), Perpetuum.Tests.Regression, TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Update(), _presenceFactory(), OnPresenceExpired(), GetPresences(), LoadAll(), Factory(), Perpetuum.Zones.NpcSystem.Presences

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, CreateAndConfigureRcu(), AddProperty(), SupportRemoteControllerModule(), Perpetuum.Modules, if(), SetupEffect()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Stop(), Update(), Start(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceManager(), foreach()

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitLock(), ILockVisitor, LockVisitor, Perpetuum.Zones.Locking, VisitTerrainLock(), VisitUnitLock()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, using(), if(), HandleRequest(), foreach(), TechTreeDonate(), Perpetuum.RequestHandlers.TechTree

### Community 847 - "Entity (Community 847)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, NpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcements(), CreateFromRecord(), CreateNpcBossAddSpawn(), CreateOreNPCSpawn()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, return(), SimpleTileTerraformingOperation(), AcceptVisitor(), if()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, NodeUnlocked(), AddInfoToDictionary(), GetUnlockedNodes(), GetInfo(), TechTreeService(), Perpetuum.Services.TechTree

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, SendEndProgressBar(), Perpetuum.Players.ExtensionMethods, foreach(), ToCharacters(), SendPacket(), SendStartProgressBar()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), if(), foreach(), MineralScanResultDelete

### Community 767 - "Entity (Community 767)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, IsZero(), IsInRange(), Clamp(), IsApproximatelyEqual(), if(), Mix(), return()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, if(), CheckArguments(), foreach(), Command(), ToString(), Perpetuum

### Community 762 - "Entity (Community 762)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, while(), UpdatePrimaryTarget(), SetPrimaryUpdateDelay(), SetLock(), if(), BuildPath(), CombatDroneAI()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, FindArtifactPosition(), GenerateArtifacts(), GetNextArtifactType(), HasArtifacts(), foreach(), while(), Perpetuum.Zones.Artifacts.Generators

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, if(), AddKeys(), DeliveryHelper(), Factory(), EnqueueProgressInfo(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 734 - "Entity (Community 734)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, default(), return(), for(), Perpetuum, IsNullOrEmpty(), action(), while()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, NamedParameter(), foreach(), Load(), EntitiesModule, InitItems(), Perpetuum.Bootstrapper.Modules

### Community 834 - "Entity (Community 834)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, if(), for(), GetAngle(), LineTo(), Perpetuum, IsInRange()

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Update(), Start(), SelectRandomDirection(), if(), Perpetuum.Zones.Movements, RandomMovement()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, foreach(), if(), GenerateNoise(), while(), RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 839 - "Entity (Community 839)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, ProduceDirection(), if(), BlurTerraformingOperation(), foreach(), AcceptVisitor(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 843 - "Entity (Community 843)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), KioskSubmitItem, PerpetuumException(), using()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, PerpetuumException(), using(), if(), GangDelete(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 629 - "Entity (Community 629)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, ConvertBack(), CategoryFlagsDescriptionConverter, Convert(), AttributeFlagsDescriptionConverter, Perpetuum.AdminTool.Common, if()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, ZoneDrawRamp, PerpetuumException(), MixValues(), Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), RampSample

### Community 642 - "Entity (Community 642)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, OnApplyEffect(), CollectCoreConsumption(), GetTargetUnits(), foreach(), Perpetuum.Zones.PBS.EffectNodes, PBSEffectEmitter, OnPropertyChanged()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, var(), CanRefresh(), RefreshAsync(), EconomyNicFlowViewModel(), catch(), Perpetuum.AdminTool.ViewModels, TotalIn()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule(), Perpetuum.Modules, OnAction(), AcceptVisitor(), if(), DoExtractMinerals()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, Start(), RemoveProcess(), AddProcess(), Perpetuum.Threading.Process, while(), UpdateLoop(), Stop()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, using(), ReturnCorporationOwnderItems(), Perpetuum.RequestHandlers, if(), foreach(), HandleRequest()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, if(), ApplySetEffect(), foreach(), Update(), SetBonusEffectApplicator, Perpetuum.Robots.EquipmentSets

### Community 631 - "Entity (Community 631)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithOptimalRange(), WithSourcePosition(), WithFalloff(), WithExplosionRadius(), if(), WithAttacker(), WithDamage()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, SparkTeleportSet(), using(), Perpetuum.RequestHandlers.Sparks, if(), HandleRequest(), PerpetuumException()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, OnAddClick(), AddSetMemberWindow(), InitializeComponent(), if(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, Perpetuum.Services.ExtensionService, ExtensionBonus(), GetHashCode(), if(), Equals(), ToDictionary()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Remove(), Perpetuum.Services.ExtensionService, CharacterExtensions(), Get(), Clear(), if()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, Perpetuum.RequestHandlers, ItemShopBuy, HandleRequest(), if(), using(), PerpetuumException()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, Update(), WriteSessionCountToDb(), Stop(), Start(), Perpetuum.Services.Sessions, SessionCountWriter()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, UnitProperty(), if(), foreach(), CalculateValue(), Perpetuum.Units, IsRelated()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, var(), Save(), ConnectionSettingsViewModel(), BuildSnapshot(), Perpetuum.AdminTool.ViewModels, TestAsync()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, LootItem(), AppendToPacket(), ToString(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 696 - "Entity (Community 696)"
Cohesion: 0.25
Nodes (8): Effect.cs, Update(), OnTick(), AppendToStream(), EffectFactory(), EffectEventHandler(), ApplyTo(), Perpetuum.Zones.Effects

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, NpcLootSnapshot, NpcLootRow(), ApplySnapshot(), CreateNew(), Perpetuum.AdminTool.Loot, RefreshOriginalFromCurrent()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, SetupEffect(), MineDetectorModule(), AddProperty(), AcceptVisitor(), if(), Perpetuum.Modules.EffectModules

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Npc, PresenceRow(), PresenceSnapshot, RefreshOriginalFromCurrent()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, var(), LoadFromClone(), AddTechTreeRow(), AddEnablerExtension(), AddResearchCost(), Initialize(), Perpetuum.AdminTool.NewItem

### Community 692 - "Entity (Community 692)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, foreach(), CollectTargetsFromAllGangMembers(), EnqueueMissionEventInfo(), EnqueueMissionEventInfoLocally(), SignalParticipationAsync(), MissionHandler(), if()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Update(), Perpetuum.Groups.Corporations, Insert(), Delete(), Get(), CreateVolunteerCEOFromRecord(), NotImplementedException()

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, MissionForceAbort(), CharacterCleaner(), if(), CleanUp(), ProductionAbort(), Perpetuum.Accounting.Characters

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, if(), CheckUndockConditionsAndThrowIfFailed(), HandleRequest(), PerpetuumException(), Undock, Perpetuum.RequestHandlers

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), if(), InitializeComponent(), AddSetThresholdWindow(), OnCancelClick()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, Perpetuum.Zones.Scanning.Modules, BuildScanResultPacket(), foreach(), OnTargetScanned(), if(), ScanItems(), UnitScannerModule

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, Perpetuum.RequestHandlers.Trades, TradeSetOffer(), lock(), HandleRequest(), CheckTradersAndThrowIfFailed(), catch()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Perpetuum.Threading.Process, Create(), AnonymousProcess(), Stop(), Update(), Start()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, if(), ModuleActivator(), Perpetuum.Zones.NpcSystem.AI, Visit(), TryActiveModule(), Update()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TargetRichestTile(), TryInvokeStrategy(), TargetPoorestTile(), Perpetuum.Zones.NpcSystem.TargettingStrategies, GetStrategy(), IndustrialTargetSelectionStrategy(), TargetRandomTile()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, SensorDampenerEventArgs, KillingBlowEventArgs, DemobilizerEventArgs, CombatEventArgs, DamageTakenEventArgs, Perpetuum.Zones.DamageProcessors

### Community 673 - "Entity (Community 673)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, RemoveFriend(), foreach(), GetFriendSocialState(), GetFriends(), Perpetuum.Services.Social, SetFriendSocialState(), ToDictionary()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, switch(), SpeedMaxProperty(), IsRelated(), if(), CalculateValue(), Perpetuum.Units.ItemProperties

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, OnAddClick(), AddPresenceRowWindow(), foreach(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, Perpetuum.AdminTool.Npc, RefreshOriginalFromCurrent(), FlockRow(), CreateNew(), ApplySnapshot(), FlockSnapshot

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, Perpetuum.AdminTool.Npc, LoadZoneSpawnPicksAsync(), LoadAllAsync(), while(), PresenceLoad, PresenceRepository()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, foreach(), if(), LoadPlantRulesWithOverrides(), PlantRuleLoader(), Perpetuum.Zones.Terrains.Materials.Plants, LoadRuleByName()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, PickRandomItem(), WeightInfo(), Perpetuum.Items, LotteryItem(), if(), AcceptVisitor()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): SessionDiagnosticsTests.cs, SessionDiagnosticsTests.cs, SessionDiagnosticsTests, Perpetuum.Tests.Unit, A_stale_login_that_still_holds_a_session_reports_how_long_it_has_been_silent(), A_closing_session_is_reported_with_everything_needed_to_stitch_the_other_lines(), A_census_reports_the_flags_that_have_nobody_connected_behind_them(), A_stale_login_with_no_session_left_is_reported_as_a_flag_nobody_cleared()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, OnFilterTextChanged(), if(), AddAutoMarketItemViewModel(), foreach(), MatchesFilter(), Perpetuum.AdminTool.ViewModels

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, Send(), TcpConnectionEventHandler(), Perpetuum.Network, Disconnect(), ITcpConnection, Receive()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, LoadAllConfig(), foreach(), Insert(), Get(), Update(), PerpetuumException(), Perpetuum.Zones.NpcSystem.Flocks

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, Factory(), DoTeleportAsync(), catch(), Perpetuum.Zones.Teleporting.Strategies, TeleportWithinZone(), if()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), if(), AddLanguageWindow(), InitializeComponent(), OnCancelClick()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, catch(), HandleRequest(), CheckTradersAndThrowIfFailed(), TradeBegin(), if(), Perpetuum.RequestHandlers.Trades

### Community 804 - "Entity (Community 804)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestName(), Perpetuum.AdminTool.NewItem, BasicPanelViewModel(), OnCategoryFlagsChanged(), LoadFromClone(), OnDefinitionNameChanged(), SuggestDescriptionToken()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, GetDestinationZones(), foreach(), GetAll(), Perpetuum.Zones.Teleporting, MobileTeleportZoneMapCache(), IMobileTeleportToZoneMap

### Community 835 - "Entity (Community 835)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, using(), Perpetuum.RequestHandlers.Markets, if(), foreach(), HandleRequest(), MarketInsertAverageForCF()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, Perpetuum.Services.Relics, if(), BuildAndAddToZone(), SetOutpost(), PopRelic(), SAPRelic

### Community 828 - "Entity (Community 828)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithOwner(), WithPropertyModifier(), WithDuration(), if(), foreach(), EffectBuilder(), Build()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, GetMaximalQuantity(), AddItem(), CheckCapacityAndThrowIfFailed(), AcceptVisitor(), PerpetuumException(), LimitedCapacityContainer, Perpetuum.Containers

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, RandomPassablePositionFinder(), while(), if(), FindPositionWithinIsland(), Find(), Perpetuum.Zones.Finders.PositionFinders

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, HandleRequest(), DockAll(), foreach(), catch(), using(), Perpetuum.RequestHandlers

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, Perpetuum.Accounting.Characters, GetAll(), CharacterProfileRepository, Get(), CreateCharacterProfileFromRecord(), GetAllByAccount()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, if(), GetTargets(), GangEffect, OnTick(), Perpetuum.Zones.Effects, OnRemoved()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, Perpetuum.Services.ExtensionService, IExtensionReader, GetExtensions(), GetEnablerExtensions(), GetCharacterDefaultExtensions(), GetRobotComponentExtensionBonus()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, foreach(), HandleRequest(), if(), using(), SparkSetDefault(), Perpetuum.RequestHandlers.Sparks

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, InfiniteBoxContainer, if(), Create(), AcceptVisitor(), return(), Perpetuum.Containers

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, using(), MarketBuyItem(), if(), HandleRequest(), ActivityEvent(), Perpetuum.RequestHandlers.Markets

### Community 768 - "Entity (Community 768)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, GetSolvableRandomMissionsAtLocation(), if(), GetRaceSpecificCoinDefinition(), MissionLocation(), Visit(), PerpetuumException(), UpdatePositionById()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, Format(), ChatLogEvent(), ChatLoggerFactory(), ChatLogFormatter, Perpetuum.Common.Loggers, LogMessage()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, RecalculateAsync(), EconomyInsuranceRepository(), Perpetuum.AdminTool.Economy, LoadConfigAsync(), LoadPricesAsync(), while()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, GameTimeInfo(), FromCurrentTime(), FromTime(), Perpetuum.Services.Daytime, GetDayState(), if()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, Perpetuum.Services.Looting, ISplittableLootGenerator, ILootGenerator, GetInfos(), Generate(), GetGenerators()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, GetUseResult(), CheckErrorAndOmitSwitchActive(), CreateInteractionBeam(), CanUseAndCheckError(), Use(), MissionSwitch(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, ProductionCost, ProductionCostReader(), Perpetuum.Services.ProductionEngine, IProductionCostReader, GetProductionCostByED(), GetProductionCostModByED()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, if(), LoadPlayerAndSendReply(), OnQueueChanged(), lock(), ZoneEnterQueueService(), while(), SendReplyCommand()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, PerpetuumException(), return(), if(), EndResearch(), CalculateMaterialAndTimeEfficiency(), CalculateFinalResearchTimeSeconds(), LoadItemAndResearchKit()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, MarketRobotPriceWriter(), if(), foreach(), Update(), WriteRobotPrices(), Perpetuum.Services.MarketEngine

### Community 837 - "Entity (Community 837)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, SessionManager(), Stop(), OnSessionAdded(), GetByCharacter(), Add(), GetByAccount(), if()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, if(), Compute(), EquipmentSetBonusResult(), foreach(), EquipmentSetBonusCalculator(), Perpetuum.Robots.EquipmentSets

### Community 824 - "Entity (Community 824)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, HandleRequest(), CheckContainerType(), CheckFieldTerminalRange(), StackItems, using(), Perpetuum.RequestHandlers.Zone.Containers

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow(), Perpetuum.AdminTool.Views, OnCancelClick(), if(), InitializeComponent(), OnOkClick()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, InitializeComponent(), Close(), if(), Perpetuum.AdminTool.Views, SeasonWizardWindow(), OnFinishOrNextClick()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.25
Nodes (8): Coin.cs, Perpetuum.Services.ItemShop, CreateASICoin(), if(), CreateTMCoin(), AddInfoToDictionary(), RemoveFromContainer(), PerpetuumException()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, using(), ZonePutPlant, PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, if(), foreach(), HandleRequest(), ExtensionRevert, using(), Perpetuum.RequestHandlers.Extensions

### Community 846 - "Entity (Community 846)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, using(), HandleRequest(), PerpetuumException(), if(), Perpetuum.RequestHandlers.Zone, GateSetName

### Community 822 - "Entity (Community 822)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, Perpetuum.Zones.Intrusion, ResetDecayTimer(), OnUpdate(), if(), DoDecay(), OutpostDecay()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, ToString(), ToDictionary(), SetComponentsFromRunningTargets(), CollectComponentsFromIndustrialMissions(), OnInsertToDb(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, SetTargetDefinition()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, if(), IsValid(), GetRandomTargetPosition(), ToDictionary(), TeleportDescription, Perpetuum.Zones.Teleporting

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, using(), Perpetuum.RequestHandlers.FittingPreset, if(), foreach(), FittingPresetApply(), HandleRequest()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, if(), AcceptVisitor(), GetTrainingCorporation(), return(), TrainingDockingBase(), Perpetuum.Zones.Training

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, using(), PerpetuumException(), if(), GangSetLeader(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, Perpetuum, IsAdminOrGm(), IsAnyPrivilegeSet(), IsAny(), switch(), return()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, GenerateMineralNode(), if(), VisitMineralLayer(), VisitGravelLayer()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationVolunteerForCeo(), HandleRequest(), using(), PerpetuumException()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, Perpetuum.EntityFramework, foreach(), DeleteTree(), DeleteTreeButNotRoot(), ForceUpdate(), LoadOrThrow()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, GetArtifacts(), GetArtifactInfo(), CreateArtifactFromRecord(), GetArtifactLoots(), Perpetuum.Zones.Artifacts.Repositories, if()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Perpetuum.Services.Channels, Update(), IChannelRepository, GetAll(), Delete(), Insert()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, if(), AddProperty(), CreateAndConfigureRcu(), SetupEffect(), Perpetuum.Modules, IndustrialRemoteControllerModule()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, SetFlags(), return(), BlockingInfo(), Perpetuum.Zones.Terrains, HasFlags(), Equals()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, if(), GetLineOfSight(), ExpiringLosHolder(), UnitVisibility(), Perpetuum.Units, ResetLineOfSight()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.25
Nodes (8): Mapping.cs, ToString(), switch(), Open.Nat, GetHashCode(), IsExpired(), Equals(), ShoundRenew()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, PBSHighwayHandler(), if(), foreach(), Init(), for(), ProcessStuff(), ProcessEnquedAreas()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationRentHangar(), if(), PerpetuumException()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, GetAll(), Add(), Delete(), Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, NpcSafeSpawnPointsRepository()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, Perpetuum.RequestHandlers.Missions, MissionLogList, RecordToMissionHistory(), if(), GetMissionLog(), HandleRequest()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, Perpetuum.RequestHandlers.Corporations, CorporationVoteCast, HandleRequest(), if(), using(), PerpetuumException()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, if(), GangKick(), HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs

### Community 772 - "Entity (Community 772)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, PerpetuumException(), using(), HandleRequest(), GangSetRole(), if(), Perpetuum.RequestHandlers.Gangs

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests, ToBool_is_true_only_above_zero(), Perpetuum.Tests.Unit, Min_returns_the_lower_of_the_two(), Max_returns_the_higher_of_the_two(), Clamp_int_bounds_the_value()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, OnReloadClick(), NpcLootView(), InitializeComponent(), OnAddClick(), Perpetuum.AdminTool.Views, while(), OnSaveClick()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, Load(), GetCommands(), foreach(), CommandsModule, Perpetuum.Bootstrapper.Modules, typeof()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, if(), foreach(), CategoryFlagsCatalog(), Describe(), Entry(), Perpetuum.AdminTool.Entities

### Community 736 - "Entity (Community 736)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), GangLeave(), using(), PerpetuumException()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Stop(), foreach(), catch(), Start(), Perpetuum.Accounting, using(), Update()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, Trashcan, return(), Perpetuum.Containers.SystemContainers, Get(), IsItemTrashed(), MoveToTrash()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.25
Nodes (8): Npc.cs, EnqueueKill(), if(), IsHostile(), IsWalkable(), SetEP(), SearchForMissionOwnerAndSubmitKill(), Npc()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, SystemContainer(), return(), if(), GetByName(), AcceptVisitor(), Perpetuum.Containers.SystemContainers

### Community 831 - "Entity (Community 831)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayAsMineral(), MissionTargetRewardCalculator(), PayAsArtifact(), if(), Log(), PayReward(), PayQuantityAndReward()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, return(), ChangeModule(), InitModules(), if(), EquipModule(), foreach(), IsRobotAllowed()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.25
Nodes (8): Robot.cs, InitComponents(), if(), foreach(), CheckEnergySystemAndThrowIfFailed(), GetRobotComponent(), StopAllModules(), ResetTimer()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, ToDictionary(), Perpetuum.Services.Channels, ChannelMember(), HasRole(), WithRole(), ToString()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, Visit(), Perpetuum.Zones.Scanning.Scanners, foreach(), BuildScanArtifactResultPacket(), CreateArtifactScanner(), using()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, Perpetuum.Services.Insurance, ToString(), InsurancePayOut(), if(), InsuranceDescription, PayOut()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, if(), for(), HandleRequest(), ZonePlaceWall, Perpetuum.RequestHandlers.Zone, using()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, SetArea(), SetValue(), Perpetuum.Zones.Terrains, ILayer, GetArea(), GetValue()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), if(), SendRobotTemplateListWhenTransactionCompleted(), using(), RobotTemplateAdd()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, while(), return(), MatchesAnyRoot(), GetTierLabel(), CategoryFlagsMask(), BuildFilteredList(), Perpetuum.AdminTool.Packages

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, if(), AcceptVisitor(), Equals(), ToString(), UnitLock(), Perpetuum.Zones.Locking.Locks

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, if(), AcceptVisitor(), AddProperty(), TargetBlinderModule(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, OnCommited(), CorporationWallet(), GetBalance(), OnBalanceUpdating(), SetBalance(), Perpetuum.Groups.Corporations

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, OnFilterTextChanged(), if(), foreach(), AddSetThresholdViewModel(), MatchesFilter(), Perpetuum.AdminTool.ViewModels

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, RobotTemplateReader, Perpetuum.Items.Templates, if(), CreateRobotTemplateFromRecord(), GetAll(), Get()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, TargetPainterModule(), SetupEffect(), if(), AcceptVisitor(), AddProperty(), Perpetuum.Modules.EffectModules

### Community 689 - "Entity (Community 689)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, GetVolunteer(), ClearVolunteer(), AddVolunteer(), catch(), TakeOverCeoRole(), using(), Perpetuum.Groups.Corporations

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Remove(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, IPseudoThreatManager, AwardPseudoThreats(), AddOrRefreshExisting()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, ToDictionary(), Spark, SetRelatedExtensions(), foreach(), DeleteRelatedExtensions(), Perpetuum.Services.Sparks

### Community 684 - "Entity (Community 684)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, ParsePartIds(), PartRef(), ExportAsync(), Perpetuum.AdminTool.Export, while(), var(), return()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TranslationsViewModel(), Load(), Perpetuum.AdminTool.ViewModels, Save(), RemoveSelected(), TryAddLanguage(), TryAddKey()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, Perpetuum.Zones.NpcSystem.Presences, RoamingPresence(), OnUpdate(), Log(), IRoamingPresence, OnSpawned()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, GetAll(), CreatePresenceConfigurationFromRecord(), Get(), Perpetuum.Zones.NpcSystem.Presences, PresenceConfigurationReader, if()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, SendSafeSpawnPoints(), Sender(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, if(), AddSafeSpawnPoint(), HandleRequest()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, TakeDamage(), while(), Perpetuum.Zones.DamageProcessors, foreach(), CalculateKersValue(), CalculateAbsorbedDamage(), ProcessFirstDamage()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, ToActiveAI(), Update(), SelectPrimaryTarget(), Enter(), AttackHostile(), Perpetuum.Zones.NpcSystem.AI, Exit()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, OnIsLoadingChanged(), AutoMarketRawMaterialsViewModel(), CanRefresh(), catch(), foreach(), RefreshAsync(), Perpetuum.AdminTool.ViewModels

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, WriteLogEventToDb(), Perpetuum.Groups.Corporations.Loggers, GetHistory(), CorporationLogger(), Factory(), SetMemberRole()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, Remove(), AddItem(), LoadAsync(), Perpetuum.AdminTool.ViewModels, AutoMarketTradeListViewModel(), catch(), QueueSave()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, if(), AttributeFlagsPickerViewModel(), foreach(), ComposeValue(), BitItem(), Perpetuum.AdminTool.ViewModels

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, PriorityQueue(), if(), Perpetuum.Collections, Enqueue(), while(), TryDequeue()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, TeleportUse(), if(), TeleportPlayerValidator(), switch(), VisitMobileTeleport(), VisitTeleport(), ValidatePlayer()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, if(), HunterSelfDestructAI(), Enter(), Update(), RepathToTarget(), Perpetuum.Zones.NpcSystem.AI.HunterDrones

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterSelfDestructAI(), ToHunterRetreatAI(), ToHunterApproachAI(), HunterDroneAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterPatrolAI()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, NpcsModule, Load(), if(), return(), switch(), Perpetuum.Bootstrapper.Modules

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, ZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories, GetAll(), CreateUnit(), catch(), if()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, GetTerminalPositionsFromZone(), foreach(), GetRandomPointSpotsFromTargets(), GenerateMissionSpotsFromPositions(), MissionSpotStat(), MissionSpot(), if()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): StaleOnlineFlagCensus.cs, StaleOnlineFlagCensus.cs, Start(), StaleOnlineFlagCensus(), Report(), Perpetuum.Services.Sessions, Update(), Stop()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUnitTileChanged(), AcceptVisitor(), OnUnitEffectChanged(), OnEnterZone(), AddLock(), OnUpdate(), Perpetuum.Zones.NpcSystem

### Community 663 - "Entity (Community 663)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, SendUpdateToOwnerAsync(), ReloadItems(), AcceptVisitor(), AddItem(), Perpetuum.Robots, RobotInventory, RelocateItem()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, catch(), CreateSuccessBeam(), CreateInteractionBeam(), AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures, using(), OnPeriodOver()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, if(), ArgumentException(), Empty(), foreach(), FromRows(), Perpetuum.Tests.Fakes.Data

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, HandleRequest(), ListContainer, Perpetuum.RequestHandlers.Zone.Containers, using(), CheckFieldTerminalRange(), CheckContainerType()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), Perpetuum.Server, foreach(), catch(), DisplayException(), if()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, MtProductRepository, Perpetuum.Accounting, GetAll(), Get(), CreateMtProductFromRecord(), if()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, IncrementPlayerScore(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), ActiveHackingSAP(), Perpetuum.Zones.Intrusion, OnModuleUse()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, if(), InsuranceHelper(), DeleteInsurance(), DeleteAndInform(), SendInsuranceListToCharacter(), return(), IsInsured()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, OnAddClick(), OnReloadClick(), InitializeComponent(), OnSaveClick(), Perpetuum.AdminTool.Views, while(), RobotTemplateRelationsView()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Update(), Delete(), GetAll(), IMineralNodeRepository, Perpetuum.Zones.Terrains.Materials.Minerals, Insert()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, GetNextPresence(), GetAllActivePresences(), GetActivePresence(), Perpetuum.Zones.NpcSystem, HasActivePresence(), INpcPresences

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, foreach(), if(), HandleRequest(), using(), Perpetuum.RequestHandlers, RedeemableItemRedeem()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Start(), Perpetuum.Network, if(), AcceptSocketCallback(), catch(), ListenerHelper()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, Perpetuum.Zones.Terrains.Materials.Plants, GetNextState(), IsBlocking(), if(), while(), PlantPhase, ToDictionary()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, AcceptVisitor(), DoHarvesting(), if(), RemoteControlledHarvesterModule(), Perpetuum.Modules, OnAction()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, IncrementPlayerScore(), AppendPlayerTopScoresToPacket(), GetPlayersInSAPRange(), AppendTopScoresToPacket(), RemovePlayerInfo(), Perpetuum.Zones.Intrusion, OnUpdate()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, return(), foreach(), GetMaterialExtensionBonus(), GetFacilityInfo(), GetAdditiveComponent(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialMultiplier()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, while(), StartMission(), StartAsync(), MissionStartForRequest(), AdminMissionStartByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, using()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, ClearLog(), LogsToDictionary(), ContainerLogEntry, in(), and(), Perpetuum.Containers, SaveToDb()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, PerpetuumException(), Perpetuum.RequestHandlers.Corporations, CreateCorporationHangarStorage(), HandleRequest(), if(), using()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationRow(), CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Templates, RefreshOriginalFromCurrent(), RobotTemplateRelationSnapshot

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, Perpetuum.Threading, if(), fixed(), Update(), while()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, AcceptVisitor(), ToDictionary(), if(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, IntrusionScannerAmmo(), if(), AcceptVisitor(), ModifyCycleTime()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, using(), if(), incrementLifeSpan(), SetAlive(), SetLoots(), PopRelic()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, if(), using(), DrawEnvironmentWithMirrorAndTurns(), CleanEnvironmentFromLayers(), CleanEnvironmentWithMirrorAndTurns(), foreach()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, if(), AccountUnban(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, OfNullableLong(), Of(), Perpetuum.AdminTool.Editing, OfNullableInt(), Identifier()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.TechTree, TechTreeResearch, foreach()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetGroupInfos(), Perpetuum.Services.TechTree, TechTreeInfoService, GetPrices(), GetNodes()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, using(), if(), SparkTeleportDelete(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, using(), SocialBlockFriend, Perpetuum.RequestHandlers.Socials, HandleRequest(), if()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, StealthModule(), CalculateCorePerTick(), AddProperty()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, Activate(), if(), Perpetuum.Items, PerpetuumException(), RespecToken

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, Heuristic(), _calculator(), Perpetuum.PathFinders, HeuristicCalculator(), Calculate()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, Parse(), Message(), ToBytes(), ToString(), Perpetuum

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, Generate(), foreach(), CompositeLootGenerator(), Perpetuum.Services.Looting, GetInfos()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, OnLoaded(), InitializeComponent(), EconomyInsuranceView(), if(), Perpetuum.AdminTool.Views

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, Perpetuum.AdminTool.Views, OnFirstLoaded(), EconomyNicFlowView(), await(), InitializeComponent()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, GetBaseEid(), GetAveragePriceByMarket(), CreateCollector(), InsertAveragePrice(), IsVisible(), Perpetuum.Services.MarketEngine

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, if(), Perpetuum, RegisterCreator(), TryCreate(), Factory

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Update(), ToRetreatCombatDroneAI(), ToAttackCombatDroneAI(), ToGuardCombatDroneAI()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, ToHunterRetreatAI(), ToHunterSelfDestructAI(), Update(), ToHunterPatrolAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule(), CreateDeployableItem(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, foreach(), AddGenerator(), CompositeArtifactGenerator(), GenerateArtifacts()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, GetWorldTargets(), TeleportWorldTargetHelper(), Perpetuum.Zones.Teleporting, foreach(), if()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, LoadAsync(), NewSeason(), NavigateToSeason(), ShowPackagesPanel(), OnPropertyChanged(), catch()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, using(), Perpetuum.RequestHandlers.Missions, HandleRequest(), foreach(), MissionFlush()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, UpdateHostile(), Update(), ToRetreatCombatDroneAI(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Exit()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, CharacterRename(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, OnBackClick(), InitializeComponent(), Perpetuum.AdminTool.Views, while(), SeasonDetailView()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, UpnpSearcher(), catch(), Exception(), Discover(), foreach(), if()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, SelectRandomFlockByPresence(), Perpetuum.Zones.NpcSystem.Presences, if(), foreach(), RandomFlockSelector()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, OnCreateClick(), NewTemplateWindow(), Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, OnTick(), CoTEffect, Perpetuum.Zones.Effects, if(), SetCorePerTick()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, if(), TerrainLock(), Perpetuum.Zones.Locking.Locks, Equals(), AcceptVisitor()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, if(), AwardPseudoThreats(), AddOrRefreshExisting(), Update(), Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder(), IndustrialPrimaryLockSelectionStrategySelector(), Create(), TryUseStrategy()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest(), AccountConfirmEmail(), if()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, Perpetuum.AdminTool.Export, if(), ExportScriptViewModel(), SaveAs(), CopyToClipboard()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, FillBufferWithCurrentAltitude(), ExecuteTerraforming(), DisplaySlopesFromBuffer(), CalculateBufferOffset(), return(), if()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, Perpetuum.RequestHandlers.Zone, ZoneDrawBlockingByDefinition(), if(), HandleRequest(), foreach()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, HandleRequest(), Perpetuum.RequestHandlers, PollAnswer, using(), if()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, BuildStatusMessage(), ExpiringPBSDockingBase(), OnFirst(), using(), SendMailStatusAsync(), if()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Missions, if(), MissionReset()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveEnablerExtension(), RemoveTechTreeRow(), RemoveResearchCost(), HasDuplicatePointTypes(), foreach(), if()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, catch(), PresenceFlocksViewModel(), ReloadAsync(), foreach(), Perpetuum.AdminTool.ViewModels

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, TimerList, Perpetuum.Timers, Add(), foreach(), Update()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, using(), ProductionRemoveFacility(), Perpetuum.RequestHandlers.Production, HandleRequest(), if()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly(), foreach(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, PlaceOneType(), SendDrawFunctionFinished()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility, using(), Perpetuum.RequestHandlers.Zone.PBS, if(), HandleRequest()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, Perpetuum.Modules, OnGathererMaterial(), if(), GathererModule(), CalculateEp()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, Build(), IndustrialPrimaryLockSelectionStrategySelector(), WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, if(), Save(), Perpetuum.AdminTool.Settings, Load(), AppSettingsStore

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel(), Refresh(), Perpetuum.AdminTool.ViewModels, foreach(), LoadAsync()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetType(), SetSourceTeleport(), SetTargetZone(), SetSourceZone(), SetTargetTeleport(), TeleportDescriptionBuilder()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, UnitHelper(), return(), if(), GetAllPublicDockingBases(), CreateUnit(), DockingBaseHelper()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, foreach(), CharacterGetProfiles(), Perpetuum.RequestHandlers.Characters, HandleRequest(), if()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, HandleRequest(), catch(), CharacterCheckNick(), if(), Perpetuum.RequestHandlers.Characters

### Community 923 - "Entity (Community 923)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, RefreshFilter(), RebuildPickItems(), if(), OnPropertyChanged(), foreach(), catch()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, DbQuery(), Execute(), ExecuteHelper(), if(), SetParameter(), foreach()

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, Perpetuum.Zones.Teleporting, GetAll(), Insert(), ITeleportDescriptionRepository, UpdateActive()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, foreach(), using(), TryGetRobotFromZone(), switch(), HandleRequest(), Perpetuum.RequestHandlers

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, HandleRequest(), Perpetuum.RequestHandlers, GetDefinitionConfigUnits(), GetDefinitionConfigDict(), return()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, GetBySteamId(), Perpetuum.Accounting, IAccountRepository, GetAccessLevel(), Get()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, foreach(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentOpen, HandleRequest(), if()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, ReloadRegistration(), GetMaxRegisteredCount(), CharactersRegisterHelper(), GetRegisteredCharacters(), Perpetuum.Zones.PBS

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, LoadCwData(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CreateCharacterWizardData(), CharacterWizardData()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, ChannelCreateForTerminals(), if(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, ISparkTeleportRepository, Perpetuum.Services.Sparks.Teleports, GetAllByCharacter(), GetAllByDockingBase(), GetCommon()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithDuration(), BeamBuilder(), if(), WithTargetPosition(), WithSourcePosition(), WithPosition()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, using(), RobotTemplateDelete(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted(), HandleRequest()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), AddSafeSpawnPoint(), using()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint, SendSafeSpawnPoints(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, Perpetuum.AdminTool.Common, if(), Convert(), EnumIntConverter, ConvertBack()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, MarketFlush(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets, using()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, IsAdmin(), commandMethod(), CommandDelegate(), TryParseAdminCommand(), IsAdminCommand(), Perpetuum.Services.Channels.ChatCommands

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, KioskInfo, Perpetuum.RequestHandlers.Zone, if(), PerpetuumException(), HandleRequest()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, NotifyListeners(), if(), catch(), EventListenerService(), lock(), PublishMessage()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, OnStateChanged(), Perpetuum.Host, HostStateService, catch(), if()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), FittingPresetDelete, using(), SendAllPresetsToCharacter()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost(), Perpetuum.RequestHandlers.Extensions, if(), using(), HandleRequest()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, foreach(), AddWithStack(), AddMany(), Perpetuum.Services.Looting, if()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, Perpetuum.Common.Loggers, PerpetuumException(), if(), BuildCommand(), Log()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, HandleRequest(), FittingPresetSave(), Perpetuum.RequestHandlers.FittingPreset, using(), SendAllPresetsToCharacter()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, AccountOpenCreate(), HandleRequest(), if()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, AccountGet(), if(), HandleRequest()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, IGangInviteService, AddInvite(), GetInvites(), RemoveInvite(), Perpetuum.Groups.Gangs

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, Perpetuum.RequestHandlers.Missions, using(), MissionStart(), if(), HandleRequest()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), catch(), MarketGetInfo, foreach()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, ToGenxyString(), Position(), Perpetuum.EntityFramework, EntityDefaultOptions(), return()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, Perpetuum.RequestHandlers.Zone, if(), foreach(), HandleRequest(), ZoneCleanBlockingByDefinition()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, ToPlayerOrGetOwnerPlayer(), SendMessageToPlayers(), Perpetuum.Zones, GetPlayerOrThrow(), GetPlayer(), GetCharacters()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, ProcessNpcThreats(), BodyPullThreatHelper(), Perpetuum.Zones.NpcSystem.AI, if(), Visit()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), ZoneDrawBlockingByEid(), HandleRequest()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, Factory(), Init(), ToDictionary(), Perpetuum.Services.ProductionEngine, for(), WriteToSql()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), AddProperty(), AcceptVisitor(), OnApplyingEffect(), CanApplyEffect()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, if(), ItemPacker, foreach(), PerpetuumException(), Perpetuum.Items, Pack()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), BaseListFacilities(), switch()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers, CreateFromRecord(), CreateSapAttackersSpawn(), SapAttackers()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, Perpetuum.Services.RiftSystem, RiftSpawnPositionFinder(), Update(), OnRiftRemovedFromZone(), while(), if()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, GetFlockLootInfos(), ILootService, GetNpcLootInfos(), Perpetuum.Services.Looting, GetIntrusionLootInfos()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, LayerFileIO(), foreach(), CreateTerrainDataFilename(), if(), for(), while()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.29
Nodes (7): StaleOnlineFlagCensusTests.cs, The_census_reports_every_cycle_so_a_quiet_server_is_told_apart_from_a_dead_census(), Perpetuum.Tests.Unit, Two_flags_on_one_account_with_no_session_are_both_counted(), The_census_takes_a_reading_as_soon_as_it_starts(), Nothing_is_orphaned_while_every_flag_has_a_session_behind_it(), A_flag_whose_account_has_no_session_is_counted_as_orphaned()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostMill, OutpostRefinery, OutpostPrototyper, OutpostRepair, OutpostResearchLab, Perpetuum.Services.ProductionEngine

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, GetAll(), foreach(), DefaultZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories, if()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, _onCommit(), Rollback(), InDoubt(), Prepare(), Perpetuum.Data, Commit()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using(), PBSRenameNode, if()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, DeactivatePresence(), SetActivePresence(), IsActivePresence(), Perpetuum.Zones.NpcSystem, INpcPresence

### Community 960 - "Entity (Community 960)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckPvpState(), CheckContainerType(), CheckFieldTerminalRange(), CheckCombatState(), CheckActiveModules(), Perpetuum.RequestHandlers.Zone.Containers

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, Perpetuum.Groups.Gangs, RemoveInvitesByGang(), if(), GetInvite(), foreach()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, ZoneItemShopList, PerpetuumException(), if(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, HandleRequest(), TakeTransportAssignment(), using(), TransportAssignmentTake, Perpetuum.RequestHandlers.TransportAssignments

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, SocialDeleteFriend, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, GetTrade(), Perpetuum.Services.Trading, ClearTrade(), ITradeService, AddTrade()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, GetCharacterHighScores(), where(), HighScoreService, GetHighScores(), Perpetuum.Services.HighScores, UpdateHighScore()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, ShieldHardenerModule(), GetProperties(), CreateEffect(), Perpetuum.Modules.EffectModules, UpdateAllProperties()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, PerpetuumException(), if(), Perpetuum.RequestHandlers, ItemShopList(), HandleRequest()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, GetCurrentDayTime(), Subscribe(), Update(), if(), OnSubscribe(), Perpetuum.Services.Daytime

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, TranslationRow, Perpetuum.AdminTool.Translations, OnPropertyChanged(), if(), HasValue()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, OnAddClick(), Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), AddTemplateRelationRowWindow()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, AutoMarketView(), Perpetuum.AdminTool.Views, OnFirstLoaded(), if(), InitializeComponent()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Contains(), IIndustrialValueManager, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Clear(), Remove()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, ZoneSetRuntimeZoneEntityName

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Update(), Perpetuum.Zones.ZoneEntityRepositories, Insert(), Delete(), IZoneUnitRepository

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold, HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, CheckAccuracy(), FirearmWeaponModule(), AddProperty(), GetDamageBuilder(), Perpetuum.Modules.Weapons

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, UpdatePlayerScores(), PassiveHackingSAP(), if(), CheckPlayersInRange(), CheckInactivePlayers(), foreach()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, UpdatePlayerVisibility(), OnUnitsFound(), GetNoticedUnits(), AcceptVisitor(), Perpetuum.Zones.ProximityProbes, ProximityProbe

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, if(), ArmorHardenerModule, AcceptVisitor(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), OnApplyingEffect(), OnError(), CanApplyEffect(), AcceptVisitor()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, CylinderIntersection(), Perpetuum.Zones, LOSResult, LineOfSight(), for(), GetAltitude()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences, GetPresences(), CreatePresence(), IPresenceManager, AddPresence()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, Create(), CombatPrimaryLockSelectionStrategyBuilder(), CombatPrimaryLockSelectionStrategySelector(), TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, PerpetuumException(), if(), GetFinishedAndLastMissions(), TriggeredMissionStart(), SelectAndStartRandomMission(), SelectAndStartConfigMission()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, Perpetuum.Zones.Teleporting, if(), SelectMany(), foreach(), ToDictionary()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, HandleRequest(), using(), CorporationHangarPayRent, Perpetuum.RequestHandlers.Corporations, if()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, Perpetuum.Data, if(), catch(), FindUnsupportedKeywords(), foreach()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, SendRobotTemplateList(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateRequestHandler(), SendRobotTemplateListWhenTransactionCompleted()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, foreach(), HandleRequest(), ForceFactionStandings(), using(), Perpetuum.RequestHandlers.Standings

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileTeleport(), VisitMobileWorldTeleport(), VisitTeleport(), Perpetuum.Zones.Teleporting, VisitMobileStrongholdTeleport()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, IncrementPlayerScore(), OnDamageTaken(), IncrementNpcScore(), foreach(), Perpetuum.Zones.Intrusion, OnTakeOver()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.29
Nodes (7): LandMine.cs, GetThis(), CheckDeploymentAndThrow(), OnDead(), IsDetected(), UpdateVisibility(), if()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, if(), NeuralyzerModule(), OnAction(), Perpetuum.Modules, foreach()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), GetArtifactInfo(), GetArtifactLoots(), IArtifactReader

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, switch(), if(), ReadMissionInProgressByRecord(), foreach(), for(), FindMyStructure()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, foreach(), if(), return(), InsuraceFacility(), GetInsurancePrice(), InsuranceBuy()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, FromDelta(), IsBetween(), GetHashCode(), ToString(), return(), Perpetuum

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), using(), ProximityProbeRegisterSet()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, WarmUpEnergyState(), if(), PBSArmorRepairerNode(), foreach(), ActiveEnergyState(), EnergyStateFactory()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, Perpetuum.RequestHandlers.Zone, if(), using(), ZoneForceDeconstruct, HandleRequest()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, ServerWideEpBooster, Perpetuum.Items, AddProperty(), Activate(), Initialize()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Perpetuum.AdminTool.Editing, AddNewEntityName(), ChangeQueue, Clear(), Add()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using(), NpcPlaceSafeSpawnPoint, AddSafeSpawnPoint()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, MoveLayerFile(), CreateLayerPath(), CreatePath(), Perpetuum.IO, ReadLayerAsByteArray()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, GetHighScores(), IHighScoreService, Perpetuum.Services.HighScores, UpdateHighScore(), GetCharacterHighScores()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, GetAveragePrice(), GetDefaultPrice(), LoadPrices(), Factory(), GetAverageWorldPriceByComponents(), Perpetuum.Items

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, HandleRequest(), PerpetuumException(), FieldTerminalInfo, if(), Perpetuum.RequestHandlers.Zone

### Community 879 - "Entity (Community 879)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, ToString(), HasActivePresence(), GetActivePresence(), GetAllActivePresences(), Perpetuum.Zones.NpcSystem.Reinforcements, if()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, Perpetuum.Common, LoadSettingsFromFile(), SettingsLoader(), foreach(), if()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Stop(), Start(), Perpetuum.Threading.Process, Update(), IProcess

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, ModifyValueByReactorRadiation(), OnAction(), AddProperty(), Perpetuum.Modules, AcceptVisitor(), OnError()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.29
Nodes (7): Logger.cs, Error(), Exception(), DebugInfo(), Logger(), DebugWarning(), Perpetuum.Log

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, FlockConfigurationRepository(), if(), GetAllByPresence(), GetAll(), cast(), Delete()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, Perpetuum.RequestHandlers.Gangs, HandleRequest(), if(), GangInvite(), PerpetuumException()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, ProfitingOwnerSelector, Visit(), GetProfitingOwner(), Perpetuum.Services.MarketEngine, if()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.52
Nodes (7): SessionDiagnostics.cs, SessionDiagnostics.cs, DescribeStaleLogin(), DescribeClosing(), DescribeCensus(), Perpetuum.Services.Sessions, Seconds()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, RespawnAllDeadNpcs(), if(), ModifyRespawnMultiplier(), NormalFlock(), Log(), CreateMemberInZone()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, values(), CorporationTransactionLogger, BuildCommand(), if(), Perpetuum.Groups.Corporations

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, The_connection_string_comes_from_perpetuum_ini(), The_database_accepts_a_connection(), EnvironmentDiscoveryTests, Writes_are_disabled_unless_explicitly_allowed(), Perpetuum.Tests.Integration.Infrastructure

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, Perpetuum.Accounting.Characters, if(), ToCharacter(), foreach(), GetCharacterIDs()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, PerpetuumException(), if(), Check(), Argument(), Perpetuum

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, LevelTerraformingOperation(), AcceptVisitor(), if(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, if(), LargeHarvesterModule(), Perpetuum.Modules, DoHarvesting(), catch(), CreateBeam()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, if(), ArenaRelic, Perpetuum.Services.Relics.Relics, SetAlive(), PopRelic()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, foreach(), if(), HandleRequest(), ProductionInProgressCorporation(), Perpetuum.RequestHandlers.Production

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, HandleRequest(), if(), ProximityProbeRemove, Perpetuum.RequestHandlers.Zone, using()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, OnCancelClick(), AddNpcLootRowWindow(), OnAddClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, GenerateLoot(), ArtifactLootItems(), if(), Perpetuum.Zones.Artifacts.Generators.Loot, TrainingArtifactLootGenerator()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, WithIDGenerator(), Factory(), Perpetuum.Zones.NpcSystem.Flocks, action(), FromDictionary(), SetHomeRange()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, Perpetuum.RequestHandlers.Corporations, CorporationSetMembersNeutral(), foreach(), HandleRequest(), using()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, Perpetuum.Reactive, _onNext(), _onError(), AnonymousObserver(), _onCompleted()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, ClearPlantBlocking(), IsPassable(), IsBlocked(), for(), DamageToPlantOnArea(), if()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, if(), HandleRequest(), PerpetuumException(), ZoneGetZoneObjectDebugInfo(), Perpetuum.RequestHandlers

### Community 986 - "Entity (Community 986)"
Cohesion: 0.29
Nodes (7): Trade.cs, SetOffer(), TransferItems(), Perpetuum.Services.Trading, SendFinishCommand(), GetItems(), Factory()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, if(), Perpetuum.Services.MissionEngine.MissionStructures, GetKioskInfo(), AcceptVisitor(), Kiosk()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, PackagesView(), InitializeComponent(), if(), OnReloadClick(), Perpetuum.AdminTool.Views

### Community 919 - "Entity (Community 919)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, TryGetValue(), Perpetuum.Collections, ContainsKey(), Clear(), Contains(), CopyTo()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Min(), Divide(), DivideTicks(), Average(), Max(), Perpetuum

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, if(), Perpetuum.Zones, foreach(), DistanceConstants, GetEnumDictionary()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneRestoreOriginalGamma, for()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, using(), ZoneSetLayerWithBitMap()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, Perpetuum.Services.MissionEngine.Missions, MissionResolveInfo, InsertToDb(), if(), FromRecord()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, LongIDGenerator(), CreateLongIDGenerator(), CreateIntIDGenerator(), IntIDGenerator(), Perpetuum.IDGenerators

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, ZoneArtifactRepository(), Perpetuum.Zones.Artifacts.Repositories, values(), DeleteArtifact(), InsertArtifact()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, if(), foreach(), CorporationDocument(), DeleteAllRegistered(), CorporationDocumentConfig(), ToDictionary()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Update(), Insert(), Perpetuum.Zones.ZoneEntityRepositories, Delete(), DefaultZoneUnitRepository()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, if(), CategoryFlagsPickerViewModel(), MatchesFilter(), OnFilterChanged(), Perpetuum.AdminTool.ViewModels

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, using(), Perpetuum.RequestHandlers, ForceDock, HandleRequest(), ForceDockAdmin()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Production, ProductionInsuranceBuy()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, foreach(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, if(), OnSpawned(), OnUpdate(), OnPresenceExpired()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, Init(), Perpetuum.Robots.EquipmentSets, GetSetIdsForDefinition(), IEquipmentSetRepository, GetThresholds()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, if(), HandleRequest(), CorporationDropRoles, Perpetuum.RequestHandlers.Corporations, using()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, OnTargetDefinitionIdChanged(), InitializeMaterialLists(), OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged(), OnActivityTypeChanged(), Perpetuum.AdminTool.Seasons

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, Factory(), Perpetuum.Zones, while(), EnqueueHarvestLog(), HarvestLogEntry, Update()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, PwdBox_PasswordChanged(), InitializeComponent(), if(), LoginWindow(), Perpetuum.AdminTool.Views

### Community 949 - "Entity (Community 949)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, Perpetuum.AdminTool.ViewModels, while(), PopulateModulePicks(), RobotTemplateSlotViewModel(), OnModuleDefinitionChanged(), CategoryFlagsMask()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, ComputeAmountOnDead(), GetConstructionAmmoLootOnDead(), GetConstructionAmmoLootOnDeconstruct(), Perpetuum.Zones.PBS, GetByTargetDefinition(), ComputeAmountOnDeconstruct()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, CharacterDelete(), if(), Perpetuum.RequestHandlers.Characters, using(), HandleRequest()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, Perpetuum.Services.TechTree, ITechTreeService, NodeUnlocked(), GetUnlockedNodes(), AddInfoToDictionary()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, Perpetuum.RequestHandlers.Zone, catch(), foreach(), ZoneDrawAllDecors, HandleRequest()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, Perpetuum.Modules, OnError(), AddProperty(), OnAction(), ModifyValueByReactorRadiation(), AcceptVisitor()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, IThreatManager, Clear(), Contains(), Remove()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Converter, Perpetuum.Groups.Corporations.Applications, InsertToDb(), DeleteFromDb(), GetAllByCharacter(), Convert()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, LoadAccount(), SignInSteam(), PerpetuumException(), if(), Perpetuum.RequestHandlers

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, GangRepository(), foreach(), PerpetuumException(), if(), InsertMember(), NotImplementedException()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): StaleOnlineFlagsTests.cs, StaleOnlineFlagsTests.cs, Clearing_stale_flags_only_matches_rows_that_are_actually_set(), StaleOnlineFlagsTests(), Clearing_stale_flags_says_nothing_when_none_were_set(), Perpetuum.Tests.Unit, Clearing_stale_flags_reports_how_many_it_cleared()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, ZoneStorage, Perpetuum.Zones, GetNameByZoneId(), return(), Get()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow(), InitializeComponent(), OnOkClick(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, UnicastAddresses(), DnsAddresses(), GatewayAddresses(), IIPAddressesProvider, Open.Nat.Utils

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, if(), Advance_SimpleTarget(), AdvanceTarget_WithQuantity(), PerpetuumException(), WriteSuccessLog(), MissionTargetInProgress()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, ItemShop(), GetAll(), CheckStanding(), if(), UpdateGlobalPurchaseCount(), PerpetuumException()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, VisitOreLayer(), VisitLiquidLayer(), CompareTo(), Perpetuum.Zones.Terrains.Materials.Minerals, VisitGravelLayer(), while()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, if(), OnAction(), Perpetuum.Modules, ConsumeAmmo(), CoreBoosterModule()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, RemoveEffect(), Perpetuum.Zones.Effects.ZoneEffects, OnEnterZone(), IZoneEffectHandler, AddEffect()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, using(), RemoveAmmo(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, if(), DoBeams(), ExpireWave(), DoSpawning(), CheckReinforcements(), OnSpawning()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, IsMatchingWithItem(), if(), GetCalibrationDefaults(), Perpetuum.Services.ProductionEngine.ResearchKits, RandomResearchKit()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, CachedTechTreeService(), GetUnlockedNodes(), Perpetuum.Services.TechTree, AddInfoToDictionary(), NodeUnlocked()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, NpcReinforcementSpawner(), foreach(), SpreadAggro(), UpdateAggro(), if(), CleanupAllAttackers()

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategySelector(), CombatPrimaryLockSelectionStrategyBuilder(), Build(), Perpetuum.Zones.NpcSystem.TargettingStrategies, WithStrategy()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, CorporationHangarSetAccess, Perpetuum.RequestHandlers.Corporations, using(), if(), HandleRequest()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountDelete(), if(), PerpetuumException()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), OnAddClick(), AddKeyWindow()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, if(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetStandingLimit, HandleRequest(), using()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, InvalidOperationException(), Perpetuum.Tests.Integration.Infrastructure, OpenConnection(), if(), DatabaseFixture()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, for(), using(), if(), Perpetuum, action()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), ZoneSetReinforceCounter

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), OnConfirmClick(), ConfirmSqlWindow(), InitializeComponent()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, return(), SetFlag(), Perpetuum.ExportedTypes, EntityAttributeFlags(), HasFlag()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, if(), Detonate(), IsArmed(), Perpetuum.Zones.Effects, Arm()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDecorSet, PerpetuumException()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCloseClick(), OnReloadClick(), InitializeComponent(), PresenceFlocksWindow()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, switch(), return(), Perpetuum.RequestHandlers, HandleRequest(), GetMyKillReports

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDrawDecorEnvByDef, catch(), foreach()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ActivityTypeOption(), ScoringModeOption(), OnPropertyChanged(), if(), foreach(), ValidateStep1()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcDeleteSafeSpawnPoint, SendSafeSpawnPoints(), using()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, if(), using(), ProductionLineSetRounds(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, CreateBossInfoFromDB(), NpcBossInfoBuilder(), GetBossInfoByFlockID(), Perpetuum.Zones.NpcSystem, if()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, if(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetDefinitionAveragePrice()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnNameChanged(), OnItemCountChanged(), OnPropertyChanged(), Perpetuum.AdminTool.Packages, OnSeasonCountChanged()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.29
Nodes (7): IState.cs, IState, _onEnter(), Create(), _onExit(), _onUpdate(), Perpetuum.StateMachines

### Community 998 - "Entity (Community 998)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, ToDictionary(), PBSActiveObjectAction(), CoreFromEnergyWell(), FeedWithItems(), GetDebugInfo(), Perpetuum.Zones.PBS.Reactors

### Community 877 - "Entity (Community 877)"
Cohesion: 0.29
Nodes (7): Module.cs, Module(), foreach(), AddProperty(), ApplyRobotPropertyModifiers(), OnUpdateProperty(), if()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, PerpetuumException(), HandleRequest(), if(), IntrusionSAPGetItemInfo, Perpetuum.RequestHandlers.Intrusion

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockSet(), if()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Visit(), foreach(), Perpetuum.Items, Repair(), ItemRepairer

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, InvulnerableEffect, if(), Perpetuum.Zones.Effects, OnRemoved(), OnTick()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, Update(), FillModuleActivators(), ToHomeAI(), Enter(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, Perpetuum.RequestHandlers.Missions, using(), if(), MissionDeliver(), HandleRequest()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, while(), MiningLogEntry, EnqueueMiningLog(), Perpetuum.Zones, Update(), Factory()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, if(), CreateUnlockedSparkFromRecord(), CreateSparksListMessage(), SparkHelper(), SetSparkState(), UnlockSpark()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, using(), if(), HandleRequest(), CorporationInviteReply(), Perpetuum.RequestHandlers.Corporations

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, InsuranceQueryTests, The_insurance_prices_columns_have_the_types_the_code_reads_them_as(), The_insurance_prices_query_runs_and_returns_the_expected_columns(), Perpetuum.Tests.Integration.Data, The_insurance_price_recalculation_procedure_exists()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), BaseGetMyItems(), PerpetuumException()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, if(), AccountBan(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, Stop(), RemoveInvite(), OnGangDisbanded(), GetInvites(), foreach(), Perpetuum.Groups.Gangs

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Perpetuum.Robots.Fitting, GetAll(), Get(), CharacterFittingPresetRepository(), Insert()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, AnalyseReceivedResponse(), Open.Nat.Discovery, ISearcher, Search(), Receive()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, PBSSetReimburseInfo, if(), using()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): HunterRemoteControllerModule.cs, HunterRemoteControllerModule.cs, HunterRemoteControllerModule(), CreateAndConfigureRcu(), AddProperty(), SetupEffect(), Perpetuum.Modules

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, if(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationSearch

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Dispose(), Perpetuum.Threading, Create(), if(), AnonymousDisposable()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, ArmorRepairerBaseModule(), ArmorRepairModule(), AcceptVisitor(), AddProperty(), Perpetuum.Modules, UpdateProperty()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, UpdateChannel(), LeaveChannel(), ChannelManager(), DiscordIntegrationMessage(), foreach(), if()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, Perpetuum.Zones.Environments, IEnvironmentHandler, ListEnvironmentDescriptions(), SampleEnvironment(), CollectEnvironmentFromPosition()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, InitializeComponent(), NewEntityWindow(), OnCancelClick(), Perpetuum.AdminTool.Views, OnCreateClick()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Update(), GangInviteInfo(), ForceRemove(), Perpetuum.Groups.Gangs, if()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, TerrainDegradeOperation(), Perpetuum.Zones.Terrains.Terraforming, DoTerraform(), AcceptVisitor(), Prepare()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, ProductionLineStart(), HandleRequest(), if(), Perpetuum.RequestHandlers.Production, using()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, GoodiePack, for(), ToDictionary(), Perpetuum.Services.Relay, if()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, for(), Perpetuum.Zones.NpcSystem.Presences, DirectPresence(), CreateFlockConfigurationBuilder(), LoadFlocks(), _flockConfigurationBuilderFactory()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), UpdateNews

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, TransportAssignmentDeliver, HandleRequest(), using(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, TransportAssignmentSubmit, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, if(), Perpetuum.RequestHandlers.Zone, ZoneDrawBeam, HandleRequest()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), foreach(), CorporationCreate()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, while(), LoadCategoryRowsAsync(), LoadAutoMarketRowsAsync(), var(), Perpetuum.AdminTool.Economy

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties, GetValueByPlantType(), switch(), CalculateValue()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, if(), for(), Perpetuum.Zones.Terrains, IsValidPosition()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, GetWreckBeamType(), Perpetuum.Units, WreckBeamBuilder(), Build()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationSetColor, using()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Stop(), catch(), Start(), Perpetuum.Threading.Process, if()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnUpdated(), OnUpdating(), Layer(), for(), OnAreaUpdated()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, foreach(), ZoneDisplayMissionRandomPoints(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, MissionSpotUpdate, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), using()

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, foreach(), Log(), Perpetuum.Log.Loggers, CompositeLogger()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, using(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentGiveUp, HandleRequest()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, GetStaticZoneEffects(), CreateZoneEffectFromRecord(), catch(), Perpetuum.Zones.Effects.ZoneEffects

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, MineralScanResultCreateItem, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, HandleRequest(), if(), CorporationDocumentCreate, Perpetuum.RequestHandlers.Corporations

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationDeleteApplication

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, OnAction(), AddProperty(), AcceptVisitor(), OnError(), Perpetuum.Modules

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, GetPropertyModifier(), Perpetuum.Items, TryGetPropertyModifier(), IPropertyModifierCollection

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, INotifyLayerUpdated, LayerAreaUpdated(), LayerUpdated(), Perpetuum.Zones.Terrains

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Clear(), Add(), Perpetuum.Zones.Beams, IBeamService

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, Perpetuum.Zones.Effects, EffectPacketBuilder(), Build(), if()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadMembersAsync(), LoadAllSetsAsync(), LoadAggregateFieldsAsync(), LoadThresholdsAsync(), Perpetuum.AdminTool.EquipmentSets

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, NpcLootRepository(), LoadAllAsync(), while(), Perpetuum.AdminTool.Loot

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Perpetuum.Services.Looting, NullLootGenerator, Generate(), GetInfos()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, CachedRobotTemplateReader(), Load(), RobotTemplatesModule, Perpetuum.Bootstrapper.Modules

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), PBSGetReimburseInfo, SendReimburseInfo()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, OnStartup(), if(), Shutdown(), Perpetuum.AdminTool

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlope(), for(), UpdateSlopeByArea(), SlopeLayer(), CheckSlope()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.33
Nodes (6): StackTo.cs, catch(), foreach(), HandleRequest(), Perpetuum.RequestHandlers, StackTo

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, IRelayStateService, ConfigOnlyAllowAdmins(), SendStateToClient(), Perpetuum.Services.Relay

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, OnMineralScanned(), if(), Perpetuum.Zones.Scanning.Scanners, Visit()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, ZoneHealAllWalls, if(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, ColoredConsoleLogger(), switch(), Log(), Perpetuum.Log.Loggers

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, CharacterNickHistory, Perpetuum.RequestHandlers.Characters, foreach(), HandleRequest()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, ToDictionary(), Activate(), GetTeleportDescriptions(), Perpetuum.Zones.Teleporting, AcceptVisitor()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, ToDictionary(), randomQuantity(), Perpetuum.Items, GetHashCode(), ToString()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, ICharacterExtensions, Remove(), Get(), Perpetuum.Services.ExtensionService

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), MineralScanResultUploadFromItem

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector, Perpetuum.Units.DockingBases, SelectSpawnPosition(), Visit()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, if(), Perpetuum.Services.Relay, ServerInfoService(), Update()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLootItems(), GetLootItemBuilder(), if(), RelicLootGenerator(), RelicLoot()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingReward(), GetAllRewards(), TrainingRewardRepository(), Perpetuum.Zones.Training.Reward

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, using(), HandleRequest(), CorporationDocumentTransfer, Perpetuum.RequestHandlers.Corporations

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToDictionary(), ToString(), ExtensionInfo(), Perpetuum.Services.ExtensionService

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneKillNPlants, if()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, ZoneUploadScanResult(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, Perpetuum.Zones.Terrains, ITerrain, GetLayerByType(), GetMaterialLayer()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, using(), Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelCreate()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, MailMoveToFolder, HandleRequest(), Perpetuum.RequestHandlers.Mails, using()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, Translate(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), AutoMarketStatisticsViewModel(), CanRefresh()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, if(), BaseGetInfo(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, Perpetuum.RequestHandlers, using(), GoodiePackRedeem(), HandleRequest()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, using(), IntrusionSAPSubmitItem, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, if(), HandleRequest(), GetIntrusionMySitesLog, Perpetuum.RequestHandlers.Intrusion

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, RunTask(), Update(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, IsAllNotIdle(), FindNextRoamingPosition()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, GetAll(), IPresenceConfigurationReader, Get(), Perpetuum.Zones.NpcSystem.Presences

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, Perpetuum.RequestHandlers.Zone, using(), Dock, HandleRequest()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, GetRifts, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, using(), Perpetuum.RequestHandlers.Zone.MissionRequests, MissionSpotPlace, HandleRequest()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, Perpetuum.Robots, foreach(), RobotSetup(), if()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckCombatState(), CheckFieldTerminalRange(), CheckPvpState(), Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, foreach(), DrillerModule(), CheckEnablerEffect(), DoExtractMinerals(), if()

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), using()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, ToDictionary(), if(), DefinitionConfig(), Perpetuum.EntityFramework

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, GetMaterialInfo(), LoadMaterials(), Perpetuum.Zones.Terrains.Materials, MaterialHelper()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, HandleRequest(), ProductionUnrepairItem, using(), Perpetuum.RequestHandlers.Production

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, CopyAreaToByteArray(), CopyFromStreamToArea(), Perpetuum.Zones.Terrains, IUpdateableLayer

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, MissionStartFromZone(), Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, foreach(), GetAllBySparkID(), SparkExtensionsReader, Perpetuum.Services.Sparks

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, if(), AcceptVisitor(), OneTileScannerAmmo, Perpetuum.Zones.Scanning.Ammos

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Perpetuum.Log.Formatters, Format(), DelegateLogEventFormatter(), _formater()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Perpetuum.Zones.Scanning.Scanners, Scanner(), Factory(), OnMineralScanned()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, PBSActiveObject(), OnUpdate(), LazyInitCycleTime(), PBSActiveObjectAction(), Perpetuum.Zones.PBS

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, AddSetMemberViewModel(), OnFilterTextChanged(), foreach(), Perpetuum.AdminTool.ViewModels, MatchesFilter()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, WriteLog(), GetHashCode(), AddWeight(), if(), PBSConnection()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, TransactionLogEventBuilder(), Builder(), TransactionLogEvent, Perpetuum.Common.Loggers.Transaction

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, HandleRequest(), using(), ZoneDecorLock, Perpetuum.RequestHandlers.Zone

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, HandleRequest(), MailUsedFolders, if(), Perpetuum.RequestHandlers.Mails

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, CharacterSettingsGet, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, SendRobotTemplateList(), RobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, RequestInfiniteBox, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.33
Nodes (6): Guard.cs, IsTrue(), IsInRange(), IsNotNull(), ArgumentNullException(), Open.Nat.Utils

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, Perpetuum.Zones.Artifacts, ArtifactLoot(), GetLootItemBuilder(), IArtifactLoot

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, MissionArtifactGenerator(), if(), GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.33
Nodes (6): SessionID.cs, GetHashCode(), ToString(), if(), Perpetuum.Services.Sessions, int()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, Perpetuum.Zones.NpcSystem.AI, GetHashCode(), Node(), CompareTo()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, Perpetuum.RequestHandlers, ProximityProbeSetName(), using(), HandleRequest()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, LoadAllAsync(), LoadByPresenceAsync(), FlockSummary, Perpetuum.AdminTool.Npc, FlockLoad

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, using(), ProductionResearch(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, Perpetuum.RequestHandlers.Corporations, CorporationTransfer, HandleRequest(), using()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, CorporationVoteSetTopic, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, if(), WriteHexInteger(), WriteChar(), for(), GenxyWriter()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Perpetuum.Robots.Fitting, Get(), CorporationFittingPresetRepository(), GetAll()

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.33
Nodes (6): Observer.cs, Observer, Perpetuum.Reactive, Dispose(), Subscribe(), OnError()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, InsertArtifact(), TrainingZoneArtifactRepository, Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, AccountCreate(), if(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, return(), if(), foreach(), PBSEnergyWell(), SaveToDb()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, using(), TrashItems(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Perpetuum.Units, GetTagger(), ITaggable, Tag()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, ItemPropertyModifier(), switch(), Modify(), Create(), if()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, PerpetuumException(), DeliverSingleMission(), DeliverMissionByRequest(), GenerateDeliveryHelpers(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationBulletinEntryDelete(), HandleRequest()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSearch, if()

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), IArtifactRepository, DeleteArtifact()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, Perpetuum.RequestHandlers.Production, using(), ProductionCPRGForge(), HandleRequest()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, GetStrongholdTargets(), foreach(), Perpetuum.Zones.Teleporting, StrongholdTeleportTargetHelper()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, if(), Update(), Perpetuum.Zones.PBS, PBSObjectSaver()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, MarketInsertStats, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, foreach(), if(), RandomCalibrationProgram(), CollectComponentsFromMission(), SetComponents()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, PBSSetEffect, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Gift(), Perpetuum.Items, LootInfo(), Open()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, Perpetuum.RequestHandlers.Missions, if(), HandleRequest(), MissionGetOptions()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, foreach(), DateTimeOffset(), Clear(), HandleRemovedCacheItem(), Perpetuum

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, MaterialInfo, ToItem(), ItemInfo(), Perpetuum.Zones.Terrains.Materials

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, GetAltitude(), Perpetuum.Zones.Terrains, return(), IAltitudeLayer, GetValue()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, GetCenter(), Perpetuum, Point(), GetRandomPosition(), Ground()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, ParseAdminCommand(), TryInvokeCommand(), WriteLogToDb(), if(), AdminCommandRouter()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, HandleRequest(), using(), ProductionSpawnCPRG, Perpetuum.RequestHandlers.Production

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, ErrorPacketBuilder(), Packet(), Perpetuum.Players, Build()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, foreach(), Perpetuum.Groups.Corporations, Update(), VolunteerCEOProcessor()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, ProductionHistory, if(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Enter(), TurretAI(), Perpetuum.Zones.NpcSystem.AI, Update(), ToActiveAI()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, using(), HandleRequest(), ProductionLineDelete(), Perpetuum.RequestHandlers.Production

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, Log(), lock(), Clear(), Perpetuum.Tests.Fakes

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, HandleRequest(), CorporationHangarLogSet, using(), Perpetuum.RequestHandlers.Corporations

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, EjectCargo(), IsHostile(), Kill(), if(), IndustrialTurret()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, IRoamingPathFinder, FindSpawnPosition(), FindNextRoamingPosition(), Perpetuum.Zones.NpcSystem.Presences.PathFinders

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, Perpetuum.Containers, GetOrThrow(), return(), GetContainersWithItems(), Container

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, Perpetuum.Items, GetByDefinition(), DefaultPropertyModifierReader, Init()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, using(), ZoneItemShopBuy, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, MassMailDelete, HandleRequest(), Perpetuum.RequestHandlers.Mails, using()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, GrowingNPCBasePresence(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, WithinRangeOfNPCBase(), InitStateMachine()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, HandleRequest(), if(), GetIntrusionSiteInfo, Perpetuum.RequestHandlers.Intrusion

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, Update(), ToRetreatIndustrialDroneAI(), ToEscortIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, Perpetuum.Zones.Training.Reward, if(), TrainingRewardBuilder(), Build()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, TrainingKillSwitch, Perpetuum.Zones.Training, if(), UseItem()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, TechTreeGetLogs, if(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Perpetuum.EntityFramework, if(), EntityFactory(), Create()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, IsPassed(), Perpetuum.Timers, if(), GlobalTimer()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, OnPBSStartFacility(), using(), Perpetuum.Services.ProductionEngine.Facilities, OnPBSStopFacility(), catch()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, ExtensionHistory(), Perpetuum.RequestHandlers.Extensions, GetExtensionHistory(), HandleRequest()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), CorporationDocumentDelete

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, PBSBreakConnection, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Artifact(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactReader

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, ZoneCopyGroundType(), Perpetuum.RequestHandlers, for(), HandleRequest()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationCeoTakeOverStatus()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, if(), HandleRequest(), CorporationBulletinModerate(), Perpetuum.RequestHandlers.Corporations

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, DetectionModule(), SetupEffect(), Perpetuum.Modules.EffectModules, AddProperty()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), MaxLockedTargetsProperty(), if()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, HandleRequest(), ZoneClearWalls, Perpetuum.RequestHandlers.Zone, if()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, Perpetuum.RequestHandlers.Zone, ZoneFillGroundTypeRandom, IsGroundTypeFilled(), HandleRequest(), PickRandom()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, using(), Perpetuum.RequestHandlers, BaseSelect, HandleRequest()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, ITechTreeInfoService, Perpetuum.Services.TechTree, GetNodes(), GetGroupInfos()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, if(), YellowPagesSubmit(), HandleRequest()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, HandleRequest(), LoadExtensionCategories(), Perpetuum.RequestHandlers.Extensions, ExtensionCategoryList()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, if(), foreach(), Update(), Perpetuum.Services.RiftSystem.StrongholdRifts, return()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, MineralLayerVisitor, VisitLiquidLayer(), LayerVisitor

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, GetNews, if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionFreeLockedEp()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, Perpetuum.RequestHandlers.Extensions, using(), ExtensionFreeAllLockedEpByCommand(), HandleRequest()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, Perpetuum.RequestHandlers.Production, if(), HandleRequest(), ProductionInProgressHandler()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, Perpetuum.Services.Mail, TrackedMail, toDictionary(), if()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, Perpetuum.Modules.ModuleProperties, IsRelated(), foreach(), CalculateValue(), AddEffectModifier()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, ToAggressorAI(), Update(), ReturnToHomePosition(), Perpetuum.Zones.NpcSystem.AI, Exit()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, Update(), Start(), if(), AddInvite(), GangInviteService()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, DamageProcessor(), lock(), ProcessDamage(), OnRequipUnit(), if()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, Update(), ToHunterPatrolAI(), Enter(), ToHunterRetreatAI()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetReinforceOffset

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, PollGet, if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, HandleRequest(), Ping, Perpetuum.RequestHandlers, if()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, EPBonusEventService(), using(), Init(), Dispose(), if()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentRetrieve

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, SocialService, Perpetuum.Services.Social, if(), GetCharacterSocial()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Update(), NullMovement, Perpetuum.Zones.Movements, Start()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, if(), Perpetuum.RequestHandlers.Characters, CharacterIsOnline(), HandleRequest()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, HandleRequest(), lock(), Perpetuum.RequestHandlers.Trades, TradeRetractOffer()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, using(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentCancel, HandleRequest()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, IRequestHandler, HandleRequest(), Perpetuum.Host.Requests, RequestHandlerProfiler()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, ZoneSampleEnvironment, HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, PrintDebug(), foreach(), GetLootItems(), IsInAssignment(), if()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, Exception_is_recorded_as_an_exception_event(), Info_is_recorded(), RecordingLoggerTests(), Perpetuum.Tests.Unit

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, GetMarketState(), Perpetuum.RequestHandlers.Markets, MarketStateRequestHandler(), HandleRequest()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, CreateInfoDictionaryForProximityProbe(), GetVisibleUnits(), GetThis(), if(), UpdateVisibility()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, Perpetuum.Services.EventServices.EventProcessors, DiscordIntegrationHandler(), HandleMessage(), if()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Initialize(), Perpetuum.Zones.NpcSystem, NpcEgg, OnSummonSuccess()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, Query(), Perpetuum.Collections.Spatial, for(), while(), foreach()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, OnValidate(), CreateFromDictionary(), OnBuild(), Perpetuum.Items.Templates, ToDictionary()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogClear

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, CreateOreNPCSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements, CreateNpcBossAddSpawn(), INpcReinforcementsRepository

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, HandleRequest(), CorporationHangarFolderSectionDelete(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Size(), CalculateGridSize(), Grid, Perpetuum.Collections.Spatial

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, GetPlayer(), TryGetPlayer(), ZoneManager, Perpetuum.Zones, IZoneManager

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, GetNames(), ToEnumerable(), for(), if(), return()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, Update(), Perpetuum.Services.ExtensionService, DoGiveExtensionPointsToAccounts(), GiveExtensionPointsService, WasExtensionPointsCheckToday()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, if(), HasAccess(), return(), CheckAllowedTypesForAddAndThrowIfFailed(), foreach()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, GetBeamByDefinition(), Perpetuum.Zones.Beams, GetBeamDelay(), if()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, ToString(), PlantRule(), return(), CheckConsistency(), GetBlockingHeight()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, IBlobHandler, UpdateBlob(), ApplyBlobPenalty(), Perpetuum.Zones.Blobs

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, ISeasonService, Perpetuum.Services.Seasons, OnCharacterLogin(), RecordActivity()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, Perpetuum.Builders, Build(), builder(), AnonymousBuilder()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, if(), IsNullOrEmpty(), foreach(), Perpetuum

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, if(), GetEnablerExtensions(), ExtensionReader(), GetAllRaceExtensions(), GetCharacterDefaultExtensions()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, MissionAdminTake(), using(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, CanDeploy(), if(), Perpetuum.Deployers, AreaBombDeployer()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, foreach(), AddPresence(), CreatePresence(), if(), PresenceManager()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), PBSFeedItemsHander, HandleRequest()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, using(), Perpetuum.RequestHandlers.Standings, HandleRequest(), ForceStanding()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, if(), ApplyFieldEffect(), GetTargetsByPosition(), FieldEccmEffectGenerator(), AddProperty()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, foreach(), TryAdd(), OnPropertyChanged(), if(), catch()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, Perpetuum.Zones.RemoteControl, AddProperty(), Initialize(), RemoteControlledUnit

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, ICharacterCreditService, SetCredit(), Perpetuum.Accounting.Characters, GetCredit()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionTargetProduction(), Visit_RandomMissionTarget(), Visit_MissionTargetRunsOnZone(), Visit_MissionTarget(), Visit_MissionStructureTarget()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, PerpetuumException(), GenxyException(), CanUse(), if(), switch()

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, ConsumeAmmo(), using(), Perpetuum.Modules.Terraforming, CreateBeam(), OnAction()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, Perpetuum, LogExceptions(), catch(), if()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, PerpetuumException(), LoadItem(), Perpetuum.Items.Helpers, LoadItemOrThrow(), if()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Build(), Create(), ToDictionary(), Validate(), Perpetuum.Items.Templates

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, PBSSetConnectionWeight, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), using()

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, if(), lock(), Install(), Perpetuum.Tests.Infrastructure

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, FindSpawnPosition(), PveRiftSpawnPositionFinder(), RiftManager(), SpawnRift(), PvpRiftSpawnPositionFinder()

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, GetWinnerCorporationEid(), DestructionSAP(), AppendTopScoresToPacket(), if(), OnDead()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, StandingList(), HandleRequest(), if(), Perpetuum.RequestHandlers.Standings

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails, MassMailSend

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, PBSFacilityUpgradeNode(), EnergyStateFactory(), if(), WarmUpenergyState(), ActiveEnergyState()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, IsDefinitionDynamic(), GetDynamicTemplateDefinition(), CheckTargetForForgeAndThrowIfFailed(), OnInsertToDb()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, IntrusionEnabler(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion, foreach()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, HandleRequest(), using(), MailDeleteFolder, Perpetuum.RequestHandlers.Mails

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), TransferData()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, GetStandingForDefaultCorporations(), GetStanding(), GetStandingForDefaultAlliances(), SendStandingToDefaultAlliances(), Perpetuum.Services.Standing

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, AddNews

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, return(), Create(), Perpetuum.Containers.SystemContainers, DefaultSystemContainer

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Perpetuum.Converters, Convert(), DelegateConverter(), _converter()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, LimitedBoxContainer, AcceptVisitor(), Perpetuum.Containers, if()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, RequestStarterRobot, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, RedeemableItemActivate(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, RemoveFromContainer(), ToDictionary(), CreateTargetItem(), Perpetuum.Services.ItemShop, CheckGlobalLimit()

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition, HandleRequest(), Perpetuum.RequestHandlers.Zone, foreach()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, HandleRequest(), switch(), Perpetuum.RequestHandlers.Zone, ZoneClearLayer

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToDetailedDictionary(), ToSimpleDictionary(), Perpetuum.Services.Mail, MassMail

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, ProductionInsuranceDelete(), if(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, DecorHandler(), catch(), SetDecor(), return(), if()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, Activate(), ToDictionary(), GetTeleportDescriptions(), AcceptVisitor(), Perpetuum.Zones.Teleporting

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, Perpetuum.RequestHandlers.Production, ProductionPrototypeStart(), HandleRequest(), using()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, Perpetuum.Zones.Finders.PositionFinders, CheckResult(), GetRandomPos(), RandomWalkableOnCircle()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, using(), CorporationPayOut, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Perpetuum.Units, Build(), foreach(), UnitPropertiesUpdatePacketBuilder()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, Perpetuum.Deployers, PerpetuumException(), CanDeploy(), if(), CreateDeployableItem()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, MissionResolveTest(), if(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, UnlockedSpark(), ToDictionary(), Perpetuum.Services.Sparks, if()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, using(), SelectActiveRobot(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Insert(), if(), Perpetuum.Robots.Fitting, Update(), Delete()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, RefreshThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, PseudoThreat(), Update()

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, FittingPresetList, HandleRequest(), SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, Perpetuum.Zones, ZoneExtensions, FindContainerOrThrow(), FindContainer(), foreach()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, HandleMessage(), TryGetValidPosition(), return(), ValidateMessage(), Perpetuum.Services.EventServices.EventProcessors

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.33
Nodes (6): Channel.cs, Channel(), GetMember(), if(), SendToAll(), SendToOne()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, if(), GetTargetsByPosition(), FieldReactorStabilizerEffectGenerator(), ApplyFieldEffect(), AddProperty()

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, FromLength(), GetHashCode(), Perpetuum, ToString(), return()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), CompositeArtifactReader(), AddReader()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, using(), Perpetuum.RequestHandlers.Zone.MissionRequests, RemoveMissionStructure, HandleRequest()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, _onNext(), WeatherEventListener(), Perpetuum.Services.Weather, WeatherMonitor()

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), using(), MassMailOpen

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, if(), TileScannerAmmo(), AcceptVisitor()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, foreach(), Perpetuum.RequestHandlers.Zone, ZoneMakeGotoXY(), HandleRequest()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete(), using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, Convert(), Perpetuum.AdminTool.Common, InverseBoolConverter, ConvertBack()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, GetEnumerator(), LazyLookup(), Contains(), Perpetuum.Collections

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, Perpetuum.RequestHandlers.Missions, MissionAbort(), HandleRequest(), using()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, HandleRequest(), MissionAdminListAll(), Perpetuum.RequestHandlers.Missions, foreach()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, using(), ProductionScaleComponentsAmount(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Perpetuum.Items, Unpack(), Visit(), ItemUnpacker

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, PriceCalculator(), Visit(), if(), ItemPriceHelper(), foreach()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, ToString(), Threat(), Perpetuum.Zones.NpcSystem.ThreatManaging, Multiply()

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ForceConfirmEmail(), Account, Perpetuum.Accounting, ToDictionary()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, ToString(), PresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences, DirectPresenceConfiguration()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, Perpetuum.Groups.Corporations, HandleCorporationCommand(), switch(), GetOrAddCorporation(), Factory()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Update(), Enter(), ToRetreatIndustrialDroneAI(), ToEscortIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, PerpetuumException(), CreateFromRecord(), if(), NotImplementedException(), SparkTeleportRepository()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, TryGetMiningAmmoModifier(), CalculateValue(), AddProperty(), ApplyMiningAmountModifier(), Perpetuum.Modules

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, TryGetGameTimeMessage(), Perpetuum.Services.EventServices.EventProcessors, GetEffect(), HandleMessage(), TryGetWeatherMessage()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSNodeInfo, if()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, while(), Perpetuum.Data, ToEnumerable(), return()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, Perpetuum.RequestHandlers, StackSelection, using(), HandleRequest()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, if(), CharacterTransferCredit, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSampleDecorEnvironment, using()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.33
Nodes (6): FakeAccountRepository.cs, FakeAccountRepository(), Update(), Perpetuum.Tests.Fakes.Sessions, Insert(), GetBySteamId()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest(), PBSSetBaseDeconstruct

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, Create(), IContainerAccessChecker, Perpetuum.Containers, switch(), CheckDockedState()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, Perpetuum.Services.EventServices.EventProcessors, if(), HandleMessage(), AffectOutpostStability()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach(), CharacterList()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, if(), Perpetuum.RequestHandlers.Characters, CharacterSetAvatar, HandleRequest()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, CharacterSetNote, if(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, Perpetuum.Accounting.Characters, SetCredit(), CharacterCreditService, GetCredit()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, Init(), OnSave(), Perpetuum.Zones.PBS.ProductionNodes, AddToDictionary(), OnConnectionCreated()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, using(), Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionLineCalibrate()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), ZoneSOS()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneNpcFlockSetParameter

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, CheckBlockingAndThrow(), Perpetuum.Zones.Gates, Deploy(), GateDeployer()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, CorporationMyStandings(), Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, GangCreate()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, HandleRequest(), ChangeModule(), Perpetuum.RequestHandlers, using()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, CorporationRename(), Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, SoapClient(), if(), GetWebResponse(), using(), InvokeAsync()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, BuildCommand(), Perpetuum.Accounting.Characters, CharacterTransactionLogger, if()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, foreach(), ApplyFilter(), if(), OnOrderTypeFilterChanged(), CanRefresh()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), EnableSelfTeleport()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToDictionary(), ToString(), Perpetuum.Zones.Artifacts, Artifact()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, using(), new(), if(), while(), AutoMarketRepository()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, GetByPresence(), Init(), Perpetuum.Zones.NpcSystem.Presences, RandomFlockReader

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, if(), Perpetuum.AdminTool.Settings, ConnectionSettings, BuildConnectionString()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, LoadAllAsync(), while(), RobotTemplateRelationRepository(), Perpetuum.AdminTool.Templates

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ProductionComponent(), Perpetuum.Services.ProductionEngine, ItemResearchLevelFilter(), ProductionDecalibration(), Init()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, Perpetuum.AdminTool.NewItem, IN(), LoadCloneExtendedAsync(), LoadAsync(), for()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, ToEscortCombatDroneAI(), ToRetreatCombatDroneAI(), Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter()

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, HandleRequest(), PBSGetTerritories, GenerateTerritoryDictionary(), Perpetuum.RequestHandlers.Zone.PBS, foreach()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, FlockConfigurationBuilder(), Build(), With(), WithDefinition(), SetID()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, foreach(), LoadFromGenxy(), if(), RebuildSlots(), PopulatePicks()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, SendReimburseInfo(), HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionCancel()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, RobotEmpty, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, Perpetuum.AdminTool.AutoMarket, OnCreateBuybackOrdersChanged(), OnAmountChanged(), OnCreateSellOrdersChanged()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, using(), HandleRequest(), CorporationVoteStart, Perpetuum.RequestHandlers.Corporations

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, CorporationVoteDelete, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationHangarFolderSectionCreate()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, HandleRequest(), CorporationGetDelegates, Perpetuum.RequestHandlers.Corporations, if()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDeleteMyApplication

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, ToString(), StabilityBonusThreshold(), Perpetuum.Zones.Intrusion, ToDictionary()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, ProductionRepair(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetPlayerKiller(), GetMessage(), Perpetuum.Services.EventServices.EventMessages, NpcMessage()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, OnFlockRemoved(), OnPresenceExpired(), if(), InterzonePresence(), InterzoneRoamingPresence()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), Update(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToGatheringIndustrialDroneAI()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, using(), HandleRequest(), MailDelete, Perpetuum.RequestHandlers.Mails

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, Perpetuum.RequestHandlers, HandleRequest(), ItemCountOnZone(), if()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, HandleRequest(), using(), ProductionMergeResearchKitsMulti(), Perpetuum.RequestHandlers.Production

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, ExtensionTest(), using(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, Update(), FiniteStateMachine, Perpetuum.StateMachines, ChangeState()

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, if(), Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelLeave()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, using(), Perpetuum.RequestHandlers.Extensions, ExtensionReset, HandleRequest()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, AdminCommandData, CommandArgs(), Create(), Perpetuum.Services.Channels.ChatCommands

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, Dispose(), if(), PlayerMoveChecker(), PlayerMoveCheckQueue(), catch()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, GetNodes(), Perpetuum.Services.TechTree, CachedTechTreeInfoService(), GetGroupInfos()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, while(), IsPassable(), Build(), Perpetuum.Zones.Terrains, Generate()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GenerateConfigMissionOptions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetOptionsByRequest(), GetFinishedAndLastMissions(), GenerateRandomMissionOptions()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, Load(), if(), RelicsModule, Perpetuum.Bootstrapper.Modules

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, AddLogEntry(), WriteLog(), if(), ContainerLogger(), foreach()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, using(), ProcessCircleHardEdge(), if(), UpdateControlInfoWithinRange(), for()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, fixed(), catch(), SetKeepAlive(), Perpetuum.Network

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, EpForActivityDailyLog, Perpetuum.RequestHandlers, HandleRequest(), foreach()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, Perpetuum.RequestHandlers, HandleRequest(), SetRobotTint, using()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, Perpetuum.Items.Templates, Init(), CachedRobotTemplateReader(), GetAll()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), foreach(), CorporationHangarListAll()

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, UseItemVisitor(), Perpetuum.RequestHandlers.Zone, Visit(), if()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, GetRandomPos(), FindClosestWalkable(), Find(), Perpetuum.Zones.Finders.PositionFinders, CheckResult()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, DoTeleport(), ITeleportStrategy, Perpetuum.Zones.Teleporting.Strategies, ITeleportStrategyFactories

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.33
Nodes (6): Behavior.cs, switch(), Perpetuum.Zones.NpcSystem.AI.Behaviors, AggressiveBehavior(), RemoteControlledTurretBehavior(), Create()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, CustomRiftConfigReader(), CustomRiftConfig(), if(), GetById(), Destination()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, CollectReprocessSession(), RealMaxSlotsPerCharacter(), if(), ReprocessQuery(), Reprocessor()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, ToDictionary(), ToString(), Perpetuum.Services.Social, FriendInfo()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.33
Nodes (6): Wallet.cs, OnCommited(), Perpetuum.Wallets, ToString(), GetBalance(), Wallet()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, HandleRequest(), GetZoneConfigDictionary(), Perpetuum.RequestHandlers, GetZoneInfo()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationForceInfo, using()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, HandleRequest(), Perpetuum.RequestHandlers, GiftOpen(), using()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, ProductionReprocess(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, Perpetuum.RequestHandlers.Production, using(), HandleRequest(), ProductionRefine()

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, InactiveAI(), Enter(), ToInactiveAI(), Perpetuum.Zones.NpcSystem.AI

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, _logger(), DelegateLogger(), Log(), Perpetuum.Log.Loggers

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, foreach(), if(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, ValidateMissionObjectLocations()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), SignOut

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, HandleRequest(), RobotTemplateBuild(), using(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint, SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, if(), PBSFeedableInfo

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, DoRefresh(), Perpetuum.Services, ArtifactRefresher, Update()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, HandleRequest(), EquipAmmo(), using(), Perpetuum.RequestHandlers

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, if(), using(), RecalculatePricesAndRenewOrders(), Init(), catch()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, Perpetuum.AdminTool.Common, Convert(), LongToForegroundConverter, ConvertBack()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, GangInfo(), if(), Perpetuum.RequestHandlers.Gangs, HandleRequest()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, MailOpen, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, Perpetuum.RequestHandlers.Markets, MarketCleanUp(), foreach(), HandleRequest()

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, GangModule(), AddProperty(), Perpetuum.Modules, SetupEffect()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, if(), SentryTurretIdleAI(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, CorporationHangarSetName, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, BuildScanResultPacket(), ItemScannerModule(), ScanItems(), HandleOffensivePVPCheck(), Perpetuum.Zones.Scanning.Modules

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLine(), using(), HandleRequest()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, Perpetuum.RequestHandlers.Zone, using(), JumpAnywhere(), HandleRequest()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, CalibrationProgramCapsule(), Activate(), CalibrationCapsuleRecord(), Perpetuum.Items

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, GetAggregateFields(), Perpetuum.RequestHandlers, LoadAggregateInfos(), HandleRequest()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, InitMedicine(), if(), DecreaseMedicineAmount(), WallHealerDeployer(), return()

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, ExportScriptWindow(), Perpetuum.AdminTool.Views, InitializeComponent(), OnCloseClick()

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), ToRetreatCombatDroneAI(), ToEscortCombatDroneAI()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), RedeemableItemList()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.33
Nodes (6): Zone.cs, UpdateSessions(), if(), UpdateUnits(), MeasureUpdate(), foreach()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, if(), AcceptVisitor(), ArtifactScannerAmmo()

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, DirectionalScannerAmmo, if(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, ProcessManager(), foreach(), if(), catch(), StopProcess()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, ToString(), ToDictionary(), VolunteerCEO, Perpetuum.Groups.Corporations

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, OnAction(), OnStateChanged(), Perpetuum.Modules.EffectModules, CanApplyEffect(), AcceptVisitor()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, RegisteredPlayer(), OnPeriodOver(), AlarmSwitch(), if(), foreach()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, MarketTaxChange, HandleRequest(), using(), Perpetuum.RequestHandlers.Markets

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, using(), while(), Perpetuum.RequestHandlers, foreach(), HandleRequest()

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, LoadAveragePrice(), if(), MarketAveragePriceEntry(), Perpetuum.Services.MarketEngine

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, Perpetuum.Zones.Effects, ToDictionary(), EffectInfo()

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, NotOfTypeHolder(), if(), GetEnumerator(), foreach()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, Perpetuum.RequestHandlers.Production, ProductionSpawnComponents(), HandleRequest()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Perpetuum.Network, using(), Post()

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, LoadPackageItemsAsync(), Perpetuum.AdminTool.Packages, LoadAllPackagesAsync(), LoadSeasonUsageAsync()

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, ProductionServerInfo(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SiegeItem(), if(), SpecimenProcessingSAP(), SendProgressToPlayer()

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionLog()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, GetUnitInfo(), CombatLogHelper(), Perpetuum.Zones.CombatLogs

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, CreateRobotFittingPresetFromRecord(), DeleteById(), GetAll(), Get()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, Perpetuum.Zones.Training.Reward, GetAllRewards(), ITrainingRewardRepository

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter, Perpetuum.Services.MarketEngine, WriteRobotPrices()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, SiegeHackModule(), OnAction(), Perpetuum.Modules

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, HandleRequest(), CreateMessageToClient(), Perpetuum.RequestHandlers.Socials

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, Perpetuum.RequestHandlers.Corporations, CorporationCharacterInvite(), HandleRequest()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, GetName(), Perpetuum.Zones.Terrains.Materials, ToMaterialType()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.40
Nodes (5): IState.cs, AnonymousState(), Exit(), Enter(), Update()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.40
Nodes (5): Mill.cs, return(), if(), foreach(), EndMassProduction()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, ZoneGetBuildings, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, Perpetuum.Units, TagHelper, if()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, Perpetuum.RequestHandlers.Missions, MissionListAgents(), HandleRequest()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, ToXml(), GetExternalIPAddressRequestMessage, Open.Nat.Upnp.Messages.Requests

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, InitSelector(), Perpetuum.Zones.NpcSystem.AI, Update(), SetPrimaryDwellTime()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, Update(), IsPresenceInSpawningState(), GetSpawnPosition()

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationGetMyInfo, HandleRequest()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, LockingTimeProperty(), CalculateValue(), Perpetuum.Zones.Locking.UnitProperties

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, HandleRequest(), CharacterForceDisconnect(), Perpetuum.RequestHandlers.Characters

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, HandleRequest(), CharacterGetMyProfile, Perpetuum.RequestHandlers.Characters

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterForceDeselect()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterGetNote

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarClose()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), ChangeSessionPassword()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, Perpetuum.RequestHandlers.Characters, GetJoinChannelData(), foreach(), HandleRequest()

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, if(), OnIsLoadingChanged(), foreach(), catch()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, for(), if(), MineralDistance(), MineralExtractor()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, Perpetuum.RequestHandlers.Zone, ZoneNpcFlockKill, HandleRequest()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountGetTransactionHistory()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, IsMember(), Perpetuum.Groups.Gangs, if()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, Perpetuum.Groups.Alliances, AllianceDescription, ToDictionary()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, if(), while(), Perpetuum.AdminTool.Entities, BuildRoots()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, Perpetuum.RequestHandlers, ProximityProbeGetRegistrationInfo(), HandleRequest()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, GetNext(), Perpetuum.Selectors, ModuloBasedSelector()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentListContent, HandleRequest()

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, HandleRequest(), AllianceGetDefaults(), Perpetuum.RequestHandlers

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, foreach(), if(), catch(), SetStatus()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, ISelector, Perpetuum.Selectors, GetNext()

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, Perpetuum.AdminTool.Common, BindingProxy, CreateInstanceCore()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, ISocialService, Perpetuum.Services.Social, GetCharacterSocial()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetAll()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, HandleRequest(), Extension(), Perpetuum.RequestHandlers.Extensions, using()

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, IPlantHarvester, HarvestPlant()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, IProductionDataAccess, GetDecalibration(), Perpetuum.Services.ProductionEngine

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, LiquidLayer(), AcceptVisitor()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ToDictionary(), ItemResearchLevel, Perpetuum.Services.ProductionEngine

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, for(), Perpetuum.Services.MissionEngine, TestOne(), catch()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, GetResearchLevels(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, Perpetuum.RequestHandlers.Production, ProductionFacilityOnOff(), HandleRequest()

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, LookUpContainerForMissionDeliverItems(), if(), DeliverMissionByTargetList(), foreach()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionCPRGInfo()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Perpetuum.Zones.Movements, foreach(), Update(), Start()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, BuildCommand(), Perpetuum.Accounting, AccountTransactionLogger

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, DeleteById(), IFittingPresetRepository, Perpetuum.Robots.Fitting

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, CorporationApply(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), catch(), ArgumentOutOfRangeException(), TimeoutException()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, GetWithItems(), if(), GetFromStructure(), ContainerHelper()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, ToDictionary(), Perpetuum.Services.MarketEngine, MarketTaxChangeLogEvent()

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetCorporation(), SetItem(), SetInvolvedCorporation(), SetContainer()

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentUnmonitor

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, MailSend, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, HandleRequest(), CorporationDocumentRent, Perpetuum.RequestHandlers.Corporations

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailNewCount

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, HighScore(), if(), SendHighScoreToPlayer(), CreateHighScoreFromRecord()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, CheckAccess(), if(), Visit(), ContainerAccessChecker()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, OnNext(), GameTimeObserver(), Perpetuum.Services.Daytime

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), HandleRequest_old()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGlobalMute

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, IIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetCharacter(), SetInvolvedCharacter(), Perpetuum.Accounting.Characters

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, Perpetuum.AdminTool.Editing, IPendingChange, ToSql()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, ChangeApplier(), Perpetuum.AdminTool.Editing, ExecuteAsync()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, ISparkExtensionsReader, Perpetuum.Services.Sparks, GetAllBySparkID()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, CreateDeployableItem(), ProximityProbeDeployer(), Perpetuum.Zones.ProximityProbes

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), IArtifactGenerator

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Perpetuum.Services.EventServices, Upsert(), IDiscordPinStateRepository

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, Perpetuum, for(), return()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, SocialFriendRequest, HandleRequest(), Perpetuum.RequestHandlers.Socials, switch()

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, HandleRequest(), ServerShutDownState(), Perpetuum.RequestHandlers

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, ZoneSelfDestruct(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, if(), GetExternalIPAddressResponseMessage(), Open.Nat.Upnp.Messages.Responses

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, GetNode(), Open.Nat.Upnp, ResponseMessageBase()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelListAll()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Load(), ZoneRequestHandlersModule, Perpetuum.Bootstrapper.Modules

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, HandleRequest(), CharacterSettingsSet, Perpetuum.RequestHandlers.Characters

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, ProductionLineList(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, HandleRequest(), ProductionRefineQuery(), Perpetuum.RequestHandlers.Production

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, Perpetuum.Units, ICoreRecharger, RechargeCore()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, if(), foreach(), SetPauseInFacility(), NotifyClient()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, OnCommited(), if(), Perpetuum.Data, catch()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, ToDictionary(), Perpetuum.Accounting, EpForActivityLogEvent()

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, while(), Perpetuum, if()

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, GetTradeInfo(), ToDictionary(), Perpetuum.Services.Trading, ItemTradeInfoBuilder

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditPayments(), AccountCreditHandler(), if(), ProcessCreditQueue()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, IRequest, Perpetuum.Host.Requests, IZoneRequest

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorRemoteRepairAmountProperty(), CalculateValue()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, CorporationBulletinDelete(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, Perpetuum.Zones.Intrusion, ToString(), SAPInfo()

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, CreateAndConfigureRcu(), Perpetuum.Modules, SetupEffect(), if()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Perpetuum.Bootstrapper.Modules, MtProductsModule, Load()

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, Perpetuum, LoggerCache(), ILoggerCache

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, GetHighScores(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.40
Nodes (5): IntRange.cs, return(), GetHashCode(), Perpetuum, if()

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, IntrusionSetPauseTime, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, ZoneSwitchDegrade, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, Perpetuum.RequestHandlers, HandleRequest(), GoodiePackList()

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, Perpetuum.RequestHandlers.Intrusion, BaseGetOwnershipInfo, HandleRequest()

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), GetNonPersistentArtifactIds(), foreach()

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationMemberRoleHistory()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Visit(), Perpetuum.EntityFramework, IEntityVisitor

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, if(), switch(), OnRepair(), OnAction()

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, ZoneCreateIsland, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, IRiftManager, Perpetuum.Services.RiftSystem, Update()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, HandleRequest(), ZoneNpcFlockNew(), Perpetuum.RequestHandlers.Zone

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, Dispose(), Perpetuum.Tests.Infrastructure, PerpetuumStaticsFixture()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, CreateAndConfigureRcu(), if(), SetupEffect(), Perpetuum.Modules

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.40
Nodes (5): FakeAccountRepository.cs, GetAll(), Get(), Delete(), GetAccessLevel()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, HandleRequest(), ZoneUpdateStructure, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, GetCapacityInfo(), ToDictionary(), IsEnoughCapacity(), if()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, CharacterRemoveFromCache, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, Perpetuum.RequestHandlers, ServerShutDown(), HandleRequest()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, GetNextID(), IntIDGenerator(), Perpetuum.IDGenerators

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, LoadAccount(), Perpetuum.RequestHandlers, SignIn()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, HandleRequest(), Perpetuum.RequestHandlers, SetMaxUserCount()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, ServerShutDownCancel(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, if(), GetModifiers(), Perpetuum.Modules, Init()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, foreach(), Perpetuum, if()

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, HandleRequest(), AllianceRoleHistory, Perpetuum.RequestHandlers

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, VolunteerCEORepository(), if(), GetAll(), PerpetuumException()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, InitSelector(), Perpetuum.Zones.NpcSystem.AI, SentryTurretCombatAI()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValue(), ToString()

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningAmmo(), if(), MiningCycleTimeModifierProperty(), MiningAmmoModifier()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView(), OnAddItemClick(), Perpetuum.AdminTool.Views

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, GetSpecificPortMappingEntryRequestMessage()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, Roll(), PinToString(), Perpetuum.Services.Looting

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, ToString(), FlockConfiguration()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, ZoneSetQueueLength, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, GetSetIdsForDefinition(), GetThresholds(), Perpetuum.Robots.EquipmentSets, Init()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, Perpetuum.RequestHandlers.Channels, ChannelJoin(), HandleRequest()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, The_recalculation_runs_inside_a_transaction(), Perpetuum.Tests.Regression, Both_statements_run_and_in_order(), The_cache_reload_runs_outside_any_transaction()

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, foreach(), Perpetuum.Services.Sparks, Get(), CreateSparkFromRecord()

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Load(), Perpetuum.Bootstrapper.Modules, SeasonModule

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Remove(), Perpetuum.Collections.Spatial, QuadTreeItem()

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, DeselectCharacter(), HasFreeSlot(), Perpetuum.Services.Sessions

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, IArtifactLootGenerator, GenerateLoot()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Perpetuum.Items, Activate(), Paint()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, if(), Perpetuum.Services.Relay, SendStateToClient(), ConfigOnlyAllowAdmins()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, foreach(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), using()

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, Perpetuum.Services.Relay, ILoginQueueService, EnqueueAccount()

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ProductionRefreshInfo, Perpetuum.Services.ProductionEngine, ToString()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, ProxyBuilder(), Build(), Perpetuum.Builders

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Perpetuum.Builders, Build(), IBuilder

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, Perpetuum, if(), return()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, if(), Perpetuum, return()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, ReloadStandingForCharacter()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, foreach(), Perpetuum.Zones.Scanning.Results, Create(), Build()

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, PerpetuumException(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, TransportAssignmentList, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, ContainsZone(), foreach(), if(), GetZone()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, PbsModule

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, GetTargets(), Perpetuum.Zones.Effects, NoxEffect

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateGarder, HandleRequest()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, MissionEventInfo(), IsDefinitionMatching(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, ToDictionary(), Points(), Perpetuum.Services.TechTree

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, ProductionFacilityInfo(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Get(), Contains(), Perpetuum.Services.Sessions, ISessionManager

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, if(), PBSEgg(), DoSummon(), SetStartCore()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Format(), DefaultLogEventFormatter, switch(), Perpetuum.Log.Formatters

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentRegisterList

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, return(), Remove(), ToInsertString(), Perpetuum

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentList

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, return(), EconomyRepository(), if(), using()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, ZoneSetPlantsMode, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, YellowPagesDelete(), HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, HandleRequest(), ServerInfoGet(), Perpetuum.RequestHandlers.AdminTools

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), TriggerMissionStructure

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DisplaySpots(), DrawResultOnBitmap(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, GetCommandByText(), Commands(), Perpetuum

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, Perpetuum.Services.ProductionEngine, ProductionItemInfo(), ToDictionary()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, Perpetuum.RequestHandlers.Channels, ChannelGetBannedMembers(), HandleRequest()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationLogHistory

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, Perpetuum.AdminTool.NewRobot, RobotTemplateRelationData(), LoadFromClone()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, ToDictionary(), HighScore(), Perpetuum.Services.HighScores

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, GetResearchLevel(), GetCalibrationDefault(), foreach(), if()

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, Perpetuum.AdminTool.Packages, OnSelectedPickItemChanged(), if()

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Terrain, Perpetuum.Zones.Terrains, GetLayerByType(), GetMaterialLayer()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, IZoneEffectRepository, GetZoneEffects(), Perpetuum.Zones.Effects.ZoneEffects

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, MissionsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, Perpetuum.Zones.Effects, SelfDestructCountdownEffect, OnRemoved()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, TechTreeInfo(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinList()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, GetEpForNpc(), if(), Perpetuum.Zones.NpcSystem

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, if(), DoStrictDefinitionFlocks(), DoSelectNpcsFromPool(), CreateAndAddFlock()

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, AllianceGetMyInfo, Perpetuum.RequestHandlers, HandleRequest()

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Collect(), Perpetuum.Services.ProductionEngine, if(), Factory()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, HandleRequest(), MarketTaxLogList, Perpetuum.RequestHandlers.Markets

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinEntry()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, MarketListFacilities(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, Perpetuum.RequestHandlers.Markets, MarketGetMyItems(), HandleRequest()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, TransportAssignmentRunning, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, Clear(), OnPropertyChanging(), if(), Perpetuum.EntityFramework

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, Perpetuum.RequestHandlers.Characters, CharacterGetZoneInfo, HandleRequest()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, CreatePortMappingRequestMessage(), ToXml()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, Perpetuum.AdminTool.Templates, RobotTemplateEditorEntity, EntityAttributeFlags()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesGet(), HandleRequest()

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), if()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator, Compute(), Perpetuum.Robots.EquipmentSets

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters, Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, ChannelBan(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, Perpetuum.RequestHandlers.Sparks, using(), foreach(), HandleRequest()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, ConsoleLogger(), Log(), Perpetuum.Log.Loggers

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Dispose(), BufferedLogger(), Perpetuum.Log.Loggers, Log()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, AutoActivatedTypesModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, ToDictionary(), Perpetuum.Groups.Corporations, CorporationAlias()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarRentPrice

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, CorporationInfoFlushCache, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, HandleRequest(), CorporationInfo, Perpetuum.RequestHandlers.Corporations

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, CorporationNameHistory, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, Perpetuum.RequestHandlers.Corporations, CorporationListMyApplications, HandleRequest()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelSetMemberRole()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, SparkExtension, Perpetuum.Services.Sparks, ToDictionary()

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, CharactersOnline(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, Perpetuum.RequestHandlers, ServerMessage, HandleRequest()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Find(), IFinder, Perpetuum

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.40
Nodes (5): Trade.cs, Trade(), if(), foreach(), TransferCredit()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, ToDictionary(), Perpetuum.Services.Standing, StandingLogEntry

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, UnitOptionalProperty(), PropertyOnPropertyChanged(), Perpetuum.Units

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, IRobotTemplateRepository, DeleteByID(), Perpetuum.Items.Templates

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, GetCommands, Perpetuum.RequestHandlers, HandleRequest()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, if(), WriteMiningLogToSql(), MiningLogHandler(), foreach()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailNewCount

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, Clear(), IDynamicProperty, Perpetuum.EntityFramework

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.40
Nodes (5): ConnectionActivity.cs, IsSilentForLongerThan(), Perpetuum.Network, Touch(), ConnectionActivity()

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, using(), GenerateHeat(), foreach(), OnGathererMaterial()

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, Perpetuum.Zones.PBS, PBSEventArgs(), NodeAttackedEventArgs()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, foreach(), CountPlants(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, Perpetuum.RequestHandlers, HandleRequest(), GetEnums

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, HandleRequest(), Perpetuum.RequestHandlers, GetMyHighScores()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, TeleportToZoneObject, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentContainerInfo

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, Perpetuum.AdminTool.Export, IfNotExistsInsert(), DeclareIdVar()

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, SendPackets(), Perpetuum.Zones, foreach()

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionPrerequireList()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.40
Nodes (5): Effect.cs, foreach(), Effect(), OnRemoved(), if()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, Perpetuum.Units, GetLineOfSight(), IUnitVisibility

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsCommandBotPrimaryLock(), IsHostile(), if(), CombatDrone()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, ProductionFacilityDescription(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, ToDictionary(), Perpetuum.Zones.PunchBags, PunchBag

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketRawMaterialsView(), InitializeComponent()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, ProductionResearchQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, Perpetuum.RequestHandlers, HandleRequest(), MtProductPriceList()

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, Perpetuum.Zones.NpcSystem.Flocks, AddDebugInfoToDictionary(), ISmartCreatureGroup

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, AttackCombatDroneAI(), ReturnToHomePosition(), if(), WriteLog()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, foreach(), StartRetreatPath(), if(), FleeAI()

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, Perpetuum.Items, CalculateValue(), InfoProperty()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, MissionReloadCache(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Perpetuum.Log, Log(), ILogger

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnValidate(), if(), OnBuild(), ItemTemplate()

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Format(), Perpetuum.Log, ILogEventFormatter

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, OnBuild(), foreach(), Perpetuum.Items.Templates, if()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, SetWithAbsoluteExpiration(), return(), Set(), if()

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, TeleportQueryWorldChannels

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, AttackHostile(), ToInactiveAI(), Exit(), WriteLog()

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, MarketGetAveragePrices, HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, DrawRamp(), for(), if(), foreach()

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, FreeRoamingPathFinder(), if(), catch(), Node()

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, CorporationMember, Perpetuum.Groups.Corporations, ToDictionary()

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, Perpetuum.RequestHandlers.Markets, MarketCreateGammaPlasmaOrders(), HandleRequest()

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, SendOnlineStateToFriends(), Perpetuum.Services.Social, FilterWhoBlockedMe()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, Perpetuum.AdminTool.NewRobot, LoadChassisBonusesAsync(), RobotTemplateRelationData(), if()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, HandleRequest(), CorporationVoteList, Perpetuum.RequestHandlers.Corporations

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), AlarmStart

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, TeleportList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, IConverter, Convert(), Perpetuum.Converters

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, CorporationRoleHistory(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, Perpetuum.Services.ProductionEngine, NextRoundProduction(), DoNextRound()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, HandleRequest(), FreshNewsCount, Perpetuum.RequestHandlers

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Save(), ICombatLogSaver, Perpetuum.Zones.CombatLogs

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, ProductionInsuranceList, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, catch(), if(), OnPropertyChanged(), TryAdd()

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), Update(), Enter()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, if(), GetByLevel(), BuildConstructionAmmoLoot(), return()

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionReprocessQuery()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, HandleRequest(), MarketGetState(), Perpetuum.RequestHandlers.Markets

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, Build(), StripPartRefKeys(), RawSqlChange(), Perpetuum.AdminTool.NewRobot

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, Perpetuum.RequestHandlers.Production, ProductionInsuranceQuery(), HandleRequest()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, Perpetuum.Zones.Terrains, if(), OnUpdating(), for()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, HandleRequest(), Quit, Perpetuum.RequestHandlers

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Perpetuum.Timers, if(), Update(), Reset()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionSetInsurance

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, ICustomDictionary, GetDictionary(), catch(), Perpetuum

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, OnProcessOutputPacketData(), OnProcessReceivedRawData(), for(), Perpetuum.Network

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, CalculateValue(), Perpetuum.Items.Ammos, AmmoProperty()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionGetPointParameters()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, CategoryFlagsNode, ContainsOrEquals(), ParentOf(), Perpetuum.AdminTool.Entities

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Load(), RequestHandlersModule, Perpetuum.Bootstrapper.Modules

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneGetPlantsMode

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Contains(), Position(), ToArea(), Diagonal()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, CreateUpdatePacket(), Perpetuum.Services.Weather, getWeatherState(), Update()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, RawSqlChange(), ToSql(), Perpetuum.AdminTool.Editing

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, CombineHashCodes(), return(), Perpetuum

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, CharacterClearHomeBase, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, TransferToConnections(), AddToDictionary(), Perpetuum.Zones.PBS, ICorePumpHandler

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, HandleRequest(), ItemCount(), Perpetuum.RequestHandlers

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, CorporationCancelLeave(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, Perpetuum.Accounting, AccountTransactionLogEvent(), ToDictionary()

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, ToXml(), DeletePortMappingRequestMessage(), Open.Nat.Upnp.Messages.Requests

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder(), Perpetuum.Units, Build()

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, Open.Nat.Upnp.Messages.Requests, ToXml(), GetGenericPortMappingEntry()

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder(), Perpetuum.Zones.Locking.Locks, Build()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, if(), RequiresGameRootFactAttribute(), Perpetuum.Tests.Integration.Infrastructure

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, HandleRequest(), ZoneEnvironmentDescriptionList, Perpetuum.RequestHandlers.Zone

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, ZoneEntityChangeState, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, _onCompleted(), _onRollback(), Create(), AnonymousEnlistmentNotification()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawAllTargetsOnZone(), DrawEntriesOnBitmap(), foreach(), if()

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, ZoneDebugLOS, Perpetuum.RequestHandlers, HandleRequest()

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, GetAllByAccount(), Perpetuum.Accounting.Characters, ICharacterProfileRepository

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, SparkList()

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, GetPlayerByCharacterId(), GetPrimaryLockedTileOrThrow(), TryGetPlayer(), if()

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, Perpetuum.Threading, _dispose(), AnonymousDisposable()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, for(), if(), ZoneEnvironmentHandler(), CollectEnvironmentFromPosition()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, HandleRequest(), CharacterTransactionHistory, Perpetuum.RequestHandlers.Characters

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, ComputeChanges(), StringEqualsNullSafe(), Perpetuum.AdminTool.Editing, ComputeDeleteChanges()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Gangs, PerpetuumException()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, TransportAssignmentLog, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, SelectRandomFlockByPresence(), IRandomFlockSelector, Perpetuum.Zones.NpcSystem.Presences

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, ChannelSetPassword(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, Perpetuum.Items.Templates, OnBuild(), OnValidate(), Create()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, HarvestLogHandler(), if(), WriteHarvestLogToSql(), foreach()

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionForceEnd()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), IZoneUnitReader

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionData()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountEpForActivityHistory()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, return(), if(), Node(), NormalRoamingPathFinder()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, Perpetuum.Modules, OnAction(), AcceptVisitor(), AddProperty()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Create(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGeneratorFactory

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, HandleRequest(), Perpetuum.RequestHandlers, MineralScanResultList

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, HandleRequest(), NewsCategory(), Perpetuum.RequestHandlers

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, ZonePBSTest, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, CorporationTransactionHistory, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, public(), Perpetuum.AdminTool.NewItem, CloneExtendedData

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, CharacterCorporationHistory, Perpetuum.RequestHandlers, HandleRequest()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, if(), ExplosionRadiusProperty(), MissileWeaponModule(), AddProperty()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, SpawnPortalMessage(), Perpetuum.Services.EventServices.EventMessages, ToString()

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, ProductionDecalibration(), Perpetuum.Services.ProductionEngine, DistortionMultiplier()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDecorAdd()

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, CreateDeployableItem(), FieldReactorStabilizerEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, HandleRequest(), RelayOpen(), Perpetuum.RequestHandlers

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): StaleOnlineFlags.cs, StaleOnlineFlags.cs, Perpetuum.Services.Sessions, if(), ClearForAccount()

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, foreach(), GenerateLoot(), ArtifactLootItems()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, HandleRequest(), ZoneGetQueueInfo, Perpetuum.RequestHandlers.Zone

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, MailList, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, HandleRequest(), CorporationDocumentConfig(), Perpetuum.RequestHandlers.Corporations

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.40
Nodes (5): Behavior.cs, NeutralBehavior(), RemoteControlledDroneBehavior(), Behavior(), PassiveBehavior()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, Perpetuum.AdminTool.ViewModels, CanRefresh(), EconomyMoneySupplyViewModel(), RefreshAsync()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Perpetuum.Services.ExtensionService, CleanUpPayingCustomersService, Update()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.40
Nodes (5): Chat.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, catch()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetHomeBase

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, BuildCommand(), EpForActivityLogger, Perpetuum.Accounting

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, HandleRequest(), CorporationListApplications, Perpetuum.RequestHandlers.Corporations

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, ISapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers, CreateSapAttackersSpawn()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), MissionArtifactReader()

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, HandleRequest(), CharacterSetMoodMessage, Perpetuum.RequestHandlers.Characters

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, CorporationBulletinDetails(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, CorporationAcceptApplication, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, HandleRequest(), ChannelRemoveBan(), Perpetuum.RequestHandlers.Channels

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, if(), AddRobotTemplateMergeAsync(), AddChassisBonusAsync(), foreach()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelList()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, ConvertTo(), IConvertible

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ToDictionary(), SafeSpawnPoint

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, HandleRequest(), ZoneListPresences, Perpetuum.RequestHandlers.Zone

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEffects()

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, FeedWithItems(), PBSMiningTower, Perpetuum.Zones.PBS.EffectNodes

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, GetDistances, HandleRequest()

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, SignInRequestHandler(), HandleRequest(), Perpetuum.RequestHandlers, LoadAccount()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, SendUpdateToOwner(), CheckParentRobotAndThrowIfFailed(), if(), CheckParentRobot()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, SocialGetMyList, Perpetuum.RequestHandlers.Socials, HandleRequest()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, Perpetuum.Zones.Locking, VisitLock(), BuildPacket(), VisitUnitLock()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, ChannelTypesModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.40
Nodes (5): MappingException.cs, GetObjectData(), if(), Open.Nat.Exceptions, ArgumentNullException()

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), MissionGetSupply

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, Perpetuum.Collections, GetRandom(), Add(), WeightedCollection

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, Perpetuum.Services.Insurance, ToDictionary(), InsurancePrice

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, IGameTimeService, Perpetuum.Services.Daytime, GetCurrentDayTime()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, if(), while(), using(), NewItemRepository()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, Perpetuum, if(), GetCallStack()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, RelayClose(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, LoadEnvironmentSql(), ConvertTilesToList(), EntityEnvironmentDescription(), Perpetuum.Zones.Environments

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, EntityEnvironmentDescription, ToDictionary(), Perpetuum.Zones.Environments

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Perpetuum.Robots, Build(), GetOrThrow(), Robot

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), EffectsModule

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, SparkTeleport, ToDictionary(), Perpetuum.Services.Sparks.Teleports

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinNewEntries(), HandleRequest()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Perpetuum.Log.Loggers, Log(), NullLogger

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, OnTargetScanned(), GetProbability(), if(), OnAction()

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, EPBonusEvent(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, GetAccountsWithCharacters(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, GetDecalibration(), ProductionDataAccess(), foreach(), if()

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinStart(), HandleRequest()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, GetSuppliedItem(), ItemSupply(), if(), foreach()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, for(), NpcReinforcements(), NotImplementedException(), GetNextPresence()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, CreateNewCharacter(), _characterFactory(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, SetupEffect(), if(), OnApplyingEffect(), EffectModule()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, Perpetuum.RequestHandlers.Missions, MissionListRunning(), HandleRequest()

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationGetReputation()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, CompareTo(), AddIndustrialValue(), return(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, Perpetuum.RequestHandlers.Production, ProductionRepairQuery(), HandleRequest()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, Execute(), SaveMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Update(), Perpetuum.Zones.Terrains, Stop(), Factory()

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute(), DeleteMineralNode()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, OnAfterPropertyChanging(), Perpetuum.Units.UnitProperties, ArmorMaxProperty()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarListOnBase

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarLogList

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, GiveExtensionPointsToAccounts(), if(), InformAffectedCharacters(), foreach()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, HandleRequest(), CharacterDeselect(), Perpetuum.RequestHandlers.Characters

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, CharacterCorrectNick(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelSetTopic()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCancelEnterQueue

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, CharacterProfile, Perpetuum.Accounting.Characters, ToDictionary()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, Execute(), ILayerAction

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, CharacterListNpcDeath, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, DataRecordStepper(), Perpetuum.Data, IDataRecordStepper

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, Open.Nat.Upnp, UpnpNatDeviceInfo(), if()

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetBlockTrades

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Perpetuum.Zones.Artifacts.Scanners, Scan(), IArtifactScanner

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, OnPropertyChanging(), CalculateValue(), Perpetuum.Units.UnitProperties, CalculateArmorByPercentage()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionQueryLineNextRound()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionMergeResearchKitsMultiQuery()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, IPBSEventHandler, Perpetuum.Zones.PBS, HandlePBSEvent()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, MailEventReport(), SendWelcomeMail(), SendMail(), if()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketSetState()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, Perpetuum.Zones, UseItem(), IUsableItem

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, MarketItemList(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll(), IInterzonePresenceConfigurationReader

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Perpetuum.Collections.Spatial, Cell(), ToString()

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, GetGangMembersByGangId(), Perpetuum.Zones, GetAlliedTurretsByPlayers(), foreach()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, LazyDictionary(), Remove(), Add(), GetEnumerator()

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, HandleRequest(), GetStandingForDefaultAlliances(), Perpetuum.RequestHandlers.Standings

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators, FieldStealthEffectGeneratorDeployer()

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.40
Nodes (5): Creature.cs, UpdateVisibility(), if(), SelectOptimalLockIndustrialTargetFor(), OnUnitTileChanged()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfigurationRepository, GetAllByPresence()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), MaxTargetingRangeProperty()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionComponentsList()

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, PBSDeployer(), Perpetuum.Zones.PBS, CreateDeployableItem()

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, OreLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor()

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, foreach(), PseudoThreatManager(), CleanExpiredThreats(), lock()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, CalculateValue(), GeoScannerAmmo(), Perpetuum.Zones.Scanning.Ammos, AddProperty()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, SendVolunteerStatusToMembers(), VolunteerCEOService(), GetExpiredVolunteers(), if()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, Perpetuum.RequestHandlers.Zone, ZoneSetPlantSpeed, HandleRequest()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailList

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Perpetuum.Items.Extensions, Combine(), PropertyModifierCollection()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, ToBytes(), Perpetuum, IMessage

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorDamageProperty(), CalculateValue()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, NullArtifactGenerator, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, Perpetuum.RequestHandlers.Zone, ZoneMoveUnit(), HandleRequest()

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, Perpetuum.RequestHandlers.Channels, ChannelTalk(), HandleRequest()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), foreach()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionGetPauseTime

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionStabilityLog()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, HandleRequest(), GetStabilityBonusThresholds, Perpetuum.RequestHandlers.Intrusion

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, HandleRequest(), GetIntrusionPublicLog, Perpetuum.RequestHandlers.Intrusion

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, ServerInfoSet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, HandleRequest(), UseItem, Perpetuum.RequestHandlers.Zone

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, HandleRequest(), Perpetuum.RequestHandlers.Trades, TradeCancel()

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, Perpetuum.Services.TechTree, TechTreeGroupInfo, ToDictionary()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades, HandleRequest()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, HandleRequest(), CorporationDocumentMonitor, Perpetuum.RequestHandlers.Corporations

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, Perpetuum.AdminTool.Data, return(), catch()

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, HandleRequest(), CorporationDocumentRegisterSet, Perpetuum.RequestHandlers.Corporations

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.40
Nodes (5): Turret.cs, if(), Turret(), LockHostile(), IsHostile()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, GetByPresence(), IRandomFlockReader

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, foreach(), OnIsLoadingChanged(), OnPropertyChanged(), TotalOut()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, GetNominalExtensionPoints(), Perpetuum.Services.ExtensionService, ExtensionPoints

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, ZoneServerMessage, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, OnUpdate(), Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitterUnit

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, Perpetuum.RequestHandlers, ProximityProbeList(), HandleRequest()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, Perpetuum.RequestHandlers.Sparks, SparkTeleportList(), HandleRequest()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, HandleRequest(), ExtensionLearntList, Perpetuum.RequestHandlers.Extensions

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.TechTree, foreach()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, HandleRequest(), SendInfoToCorporation(), Perpetuum.RequestHandlers.TechTree

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, HandleRequest(), CharacterSetCredit, Perpetuum.RequestHandlers.Characters

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, switch(), foreach(), GetArtifacts()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, Perpetuum.RequestHandlers.RobotTemplates, using(), HandleRequest(), SendRobotTemplateListWhenTransactionCompleted()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, StandingHistory(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, DecorCategoryList, Perpetuum.RequestHandlers, HandleRequest()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, Perpetuum.RequestHandlers, SystemInfo, HandleRequest()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Load(), IntrusionsModule, Perpetuum.Bootstrapper.Modules

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, AcceptVisitor(), if(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, LongIDGenerator, Perpetuum.IDGenerators, GetNextID()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneDisplayMissionSpots()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, ZoneRemoveObject(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnCompleted(), Create(), OnNext(), OnDispose()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, ProductionGetInsurance, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, foreach(), if(), Perpetuum.Data

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.40
Nodes (5): FakeSessionManager.cs, Get(), Contains(), Add(), Perpetuum.Tests.Fakes.Sessions

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, ConvertTo(), ToDictionary(), CorporationApplication(), GetAllByCorporation()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, AccountList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, Perpetuum.Units.UnitProperties, CalculateValue(), DetectionStrengthProperty()

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Perpetuum.Items, EPBoost, Activate()

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, Perpetuum.Deployers, ItemDeployerHelper(), GetDeployerItemDefinition()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, Perpetuum.Items, DefaultItemPropertyModifiers(), GetPropertyModifiers()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, HandleRequest(), Perpetuum.RequestHandlers, PBSGetLog

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, HandleRequest(), ProductionPrototypeQuery(), Perpetuum.RequestHandlers.Production

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, using(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Markets

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, ZoneRequest(), Request, Perpetuum.Host.Requests

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Update(), Perpetuum.Host, if(), Stop()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGenerator, Generate()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, IArgument, Check(), Perpetuum

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetAvailablePoints()

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, BeamPacketBuilder(), Perpetuum.Zones.Beams, Build()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, UpdatePoints(), GetAvailablePoints(), Perpetuum.Services.TechTree, AddAvailablePointsToDictionary()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.40
Nodes (5): Hostile.cs, AddThreat(), return(), Perpetuum.Zones.NpcSystem.ThreatManaging, CompareTo()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorArmorMaxProperty()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, EventMessageSimple(), GetMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, if(), ConsumeAmmo(), Perpetuum.Zones.PBS, OnAction()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelKick()

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, AnonymousObservable(), Perpetuum.Reactive, _onSubscribe()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelMyList()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): GZip.cs, Perpetuum, Decompress(), fixed()

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, Select(), CorporationData(), if()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, RandomWalkableAroundPositionFinder(), if(), for()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, PerpetuumException(), if(), GetRobotInfo()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, Perpetuum, if()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, ILogEvent, Perpetuum.Log

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, if(), Flush(), OnFlushing()

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, RobotComponentTemplate(), foreach(), if()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, RobotTemplate(), foreach(), if()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, UpdateStatus(), if(), catch()

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, if(), CellCoord(), Equals()

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, Perpetuum.AdminTool.Economy, EconomySnapshotRow

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, ToHumanTimeString(), if(), Multiply()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, MtProduct, Perpetuum.Accounting

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, Perpetuum.Groups.Corporations, IVolunteerCEORepository

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, Perpetuum.Units, ExpiringLosHolder()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSGetNetwork

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, Perpetuum.AdminTool.EquipmentSets, AggregateFieldPickItem

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, RiftsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, SeasonRepository(), SendMessageToAll(), if()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, while(), Perpetuum.Players, Update()

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, CreateNewSteamAccount(), SteamListAccounts(), if()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), using()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, RefreshDerivedAsync(), foreach(), if()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, RobotLeg(), Perpetuum.Robots

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketRawMaterialRow

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderRow

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, LogTransaction(), ItemDeployer(), Deploy()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, ToRange(), Perpetuum

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, if(), LoadFromDb(), CharacterSocial()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, Equals(), if(), DateTimeRange()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, GetByName(), Perpetuum.Items.Templates

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, Perpetuum.Zones, AddDynamicPresenceToPosition()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, GetMostHatedHostile()

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, Perpetuum.EntityFramework, IEntity

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, AbortMissionByRequest()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, foreach(), Build(), Perpetuum.AdminTool.Editing

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, NewRobotRepository(), while(), ChassisBonusRow()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, Perpetuum.AdminTool.Economy, EconomyVelocityRow

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, RemoteChannelEventHandler(), Perpetuum.Zones.RemoteControl, Equals()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, Perpetuum.Host, GetLastOnline()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, MarketInfoService(), Perpetuum.Services.MarketEngine

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, SendStandingToDefaultCorps(), if(), GetStandingServerEntityToPlayerHierarchy()

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, CreateDeployableItem(), if(), Perpetuum.Zones.Teleporting

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, OnEffectRemoved(), GetTargetsByPosition(), if()

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, if(), ToDictionary(), DynamicCalibrationProgram()

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, if(), MineralScanResultBuilder(), for()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, Perpetuum.Zones.Finders, IPositionFinder

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, AddReactorInfo(), PBSReactor(), if()

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, IRobotTemplateRelation, Perpetuum.Items.Templates

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, Perpetuum.AdminTool.Views, EconomySinkEffectivenessView()

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, foreach(), if(), PassableMapBuilder()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): NewRobotDialog.xaml.cs, PickAttributeInventory_Click(), PickAttributeLeg_Click(), if()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, Perpetuum.Tests.Infrastructure, PerpetuumStaticsCollection

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, CalculateBarrier(), BarrierInfo(), TerraformableAltitude()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnPickAttributeClick(), if(), OnRemoveStatClick()

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, Perpetuum.Units, UnitUpdatedEventArgs

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, NatDeviceNotFoundException(), Open.Nat.Exceptions

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, ItemPropertyModifier(), if(), InterlockedAddWithOverflowCheck()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, SparkRepository(), if(), GetAll()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateICSCoin(), CreateUniversalCoin(), Coin()

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, RobotTemplateRelation, Perpetuum.Items.Templates

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, Create(), RobotInventoryTemplate(), OnValidate()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Update(), SupportModuleActivator(), Perpetuum.Zones.NpcSystem.AI

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, if(), EscortIndustrialDroneAI(), WriteLog()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, DiscoveryResponseMessage(), Open.Nat.Upnp

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, if(), CreateArtifactScanner(), Perpetuum.Zones.Artifacts.Scanners

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, if(), foreach(), MissionFilter()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketNicFlowRow

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, MobileStrongholdTeleport(), CheckDeploymentAndThrow(), if()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Encode(), Open.Nat.Upnp.Messages

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, if(), CheckDeploymentAndThrow(), MobileWorldTeleport()

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, Perpetuum.Zones.Locking, VisitUnitLock(), VisitTerrainLock()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView(), Perpetuum.AdminTool.Views

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, Perpetuum.AdminTool.ViewModels, ConfirmSqlViewModel()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): NewItemDialog.xaml.cs, PickPrototypeAttribute_Click(), PickCalibrationAttribute_Click(), if()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, Visit(), TradeItem(), AddItemTradeInfo()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2443 - "Entity (Community 2443)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, Perpetuum.Zones.PunchBags, PunchBagDeployer()

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, if(), HomingAI(), WriteLog()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, IsInRange(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, OnSpawned()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, PvpZone(), Perpetuum.Zones

### Community 2447 - "Entity (Community 2447)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, Perpetuum.Zones.NpcSystem.Presences, INotifyPresenceExpired

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, Perpetuum.Zones.Effects.ZoneEffects, if(), GetHashCode()

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, IndustrialTarget(), OnIndustrialValueUpdated(), if()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, if(), GuardCombatDroneAI(), ToAttackCombatDroneAI()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, OnUnitVisibilityUpdated(), if(), UpdateUnitVisibility()

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, StandingInfo(), Perpetuum.Services.Standing

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, WeatherEventMessage()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, Perpetuum.Services.Seasons, ActivityEvent()

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, Perpetuum.Services.Channels, CreateAndJoinChannel(), GetChannelMemberRoleByCorporationRole()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, Perpetuum, if()

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, DeviceEventArgs(), Open.Nat.EventArgs

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, RobotChassis(), Perpetuum.Robots

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, Perpetuum.AdminTool.Economy, EconomyListingAgeBuckets

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, Perpetuum.Zones.LandMines, CreateDeployableItem(), CanDeploy()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, Open.Nat.Upnp, ToXml()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, SensorDampenerModule(), AddProperty(), if()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, ExtensionPickItem(), Perpetuum.AdminTool.NewItem

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, foreach(), CorePumpHandler(), if()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, CreateBeam(), ConstructionModule(), DoConstruct()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Update(), Start(), Perpetuum.Zones.Movements

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, PBSControlTower, Perpetuum.Zones.PBS.ControlTower

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, if(), foreach(), ActiveAI()

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, Perpetuum.AdminTool.Common, TemplatePickItem

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, CharacterSelect(), PerpetuumException(), if()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, Perpetuum.AdminTool.Common, ZoneSpawnPickItem

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, Perpetuum.Units, TryGetOptionalPropertiesForLooting(), WriteToStream()

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, EconomyMoneySupplyData, Perpetuum.AdminTool.Economy

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, Perpetuum.AdminTool.Common, PresencePickItem

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageUsageRow(), PackageRepository(), while()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, TechTreeGroupPickItem(), Perpetuum.AdminTool.NewItem

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, IEntityFactory, IEntityServices, Perpetuum.EntityFramework

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, switch(), ZoneMissionInProgress(), if()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, RandomMission(), CheckForBrokenLinks(), if()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, if(), OnUpdated(), GetOrAdd()

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, RefreshAvailableMaterials(), if(), OnPropertyChanged()

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, Perpetuum.RequestHandlers.Zone, NPCCheckCondition, HandleRequest()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, Perpetuum.Accounting, GetProductInfos(), GetByAccountTransactionType()

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, Perpetuum.AdminTool.Economy, EconomySinkRow

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, Perpetuum.Modules, OnAction(), AcceptVisitor()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, ZoneCreateTeleportColumn, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, Perpetuum, CorporationConfiguration

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, if(), SensorJammerModule(), SensorJammerEventArgs()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, foreach(), ExtensionRemoveLevel(), if()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.50
Nodes (4): FakeSessionManager.cs, GetByAccount(), IsOnline(), GetByCharacter()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, Equals(), TechTreeNode(), if()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, WebberModule(), if(), OnError()

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, OreNpcSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): Hostile.cs, Hostile(), if(), OnThreatUpdated()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, foreach(), catch(), if()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, foreach(), if(), ReprocessSessionMember()

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, OnPropertyChanged(), catch(), if()

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, Perpetuum.AdminTool.AutoMarket, OnParamValueChanged()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, AutoMarketGatherRow, Perpetuum.AdminTool.AutoMarket

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketCoveredMaterialRow

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem, Perpetuum.AdminTool.AutoMarket

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, Perpetuum.Services.MissionEngine.TransportAssignments, ToDictionary()

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, Perpetuum.Tests.Integration.Infrastructure, TryLoad(), catch()

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, IBlobableUnit, Perpetuum.Zones.Blobs

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, for(), foreach(), if()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, ZoneEnterInfo(), Perpetuum.Zones

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.50
Nodes (4): Wallet.cs, if(), OnBalanceUpdating(), SetBalance()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, DatabaseCollection, Perpetuum.Tests.Integration.Infrastructure

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, GetGangMembersCached(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.50
Nodes (4): ContentInvariantTests.cs, new(), COUNT(), EXISTS()

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, action(), OnCompleted(), EnlistVolatile()

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, Get(), if(), CreateAccountFromRecord()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, Perpetuum.Zones, StrongHoldZone()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, if(), SendAmmoUpdatePacketToPlayer(), SetAmmo()

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, ZoneFixPBS, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.50
Nodes (4): Transactional.cs, InDoubt(), if(), Enlist()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): Logger.cs, Warning(), Log(), Info()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Perpetuum.Threading, Dispose()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, VisitTerrainLock(), AppendTo(), LockPacketBuilder()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, Perpetuum.Units, INotifyOptionalPropertyChanged

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, RepathToTarget(), if(), HunterApproachAI()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, EscortCombatDroneAI(), WriteLog(), if()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Kernel, Perpetuum.Services.TechTree

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage(), Open.Nat.Upnp.Messages.Responses

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, ISparkRepository, Perpetuum.Services.Sparks

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, ReownDefaultStructure(), if(), BaseReown()

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, EconomySinkData, Perpetuum.AdminTool.Economy

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, if(), OnDebugLOS(), IsInLineOfSight()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ModuleProperty(), if(), ApplyEffectModifiers()

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, Perpetuum.Modules.EffectModules, ExcavatorModule(), SetupEffect()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, if(), ModuleTemplate(), Create()

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView(), Perpetuum.AdminTool.Views

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, if(), CharacterCreate(), PerpetuumException()

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView(), Perpetuum.AdminTool.Views

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): SessionID.cs, SessionID(), Equals(), New()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, NpcStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, Perpetuum.Items, GetPropertyModifier(), TryGetPropertyModifier()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, NullGenerator

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, catch(), foreach(), OnIsLoadingChanged()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, Perpetuum.Zones.RemoteControl, if(), AcceptVisitor()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapAttackersSpawnMessage()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, if(), catch(), ReloadAsync()

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, Perpetuum.Items.Templates, IRobotTemplateServices

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, OnPropertyChanged(), if(), QueueSave()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, ItemInfo(), Equals(), if()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, HandleRequest(), YellowPagesSearch, Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, if(), ArtifactSpawnRate(), PersistentArtifactGenerator()

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Fix(), Perpetuum.EntityFramework, RandomIDGenerator

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, Perpetuum.AdminTool.Seasons, TodaysDailyObjectiveRow()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, OnNameChanged(), Perpetuum.AdminTool.NewRobot

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers()

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, IWallet, Perpetuum.Wallets

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, SpawnRift(), SpawnAll(), StrongholdRiftManager()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, while(), Perpetuum.AdminTool.Templates, LoadAllAsync()

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, Perpetuum.AdminTool.NewItem, NewItemLookups

### Community 2439 - "Entity (Community 2439)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, SetupEffect(), if(), ApplyEffectToTargets()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, Perpetuum.Zones.Terrains.Materials, IMaterialLayer

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, if(), IntervalLayerSaver(), SaveLayer()

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, IsPassed(), action(), ShiftedConsumerTimer()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, ArtifactScanResult, Perpetuum.Zones.Artifacts.Scanners

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, if(), Equals(), TimeRange()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceConfiguration

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, ProcessDecorator(), Update(), TimedProcess()

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, if(), return(), foreach()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, GuardIndustrialDroneAI(), if(), ToGatheringIndustrialDroneAI()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, SparkTeleportDevice, Perpetuum.Items

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): Lock.cs, if(), Equals(), OnChanged()

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, CalibrationDefault(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, Perpetuum.Zones.Finders, FindOrThrow()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, while(), Find()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, AutoMarketOrderData(), Perpetuum.AdminTool.AutoMarket

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, ICharacterTransactionLogger

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendWelcomeMessageExitTutorial(), Perpetuum.Services.Channels, SendNewPlayerTutorialMessage()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, MissionStructureNameGenerator, Generate(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, catch(), Perpetuum.RequestHandlers, if()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, if(), PerpetuumException(), RobotTemplateUpdate()

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, CreateMessageToClient(), PerpetuumException(), using()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveLog(), SaveToDb(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, PerpetuumException(), TechTreeUnlock(), if()

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, IHostStateService, Perpetuum.Host

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, AddFlockRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, AddProperty(), if(), ConfirmRetreat()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, CreateItem(), return(), ItemHelper()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, Perpetuum.AdminTool.ViewModels, AddLanguageViewModel()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, Perpetuum.Zones.NpcSystem.AI, NullAI()

### Community 2456 - "Entity (Community 2456)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, IFlockConfiguration, Perpetuum.Zones.NpcSystem.Flocks

### Community 2455 - "Entity (Community 2455)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, StationaryIdleAI(), if(), ToAggressorAI()

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, RetreatIndustrialDroneAI(), WriteLog(), if()

### Community 2457 - "Entity (Community 2457)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetSpawnPosition(), GetHomePosition(), Perpetuum.Zones.NpcSystem.Flocks

### Community 2451 - "Entity (Community 2451)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, IsPresenceInSpawningState(), GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, if(), ConvertFromString(), WriteEnvironmentToSql()

### Community 2454 - "Entity (Community 2454)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, FindHostiles(), StationaryCombatAI(), if()

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, IRandomStaticPresence, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, InitStateMachine(), RandomSpawningExpiringPresence(), ResetDynamicDespawnTimer()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, foreach(), if(), ProductionDescription()

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, PerpetuumException(), ExtensionResetCharacter(), if()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), PerpetuumException()

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, ICharacterWallet, Perpetuum.Accounting.Characters

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): Chat.cs, GetChatLogger(), Chat(), _chatLoggerFactory()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, Visit(), CollectProductionComponents(), ProductionComponentCollector()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, HandleRequest(), Perpetuum.RequestHandlers, GetItemSummary

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, Visit(), UnitScanner(), AddScannedItem()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexRow

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, Perpetuum.AdminTool.Common, EntityPickItem

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, IBlobEmitter

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, IOptionalProperty, Perpetuum.Units

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, if(), SendPacketToGang(), GetGangMembers()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty(), Perpetuum.Units

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers(), CalculateValue()

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordPinnableMessage()

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, Perpetuum.AdminTool.Economy, InsurancePriceRow

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, if()

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, if(), foreach(), TranslationStore()

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.Economy

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, if(), HybridRobotBuilder(), return()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, Perpetuum.Bootstrapper, EntityAggregateServices

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, IAccountWallet, Perpetuum.Accounting

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, Build(), foreach(), Perpetuum.Robots

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, IMtProductRepository, Perpetuum.Accounting

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, Perpetuum.Robots, RobotHead()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, RetreatCombatDroneAI(), WriteLog(), if()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, if(), ItemShopEntry(), PerpetuumException()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, MaterialPickItem(), Perpetuum.AdminTool.Seasons

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, if(), AppendPartStats(), foreach()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, SetupEffect(), if(), Perpetuum.Modules.EffectModules

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, Perpetuum.AdminTool.Entities, AggregateFieldInfo

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, EquipmentSetMemberRow, Perpetuum.AdminTool.EquipmentSets

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, EntitiesSnapshot, Perpetuum.AdminTool.Entities

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, OnApplyingEffect(), AddProperty(), SensorBoosterModule()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, Perpetuum.Units, NullCoreRecharger, CoreRecharger

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, if(), for(), while()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, WeightedEntry(), Perpetuum.Collections

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, foreach(), CustomDictionary(), if()

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, if(), AddEffectModifier(), HarvestingAmountModifierProperty()

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Perpetuum.Comparers, Equals(), GetHashCode()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, GetAffectedTargetsRecursively(), ScorcherModule(), if()

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, for(), SetGroundTypeWithCircle(), if()

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, HandleRequest(), PBSSetOnline, Perpetuum.RequestHandlers.Zone.PBS

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, Perpetuum.Zones.NpcSystem.Presences, GetPresenceOrThrow()

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, PassiveBehavior()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledDroneBehavior()

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, AggressiveBehavior()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, OnStateChange(), if(), EnvironmentalEffectHandler()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceFactory()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, if(), RoamingState(), foreach()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, NeutralBehavior()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockInfo

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, ForceGrowWall(), if(), WallBuilderModule()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMarketHealthView()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, if(), TargetMostHated(), TrySetPrimaryLock()

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, CreateStateMessageBuilder(), RelayStateService(), SendStateToAll()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitMineralLayer(), VisitOreLayer(), VisitLayer()

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, IsOnline(), GetByCharacter(), GetByAccount()

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, PackageItemPickItem(), if(), foreach()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, using(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, FlockRepository(), while(), LoadPresencePicksAsync()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, foreach(), if(), RebuildAvailableFields()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, if(), ToString(), WeatherInfo()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, Perpetuum.AdminTool.EquipmentSets, SetMemberPickItem

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, if(), CorporationHandler(), ArgumentOutOfRangeException()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, StatRow(), Perpetuum.AdminTool.Entities

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Perpetuum.Groups.Gangs, foreach(), Build()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, Perpetuum.Groups.Corporations, CorporationDescription, ToDictionary()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, if(), RawSqlChange(), BuildInsert()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, if(), QuadTree(), Add()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, if(), Clear(), while()

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, GenxyString(), Equals(), if()

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.50
Nodes (4): ConnectionActivity.cs, if(), SilentFor(), while()

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, RebuildAmmoPicks(), if(), foreach()

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, GameTimeMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, GameTimeService(), SendDayTimeNotification(), RefreshCurrentDayTime()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, IEventMessage, Perpetuum.Services.EventServices.EventMessages

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, Perpetuum.Bootstrapper, RobotTemplateServices

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, LabelMeta(), Perpetuum.AdminTool.AutoMarket

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, SapStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, Perpetuum.AdminTool.Settings, AppSettings

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogEvent

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.50
Nodes (4): IntRange.cs, IntRange(), Equals(), ToString()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Perpetuum.Items, AddError(), Dispose()

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyWealthRow

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, DynamicProperty(), OnPropertyChanged(), ToString()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, Perpetuum, GlobalConfiguration

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSCheckDeployment

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, if(), foreach(), while()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, Perpetuum.AdminTool.Economy, EconomyNicFlowRow

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, CorporationSetInfo, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow, Perpetuum.AdminTool.Economy

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, if(), foreach(), Perpetuum.Services.ExtensionService

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, Visit(), if(), ContainerFinder()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming, HandleRequest()

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, NpcStateAnnouncer(), WriteNPCStateAnnouncerLog(), if()

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, if(), LandMineDeployer()

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): PmpConstants.cs, PmpConstants.cs, Open.Nat.Pmp

### Community 2469 - "Entity (Community 2469)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, FalloffProperty(), if()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, if(), PortalSpawner()

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitUpdateTypes.cs, UnitUpdateTypes.cs

### Community 2468 - "Entity (Community 2468)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, GangInviteReply(), if()

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, RechargeCore(), if()

### Community 2464 - "Entity (Community 2464)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, PresetChannelRoles.cs, Perpetuum.Services.Channels

### Community 2470 - "Entity (Community 2470)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, ExtensionNames.cs, Perpetuum.ExportedTypes

### Community 2471 - "Entity (Community 2471)"
Cohesion: 1.00
Nodes (3): EffectType.cs, EffectType.cs, Perpetuum.ExportedTypes

### Community 2473 - "Entity (Community 2473)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, StabilityBonusType.cs, StabilityBonusType.cs

### Community 2472 - "Entity (Community 2472)"
Cohesion: 1.00
Nodes (3): CharacterSocialExtensions.cs, Perpetuum.Services.Social, CharacterSocialExtensions.cs

### Community 2474 - "Entity (Community 2474)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2475 - "Entity (Community 2475)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, if(), CorporationLeave()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, Perpetuum.Units, UpdatePacketControl.cs

### Community 2640 - "Entity (Community 2640)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): EntityDbState.cs, EntityDbState.cs, Perpetuum.EntityFramework

### Community 2628 - "Entity (Community 2628)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, CreateWithRandomEID(), Create()

### Community 2630 - "Entity (Community 2630)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, NewBonusRow.cs, Perpetuum.AdminTool.NewRobot

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (3): ZoneExitType.cs, ZoneExitType.cs, Perpetuum.Zones

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, AccountTransactionType.cs, Perpetuum.Accounting

### Community 2621 - "Entity (Community 2621)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, if(), CorporationDonate()

### Community 2623 - "Entity (Community 2623)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs, PlantScannerMode.cs

### Community 2637 - "Entity (Community 2637)"
Cohesion: 1.00
Nodes (3): TerrainCondition.cs, Perpetuum.Zones.Terrains, TerrainCondition.cs

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): Mapping.cs, if(), Mapping()

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs, NewEntityViewModel.cs

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (3): Finalizer.cs, Open.Nat, Finalizer.cs

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, TerrainControlFlags.cs, Perpetuum.Zones.Terrains

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, ZoneType.cs, Perpetuum.Zones

### Community 2627 - "Entity (Community 2627)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 1.00
Nodes (3): AccountState.cs, Perpetuum.Accounting, AccountState.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs, TechTreePlacementRow.cs

### Community 2639 - "Entity (Community 2639)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, if(), OnRemoveClick()

### Community 2622 - "Entity (Community 2622)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2626 - "Entity (Community 2626)"
Cohesion: 1.00
Nodes (3): Open.Nat.Utils, WellKnownConstants.cs, WellKnownConstants.cs

### Community 2520 - "Entity (Community 2520)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, AppendRobotProperties(), RobotInfoPacketBuilder()

### Community 2517 - "Entity (Community 2517)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, CycleTimeProperty(), if()

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, DefinitionNames.cs, Perpetuum.ExportedTypes

### Community 2518 - "Entity (Community 2518)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, MiningAmountModifierProperty(), AddEffectModifier()

### Community 2514 - "Entity (Community 2514)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, Issue039InsuranceTransactionTests(), InvokeRefresh()

### Community 2511 - "Entity (Community 2511)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, TeleportConnectColumns(), ConnectColumns()

### Community 2516 - "Entity (Community 2516)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2510 - "Entity (Community 2510)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, if(), SparkUnlock()

### Community 2509 - "Entity (Community 2509)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2519 - "Entity (Community 2519)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AddProperty(), AssaultRemoteControllerModule()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, Perpetuum.ExportedTypes, AggregateField.cs

### Community 2512 - "Entity (Community 2512)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): Perpetuum, AccessRoles.cs, AccessRoles.cs

### Community 2567 - "Entity (Community 2567)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2562 - "Entity (Community 2562)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, GenxyToken.cs, Perpetuum.GenXY

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Gangs, GangRole.cs, GangRole.cs

### Community 2561 - "Entity (Community 2561)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, Get(), if()

### Community 2555 - "Entity (Community 2555)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, MiningProbeRangeProperty(), if()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, Perpetuum.Zones.PBS, PBSEnergyState.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2556 - "Entity (Community 2556)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, if(), LockValidator()

### Community 2559 - "Entity (Community 2559)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs, DefinitionConfigRow.cs

### Community 2560 - "Entity (Community 2560)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs, EnablerExtensionRow.cs

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): Open.Nat.Upnp, UpnpConstants.cs, UpnpConstants.cs

### Community 2554 - "Entity (Community 2554)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2564 - "Entity (Community 2564)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, AllianceRole.cs, Perpetuum.Groups.Alliances

### Community 2553 - "Entity (Community 2553)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEventType.cs, PBSEventType.cs

### Community 2566 - "Entity (Community 2566)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, if(), GangUpdatePacketBuilder()

### Community 2563 - "Entity (Community 2563)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, Perpetuum.Groups.Corporations, CorporationDocumentType.cs

### Community 2667 - "Entity (Community 2667)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, PinSlot.cs, PinSlot.cs

### Community 2668 - "Entity (Community 2668)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences

### Community 2679 - "Entity (Community 2679)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, Perpetuum.Zones.PBS, PBSLogType.cs

### Community 2666 - "Entity (Community 2666)"
Cohesion: 1.00
Nodes (3): SapState.cs, SapState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): Faction.cs, Perpetuum.Zones.NpcSystem, Faction.cs

### Community 2674 - "Entity (Community 2674)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, if(), TrySetPrimaryLock()

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, PBSProductionFacilityNodeHelper(), if()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, NpcSpecialType.cs, Perpetuum.Zones.NpcSystem

### Community 2680 - "Entity (Community 2680)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2678 - "Entity (Community 2678)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, if(), PropertyModifierCollection()

### Community 2677 - "Entity (Community 2677)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs

### Community 2676 - "Entity (Community 2676)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Keywords.cs, Perpetuum

### Community 2673 - "Entity (Community 2673)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, EnergyVampireModule(), if()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 0.67
Nodes (3): GZip.cs, Compress(), using()

### Community 2671 - "Entity (Community 2671)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2665 - "Entity (Community 2665)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, foreach(), if()

### Community 2683 - "Entity (Community 2683)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, GetFacilityType(), PBSResearchKitForgeEnablerNode

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, NpcTemplateType.cs, Perpetuum.Zones.NpcSystem

### Community 2670 - "Entity (Community 2670)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements

### Community 2675 - "Entity (Community 2675)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs

### Community 2672 - "Entity (Community 2672)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailType.cs, MailType.cs

### Community 2535 - "Entity (Community 2535)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, MaterialType.cs, Perpetuum.Zones.Terrains.Materials

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, SlotFlags.cs, Perpetuum.Modules

### Community 2525 - "Entity (Community 2525)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs, EquipmentSetRow.cs

### Community 2524 - "Entity (Community 2524)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, PreMadeMailNames.cs, Perpetuum.Services.Mail

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): DamageType.cs, Perpetuum.Modules.Weapons, DamageType.cs

### Community 2536 - "Entity (Community 2536)"
Cohesion: 1.00
Nodes (3): LayerType.cs, LayerType.cs, Perpetuum.Zones.Terrains

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): TrainingExitTeleportColumn.cs, Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs

### Community 2534 - "Entity (Community 2534)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, SeasonActivityType.cs, Perpetuum.Services.Seasons

### Community 2530 - "Entity (Community 2530)"
Cohesion: 1.00
Nodes (3): PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs

### Community 2531 - "Entity (Community 2531)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, Position(), if()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): PortMapper.cs, Open.Nat, PortMapper.cs

### Community 2533 - "Entity (Community 2533)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relics.Relics, Relic.cs, Relic.cs

### Community 2532 - "Entity (Community 2532)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, if(), foreach()

### Community 2528 - "Entity (Community 2528)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2497 - "Entity (Community 2497)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, MissionEnums.cs, Perpetuum.Services.MissionEngine

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, NameOf(), Perpetuum.AdminTool.Translations

### Community 2492 - "Entity (Community 2492)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories, ArtifactReadMode.cs

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): NpcState.cs, NpcState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2504 - "Entity (Community 2504)"
Cohesion: 1.00
Nodes (3): EventType.cs, Perpetuum.Services.EventServices, EventType.cs

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitStateFlags.cs, UnitStateFlags.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Trading, TradeState.cs, TradeState.cs

### Community 2501 - "Entity (Community 2501)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, BuildDeleteLeaderboardReward(), RawSqlChange()

### Community 2502 - "Entity (Community 2502)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, if(), MarketPriceCollector()

### Community 2495 - "Entity (Community 2495)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, CombatEventHandler.cs, Perpetuum.Zones.CombatLogs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, Perpetuum.Units, UnitDataType.cs

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2574 - "Entity (Community 2574)"
Cohesion: 1.00
Nodes (3): Perpetuum.Collections.Spatial, GridDistricts.cs, GridDistricts.cs

### Community 2576 - "Entity (Community 2576)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs

### Community 2575 - "Entity (Community 2575)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, if(), CheckRoamingConditions()

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2577 - "Entity (Community 2577)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, Perpetuum.Zones.Scanning, MaterialProbeType.cs

### Community 2572 - "Entity (Community 2572)"
Cohesion: 1.00
Nodes (3): PathFinderNodeType.cs, Perpetuum.PathFinders, PathFinderNodeType.cs

### Community 2571 - "Entity (Community 2571)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, if(), foreach()

### Community 2583 - "Entity (Community 2583)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, if(), HunterRetreatAI()

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonScoringMode.cs, SeasonScoringMode.cs

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, EnergyTransfererModule(), if()

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): StaleOnlineFlagCensusTests.cs, StaleOnlineFlagCensusTests(), StaleOnlineFlagCensus()

### Community 2568 - "Entity (Community 2568)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2578 - "Entity (Community 2578)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, ProductionEnums.cs, Perpetuum.Services.ProductionEngine

### Community 2581 - "Entity (Community 2581)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageType.cs, ServerMessageType.cs

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageRecipient.cs, ServerMessageRecipient.cs

### Community 2739 - "Entity (Community 2739)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, OnPropertyChanged(), if()

### Community 2743 - "Entity (Community 2743)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, ErrorCodes.cs, Perpetuum

### Community 2740 - "Entity (Community 2740)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, Perpetuum.ExportedTypes, AggregateFormula.cs

### Community 2737 - "Entity (Community 2737)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, if(), SetStanding()

### Community 2741 - "Entity (Community 2741)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, Perpetuum.ExportedTypes, ArtifactType.cs

### Community 2736 - "Entity (Community 2736)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, if(), TeleportGetChannelList()

### Community 2738 - "Entity (Community 2738)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2742 - "Entity (Community 2742)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2735 - "Entity (Community 2735)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, BasicPanelMode.cs, Perpetuum.AdminTool.NewItem

### Community 2734 - "Entity (Community 2734)"
Cohesion: 1.00
Nodes (3): Perpetuum, AccessLevel.cs, AccessLevel.cs

### Community 2733 - "Entity (Community 2733)"
Cohesion: 1.00
Nodes (3): Perpetuum, EpForActivityType.cs, EpForActivityType.cs

### Community 2732 - "Entity (Community 2732)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2731 - "Entity (Community 2731)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, Equals(), ZoneEffect()

### Community 2602 - "Entity (Community 2602)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, foreach(), if()

### Community 2591 - "Entity (Community 2591)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, CorporationRole.cs, Perpetuum.Groups.Corporations

### Community 2593 - "Entity (Community 2593)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, NewComponentRow.cs, Perpetuum.AdminTool.NewItem

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewStatRow.cs, NewStatRow.cs

### Community 2601 - "Entity (Community 2601)"
Cohesion: 1.00
Nodes (3): LogType.cs, Perpetuum.Log, LogType.cs

### Community 2596 - "Entity (Community 2596)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, AddProperty(), DreadnoughtModule()

### Community 2592 - "File (Community 2592)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2597 - "Entity (Community 2597)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, OnPropertyChanged(), if()

### Community 2600 - "Entity (Community 2600)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, if(), foreach()

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): MessageConstants.cs, Perpetuum, MessageConstants.cs

### Community 2588 - "Entity (Community 2588)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, Perpetuum.Zones.Intrusion, IntrusionEvents.cs

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, Perpetuum.AdminTool.NewItem, ResearchCostRow.cs

### Community 2599 - "Entity (Community 2599)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2590 - "Entity (Community 2590)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2586 - "Entity (Community 2586)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Stubs.cs, Perpetuum

### Community 2585 - "Entity (Community 2585)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, if(), TechTreePointsHandler()

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (3): LockType.cs, LockType.cs, Perpetuum.Zones.Locking

### Community 2730 - "Entity (Community 2730)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, CopyToPointer(), Perpetuum

### Community 2713 - "Entity (Community 2713)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2719 - "Entity (Community 2719)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, if(), AccountUpdate()

### Community 2709 - "Entity (Community 2709)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, TacticalRemoteControllerModule(), AddProperty()

### Community 2726 - "Entity (Community 2726)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, NonPersistentArtifactGenerator(), if()

### Community 2729 - "Entity (Community 2729)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, ContainerAccess.cs, Perpetuum.Containers

### Community 2712 - "Entity (Community 2712)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, GenxyVersion.cs, Perpetuum.Common

### Community 2710 - "Entity (Community 2710)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, CharacterConstants.cs, Perpetuum.Accounting.Characters

### Community 2721 - "Entity (Community 2721)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, if(), foreach()

### Community 2722 - "Entity (Community 2722)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, AttributeFlags.cs, Perpetuum.ExportedTypes

### Community 2723 - "Entity (Community 2723)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, AccountExtensionPenaltyType.cs, Perpetuum.Accounting

### Community 2714 - "Entity (Community 2714)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, Perpetuum.Converters, ConverterExtensions.cs

### Community 2718 - "Entity (Community 2718)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, if(), using()

### Community 2708 - "Entity (Community 2708)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, ObservableExtensions.cs, Perpetuum.Reactive

### Community 2716 - "Entity (Community 2716)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, SelfDestructModule(), if()

### Community 2715 - "Entity (Community 2715)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, MtProductHelper(), GetAllProducts()

### Community 2717 - "Entity (Community 2717)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, foreach(), Perpetuum

### Community 2720 - "Entity (Community 2720)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, CategoryFlags.cs, Perpetuum.ExportedTypes

### Community 2724 - "Entity (Community 2724)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2725 - "Entity (Community 2725)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, CombatLogType.cs, Perpetuum.Units

### Community 2711 - "Entity (Community 2711)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, ModulePropertyModifiersReader(), foreach()

### Community 2727 - "Entity (Community 2727)"
Cohesion: 1.00
Nodes (3): TransactionType.cs, Perpetuum.Common.Loggers.Transaction, TransactionType.cs

### Community 2707 - "Entity (Community 2707)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2728 - "Entity (Community 2728)"
Cohesion: 1.00
Nodes (3): BeamType.cs, BeamType.cs, Perpetuum.ExportedTypes

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, Perpetuum.Zones.Terrains, BlockingFlags.cs

### Community 2647 - "Entity (Community 2647)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, GetAltitudeAsDouble(), AltitudeLayer()

### Community 2658 - "Entity (Community 2658)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, if(), ClosestWalkablePositionFinder()

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreeGroup.cs, TechTreeGroup.cs

### Community 2643 - "Entity (Community 2643)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreePointType.cs, TechTreePointType.cs

### Community 2661 - "Entity (Community 2661)"
Cohesion: 1.00
Nodes (3): InsuranceType.cs, InsuranceType.cs, Perpetuum.Services.Insurance

### Community 2644 - "Entity (Community 2644)"
Cohesion: 1.00
Nodes (3): TierType.cs, Perpetuum.ExportedTypes, TierType.cs

### Community 2660 - "Entity (Community 2660)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Looting, LootContainerType.cs, LootContainerType.cs

### Community 2646 - "Entity (Community 2646)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, GroundType.cs, GroundType.cs

### Community 2659 - "Entity (Community 2659)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, TerraformDirection.cs, Perpetuum.Zones.Locking.Locks

### Community 2657 - "Entity (Community 2657)"
Cohesion: 1.00
Nodes (3): MailFolder.cs, MailFolder.cs, Perpetuum.Services.Mail

### Community 2655 - "Entity (Community 2655)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, MobileTeleportDeployer(), return()

### Community 2653 - "Entity (Community 2653)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs

### Community 2650 - "Entity (Community 2650)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneCommand.cs, ZoneCommand.cs

### Community 2641 - "Entity (Community 2641)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, Create(), MineralNodeGeneratorFactory()

### Community 2645 - "Entity (Community 2645)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, BaseSetDockingRights(), if()

### Community 2654 - "Entity (Community 2654)"
Cohesion: 1.00
Nodes (3): Open.Nat.Enums, ProtocolType.cs, ProtocolType.cs

### Community 2652 - "Entity (Community 2652)"
Cohesion: 1.00
Nodes (3): TurretType.cs, Perpetuum.Zones.RemoteControl, TurretType.cs

### Community 2656 - "Entity (Community 2656)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs

### Community 2649 - "Entity (Community 2649)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects

### Community 2651 - "Entity (Community 2651)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, ExtensionBuyForPoints(), if()

### Community 2607 - "Entity (Community 2607)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, Perpetuum.ExportedTypes, EffectCategory.cs

### Community 2604 - "Entity (Community 2604)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2609 - "Entity (Community 2609)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, if(), using()

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2617 - "Entity (Community 2617)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2610 - "Entity (Community 2610)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, ExtensionGive(), if()

### Community 2613 - "Entity (Community 2613)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2608 - "Entity (Community 2608)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, CorporationRemoveMember(), if()

### Community 2614 - "Entity (Community 2614)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, MarketRemoveItems(), if()

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, return(), if()

### Community 2620 - "Entity (Community 2620)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2603 - "Entity (Community 2603)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, foreach(), if()

### Community 2605 - "Entity (Community 2605)"
Cohesion: 1.00
Nodes (3): Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs

### Community 2611 - "Entity (Community 2611)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, PackItem(), Visit()

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, RequestHandlerFactory.cs, Perpetuum.Host.Requests

### Community 2618 - "Entity (Community 2618)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host, HostState.cs, HostState.cs

### Community 2612 - "Entity (Community 2612)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, if(), MarketCreateSellOrder()

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2482 - "Entity (Community 2482)"
Cohesion: 1.00
Nodes (3): RelayState.cs, RelayState.cs, Perpetuum.Services.Relay

### Community 2477 - "Entity (Community 2477)"
Cohesion: 1.00
Nodes (3): LockState.cs, LockState.cs, Perpetuum.Zones.Locking

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2486 - "Entity (Community 2486)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Settings, ApplyMode.cs, ApplyMode.cs

### Community 2490 - "Entity (Community 2490)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, SortChildren(), foreach()

### Community 2480 - "Entity (Community 2480)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonServiceLocator.cs, SeasonServiceLocator.cs

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs, Perpetuum.AdminTool.Economy

### Community 2484 - "Entity (Community 2484)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2488 - "Entity (Community 2488)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs

### Community 2489 - "Entity (Community 2489)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, ZoneSaveLayer(), SaveZoneLayers()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneEnterType.cs, ZoneEnterType.cs

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs, ITerraformHandler.cs

### Community 2688 - "Entity (Community 2688)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2692 - "Entity (Community 2692)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, ChannelNotify.cs, Perpetuum.Services.Channels

### Community 2700 - "Entity (Community 2700)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, ChannelMemberRole.cs, Perpetuum.Services.Channels

### Community 2693 - "Entity (Community 2693)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, if(), MarketCancelItem()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations.Loggers, CorporationLogType.cs, CorporationLogType.cs

### Community 2696 - "Entity (Community 2696)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, Perpetuum.Services.Channels, ChannelType.cs

### Community 2703 - "Entity (Community 2703)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, Perpetuum.Services.Channels, ChannelCommand.cs

### Community 2701 - "Entity (Community 2701)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, SetMemberRole(), JoinChannel()

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, PresetCorporationRoles.cs, PresetCorporationRoles.cs

### Community 2687 - "Entity (Community 2687)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, RemoteChannel(), if()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, foreach(), if()

### Community 2704 - "Entity (Community 2704)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, RobotComponentType.cs, Perpetuum.Robots

### Community 2695 - "Entity (Community 2695)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, MissionPayOutLogEntry(), foreach()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2690 - "Entity (Community 2690)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2706 - "Entity (Community 2706)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, foreach(), if()

### Community 2705 - "Entity (Community 2705)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2686 - "Entity (Community 2686)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2702 - "Entity (Community 2702)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, SendMessage(), using()

### Community 2538 - "Entity (Community 2538)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Beams, BeamState.cs, BeamState.cs

### Community 2551 - "Entity (Community 2551)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs

### Community 2543 - "Entity (Community 2543)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, if(), RemoteSpawningFlock()

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2549 - "Entity (Community 2549)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, WaypointMovement(), if()

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, AggressorAI(), if()

### Community 2542 - "Entity (Community 2542)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, if(), EnergyNeutralizerModule()

### Community 2540 - "Entity (Community 2540)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, Perpetuum.Zones.Finders, ZonePositionFinder()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, if(), PathMovement()

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, CoreAcceptHandler.cs, CoreAcceptHandler.cs

### Community 2753 - "Entity (Community 2753)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2756 - "Entity (Community 2756)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2746 - "Entity (Community 2746)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2750 - "Entity (Community 2750)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2745 - "Entity (Community 2745)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2748 - "Entity (Community 2748)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2752 - "Entity (Community 2752)"
Cohesion: 1.00
Nodes (2): Perpetuum.Services.TechTree, LogType.cs

### Community 2754 - "Entity (Community 2754)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2757 - "Entity (Community 2757)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2758 - "Entity (Community 2758)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2749 - "Entity (Community 2749)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2755 - "Entity (Community 2755)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2759 - "Entity (Community 2759)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2760 - "Entity (Community 2760)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2751 - "Entity (Community 2751)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2744 - "Entity (Community 2744)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2747 - "Entity (Community 2747)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

