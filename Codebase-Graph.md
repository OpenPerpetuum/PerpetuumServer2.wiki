# Graph Report - src  (2026-09-27)

## Summary
- 20711 nodes · 34983 edges · 2728 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `SetItemName` - 3 edges
2. `RemoveModule` - 3 edges
3. `TrashItems` - 3 edges
4. `UnstackAmount` - 3 edges
5. `PackItems` - 3 edges
6. `ILootItemRepository` - 3 edges
7. `LootItemRepository` - 3 edges
8. `ListContainer` - 3 edges
9. `RelocateItems` - 3 edges
10. `SeasonRepository` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (75): AdminCommandHandlers.cs, IsDevModeEnabled(), GiveItem(), EPBonusSet(), CountOfPlayers(), RenameCorp(), RemoveFromChannel(), ZoneDeleteDecor() (+67 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, WriteModule(), WriteRobotComponent(), Kill(), IsWalkable(), ApplyEffect(), AddToZone() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, CollectTargetsByType(), CollectRewardByTargets(), IsTargetLinked(), IsAllTargetsCompletedAtCurrentOrder(), IsParticipant(), PayOutMission(), OnMissionStarting() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, GetEid(), GetDefaultExtensions(), WriteItemTransactionLog(), HasTechTreeBonus(), GetWalletWithAccessCheck(), GetZone(), GetHomeBaseOrCurrentBase() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, HandlePlayerDead(), FullArmorRepair(), GetPropertyModifier(), catch(), CamouflageBonus(), CalculateTokensDrop(), TeleportToPositionAsync() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, SetSecondaryDefinitionFromMissionItemsPool(), SetLockedNpcEids(), RandomPointMissionTarget(), ProcessPrimaryQuantityAsNpc(), ProcessSecondaryQuantity(), LockUnitRandomTarget() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, HasAllRoles(), GetTransactionHistory(), GetRoleFromSql(), OnMemberRoleUpdated(), OnMemberRemoved(), AddMember() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, Create(), foreach(), CanRemoveIfEmpty(), Build(), BuildAndAddToZone() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, PopNpcEventInfo(), PerpetuumException(), if(), HarvestPlantZoneTarget(), GetArtifactType(), foreach() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, Decode(), DateTime(), ReadDate(), ReadColor(), ParseValueAsArray(), parser() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, NotImplementedException(), LogTransaction(), GetSumExtensionPointsSpentByCharacter(), GetSumExtensionPointsSpent(), GetExtensionPointsCollected(), GetEpForActivityHistory() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, Perpetuum.Zones, OnReceived(), OnWeatherUpdated(), HandlePutLoot(), HandlePing(), OnNext(), OnDispose() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, KillRandomTarget(), ItemSupplyRandomTarget(), KillDefinitionMissionTarget(), ScanUnitMissionTarget(), ScanMineralRandomTarget(), UseItemsupplyMissionTarget() (+37 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, GetFacilityInfo(), GetAdditiveComponentForTime(), GetAdditiveComponentForPoints(), PBSProductionFacilityHelper(), PBSCalibrationProgramForgeFacility(), PBSMillFacility() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, CheckTargetDefinitionAndThrowIfFailed(), CalculateEp(), ForceEndAllProduction(), EnqueueProductionMissionTarget(), FacilityOnOff(), GetRunningProductionsCountByFacility(), GetRunningProduction() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, Start(), ScheduleCollectRend(), ScheduleIntrusionIncome(), Update(), TryGetInvite(), IsInJoinOrLeave() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, GetSourceTargetForPrimaryDefinition(), GetSourceTargetForPrimaryAndSolve(), GetRandomNpcMinimum(), GetRandomNpcMaximum(), ResolveGenericLocation(), RandomMissionTarget(), ProcessSecondaryQuantity() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): Outpost.cs, GetDockingRightsLog(), ClearSiteMessage(), CheckIntrusionStartTime(), OnEnterZone(), IntrusionLogEvent, OnEffectChanged(), IsDockingAllowed() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, OnPBSEggDeployed(), OnPBSEggRemoved(), LoadConnectionsFromSql(), ValidatePBSDockingBasePlacement(), UpdateWeightToSql(), ValidateExpiringPBSDockingBasePlacement(), GetUpdateDictionary() (+36 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, SendTargetStatusToGangAsync(), ReadSuccessInfo(), SendTargetStatusToGang(), return(), AdvanceTarget_SummonNPCEgg(), AdvanceTarget_ScanUnit(), AdvanceTarget_SubmitItem() (+35 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, Update(), ToReinforce(), ToVulnerable(), StartAsyncLog(), SetReinforceCounter(), SetNextReinforceCounterIncreaseFromNow() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, GetMissionCategoryByType(), GetLocationById(), GetMaximumPeriod(), GetPossibleMineralDefinitions(), GetPeriodicMissionIds(), GetMissionIdsByAgent(), GetRewardItems() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_drill_mineral(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionTarget_dock_in(), Visit_MissionTarget_RND_use_itemsupply(), Visit_MissionTarget_RND_submit_item(), Visit_MissionTarget_RND_use_switch(), Visit_MissionTarget_use_switch() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, IsOnGammaZone(), InsertStatsForPeriod(), InsertVendorBuyOrder(), GetMaxBuyOrderCount(), GetMarketTaxRate(), GetMarketFeeRate(), GetItemByMarketOrder() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, GetDebugInfo(), GenerateTerritoryDictionary(), GetBandwithLoad(), IsDeconstructAllowed(), IsDockingAllowed(), IsOnGammaZone() (+30 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.05
Nodes (37): Position.cs, GetAngle(), Clamp(), CompareTo(), GetWorldPosition(), GetPositionTowards2D(), GetTwentyFourNeighbours(), IsTileChange() (+29 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, CreateFromCurrentAmmo(), catch(), CheckCore(), CheckAmmo(), DecreaseCore(), Enter() (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, for(), DeleteParticipants(), DisplayComponents(), InitStaticInfos(), if(), InitSearchOrigin(), GetFinalReward() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): Robot.cs, VisitRobotComponents(), VisitModules(), VisitRobotInventory(), UseItem(), ToDictionary(), Robot(), UpdateVisibilityOf() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, CreateRequest(), CreateLocalRequest(), catch(), OnDataReceived(), OnCharacterDeselected(), OnCharacterSelected() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, if(), GetString(), GetValue(), GetValues(), Perpetuum.Tests.Fakes.Data, IndexOutOfRangeException() (+25 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, GetOutConnectionsMax(), GetConnections(), GetInConnectionsMax(), IsAnyNodeOutsideOfNetworkRange(), IPBSConnectionHandler, INotifyConnectionModified (+25 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, if(), for(), foreach(), ProcessSeasonEnd(), RecordActivity(), RedeliverLeaderboardRewards() (+24 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, CreateTargetInProgress(), DeleteByStrucureEid(), CountTypeOnZone(), UpdatePositionByStructureEid(), while(), UpdatePositionById(), ToString() (+24 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreateGroundTypeMap(), CreateDecorBlockingMap(), CreateElectroPlantMap(), CreateMissionTargetsMap(), CreateMineralBitmaps(), CreateMineralsToNormalizedBitmap(), ZoneDrawStatMap() (+24 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.06
Nodes (31): Mill.cs, using(), TryNextRound(), RealMaxSlotsPerCharacter(), RemoveStorage(), CalibrateLine(), CalculateFinalProductionTimeSeconds(), CalculateProductionPrice() (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, GetTiers(), GetParticipantRankings(), GetSetMemberDefinitions(), AddObjective(), AddLeaderboardReward(), AddActivityRate(), DeactivateSeason() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, GetTimePoints(), GetTimeMultiplier(), GetTimeEfficiencyPercentage(), SetRunningProductionId(), PerpetuumException(), PostMassProduction(), GetCalibrationTemplateDefinition() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, GetMarketOrThrow(), GetMarket(), GetItemShop(), GetDockingBaseDetails(), IsVisible(), IsInRangeOf3D() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, CalculateMaxCombatRange(), AddAssistThreat(), AddPseudoThreat(), CalculateCombatRange(), OnEnterZone(), OnPropertyChanged(), OnRemovedFromZone() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, AcceptVisitor(), IsExcluded(), IsHostileFor(), IncrementUsage(), RiftNpcGroupInfo, RiftActivator (+23 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, AppendBool(), AppendArea(), AppendStream(), AppendPoint(), AppendPosition(), AppendObject(), AtEnd() (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): Outpost.cs, if(), foreach(), DeploySAP(), InsertIntrusionEffectLog(), InitStabilityListener(), InsertDockingRightsLog(), PublishMessage() (+22 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, EnergyStateFactory(), CreateWarmUpEnergyState(), DisableFacility(), OnOnlineStatusChanged(), OnEnterZone(), OnConnectionDeleted() (+21 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, GetFacilityPoint(), GetFacilityInfo(), GetFacilityBonus(), EndProduction(), GetShortenedProductionTime(), GetPercentageFromAdditiveComponent(), GetProductionTimeSeconds() (+21 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, foreach(), CancelLock(), AddLock(), GetLockByPositionString(), GetLockByEid(), GetLockByPosition() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, CleanUpExpiredAssignmentsAsync(), CleanUpExpiredAssignments(), CancelWaitingTransportAssignment(), CharacterDeleted(), ManualDeliverTransportAssignment(), GetTransportStorageEid(), GetRunningTransportAssignmentWrapperEids() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, GetOrdersOnCorporationLeave(), GetExpiredOrders(), GetLowestSellOrder(), GetHighestBuyOrder(), Delete(), cast() (+20 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, KillDefinitionMissionTarget(), HarvestPlantMissionTarget(), FetchItemMissionTarget(), FindArtifactMissionTarget(), DrillMineralMissionTarget(), DockInMissionTarget() (+20 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, OnDeviceCreated(), IsRegistered(), OnDead(), GetProximityCheckInterval(), GetProbeRegistrationInfo(), GetProximityBoard(), GetNoticedUnits() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, foreach(), GetTargetInProgress_and_missionInProgress(), GetTargetInProgress_and_missionInProgressByTargetType(), not(), MissionTargetAdvancedAsync(), MissionTargetAdvancedSingle() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, GetInfoDictionaryForMember(), foreach(), Get(), GetVoteEntries(), GetOpenVoteIDs(), GetOrThrow(), GetVote() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, WriteLocalChatLog(), using(), WriteFQLog(), while(), SendCancelLogoutPacket(), OnStopped(), PerpetuumException() (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, TakeOver(), SetOnlineStatus(), SetReinforceOffset(), SendNodeUpdate(), IsReinforced(), IsFullyConstructed() (+19 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, CreateDoubleConverter(), Deserialize(), ConvertULong(), return(), Perpetuum.GenXY, HasValue(), ConvertGenxyString() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): Container.cs, CheckAccessAndThrowIfFailed(), AddChild(), CheckAccess(), AcceptVisitor(), RemoveChild(), PerpetuumException(), RebuildTree() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, SessionOnCharacterSelected(), SetPassword(), SetMemberRole(), GetAllChannels(), DiscordPinnableMessage(), DiscordPayload, DeleteChannel() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, GetMyDocumentsToDictionary(), GetMyCorporationDocuments(), GetDocumentConfig(), GetViewerByDocumentId(), GetRegisteredCharactersFromDocument(), GetSingleDocumentFromSql() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, DeleteBulletin(), CountEntries(), CreateBulletinDescriptionFromRecord(), IBulletinHandler, GetEntryOwner(), GetNewBulletinEntries() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.08
Nodes (26): Character.cs, RemoveAccountIdFromCache(), LogTransaction(), PerpetuumException(), GetPlayerRobotFromZone(), GetExtensions(), GetExtensionsBonusSummary(), GetExtensionBonus() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): Zone.cs, Update(), Zone(), GetPlayer(), AddUnit(), Enter(), LoadUnits(), GetUnit() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, CalculatePrototypeTimeSeconds(), CalculateMaterialMultiplier(), CalculatePrototypePrice(), StartPrototype(), RemoveStorage(), ReturnReservedItems() (+18 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, OnRecurrenceGapDaysChanged(), OnNameChanged(), OnIsRecurringChanged(), OnEndTimeTextChanged(), AddTierRow(), AddObjectiveRow(), Back() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, CommunicateAggression(), AnnouceRespawn(), AnnounceDisappearance(), AnnounceServerWide(), Perpetuum.Zones.NpcSystem, OnRespawn() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): Entity.cs, TryAcceptVisitor(), ToString(), OnDeleteFromDb(), LoadParentEntity(), IsCategory(), OnCommitedTransaction(), switch() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): SAP.cs, RemoveFromZone(), IsHostileFor(), OnUpdate(), Perpetuum.Zones.Intrusion, GetPlayerTopScores(), GetPlayerScore(), GetPlayerInfo() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, TryWithdrawCredit(), ToString(), WriteLog(), CalculateDurationSeconds(), GetByCorporation(), CreateProductionInProgressFromRecord(), GetByCharacter() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, Log(), GetCalibrationProgramFromPool(), GetDefinitionFromMissionItemsPool(), if(), while(), TryCopyQuantityFromPrimaryLink(), TryCopyQuantityFromSecondaryLink() (+17 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, OnInsertToDb(), OnConnectionCreated(), OnConnectionDeleted(), OnEnterZone(), OnDead(), ToDictionary() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, LoadAsync(), Deactivate(), ExportAsync(), CanExport(), SaveGeneral(), RemoveTier(), RemoveObjective() (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, IPlantHandler, GetNextArea(), GetNewArea(), if(), Update(), using() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, while(), SetLock(), Perpetuum.Zones.NpcSystem.AI, RunModules(), SelectPrimaryTarget(), UpdatePrimaryTarget() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, if(), GuardTests, ThrowIfError_passes_NoError_through_and_throws_on_anything_else(), ThrowIfEqual_invokes_the_exception_action_before_throwing(), ThrowIfError_invokes_the_exception_action_before_throwing(), ThrowIfEqual_throws_on_equality_and_returns_the_value_otherwise() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, TryCreateMission(), Update(), FindMissionInProgressByMissionId(), DecreaseBonus(), Factory(), FindMissionInProgressByMissionGuid(), GetRunningMissionsInfo() (+16 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, while(), SubmitItemToKiosk(), Update(), TryGetLinkedTargetOrder(), TryGetLinkedTargetOrderForContainer(), SignalParticipationByLocking(), MissionUpdateOnTileChange() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, cast(), CreateVoteDescriptionFromRecord(), DeleteVote(), CastVote(), if(), GetMyOpenVotes() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, GetPrimaryHostile(), foreach(), FindNewAttackPositionAsync(), FindNewAttackPosition(), IsValidAttackPosition(), InitSelector(), IsLockValidTarget() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, CreateChannel(), Announcement(), SetPassword(), Perpetuum.Services.Channels, SetMemberRole(), PinnedAnnouncement() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, Update(), RobotComponent(), Perpetuum.Robots, ToDictionary(), UpdateRelatedProperties(), GetPropertyModifier(), GetModule() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, AcceptVisitor(), ModuleAction(), GetDamageBuilder(), GetCleanDamages(), if(), DoDamageToPosition() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, switch(), SendDrawFunctionFinished(), while(), InitPoints(), GenerateMissionSpots(), foreach() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, Update(), SpawnState(), SetSpawnDelay(), OnSpawned(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, RunTask() (+15 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, Equals(), DecreaseValue(), if(), InitValus(), GetValue(), HasValue() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, EmptyNextRoundProduction(), CancelProduction(), catch(), CheckProductions(), RemoveFromRunningProductions(), ProductionProcessor(), RemoveFacilityFromCache() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, ReturnReservedItems(), ResearchLab, ResearchQuery(), RemoveStorage(), GetCharacterNominalResearchTimeSecondsWithLevelDifference(), GetAdditiveComponentForTimeWithLevelDifference(), GetFacilityInfo() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, foreach(), catch(), HandleInsertAveragePrice(), HandleGetWorldAveragePriceByTrades(), GetTrainingMarketEid(), GetWorldAveragePriceByTrades() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, TryCollectCoreConsumption(), OnWarmUpCycle(), OnOnlineStatusChanged(), OnUpdateToDb(), OnUpdate(), ToDictionary(), PostCoreSubtract() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, Unequip(), switch(), SendAmmoUpdatePacketToPlayer(), ToDictionary(), Initialize(), InitState(), GetLock() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, GetInsuranceEndDates(), GetCorporationInsurances(), GetConditions(), GetInsurance(), IsItemInsuredByCharacter(), InsuranceInfoRecordToDictionary(), GetInsuranceState() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.18
Nodes (22): FileSystem.cs, FileSystem.cs, while(), ToString(), ReadAllText(), using(), ReadAllBytes(), MoveFile() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.09
Nodes (22): Player.cs, ApplyEffect(), AddInCombatWith(), ApplyPvPEffect(), ApplyHighwayEffect(), using(), UpdateVisibility(), SetCombatState() (+14 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, TerrainUpdateMonitor(), UnsubscribeLayerUpdatedEvents(), TileUpdateInfo(), switch(), OnTileUpdated(), Perpetuum.Zones.Terrains (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, AddItem(), AcceptVisitor(), CollectHangarRentAsync(), CheckAccessAndThrowIfFailed(), catch(), CollectHangarRent(), GetHangarStorage() (+14 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, SpreadAssistThreatToNpcs(), TryGetConstructionRadius(), SendPacketToWitnessPlayers(), Perpetuum.Units, GetBlockingRadiusOrDefault(), AddThreat(), AddEffectsDebugInfo() (+13 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, OnCurrentModeChanged(), InitializeLookupsAsync(), MainViewModel(), Logout(), AddStubChange(), EconomyInsuranceRepository(), AutoMarketRepository() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): Item.cs, Perpetuum.Items, GetPropertyModifier(), Item, Initialize(), OnPropertyChanged(), AddProperty(), AcceptVisitor() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, UnlockEpAndReset(), Perpetuum.Accounting, LogTransaction(), PackageGenerateAll(), InsertPenaltyPoint(), AddExtensionPoints() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, OnUpdate(), PBSObjectHelper(), _pbsUnit_Dead(), OnUnitDamageTaken(), RemoveFromZone(), TakeOver(), using() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, AddEquipmentSetsMergeAsync(), AddActivityRatesAsync(), AddEquipmentSetMembersAsync(), AddPackagesMergeAsync(), AddLeaderboardRewardsAsync(), AddObjectivesAsync() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, foreach(), catch(), GetOrAddBonusCollector(), CheckBonusExpire(), using(), UpdateExpiredMissions(), SetMissionBonus() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, PerpetuumException(), Init(), GetRewardMultiplierByLevel(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_RandomMissionTarget(), Visit_MissionTarget_RND_use_itemsupply(), Visit_MissionTarget_RND_submit_item() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, ICoreUseHandler, GetCycleTimeMs(), CreateActiveEnergyState(), CreateWarmUpEnergyState(), Exit(), Perpetuum.Zones.PBS, IEnergyStateFactory (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, areaAction(), action(), GetMineralLayerOrThrow(), GetAvailableMineralTypes(), GetAvailablePlantTypes(), GetMaterialTypeAtPosition(), PutPlant() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, PerpetuumException(), SetTriggeredMissions(), ResetMissionDataCache(), switch(), InitPossibleMinerals(), InitGeoscanDocuments(), InitMissionResolveInfos() (+13 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, SendNodeUpdate(), OnRemovedFromZone(), Perpetuum.Zones.PBS.Turrets, OnUpdateToDb(), HandlePBSEvent(), LockHostile(), GetDebugInfo() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): Channel.cs, SendJoinedToMember(), SendAddMemberToAll(), RemoveMember(), Perpetuum.Services.Channels, foreach(), Equals(), CreateNotificationMessage() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, InsertDynamicArtifacts(), GenerateMissionAtLocationReport(), Init(), GetStandingData(), PlaceRandomPoint(), MissionAdvanceDockInTarget(), Perpetuum.Services.MissionEngine (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, GiveUpAssignment(), Expired(), GiveToVolunteer(), GetContainer(), SendDeliveryMessage(), return(), RetrieveToBasePublicContainer() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, GetPrimaryUnitLock(), FindNewAttackPosition(), FindNewAttackPositionAsync(), foreach(), ReturnToHomePosition(), IsAttackable(), IsValidAttackPosition() (+12 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, GetPrimaryLock(), GetLocks(), GetLockPackets(), GetLockByUnit(), GetFinishedPrimaryLock(), AddLock() (+12 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, PushPlayersFromPosition(), LogDockingBaseLoot(), HandleDockingBaseDead(), if(), InsertPBSLog(), WritePBSLog(), using() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, MarketHelper(), Init(), InsertGammaPlasmaOrders(), LoadDefaultMarketsToDictionary(), GetMaxReactorPlasmaPrice(), GetMarketOrdersCount() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, SendErrorMessageToOwner(), Repair(), Pack(), PackMany(), Perpetuum.Items, foreach() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, HarvesterModule(), DoHarvesting(), GenerateHeat(), foreach(), using(), Perpetuum.Modules (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, Build(), AddLoot(), PinCodePacketBuilder(), OnEnterZone(), SendLootListToLooters() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, Perpetuum.Services.Steam, HasSteamApp(), ISteamManager, if(), SteamEncryptedAppTicket_GetTicketAppID(), SteamEncryptedAppTicket_BIsTicketForApp() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, GetRemoteChannel(), BandwidthHandler(), foreach(), CloseAllChannels(), UseRemoteChannel(), while() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, return(), PBSActiveObjectAction(), OnUpdate(), Perpetuum.Zones.PBS.HighwayNode, IsGoodHighwayTarget(), GetConnectedHighwayTargets(), GetOutgoingLiveSegments() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, foreach(), Equals(), DamageWallOnTile(), CubeAction(), Perpetuum.Zones.Terrains, ProcessAll(), return() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, SendToAll(), ProcessMessageQueue(), SendByCorporationRole(), SendToAccount(), Enqueue(), CorporationMessageSender() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, CheckPvpState(), CheckContainerType(), CheckFieldTerminalRange(), CheckPlayerState(), Perpetuum.RequestHandlers.Zone.Containers, SendClientMessageOnComplete() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, Factory(), CanKick(), CompareGang(), CanSetRole(), HasRole(), GetGangData() (+11 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.11
Nodes (19): Mission.cs, RandomMission(), MatchStandingToLevel(), Perpetuum.Services.MissionEngine.Missions, Init(), GetTypeRelatedExtensionBonus(), GenerateMyDictionary(), GetHitMitigationBonus() (+11 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, nameof(), NewRobotDialogViewModel(), LoadCloneAsync(), InitializeAsync(), BuildRobotItems(), Cancel(), BuildSummary() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, ToOnlineCharacters(), ToAll(), ToAccount(), ToCharacter(), ToClient(), WithOk(), WithEmpty() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, Ratio(), Min(), Perpetuum, Normalize(), Max(), ToBool(), RotateLeft() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, ToGatheringIndustrialDroneAI(), ToHomeAI(), WriteLog(), Update(), foreach(), Exit() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, UpdateState(), SapStateAnnouncer(), Strip(), switch(), foreach(), BuildTopicFromState() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, Perpetuum.Services.MissionEngine.MissionBonusObjects, MissionBonus(), Init(), if(), GetBonusTimeMultiplier(), FromRecrod() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.11
Nodes (18): Npc.cs, Tag(), Perpetuum.Zones.NpcSystem, return(), ShouldFlee(), OnDead(), HandleNpcDead(), HandleNpcDeadAsync() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, HasEffectOrPending(), CancellableDespawnHelper(), Create(), DespawnStrategy(), Update(), UnitDespawnerCanApplyEffect() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.22
Nodes (18): IFileSystem.cs, IFileSystem.cs, GetFiles(), CreatePath(), Exists(), CreateDirectory(), WriteAllBytes(), WriteAllLines() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, IsEveryNTurn(), IsInSameGang(), IsZoneOrPositionValid(), GetAttachedDisplayOrderForNpc(), Perpetuum.Services.MissionEngine.MissionTargets, OnPresenceExpired(), Log() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Get(), Delete(), DeleteAll(), Add(), Update() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, AddParticipant(), AddParticipants(), Build(), WithSapEntityID(), WithWinnerCorp(), WithPoints() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, OnNodeExpired(), OnNodeDecrease(), OnNodeUpdated(), Update(), HasMineral(), LoadMineralNodes() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, AddComponentsAsync(), AddAggregateValuesAsync(), AddBeamAssignmentAsync(), AddTechTreeAsync(), AddItemResearchLevelsAsync(), AddEntityDefaultsMergeAsync() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, OnPlayerExitZone(), IStrongholdPlayerStateManager, OnPlayerAddToZone(), OnPlayerEnterZone(), StrongholdPlayerStateManager(), SendEntryMessage() (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, return(), PlantInfo, SetPlant(), SetGroundType(), GetHealthRatio(), Equals() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.11
Nodes (18): NewRobotDialog.xaml.cs, PickPrototypeAttribute_Click(), PickCategoryMain_Click(), PickPrototypeCategory_Click(), OnPreviewKeyDown(), InitializeComponent(), Close(), NewRobotDialog() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, GetId(), GetRandom(), if(), IInterzoneGroup, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzoneGroup() (+10 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, CalculateFinalReward(), CalculateAllRewards(), CalculateEstimation(), VisitMission(), VisitRandomMission(), Perpetuum.Services.MissionEngine.Missions (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.12
Nodes (17): Container.cs, RemoveItem(), if(), RelocateItem(), RelocateItems(), ReloadItems(), AddLogEntry(), AddItem() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, ExportEntityAsync(), ApplySelectedCategoryToCurrentRow(), CanExport(), EntitiesViewModel(), TranslatedName(), OpenNewRobotDialogAsync(), RemoveRow() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, HandlePaint(), HandleCalibrationTemplateItem(), HandleLottery(), HandleEPBoost(), if(), HandleServerWideEpBooster() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.12
Nodes (17): Market.cs, SeasonActivityEvent(), using(), return(), InsertVendorSellOrder(), ForceInsertAveragePrice(), GetDockingBase(), if() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, ToString(), Perpetuum.PathFinders, OnPathFinderDebug(), Node(), HasPath(), for() (+9 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, AcceptVisitor(), GetSpawnPosition(), ConsumeAmmo(), CloseAllChannels(), CreateAndConfigureRcu(), Perpetuum.Modules (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, WriteLog(), ToActiveState(), ToWarmUpState(), OnWarmUpCycle(), PostCoreSubtract(), OnActiveCycle(), GetKickStartCoreRatio() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, Update(), LootItemRepository, IsEmpty(), if(), LootItem() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, Enter(), Exit(), IsValidSupportPosition(), RunModules(), Perpetuum.Zones.NpcSystem.AI, ScoreCandidate(), HasLineOfSight() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, VisitSingleTileTerraformingOperation(), TryDoOperationAndCheckAffectedBySlope(), VisitBlurTerraformingOperation(), VisitLevelTerraformingOperation(), TerraformingOperationVisitor, ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, Perpetuum.Services.ProductionEngine.Facilities, GetRepairRatio(), GetRepairPrice(), if(), return(), Repair (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, ProductionLogList(), ProcessComponentRequirement(), Perpetuum.Services.ProductionEngine, ProductionLogInsert(), InsertComponentToSql(), InsertProductionComponentsForRobotComponent(), LoadFacilityEidsFromActiveZones() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, Perpetuum.EntityFramework, LoadTree(), Update(), LoadByOwner(), Insert(), IEntityRepository (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, StringFormatMethodAttribute(), PublicAPIAttribute(), UsedImplicitlyAttribute(), Perpetuum, NotifyPropertyChangedInvocatorAttribute(), LocalizationRequiredAttribute() (+9 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, UpdateOwnerToSql(), UpdateValidUntil(), WriteBody(), OnCreate(), GetRegisteredMembers(), GetRegisteredDictionary(), IsRegistered() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_kill_definition(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget_RND_find_artifact(), Visit_MissionTarget_RND_fetch_item(), Visit_MissionTarget_RND_drill_mineral(), Init() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, SetFindRadius(), Save(), LoadByZoneId(), Perpetuum.Services.MissionEngine, switch(), GetTerminalSpotsFromZone(), GetAmountByType() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, GetNextWave(), GetActiveReinforcments(), GetHomePos(), foreach(), FindSpawnPosition(), ComputeFieldPercentConsumed() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, RegisterCreator(), if(), foreach(), GenerateNewFlagsMap(), for(), CreatePlantMap(), CreateAltitudeBitmap() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, MissionStartFromFieldTerminal(), if(), MissionProcessor(), FindMissionInProgress(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, SendRunningMissionListAsync() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, RollNextSpawnTime(), Perpetuum.Services.Relics.RelicManagers, RefreshBeam(), Start(), foreach(), GetNextRelicType() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, OnUpdate(), OnConnectionDeleted(), OnEnterZone(), GetTargetUnits(), if(), Enter() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, AcceptVisitor(), OnAction(), DrillMineralEventInfo(), Extract(), GenerateHeat(), Perpetuum.Modules, using() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, ToDictionary(), SetRandomName(), SetItemName(), VolumeWrapperContainer, AcceptVisitor(), GetAssignmentInfo(), AddItem() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, EjectCargo(), catch(), SetTurretType(), Perpetuum.Zones.RemoteControl, Save(), OnUpdate() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, IsAffectsAverage(), GetMarket(), GetValidModifyInfo(), if(), Factory(), Cancel() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, catch(), foreach(), DrillMineralEventInfo(), for(), DoExtractMinerals(), Perpetuum.Modules (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, OnUpdate(), OnUnitLockStateChanged(), OnAggression(), Kill(), IsHostilePlayer(), IsFriendly() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, SpawnPlants(), SetBlockInfo(), RenewMaterial(), SetPlantInfo(), KillOnDistance(), GrowPlants(), ForEachInCube() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, LootService, LoadIntrusionLootInfos(), LoadNpcLootInfosFromDb(), LootGeneratorItemInfo(), IntrusionLootInfo(), GetNpcLootInfos() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, SetHealth(), SetDamaged(), AsRepackaged(), AsDamaged(), LootItemBuilder() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, Update(), RemoveExpiredOrphansFromZone(), RemoveFromZone(), SessionlessPlayerTimeout(), GetHashCode(), DoUpdate() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.12
Nodes (16): Flock.cs, ToString(), Update(), SpawnOriginSelector(), RemoveAllMembersFromZone(), SpawnAllMembers(), Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, using(), Perpetuum, NextString(), NextTimeSpan(), NextLong(), NextDouble() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, if(), OnFlockAdded(), foreach(), OnFlockAllMembersDead(), DynamicPresenceExtended(), ClearFlocks() (+8 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, WithToken(), WithRadius(), WithRadiusModifier(), WithTargetSelector(), WithDurationModifier(), SetType(), WithCorePerTick() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, Save(), ReloadAsync(), RemoveRow(), RobotTemplatesViewModel(), OnSelectedRowChanged(), MatchesFilter(), OnFilterTextChanged() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, CanApplyEffect(), AddEffect(), Apply(), RemoveEffectsByType(), ProcessNewEffects(), RemoveEffectsByCategory(), RemoveEffectByToken() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, ToDictionary(), SetCooldownInterval(), OnEnterZone(), OnUpdate(), Perpetuum.Zones.Teleporting, ApplyEffect() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.13
Nodes (15): Gate.cs, IsVisible(), IsHostileFor(), OnEnterZone(), OnDamageTaken(), GetUnitsWithinRange2D(), AcceptVisitor(), GetDebugInfo() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, if(), FlushInsertList(), FlushLogInfos(), foreach(), catch(), Perpetuum.Services.MissionEngine (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, UpdatePlayerVisibility(), Perpetuum.Services.Relics, OnUpdate(), RemoveFromZone(), ToDebugDictionary(), GetRelicInfo(), isLifeSpanExpired() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, Abbreviate(), BuildTopicFromState(), BuildChatAnnouncement(), HandleMessage(), IsUpdatable(), Strip(), Perpetuum.Services.EventServices.EventProcessors (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, AcceptVisitor(), BlobEmissionModulatorModule(), AddProperty(), ConsumeAmmo(), BlobEmissionProperty(), BlobEmissionRadiusProperty() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, foreach(), if(), EntityRepository(), while(), LoadDefaultsAsync(), LoadStatsAsync() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, if(), OnIsLoadingChanged(), LoadAsync(), foreach(), catch(), CanRecalculate() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, OnSelectedRowChanged(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, OnRowPropertyChanged(), FlocksViewModel(), catch(), TryAddNew() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, return(), RemoveSpecialCharacters(), IsNickAllowedForPlayers(), Perpetuum, RemoveComment(), IsIPv4() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, Exists(), CountNonEnabledDefinitions(), EntityDefaultReader(), GetEnablerAndRequiredExtensions(), Get(), GetByEid() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, A_string_the_driver_accepts_reports_nothing(), ConnectionStringSupportTests, An_unparseable_string_reports_nothing(), Absent_or_blank_input_reports_nothing(), A_quoted_value_containing_the_separator_does_not_invent_a_keyword(), A_keyword_no_list_could_have_predicted_is_reported() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, catch(), OnNewClick(), OnDeleteClick(), InitializeComponent(), OnDiscardClick(), Perpetuum.AdminTool.Views (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, Update(), for(), OnFlockAllMembersDead(), LoadFlocks(), if(), OnFlockAdded() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, SparkTeleportHelper(), CreateSparkTeleport(), GetCommon(), foreach(), GetAllSparkTeleports(), Get() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadTiersAsync(), LoadParticipantCountAsync(), LoadObjectiveCompletionAsync(), LoadObjectivesAsync(), LoadTierDistributionAsync(), LoadActivityRatesAsync(), LoadActiveLast7DaysAsync() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, RemoveDefaultUnit(), if(), Perpetuum.Zones.ZoneEntityRepositories, AddUserUnit(), IZoneUnitService, GetAll() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteULong(), WriteString(), WriteInteger(), WriteLong(), WritePosition(), WriteFloatBytes(), WriteDecimal() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, Update(), SetCurrentWeather(), SendWeatherUpdate(), Subscribe(), GetCurrentWeather(), for() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, GetUnlockedSparkData(), GetSpark(), GetActiveSparkId(), GetUnlockedSpark(), ConvertCharacterWizardSparkIdToSpark(), ActivateSpark(), Perpetuum.Services.Sparks (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, CreatePacketHeader(), AppendTarget(), AppendLong(), CombatLogPacket(), AppendInt(), AppendByte() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, GetTargetsByPosition(), FieldStealthEffectGenerator(), CheckDeploymentAndThrow(), foreach(), ApplyFieldEffect(), AddProperty() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, while(), AddPBSBase(), Stop(), return(), RemovePBSBase(), Start() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, ToString(), return(), Set(), SetMany(), SetAll(), Any() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, ZoneTerraformTest, CalculateSlopeByAltitude(), AreaTestProgramCodeSourceMethod(), HandleRequest(), for(), foreach(), GetSlopeFromBuffer() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, CleanupAllAttackers(), CheckState(), FindSpawnPosition(), ExpireWave(), CheckReinforcements(), CheckMessage() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildUpsertActivityRate(), BuildUpdateLeaderboardReward(), BuildUpdateTier(), BuildUpdateObjective(), BuildInsertObjective(), BuildDeleteTier(), BuildInsertLeaderboardReward() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, MakeRelic(), IsValidPos(), GetRelicListDictionary(), IsSpawnTooClose(), GetRelicCount(), Stop(), Perpetuum.Services.Relics (+7 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, while(), MineralNodeGeneratorBase(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, NormalizeNoise(), switch(), FindStartPosition(), CreateMineralNode() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): AStarFinderReusable.cs, AStarFinderReusable.cs, GetNeighbors(), Backtrace(), AStarFinderReusable, for(), foreach(), ToString() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, USING(), if(), SeasonRepository, while(), WITH(), VALUES(), TierDistributionRow() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, Perpetuum.Zones.NpcSystem.Presences, GetSummonerPlayer(), Init(), OnUpdate(), if(), DynamicPoolPresence() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, switch(), PerpetuumException(), OnAction(), LevelTerraformingOperation(), Perpetuum.Modules.Terraforming, SimpleTileTerraformingOperation() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetDescription(), if(), Perpetuum.Zones.Teleporting, SetActive(), SelectTypeByZones(), SetSourceRange(), UseTimeout() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, HasMembers(), if(), Get(), GetAllByCharacter(), GetAllChannelNamesByCharacter(), Update() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, Perpetuum.AdminTool.ViewModels, OnChassisDefinitionChanged(), OnHeadDefinitionChanged(), OnLegDefinitionChanged(), ModuleData, CategoryFlagsMask(), while() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.14
Nodes (14): Egg.cs, AcceptVisitor(), CheckSummoners(), RemoveFromZone(), Egg(), EndProgressBar(), OnUpdate(), Perpetuum.Zones.Eggs (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, Perpetuum.AdminTool.Views, while(), TranslationsView(), OnAddKeyClick(), foreach(), InitializeComponent(), OnSaveClick() (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, GetAll(), GravelRepository(), foreach(), GravelLayer(), GravelConfiguration(), Update() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, The_default_timeout_is_thirty_seconds(), ExecuteSingleRow_returns_the_first_row_and_null_when_there_are_none(), Parameters_are_passed_through_by_name(), Perpetuum.Tests.Unit, The_command_type_is_inferred_from_whether_the_text_contains_a_space(), Execute_returns_one_record_per_row() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, ToString(), OnPathFinderDebug(), FindPath(), GetHashCode(), FindPathAsync(), return() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, OnSelectedSetChanged(), LoadSetDetailAsync(), DeleteSet(), EquipmentSetsViewModel(), CreateSet(), AddThreshold(), RemoveThreshold() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, values(), MoveToFolderById(), GetAll(), if(), MineralScanResultRepository(), InsertOrThrow() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, GetEP(), CreateRelicInfoFromRecord(), GetByNameFromDB(), GetByIDFromDB(), SetPosition(), Perpetuum.Services.Relics (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, StandingInfo(), ToDictionary(), Remove(), WriteStandingLog(), TryGetStanding(), ReloadStandingForCharacter(), GetStandingLogs() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, DeleteDecor(), DecorObjectsToDictionary(), SpreadDecorChanges(), SpreadDecorDelete(), UpdateDecorSql(), Perpetuum.Zones.Decors (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, Start(), TerrainFactory(), switch(), PerpetuumBootstrapper, SteamManager(), Perpetuum.Bootstrapper, InvalidOperationException() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, RelicSpawnInfoRepository(), RelicSpawnInfo(), HasPosition(), Perpetuum.Services.Relics, Position(), if() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, SaveAll(), Perpetuum.AdminTool.ViewModels, ReloadAsync(), RemoveSelected(), ResolveName(), OnRowPropertyChanged(), MatchesFilter() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.14
Nodes (14): SessionManager.cs, OnSessionRsaKeyReceived(), foreach(), IsOnline(), Get(), OnSessionDisconnected(), OnConnectionAccepted(), Contains() (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, SetRole(), PerpetuumException(), Perpetuum.Groups.Gangs, RemoveMember(), OnGangMemberRemoved(), if() (+6 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, CreateItems(), Activate(), ListGoodiePacks(), GetMyRedeemableItems(), GetGoodiePacks(), GetNonRedeemedCampaignIds(), GetAll() (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonAddLeaderboard(), Perpetuum.Services.Channels.ChatCommands, SeasonActivate(), SeasonForceEnd(), SeasonCreate(), SeasonAddTier(), SeasonAddRate() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, if(), GetFreelancerCorporation(), GetBySchool(), DefaultCorporation(), GetDockingBase(), GetDockingBaseEid() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, IEscalatingPresenceFlockSelector, IEscalatingFlocksReader, GetMaxLevelForPresence(), foreach(), GetFlocksForPresenceLevel(), GetByPresence() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, LoadUnitOrThrow(), Perpetuum.Units.DockingBases, GetTrainingDockingBase(), GetPublicContainer(), GetPublicCorporationHangarStorage(), GetProductionFacilities(), GetStationService() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, Enter(), Exit(), Perpetuum.Zones.NpcSystem.AI, FindScreenPath(), FindNewCoverPositionAsync(), IsValidCoverPosition(), IsAtScreenTarget() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, DeleteNeutralStandings(), foreach(), Delete(), GetAll(), GetStandingForCharacter(), InsertOrUpdate() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.14
Nodes (14): Area.cs, ToString(), GetHashCode(), ForEachXY(), FromRectangle(), AddBorder(), ContainsInInnerCircle(), Point() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, ResolveEntityName(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged(), RemoveSelected(), TryAddNew(), RobotTemplateRelationsViewModel() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, UpdateAllProperties(), UpdateCleanDamages(), WeaponAmmo, Perpetuum.Modules.Weapons, if(), GetPropertyModifier() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, ToString(), if(), Perpetuum.EntityFramework, GetOrThrow(), ToDictionary(), CalculateVolume() (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, GetPublicContainer(), catch(), GenerateName(), GetFieldTerminalInfo(), FieldTerminal(), ToDictionary() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, AddEffect(), CanApplyEffect(), OnZoneEffectRemoved(), InitCollection(), OnZoneEffectAdded(), OnEnterZone() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, GetOrThrow(), GetByCorporation(), DefaultAlliance, GetCharacterMembers(), Create(), return() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, ApplyCurrentEffect(), ActiveWork(), ActiveEnergyState(), SaveToDb(), RemoveCurrentEffect(), WarmUpEnergyState(), OnEffectChanged() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, CreateAndAddFlock(), ClearFlocks(), OnWaveSpawn(), OnPresenceExpired(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, LoadFlocks() (+6 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, CreatePacket(), fixed(), Dispose(), Send(), ReceiveCallback(), Perpetuum.Network, OnProcessOutputPacketData() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, UpdateHolderCell(), UpdateGrid(), if(), Perpetuum.Zones.Terrains, Update(), TerrainUpdateNotifier() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, while(), IsUniqueCategoryFlags(), return(), Perpetuum, CategoryFlagsExtensions(), IsCategoryExists() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, SampleDecorEnvironment(), SpreadDecorChanges(), Initialize(), InsertDecorSql(), Perpetuum.Zones.Decors, DrawDecorEnvironment(), DeleteDecorSql() (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, foreach(), AllianceNameOrNickTaken(), AllianceRoleHistory(), return(), switch(), Perpetuum.Groups.Alliances (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.15
Nodes (13): Area.cs, Union(), Intersect(), FromRadius(), for(), if(), Equals(), Distance() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.29
Nodes (13): Guard.cs, Guard.cs, ThrowIfNullOrEmpty(), ThrowIfNotNull(), ThrowIfError(), ThrowIfFalse(), return(), Equals() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, CreateEntityFromRecord(), GetChildByDefinition(), GetChildrenCount(), LoadRawTree(), GetName(), Insert(), LoadByOwner() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, SaveNewPackage(), RemoveItem(), PackagesViewModel(), OnFilterTextChanged(), NewPackage(), OnSelectedPackageChanged(), LoadSelectedDetailAsync() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, TryAddNew(), SaveAll(), catch(), OnRowPropertyChanged(), OnFilterTextChanged(), MatchesFilter(), ResolveSpawnName() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, AddThreat(), AddBodyPullThreat(), UpdatePseudoThreats(), SmartCreature(), return(), RemovePseudoThreat(), LookingForHostiles() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, GetPosition(), FixZ(), CreateArea(), GetPassablePositionFromDb(), IsWalkable(), IsWalkableForNpc() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, RemoveFromZone(), SetLoots(), ToDebugDictionary(), SetAlive(), PopRelic(), IsAlive() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, FindPassablePointInRadius(), DoAoeDamage(), CheckLinearPath(), DoAoeDamageAsync(), Perpetuum.Zones, ILayerFileIO, IsTerrainConditionsMatchInRange() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, UpdateUsedComponents(), ToString(), ScaleComponents(), ProcessComponentRequirement(), SearchForAvailableComponents(), SpawnRequiredComponentsAdmin(), ToDictionary() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, Update(), while(), Start(), lock(), ProcessLayerActions(), Perpetuum.Zones.Terrains.Materials.Minerals (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, Shutdown(), if(), SendToAll(), SendStateToAll(), Perpetuum.Host, StateToDictionary() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, lock(), ItemPropertyModifier(), Increase(), OverheatHandler(), Perpetuum.Robots, if() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, CheckPvpState(), CheckCombatState(), CheckFieldTerminalRange(), CheckContainerType(), CheckActiveModules(), Perpetuum.RequestHandlers.Zone.Containers (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): ConnectionActivityTests.cs, ConnectionActivityTests.cs, ConnectionActivityTests, Silence_is_measured_from_the_last_received_data(), Perpetuum.Tests.Unit, Concurrent_receives_do_not_lose_the_longest_gap(), Receiving_data_resets_the_silence(), A_connection_that_never_received_anything_reports_no_longest_gap() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, LoadAll(), LoadCorporationInfo(), Perpetuum.Groups.Corporations, LoadAllianceRaces(), GetAllianceEidByCorporationEid(), IsAllianceDefault(), GetCorporationName() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Subscribe(), OnNext(), OnError(), OnSubscribe(), Perpetuum.Reactive, Observable (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, FindSpawnPosition(), CheckMessage(), catch(), CheckState(), CleanupAllAttackers(), OnPresenceExpired(), GetNextWave() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, Perpetuum.Services.Mail, NewMassMailCount(), OpenMail(), ListFolder(), if(), catch() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, if(), AddProperty(), AddEffectModifier(), CalculateValue(), ConsumeAmmo(), GeoScannerModule() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.15
Nodes (13): Position.cs, GetRandomPositionInRange2D(), Equals(), DirectionTo(), for(), while(), Position(), IsWithinRangeOf2D() (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, ToString(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, SetTargetFromConfig(), OnInsertToDb(), ToDictionary(), IsBetterThanOther() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, Perpetuum.AdminTool.ViewModels, SaveAsync(), SeedTranslations(), OnCloneSourceChanged(), nameof(), LoadCloneAsync(), CanSave() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, UpdateOrDeleteItem(), Perpetuum.Zones.Intrusion, IsInRangeOf3D(), SubmitItem(), PlayerItemProgress, GetItemInfo(), AppendPlayerTopScoresToPacket() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, MissionInProgressCollector, AnyMissionOfCategotryRunning(), AnyMissionOfCategotryAndLevelRunning(), GetMissionsInProgress(), IsMissionCurrentlyRunning(), AddMissionInProgress() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, if(), AcceptVisitor(), AddProperty(), foreach(), RemoteCommandTranslatorModule(), OnApplyingEffect() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, foreach(), DisplayMissionSpotsProcess(), CollectMissionSpots(), DoBeams(), Factory(), switch() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, var(), LoadVelocityAsync(), return(), LoadPriceIndexAsync(), EconomyMarketHealthRepository(), LoadBasketAsync() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.29
Nodes (13): FakeSession.cs, FakeSession.cs, HandleLocalRequest(), FakeSession(), DeselectCharacter(), ForceQuit(), CreateLocalRequest(), SignIn() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, NullMineralNodeRepository, Perpetuum.Zones.Terrains.Materials.Minerals, using(), Update(), Insert(), DecompressNodeValues() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, catch(), SwitchZoneDegrade(), ZoneSetTilesControl(), using(), LockOrUnlockZoneLayers(), foreach(), HandleLocalRequest() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, TrainingExitStrategy(), HardcodedLookUp(), if(), Perpetuum.Zones.Teleporting.Strategies, switch(), foreach() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel(), AddBasketItem(), CanRefresh(), catch(), RefreshAsync(), Perpetuum.AdminTool.ViewModels (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, LoadDerivedMaterialsAsync(), LoadCoveredMaterialsAsync(), LoadConfigAsync(), foreach(), LoadTradeListAsync(), LoadGatherBreakdownAsync(), LoadNicFlowAsync() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, Cancel(), FakeDbCommand(), Dispose(), CreateParameter(), ExecuteNonQuery(), ExecuteReader() (+5 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, Create(), Corporation, GetProximityProbeEids(), GetMaximumProbeAmount(), GetLandMineEids(), GetOrThrow() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, ToString(), TrySpawnRift(), IsExcluded(), ICustomRiftConfigReader, GetPosition(), GetExclusionCategories(), IN() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, catch(), CheckDefinitionRelatedConditionsOrThrow(), OnSummonSuccess(), GetConstructionRadius(), OnEnterZone(), OnRemovedFromZone(), OnDead() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, SendTerrainData(), Stop(), CancelLogout(), SendBeam(), NullZoneSession, EnqueueLayerUpdates() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo(), if(), HandleRequest(), using(), Perpetuum.RequestHandlers (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, while(), switch(), SendBitmapFinished(), FromRecord(), DrawOneCategory(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, MissionTargetSuccessLogEntry (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.17
Nodes (12): Presence.cs, AddDebugInfoToDictionary(), LoadFlocks(), Perpetuum.Zones.NpcSystem.Presences, FlockFactory(), CreateFlock(), OnFlockNpcCreated(), ToDictionary() (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, Perpetuum.Items.Ammos, ModifyOptimalRange(), ModifyCycleTime(), GetParentModule(), GetOrLoadParentEntity(), if() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, UnequipAmmo, using(), if(), CheckPvpState(), CheckContainerType(), CheckFieldTerminalRange() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, OnApplyingEffect(), RemoveEffect(), CanApplyEffect(), if(), Perpetuum.Modules.EffectModules, SetupEffect() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, JoinMember(), DisbandGang(), GetGangByMember(), GetGang(), CreateGang(), IGangManager (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, if(), Contains(), foreach(), GetMostValuableTarget(), Clear(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, catch(), using(), Update(), Stop(), RefreshAsync(), if() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, UpdateIfRelated(), ToPropertyModifier(), ToString(), AddToDictionary(), ToDebugString(), ItemProperty(), IsRelated() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, MissionAgent(), FromRecord(), Init(), if(), GetConfigMissionsByCategoryAndLevel(), CollectMyMissions() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, ServerInfoManager(), Serialize(), ServerInfo, PostCurrentServerInfoToWebService(), if(), Perpetuum.Services.Relay (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, Grid(), foreach(), GetCells(), GetCell(), GetCellCoordIndex(), while() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, catch(), TypedParameter(), Stop(), Map(), InitContainer(), if(), InitRelayManager() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, UpdateWeightToSql(), ToDictionary(), ToString(), return(), GetAsUnit(), GetDisplayType(), Perpetuum.Zones.PBS.Connections (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, Update(), while(), Push(), OnStateChanged(), if(), DirectClear() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, ToString(), UnitStates(), Unit, SetFlag(), OnArmorChanged(), return() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, OnUpdate(), CreateSuccessBeam(), GetUseResult(), CreateInteractionBeam(), IsInAlarmSwitchRange(), catch(), CanUseAndCheckError() (+4 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithVisibility(), WithType(), WithTarget(), WithSlot(), WithState(), WithSource(), WithBulletTime() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, CheckStanding(), ToDictionary(), ToString(), Perpetuum.Services.MissionEngine.Missions, MissionStandingRequirement(), MissionIssuer() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, ToVector2(), while(), Perpetuum, GetNonDiagonalNeighbours(), OffsetInDirection(), IsInRange(), GetNearestPoint() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, if(), HandleRequest(), RelocateItems, using(), CheckContainerType() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, using(), UnstackAmount, if(), HandleRequest(), catch() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, SendBeamIfVisible(), Perpetuum.Zones, SendBeam(), ResetLogoutTimer(), IZoneSession, SendPacket() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, GetStaticUnits(), GetBuildingsDictionaryForCharacter(), UpdateUnitRelations(), Perpetuum.Zones, IsOverlappingWithCategory(), GetTeleportColumns(), GetUnitsWithinRange2D() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, ToString(), return(), ReadAll(), IMineralConfiguration, MineralConfiguration, IMineralConfigurationReader (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, LoadAllBalancesAsync(), EconomyMoneySupplyRepository(), LoadTotalNicAsync(), LoadSnapshotsAsync(), LoadTop10CorpAsync(), LoadTop10Async() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, ProcessQueueAsync(), GetQueueInfoDictionary(), Perpetuum.Zones, ProcessQueue(), foreach(), EnqueuePlayer(), catch() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, CheckTimer(), SetSpawnDelay(), Update(), SpawnNextWave(), RunTask(), IsValidSpawnPosition(), NextWaveReady() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, UpdatePlayerVisibility(), UpdateVisibility(), UpdateVisibilityOf(), GetUnitsWithinRange2D(), foreach(), Perpetuum.Units, GetVisibleUnits() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, BuildDeleteSet(), BuildDeleteMember(), SetIdExpr(), RawSqlChange(), BuildUpsertThreshold(), BuildInsertMember() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, ToDictionary(), TryCollectCoreConsumption(), AcceptVisitor(), OnEnterZone(), CreateWarmUpEnergyState(), IsContributing(), GetLevelIncrease() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, if(), GetAllActivePresences(), GetNextPresence(), HasActivePresence(), GetActivePresence(), ToString() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, PresencesView(), Perpetuum.AdminTool.Views, while(), if(), OnShowFlocksClick(), OnReloadClick() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, OnUnitsFound(), GetRegisteredCharacters(), if(), IsAllProbesVisible(), OnDeviceDead(), GetMaxRegisteredCount(), SetDespawnTime() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, ToString(), while(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, GetHashCode(), FindSpawnPosition(), Distance(), FindNextRoamingPosition() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, Stop(), if(), Init(), Perpetuum.Services.Economy, Start(), TakeSnapshotAsync() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, SetDockingBaseVisibleOnMap(), Perpetuum.Zones.PBS, SetNetworkVisibleOnTerritoryMap(), OnSave(), if(), Init() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, VisitSingleTileTerraformingOperation(), VisitTerraformingOperation(), VisitLevelTerraformingOperation(), Factory(), using(), switch(), Point() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, OpenMail(), ListUsedFolders(), MoveToFolder(), NewMailCount(), ListMails(), DeleteFolder(), using() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, Perpetuum.RequestHandlers, Visit(), InfoBuilder(), AddEntityInfo(), HandleRequest(), AddItemInfo() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, GetDefinitionsByCategoryFlag(), GetByCategoryFlags(), GetByName(), GetByEid(), GetAll(), TryGet() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, Connect(), ClientConnection(), SendAsync(), if(), Send(), Perpetuum.Network (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, Refine(), GetMaterialExtensionBonus(), RealMaxSlotsPerCharacter(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialMultiplier(), Refinery (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, FilterByMissionLevel(), if(), Perpetuum.Items.Templates, GetRelatedTemplate(), GetRandomByMissionLevelAndRaceID(), FilterByRaceID() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, UpdateVisibility(), Perpetuum.Zones.RemoteControl, IsHostilePlayer(), OnUpdate(), OnUnitLockStateChanged(), OnAggression(), IsDetected() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage(), ToDictionary(), Perpetuum.Containers, CorporationHangarRentInfo, if(), GetParentDockingBase() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, ToDictionary(), switch(), ProductionInProgressRepository(), GetAllByFacility(), if(), GetAll(), ProductionInProgress() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, AcceptVisitor(), Perpetuum.Groups.Corporations, if(), CorporateHangarFolder, OnLoadFromDb(), CreateCorporateHangarFolder() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetExtensionIDByName(), GetExtensionName(), GetExtensionPrerequireTree(), GetExtensionsByAggregateField(), GetExtensionIDsByName(), Perpetuum.Services.ExtensionService, GetRequiredExtensions() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.17
Nodes (12): Damage.cs, Perpetuum.Modules.Weapons, DamageBuilder, foreach(), Damage(), IDamageBuilder, DamageInfo(), WithAllDamageTypes() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, Kill(), GetWallHealerRadius(), HealWallsInRadius(), Initialize(), IsMedicineLeft(), CreateDeployableItem(), Perpetuum.Zones.PlantTools (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, ICorporationMessageSender, SendToAll(), Perpetuum, SendByCorporationRole(), SendToAccount(), IMessageSender (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, Perpetuum.Services.MissionEngine.MissionDataCacheObjects, IsTargetSelectionValid(), LoadAllValidators(), ITargetSelectionValidator, if(), TwoPointIslandValidator() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, default(), DataRecordStepper(), Contains(), valueFactory(), RecordToDictionary(), GetValue(), Perpetuum.Data (+4 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, Every_documented_function_exists(), DocumentedNames(), StoredProcedureConformanceTests, for(), Every_documented_stored_procedure_exists(), ProcedureNameFromDocumentedFileName() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, Perpetuum.Zones.Intrusion, IntrusionHelper, using(), foreach(), AddOwnerIncome(), catch() (+3 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, if(), foreach(), DropLootFromSecondaryDefinitionToZone(), HandleMissionEvent(), AttachToUnit(), ToDictionary(), ToString() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.18
Nodes (11): Presence.cs, Presence(), AddFlock(), OnFlockRemoved(), if(), foreach(), Log(), CreateAndAddFlocks() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, Install(), if(), foreach(), Record(), WhenNonQuery(), RowsAffectedFor() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): RoamingState.cs, RoamingState.cs, switch(), Update(), RoamingState(), foreach(), if(), Perpetuum.Zones.NpcSystem.Presences.PathFinders (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Update(), Perpetuum.Zones.CombatLogs, Save(), if(), catch(), CombatLogger() (+3 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, Update(), BlobHandler(), BlobEffectProperty(), if(), Perpetuum.Zones.Blobs, CalculateValue() (+3 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, if(), CalculateHashCode(), foreach(), Perpetuum.Data, while(), InsertAndGetIdentity() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, if(), CanTransfer(), CanPayOut(), GetMemberRole(), CancelAllCorporationOrders(), PrivateCorporation(), return() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, Perpetuum.Services.Channels, TopicChanged(), MemberLeft(), MemberJoin(), ChannelLoggerFactory(), Log() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, OnReloadClick(), InitializeComponent(), OnAddClick(), if(), FlocksView(), Perpetuum.AdminTool.Views (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, TryGetStanding(), ReloadStandingForCharacter(), SetStanding(), Perpetuum.Services.Standing, IStandingHandler, GetStandingsList() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, OnCancelClick(), catch(), ConnectionSettingsWindow(), if(), InitializeComponent(), Perpetuum.AdminTool.Views (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, GetAll(), GetGangIDByMember(), Insert(), Perpetuum.Groups.Gangs, Update(), DeleteMember(), Delete() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, GetInfos(), for(), foreach(), Generate(), GetGenerators(), SplittableLootGenerator() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, CountNonDiagonalPlants(), catch(), PerpetuumException(), foreach(), Deploy(), Perpetuum.Zones.PlantTools, GetTargetPlantType() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, ToDictionary(), ToPosition(), Tile, SampleEnvironment(), FromDictionary(), Position(), ListEnvironmentDescriptions() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, Update(), Start(), using(), SubmitMore(), IsPointWithinRange(), GetLiveHighwaySegments(), BoundingArea() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, ToString(), switch(), ToDictionary(), Insert(), FromRecord(), DeleteFromDb(), GetIssuerCorporationByCategory() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.35
Nodes (11): FileSystemExtensions.cs, FileSystemExtensions.cs, CreateLayerPath(), ReadLayerAsByteArray(), if(), Perpetuum.IO, MD5(), MoveLayerFile() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Insert(), Update(), Perpetuum.Services.Channels, IsMember(), IChannelMemberRepository, GetAllByCharacter() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, OnSubscribe(), BeamService(), Clear(), if(), foreach(), Remove() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, switch(), GetColorBySpotType(), foreach(), if(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawWorstSpotsMap() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, InitConnected(), GetStorage(), GetDockingBase(), if(), GetPricePerSecond(), return(), foreach() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, Clear(), ToDebugString(), ThreatManager, if(), Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, OptionalPropertyCollection, Perpetuum.Units, OptionalPropertyChangeEventHandler(), GetUpdatedProperties(), OnPropertyChanged(), if() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, ConvertEnumerableStringObject(), foreach(), ConvertIntArray(), ConvertInt(), ConvertLong(), ConvertFloat(), switch() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, UpdateIndustrialTarget(), WriteLog(), Update(), ToAggressorAI(), if(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.18
Nodes (11): SAP.cs, OnTakeOver(), SAPPlayerInfo(), using(), SendSAPPlayerInfoPacketToPlayer(), OnRemove(), BroadcastSAPInfoPacket(), ExtendTimerOnce() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, CompositeProcess(), AddProcess(), AnonymousProcess(), Start(), Stop(), _updater() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, SetCommandRobot(), Scoop(), RemoteChannelDeactivated(), Perpetuum.Zones.RemoteControl, RemoveFromZone(), OnUpdate(), OnBeforeRemovedFromZone() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): StaleLoginReportingTests.cs, StaleLoginReportingTests.cs, An_ordinary_login_reports_no_ghost_at_all(), A_stale_login_still_holding_its_session_is_reported_with_its_silence(), A_stale_login_with_no_session_behind_it_is_reported_as_a_flag_left_set(), private(), TestSignInHandler(), StaleLoginReportingTests() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, foreach(), AddProcess(), Perpetuum.Threading.Process, IProcessManager, Start(), RemoveFirstProcess() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, OnAddStatClick(), InitializeComponent(), FindParentEntitiesVm(), EntityDetailView(), while(), OnDiscardClick(), Perpetuum.AdminTool.Views (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, BuildUpdatePackage(), BuildInsertPackageItem(), BuildInsertPackage(), BuildInsertPackageWithItems(), BuildDeletePackageItem(), RawSqlChange() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, GetTimeSpan(), GetMax(), CreateRelicZoneConfigFromRecord(), RelicZoneConfigRepository(), RelicZoneConfig(), Perpetuum.Services.Relics (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, foreach(), CharacterExtensionCollection(), SelectById(), if(), GetLevel(), Perpetuum.Services.ExtensionService (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, ToString(), return(), GetHashCode(), if(), Perpetuum, FromDbDataRecord() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, Insert(), GetAll(), GetAccessLevel(), GetBySteamId(), Delete(), return(), PerpetuumException() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, TryCollectCoreConsumption(), ToDictionary(), CreateActiveEnergyState(), PostCoreSubtract(), OnEnterZone(), Perpetuum.Zones.PBS.ArmorRepairers, OnUpdate() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, RefreshBeam(), RollNextSpawnTime(), OutpostRelicManager(), GetNextRelicType(), for(), if() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, while(), Perpetuum.AdminTool.Economy, LoadNicOutLast30Async(), if(), LoadActivePlayerCountAsync(), LoadInsuranceCoverageAsync() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, ContainsToken(), ContainsEffect(), RemoveEffects(), foreach(), if(), Remove(), OnEffectChanged() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, SetRole(), CleanUpHangarAccess(), CleanUpCharacterPBSRoles(), IsAnyRole(), GetRelatedRemoveAccess(), HasAllRoles(), HasRole() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, if(), ExecuteAsync(), catch(), ServerStart(), while(), StartServer() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TryInvokeStrategy(), TargetWithinOptimal(), CombatTargetSelectionStrategy(), TargetRandom(), TargetClosest(), TargetPropagatedPrimary(), TargetMostHatedOrClosest() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, PlantHarvester(), switch(), PerpetuumException(), return(), HarvestPlant(), Factory() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, HasDuplicateIngredients(), foreach(), AddComponent(), UpdateCategory(), Initialize(), RemoveComponent() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, Update(), ToHomeAI(), ToAggressorAI(), WriteLog(), Perpetuum.Zones.NpcSystem.AI, FillModuleActivators(), Enter() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, while(), Perpetuum.Collections.Spatial, IsNeighbouring(), ToArea(), ToString(), GetHashCode(), Area() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.18
Nodes (11): Module.cs, ParentIsPlayer(), BuildModuleInfoPacket(), GetPropertyModifiers(), GetPropertyModifier(), AcceptVisitor(), ToDictionary(), SimulateRobotPropertyModifiers() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, while(), Perpetuum.Threading.Process, TimedProcess(), ToCompositeProcess(), ToAsync(), if() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, GetAll(), DeleteNeutralStandings(), Delete(), IStandingRepository, GetStandingLogs(), InsertOrUpdate() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, CreateBeam(), AddProperty(), ActiveModule(), SendModuleErrorToPlayer(), if(), HandleOffensivePVPCheck(), IsInRange() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, CreateFromDictionary(), BuildComponents(), ItemScoreSum(), ToDictionary(), ModulesFromDictionary(), OnBuild(), OnValidate() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, foreach(), ContainerScannerModule, ContainerScanner(), BuildScanResultPacket(), Visit(), ScanItems() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, ComputeDeleteChanges(), AddIfChanged(), ComputeChanges(), BuildInsertEntityWithStats(), BuildStatChanges(), if() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, IsDetected(), GetVisibleUnits(), if(), HunterDrone(), IsQualifyingTarget(), Perpetuum.Zones.RemoteControl (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, return(), if(), Equals(), Perpetuum.EntityFramework, GetHashCode(), ToString() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, if(), AcceptVisitor(), GetSourceList(), GetTeleportDescriptions(), TeleportColumn(), ToDictionary() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, FindSpawnPosition(), CompareTo(), FindNextRoamingPosition(), TryGetMinSlope(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, GetHashCode(), TryGetMaxHomeRange() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), ToDictionary(), Perpetuum.Services.TechTree, Perpetuum.Log, CharacterTechTreeLogger() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, ResetToDefaultValue(), ToString(), ToDictionary(), Perpetuum.Items, Add(), ArgumentOutOfRangeException(), AppendToPacket() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, OnAction(), SetupEffect(), Perpetuum.Modules, OnError(), if(), AcceptVisitor() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, GetMaxRifts(), GetMaxLevel(), CreateZoneRiftConfigFromRecord(), GetForZone(), Perpetuum.Services.RiftSystem, ZoneRiftConfigRepository() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.18
Nodes (11): Egg.cs, WaitForSummonersState(), if(), Update(), Summoner(), OnSummonSuccess(), Exit(), Enter() (+3 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, HandleRequest(), using(), SetItemName, CheckFieldTerminalRange(), CheckContainerType() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, SendVolunteerStatusToMembers(), TakeOverCeoRole(), IVolunteerCEOService, GetVolunteer(), ClearVolunteer(), GetExpiredVolunteers() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Perpetuum.Items.Templates, GetAll(), Insert(), Update(), Get() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Get(), GetAllByCharacter(), GetAllByDockingBase(), Delete(), GetAll(), Perpetuum.Services.Sparks.Teleports, Update() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, WeatherService(), if(), Load(), Perpetuum.Bootstrapper.Modules, WeatherEventListener(), StrongholdPlayerStateManager() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, OnAction(), ModifyValueByReactorRadiation(), GetDamageBuilder(), foreach(), Perpetuum.Modules, OnError(), AcceptVisitor() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.20
Nodes (10): Item.cs, foreach(), CanStackTo(), CheckOwnerOnlyCharacterAndThrowIfFailed(), AddPropertiesToDictionary(), Unstack(), StackTo(), if() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, Vector2(), SqrDistance(), GetNeighbours(), foreach(), if(), Point(), Position() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, LoadRobotOrThrow(), GetOrLoadRobotForCharacter(), IsSelected(), GetRobot(), if(), LoadRobot() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, CreateUpdateProfiler(), action(), return(), ExecutionTimeOf(), for(), Perpetuum (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, WarmUpCoreState(), PBSTurret(), EnergyStateFactory(), Enter(), if(), IsHostile(), ActiveCoreState() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, Perpetuum.Data, ExecuteSingleRow(), CommandText(), ExecuteNonQuery(), DbConnectionFactory(), SetParameters(), using() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, while(), OnCategoryTreeSelectedItemChanged(), OnShowAllCategoriesClick(), OnNewEntityClick(), InitializeComponent(), OnReloadClick(), OnApplyCategoryClick() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, Insert(), CreateTeleportDescriptionFromRecord(), GetAll(), in(), if(), TeleportDescriptionRepository() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, OnBalanceUpdating(), OnCommited(), PerpetuumException(), SetBalance(), Perpetuum.Accounting, if() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, CheckMessage(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetActiveReinforcments(), FindSpawnPosition(), GetNextWave(), ExpireWave(), CheckState() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, OnPropertyChanged(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Entities, CreateNew(), ApplySnapshot(), EntityDefaultRow() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, SpawnRelic(), DoGetRelicListDictionary(), foreach(), if(), RefreshBeam(), AddRelicToZone(), while() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, RelayInfo, Perpetuum.Services.Relay, RelayInfoBuilder(), ToDictionary(), if(), Factory() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, EquipmentSetsView(), OnAddMemberClick(), OnAddThresholdClick(), OnFirstLoaded(), InitializeComponent(), OnReloadClick() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, HandleRequest(), CheckTradersAndThrowIfFailed(), catch(), lock(), Perpetuum.RequestHandlers.Trades, TradeAccept() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, UserZoneUnitRepository(), Update(), Insert(), GetAll(), Delete(), if() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, DrawEnvironmentByDefinitionAndPosition(), ZoneExtensions, DrawEnvironmentForDecor(), Perpetuum.Zones, DrawEnvironmentByUnit(), CleanEnvironmentByUnit(), BlockingInfo() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, Perpetuum.Tests.Fakes.Data, Open(), Dispose(), BeginTransaction(), ChangeDatabase(), CreateCommand() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, if(), BeamBuilder(), Dispose(), BeamExpiredCallback(), Beam(), Start() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, using(), HandleRequest(), UnpackItems(), Perpetuum.RequestHandlers.Zone.Containers, Perpetuum.RequestHandlers (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, AppendInt(), for(), BinaryStream(), AppendLong(), if(), ReadBytes(), AppendByteArray() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.20
Nodes (10): Layer.cs, SetArea(), fixed(), GetArea(), Perpetuum.Zones.Terrains, GetValue(), if(), CopyAreaToByteArray() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.20
Nodes (10): Flock.cs, AddMember(), RemoveMember(), OnAllMembersDead(), CreateMemberInZone(), Flock(), Log(), LootGenerator() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, ResetFinishedMissionsOnServer(), GetSuccessfullyFinishedMissions(), GetFinishedPeriodicMissions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, if(), FinishedMissionsClearCache() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, SetPrimaryUpdateDelay(), UpdateHostiles(), UpdatePrimaryTarget(), while(), ProcessHostiles(), BuildPath(), if() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, RemoveConfigRow(), HasDuplicateConfigColumns(), Perpetuum.AdminTool.NewItem, if(), Initialize(), LoadFromClone() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Decrypt(), Crypt(), lock(), Perpetuum, Rc4InitializeByte(), Rc4() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, Perpetuum.Zones.Scanning.Scanners, Visit(), CalculateTime(), BuildIntrusionPacket(), BuildReinforcePacket(), foreach() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, HandleRequest(), using(), PackItems, Perpetuum.RequestHandlers.Zone.Containers, Perpetuum.RequestHandlers (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, GetArtifactLoots(), DeleteArtifact(), GetArtifactInfo(), DeleteArtifactsByMissionGuid() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, foreach(), ActivityTypeOption(), BuildMaterialLists(), catch(), ObjectiveFilterOption(), OnPropertyChanged(), ScoringModeOption() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Describe(), Bit(), AttributeFlagsCatalog(), IsSet(), if(), Set() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, SetupEffect(), RemoteSensorBoosterModule(), OnError(), if(), CanApplyEffect(), OnApplyingEffect() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, JoinChannel(), AuthorizedCorpOfficers(), IsDeconstructAllowed(), foreach(), Perpetuum.Zones.PBS.DockingBases, OnEnterZone(), OnUpdate() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnSaveToDb(), OnRollbackTransaction(), OnEnlistTransaction(), foreach(), BaseInfoToDictionary(), OnCompletedTransaction(), if() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, OnIsQueuedChanged(), ApplySnapshot(), CreateNew(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Templates, RobotTemplateSnapshot (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, AddChild(), UnequipAmmoToContainer(), GetAmmo(), ClearChildren(), Perpetuum.Modules, ConsumeAmmo(), InitAmmo() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, foreach(), AddBonus(), ActiveBonuses(), RemoveBonus(), Perpetuum.Services.MissionEngine.MissionBonusObjects, MissionBonusCollector (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, StopAndDispose(), IsUpdateValid(), ProcessQueue(), Start(), Perpetuum.Players, foreach(), EnqueueMove() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, ZoneSectorList(), ZoneSector, HandleRequest(), Perpetuum.RequestHandlers, LoadAll(), if() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.38
Nodes (10): FakeRelayServices.cs, FakeRelayServices.cs, Stop(), Start(), SendStateToClient(), Update(), FakeRequest(), ConfigOnlyAllowAdmins() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, CheckPowerGridForModule(), BuildPropertiesDictionary(), CamouflageBonus(), CheckCpuForModule(), CamouflageUpdate(), UpdateRelatedProperties(), Perpetuum.Robots (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, UpdateProperty(), ShieldGeneratorModule(), AddProperty(), if(), Perpetuum.Modules.EffectModules, AcceptVisitor() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, if(), SendAffectedPositions(), TerraformHandler(), while(), ProcessAffectedPositions(), EnqueueTerraformingOperation(), DequeueTerraformingOperations() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, Perpetuum.Zones, GetPlayer(), Enter(), AddUnit(), GetUnit(), IZone (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, if(), ToLong(), LoadAllAsync(), ToInt(), ToIntArray(), Perpetuum.AdminTool.Templates (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, Write(), TimeoutException(), WriteLock(), Perpetuum.Threading, Dispose(), if() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonLeaderboardReward, SeasonCharacterPoints, SeasonTier, SeasonObjective, SeasonPackageItem, Season (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, Update(), CleanUp(), Perpetuum.Services.MarketEngine, if(), foreach(), MarketCleanUpService() (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, Perpetuum.Services.MarketEngine, Ice(), SparkActivator(), PerpetuumException(), if(), CreditActivator() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, if(), Factory(), catch(), FileLogger(), Flush(), foreach() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, walletFactory(), Perpetuum.Accounting.Characters, CharacterWalletHelper(), AddToWallet(), if(), GetWallet() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, AddRow(), ExtensionPickItem(), foreach(), Initialize(), RemoveRow(), LoadFromClone() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, Perpetuum.AdminTool.NewItem, RemoveAggModRow(), LoadFromClone(), RemoveModPropertyRow(), foreach(), AddModPropertyRow() (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, foreach(), PickClosestTerminalForProduction(), PickClosestMissionLocation(), GenerateFakeInfoForArtifact(), MissionTargetSuccessInfoGenerator(), if(), GenerateFakeInfoForFetch() (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, IReadOnlyRepository, Update(), Insert(), Perpetuum, IRepository, GetAll() (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, if(), ForceDeconstruct(), SendAttackAlert(), SetOnlineStatus(), SetToDeconstruct(), OnOrphanedStateChanged(), SendNodeUpdate() (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, using(), BackgroundProcess(), if(), HandleRequest(), foreach(), catch() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, OnMessageReceived(), AttachListener(), Log(), foreach(), Start(), while(), Update() (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, Perpetuum.RequestHandlers.Socials, CreateMessageToClient(), HandleRequest(), if(), SocialConfirmPendingFriendRequest, switch() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.20
Nodes (10): NewItemDialog.xaml.cs, PickCategoryMain_Click(), Perpetuum.AdminTool.Views, OnPreviewKeyDown(), PickCalibrationCategory_Click(), NewItemDialog(), PickAttributeMain_Click(), InitializeComponent() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, OnCommitClick(), Close(), catch(), MainWindow(), InitializeComponent(), Perpetuum.AdminTool.Views (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, ReturnToLocalPublicContainer(), WriteLog(), PaybackReward(), TransportAssignment(), PaybackCollateral(), if(), GetLocalPublicContainer() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, IsActive(), CalculateDecalibrationPenalty(), if(), GetDecalibratedEfficiencies(), CreateFromRecord(), ProductionLine(), SetRounds() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, SetupEffect(), SetCorporationEid(), GetTargets(), OnRemoved(), if(), CorporationEffect (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, while(), Save(), UnusedLanguages(), TryAddLanguage(), TryAddKey(), RemoveRow(), Load() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, Remove(), TryAdd(), QuadTreeNode(), if(), GetNodes(), GetItems() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, using(), DbQueryFactory(), TransactionScope(), Query(), Perpetuum.Data, CreateTransactionAsync() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, GetSpreadingBasedWinnerPlantType(), foreach(), for(), GetPlantRule(), GetPlantInfoForClient(), Perpetuum.Zones.Terrains.Materials.Plants (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, SendAllPresetsToCharacter(), CorporationFittingPresetRepository(), Perpetuum.RequestHandlers.FittingPreset, if(), GetFittingPresetRepository(), HandleRequest() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, PutPlantOrThrow(), PlantSeedDeployer(), IsWallConditionsMatch(), PlaceConcreteOrThrow(), IsWallAmountMatch(), if(), for() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetTimeExtensionBonus(), GetSlotExtensionBonus(), catch(), GetFeeExtensionBonus(), GetFacilityInfo(), GetInsuranceDays(), RealMaxSlotsPerCharacter() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, Perpetuum.Zones.PBS.EnergyWell, OnUpdateToDb(), GetDebugInfo(), OnInsertToDb(), PBSActiveObjectAction(), OnLoadFromDb(), ExtractWithinRange() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, OnSummonSuccess(), if(), foreach(), AreaBomb, IsHostileFor(), Initialize() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, foreach(), CreateFromProgressUpdate(), CreateFromRecord(), Init(), ToString(), LoadZoneTargets(), SetCurrentTargetOrder() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, catch(), SetTurretType(), OnUpdate(), IsHostileFor(), Save(), OnBeforeRemovedFromZone(), Perpetuum.Zones.RemoteControl (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, ToDictionary(), GetEnablerExtension(), Extension(), Perpetuum.Services.TechTree, CreateFromDataRecord(), GetHashCode(), Traverse() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetOriginalDefinitionFromPrototype(), GetItemReserchLevelByCalibrationProgram(), Perpetuum.Services.ProductionEngine, GetResultingDefinitionFromCalibrationDefinition(), GetPrototypePair(), IsPrototypeDefinition(), GetProductionPriceModifier() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, if(), CreateAndEncryptFor(), GetCharacterFromEncryptedTicket(), Encrypt(), TryDecrypt(), ZoneTicket() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, foreach(), ZoneConfigurationReader(), IZoneConfigurationReader, ToDictionary(), ToString(), GetStorage() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, Perpetuum, AggregateFieldExtensions(), IsPublic(), if(), GetDefaultValue(), GetFormula() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, OnHandleSocketException(), if(), Disconnect(), catch(), TcpConnection(), while(), Receive() (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, ResetDynamicDespawnTimer(), OnSpawned(), OnFlockAllMembersDead(), RemoveFlock(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, foreach() (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, if(), Perpetuum.RequestHandlers.Zone, ZoneCreateTerraformLimit, SetRadiusOnTeleports(), foreach(), Clear() (+2 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, while(), WriteLog(), PruneInactiveHostiles(), UpdateMovement(), foreach(), BuildPath(), CoveringAI() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, AutoMarketViewModel(), CanRefreshNow(), OnIsRefreshingChanged(), LoadAsync(), RefreshNow(), Perpetuum.AdminTool.ViewModels (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, VisitMobileStrongholdTeleport(), GetTeleport(), CreateTeleportStrategy(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, GetTeleportDescription() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, return(), FillBufferWithCurrentAltitude(), DoTerraform(), Prepare(), ProcessAreaHelper(), if(), VisitTerraformingOperation() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, OnReloadClick(), OnLoaded(), InitializeComponent(), if(), RequestBack(), SeasonsView() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, ToScanResult(), return(), if(), Perpetuum.Zones.Scanning.Results, Create(), MineralScanResultItem() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, Perpetuum.Services.ExtensionService, GetAllSchoolExtensions(), GetRobotComponentExtensionBonus(), GetAllMajorExtensions(), GetAllSparkExtensions(), GetExtensions(), GetAllCorporationExtensions() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, foreach(), BuildDelete(), ComputeBulkChanges(), BuildInsert(), RawSqlChange(), if() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, Reset(), IntervalTimer(), action(), IsPassed(), if(), Perpetuum.Timers (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, RawSqlChange(), ComputeBulkChanges(), BuildDelete(), Perpetuum.AdminTool.Editing, foreach(), if() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, GetQueueInfoDictionary(), IZoneEnterQueueService, LoadPlayerAndSendReply(), Perpetuum.Zones, SendReplyCommand(), RemovePlayer() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, EffectTargetSelector(), OnTick(), foreach(), Perpetuum.Zones.Effects, OnRemoved(), GetTargets(), ToString() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, AcceptVisitor(), ToDictionary(), if(), PBSCoreTransmitter(), Perpetuum.Zones.PBS.CoreTransmitters, PBSActiveObjectAction() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.22
Nodes (9): LandMine.cs, OnUpdate(), Perpetuum.Zones.LandMines, UpdateUnitVisibility(), OnUnitsFound(), LandMine, IsInRangeOf3D(), AcceptVisitor() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, Perpetuum.EntityFramework, Remove(), Contains(), EntityDynamicProperties, Clear(), ToGenxyString(), return() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, ToString(), PerpetuumException(), if(), Create(), Perpetuum, foreach() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, DeleteMember(), GetGangIDByMember(), InsertMember(), Perpetuum.Groups.Gangs, UpdateLeader(), UpdateMemberRole() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, ToDictionary(), SetOwner(), SaveToDb(), Get(), if(), IntrusionSiteInfo() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, ProductionLiveComponent, EffectiveAmount(), Perpetuum.Services.ProductionEngine, IsSkipped(), ProductionComponent(), switch() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, CalculateValue(), AcceptVisitor(), ApplyEffectModifiers(), Perpetuum.Modules.Weapons, GetDamageBuilder(), UpdateProperty(), switch() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, WarmUpEnergyState(), RefreshAll(), if(), EnergyStateFactory(), ActiveEnergyState(), foreach(), Enter() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, FittingPreset(), CreateFrom(), Perpetuum.Robots.Fitting, ToGenxyString(), ToDictionary(), ModuleInfo() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, while(), Stop(), if(), catch(), Perpetuum.Threading.Process, AsyncProcess() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, ToAggressorAI(), Enter(), IdleAI(), Perpetuum.Zones.NpcSystem.AI, if(), Update() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.22
Nodes (9): Creature.cs, UpdateUnitVisibility(), switch(), OnUnitLockStateChanged(), SelectOptimalLockTargetFor(), UpdatePlayerVisibility(), OnUnitVisibilityUpdated(), Perpetuum.Zones.NpcSystem (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, GetAllByAccount(), GetAll(), CachedCharacterProfileRepository(), Get(), NotImplementedException(), Perpetuum.Accounting.Characters (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, SaveBitmapHelper(), SaveBitmap(), if(), Perpetuum.Zones, Bitmap(), CreatePassableBitmap() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, RefreshAsync(), catch(), foreach(), EconomySinkEffectivenessViewModel(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, if(), BackToList(), foreach(), SeasonsViewModel(), Perpetuum.AdminTool.ViewModels, OnShowPackagesChanged(), ShowSeasons() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, using(), Perpetuum.RequestHandlers, ContainerMover, if(), foreach(), HandleRequest() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, foreach(), ToString(), LoadIssuer(), IsExistingIndex(), Perpetuum.Services.MissionEngine.Missions, CheckConsistency(), AcceptVisitor() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, ToString(), GetHashCode(), Perpetuum.Zones.Effects, NewToken(), Equals(), if() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, BuildPath(), RunSupportModules(), SupportAI(), while(), UpdateMovement(), if(), EnsureLock() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, Perpetuum.RequestHandlers.Zone, foreach(), HandleRequest(), CalculateBufferOffset(), if(), ZoneSmooth (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.22
Nodes (9): ContentInvariantTests.cs, ContentInvariantTests, if(), FROM(), Every_documented_content_invariant_holds(), foreach(), Perpetuum.Tests.Integration.Content, The_shape_these_invariants_use_really_does_detect_a_dangling_reference() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, SparkTeleportUse(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Sparks, if(), CheckExtensionLevelAndThrowIfFailed() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, HasFlags(), Perpetuum.Zones.Terrains, Equals(), return(), SetFlags(), TerrainControlInfo (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, UnBan(), UnBanAll(), Perpetuum.Services.Channels, GetBannedCharacters(), ChannelBanRepository, Ban() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, CreateFromRecord(), RedeemDone(), for(), foreach(), GoodiePackHandler(), if(), RedeemableItemInfo() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.22
Nodes (9): Gate.cs, OpenOrClose(), using(), if(), UseGateWithCharacter(), for(), DeleteAndCleanUp(), HasAccess() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, OnPropertyChanged(), CalculateValue(), NullProperty(), OnAfterPropertyChanging(), if(), SetValue(), Update() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, ClearConcreteCircle(), ClearPlantsCircle(), CreateGarden(), Perpetuum.Zones.Terrains, foreach(), action(), SetTerrafomProtectionCircle() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, Initialize(), AcceptVisitor(), ModifyDroneRemoteRepairAmount(), ModifyDroneMiningAmount(), Perpetuum.Items.Ammos, ModifyDroneDamage(), ModifyDroneHarvestingAmount() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, WriteSessionToSql(), Perpetuum.Services.ProductionEngine, ReprocessSession(), foreach(), Factory(), AddMember() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, RelicLootReader, GetRelicLoots(), Perpetuum.Services.Relics, IRelicLoot, HasValidLoots(), GenerateLoot(), CreateRelicLootFromRecord() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, SetupMessageSender(), if(), MessageBuilder(), SetData(), SetCommand(), ToCorporation(), WithError() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone, using(), if() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, IsMatchingWithItem(), Perpetuum.Services.ProductionEngine.ResearchKits, ResearchKit(), if(), GetResearchLevel(), GetCalibrationDefaults() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, if(), CombatLogSaver(), foreach(), CreateReportData(), SaveParticipantsToDb(), Perpetuum.Zones.CombatLogs (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, ToDictionary(), CombatSummary(), Perpetuum.Zones.CombatLogs, HandleCombatEvent(), Factory(), switch() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, Perpetuum.Players, GetHistory(), NpcDeathLogEvent, if(), WriteLogEventToDb(), Write() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, DeleteAll(), GetApplicationsByCharacter(), GetCorporationApplications(), Perpetuum.Groups.Corporations.Applications, ToDictionary(), GetApplications() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, Perpetuum.Items, Visit(), if(), ItemEnablerExtensionChecker(), CheckExtensions(), Check() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, Perpetuum.RequestHandlers, CreateItemRequestHandler(), if(), HandleRequest(), CreateItem(), GetTargetContainer() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, FromDictionary(), IsEmpty(), ToString(), string(), ToDictionary(), Perpetuum.GenXY, FromObject() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, CanUseAndCheckError(), AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures, if(), SimpleSwitch, Use() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, SetDespawnTime(), OnUpdate(), CheckDeploymentAndThrow(), OnEnterZone(), GetTargetUnits(), ApplyEffect(), foreach() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, GetAll(), CreateLogEventFromRecord(), Perpetuum.Services.TechTree, WriteLog(), values(), if() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, ToHunterRetreatAI(), Update(), if(), Enter(), HunterPatrolAI(), ToHunterApproachAI() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.22
Nodes (9): Lock.cs, Perpetuum.Zones.Locking.Locks, AcceptVisitor(), Lock(), LockEventHandler(), Cancel(), Update(), Start() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, Perpetuum.Modules, AcceptVisitor(), if(), OnError(), OnRepair(), OnAction() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, RefreshAllAsync(), foreach(), Perpetuum.AdminTool.Common, RefreshEntitiesAsync(), LookupCache, while() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, ChannelRepository(), Channel(), Insert(), Update(), GetAll(), Perpetuum.Services.Channels (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, Perpetuum.Zones.Terrains.Materials, RareMaterialHandler(), RareMaterialInfo(), GenerateRareMaterials(), CreateFromDbDataRecord(), foreach() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, using(), foreach(), if(), Perpetuum.Zones.Scanning.Scanners, BuildScanOneTileResultPacket(), OnMineralScanned() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, foreach(), ApplyEffect(), CheckDeploymentAndThrow(), OnEnterZone(), OnUpdate(), SetDespawnTime(), Perpetuum.Zones.FieldEffectGenerators (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, LoadAllianceInfo(), SelectOpposingAlliance(), IsCorporationDefault(), GetIndustrialCorpByAlliance(), if(), GetAllianceEidByPostFix(), GetAllDefaultCorporationEid() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, RawSqlChange(), ComputeBulkChanges(), foreach(), Perpetuum.AdminTool.Editing, if(), BuildInsert() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, Perpetuum.Common.Loggers.Transaction, SetCharacter(), Build(), SetTransactionType(), SetCreditChange(), TransactionLogEventBuilder, SetInvolvedCharacter() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, switch(), ArgumentOutOfRangeException(), foreach(), if(), Perpetuum.Bootstrapper.Modules, Load() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, HasDuplicateFields(), AddRow(), foreach(), LoadFromClone(), Initialize(), RemoveRow() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, AddNode(), GetNodesByArea(), WriteLog(), RunAction(), TryGetNode(), if(), foreach() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, HandleMessage(), DirectMessenger(), ChatEcho(), Perpetuum.Services.EventServices, using(), NpcChatEcho() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, SeasonRow(), RefreshOriginalFromCurrent(), SeasonSnapshot, Perpetuum.AdminTool.Seasons, if(), ApplySnapshot() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, DistanceFromLineSegment(), ReverseTensionedEaseInEaseOut(), Vector2(), TensionedEaseInEaseOut(), Perpetuum, DirectionToVector(), DirectionTo() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, Perpetuum.Zones.NpcSystem.Flocks, GetFlock(), MembersCount(), GetMembers(), GetFlockOrThrow(), foreach() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, WriteRegistersToDb(), Perpetuum.Zones.ProximityProbes, PBSRegGetEidsByRegisteredCharacter(), ClearMembersFromSql(), DeleteRegisteredMembers(), GetRegisteredMembers() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, foreach(), Buy(), EntriesToDictionary(), CreateItemShopEntryFromRecord(), ItemShopEntry(), Perpetuum.Services.ItemShop, GetEntry() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, SetFriendSocialState(), ICharacterSocial, GetFriends(), GetFriendSocialState(), Perpetuum.Services.Social, RemoveFriend() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, GetAll(), Get(), Perpetuum.Items.Templates, Init(), RobotTemplateRelations(), foreach() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, IsActivePresence(), DeactivatePresence(), SetActivePresence(), ToString(), NpcReinforcementWave(), Perpetuum.Zones.NpcSystem.Reinforcements (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, AcceptVisitor(), GetOrThrow(), CreateWithRandomEID(), return(), PublicContainer, if() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, SpawnNpcs(), foreach(), Scan(), if(), Perpetuum.Zones.Artifacts.Scanners, CreateLoots() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, Build(), AppendEntityInsert(), if(), RawSqlChange(), Perpetuum.AdminTool.NewItem, FormatConfigValue() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, ConsolidateStatistics(), Update(), Perpetuum.Services.MarketEngine, Stop(), RecalculatePricesAndRenewOrdersAsync(), Start(), MarketAutoOrdersManager (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, Perpetuum.Services.Channels, UnBan(), UnBanAll(), IsBanned(), GetBannedCharacters(), Ban() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, Perpetuum.Zones.Artifacts, NonPersistentArtifactInfo(), DynamicArtifactInfo(), GenerateArtifactInfo(), if(), ArtifactInfo() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnUnitScaleChanged(), OnPropertyChanged(), OnPointsPerUnitChanged(), OnActivityTypeChanged(), if(), GetEffectiveRateLabel() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsConfigMissionAvailable(), Perpetuum.Services.MissionEngine, IsMissionRunningWithThisCategory(), IsMissionRunningWithThisCategoryAndLevel(), IsRandomMissionAvailable(), CheckTutorialMissions(), IsCollectorAvailable() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, catch(), if(), Perpetuum.AdminTool.Data, Authenticator(), ToSha1(), AuthOutcome (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, EndEvent(), GetTimeRemained(), Update(), Start(), Stop(), SetEvent(), Perpetuum.Services.EventServices (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, Update(), Stop(), Perpetuum.Services.Relics, ForceSpawnRelicAt(), IRelicManager, GetRelicListDictionary() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, CalculateValue(), CpuProperty(), AddProperty(), PowerGridProperty(), SimulateFitting(), if(), DecayChanceProperty() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Perpetuum.Services.Relay, Stop(), RefreshQueue(), Start(), Update(), catch(), foreach() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, UpdateAllProperties(), OnAction(), Perpetuum.Modules.EffectModules, if(), CreateEffect(), GetProperties() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, using(), foreach(), HandleRequest(), if(), catch(), PBSMakeConnection (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, OnBalanceUpdating(), CharacterWallet(), GetBalance(), OnCommited(), Perpetuum.Accounting.Characters, SetBalance() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, CreateInteractionBeam(), CreateSuccessBeam(), IsBeamPublic(), if(), AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Visit(), RandomizeDirection(), foreach(), if(), BuildPacket(), Perpetuum.Zones.Scanning.Scanners (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, Perpetuum.AdminTool.ViewModels, QueueSave(), AutoMarketConfigViewModel(), if(), catch(), foreach() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSMillEnablerNode, PBSCalibrationProgramForgeEnablerNode, PBSRepairEnablerNode, Perpetuum.Zones.PBS.ProductionNodes, PBSRefineryEnablerNode, PBSReprocessEnablerNode, PBSResearchLabEnablerNode (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, TradeService, lock(), AddTrade(), ClearTrade(), if(), GetTrade() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, OnCompleted(), OnError(), Perpetuum.Services.EventServices.EventProcessors, NotImplementedException(), OnNext(), HandleMessage() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, Save(), Perpetuum.AdminTool.ViewModels, RemoveSelectedStat(), EntityDetailViewModel(), AddStat(), Discard(), EnqueueDelete() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, Perpetuum.AdminTool.Views, OnDoubleClick(), CategoryFlagsPickerWindow(), if(), OnCancelClick(), InitializeComponent() (+1 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, StandingHandler(), StandingsHolder(), SendStandingDataChangedToHosts(), foreach(), if(), GetOrAddStandingHolder(), OnStandingUpdated() (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectDefaultModifiers(), GetEffectInfo(), GetEffectDefaultModifiersDictionary(), foreach(), EffectHelper(), Perpetuum.Zones.Effects (+1 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, ToString(), Perpetuum.Zones.PBS, IHaveStandingLimit, IStandingController, AddStandingInfoToDictonary(), if() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, RawSqlChange(), if(), Perpetuum.AdminTool.Editing, ComputeBulkChanges(), BuildInsert(), BuildDelete() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets, switch(), MarketAddCategory(), using() (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, using(), foreach(), TransportAssignment(), if(), catch(), PrepareDeliverOneAssignment(), SendCommandWithTransportAssignmentsAndContainer() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.22
Nodes (9): Mission.cs, ArgumentOutOfRangeException(), if(), LoadIssuer(), Mission(), GetSlimInfo(), InitIssuer(), switch() (+1 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, DeactivatePresence(), SapAttackerPresence(), Perpetuum.Zones.NpcSystem.SapAttackers, SetActivePresence(), ToString(), ReferenceEquals() (+1 more)

### Community 629 - "Entity (Community 629)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, GetByCharacter(), Add(), GetByAccount(), Stop(), SessionManager(), if(), OnSessionAdded()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, return(), InfiniteBoxContainer, Perpetuum.Containers, Create(), AcceptVisitor(), if()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, if(), MtProductRepository, Perpetuum.Accounting, Get(), CreateMtProductFromRecord(), GetAll()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, AddSetMemberWindow(), if(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick()

### Community 617 - "Entity (Community 617)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, IsItemTrashed(), Get(), Trashcan, return(), MoveToTrash(), Perpetuum.Containers.SystemContainers

### Community 616 - "Entity (Community 616)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, using(), while(), StartMission(), StartAsync(), AdminMissionStartByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, MissionStartForRequest()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, Enqueue(), if(), TryDequeue(), while(), Perpetuum.Collections, PriorityQueue()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, RefreshOriginalFromCurrent(), FlockSnapshot, Perpetuum.AdminTool.Npc, FlockRow(), CreateNew(), ApplySnapshot()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Perpetuum, Remove(), GetAll(), Get(), CachedReadOnlyRepository(), NotImplementedException()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, if(), Close(), Perpetuum.AdminTool.Views, SeasonWizardWindow(), OnFinishOrNextClick(), InitializeComponent()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, ResetLineOfSight(), Perpetuum.Units, UnitVisibility(), if(), ExpiringLosHolder(), GetLineOfSight()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, GetByName(), AcceptVisitor(), SystemContainer(), return(), Perpetuum.Containers.SystemContainers, if()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Update(), Stop(), Start(), InterzonePresenceManager(), foreach(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences

### Community 620 - "Entity (Community 620)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, DoHarvesting(), AcceptVisitor(), Perpetuum.Modules, RemoteControlledHarvesterModule(), OnAction(), if()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, TradeSetOffer(), lock(), Perpetuum.RequestHandlers.Trades, CheckTradersAndThrowIfFailed(), catch(), HandleRequest()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): SessionDiagnosticsTests.cs, SessionDiagnosticsTests.cs, A_closing_session_is_reported_with_everything_needed_to_stitch_the_other_lines(), A_census_reports_the_flags_that_have_nobody_connected_behind_them(), A_stale_login_that_still_holds_a_session_reports_how_long_it_has_been_silent(), Perpetuum.Tests.Unit, SessionDiagnosticsTests, A_stale_login_with_no_session_left_is_reported_as_a_flag_nobody_cleared()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, PerpetuumException(), using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, KioskSubmitItem

### Community 705 - "Entity (Community 705)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithPropertyModifier(), WithOwner(), WithDuration(), if(), foreach(), Build(), EffectBuilder()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, Cancel(), Perpetuum.AdminTool.ViewModels, OpenSettings(), switch(), LoginAsync(), LoginViewModel()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, using(), PerpetuumException(), if(), CreateCorporationHangarStorage(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 699 - "Entity (Community 699)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, Get(), CreateCharacterProfileFromRecord(), CharacterProfileRepository, Perpetuum.Accounting.Characters, GetAll(), GetAllByAccount()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, Sender(), SendSafeSpawnPoints(), HandleRequest(), AddSafeSpawnPoint(), if()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, RobotInventory, RelocateItem(), AcceptVisitor(), Perpetuum.Robots, AddItem(), ReloadItems(), SendUpdateToOwnerAsync()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.25
Nodes (8): Robot.cs, StopAllModules(), InitComponents(), foreach(), if(), GetRobotComponent(), CheckEnergySystemAndThrowIfFailed(), ResetTimer()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, using(), PerpetuumException(), ItemShopBuy, HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 694 - "Entity (Community 694)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, ProcessFirstDamage(), CalculateAbsorbedDamage(), CalculateKersValue(), Perpetuum.Zones.DamageProcessors, foreach(), while(), TakeDamage()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, if(), HandleRequest(), GangSetRole(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs

### Community 691 - "Entity (Community 691)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, switch(), SetTargetPosition_ConfigTarget(), Log(), if(), CheckTargetConsistency(), ResetMyDictionary(), PerpetuumException()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, WriteSessionCountToDb(), Update(), Stop(), SessionCountWriter(), Perpetuum.Services.Sessions, Start()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Perpetuum.Services.EventServices, if(), DiscordPinStateRepository, return(), Upsert(), public()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, if(), foreach(), ComposeValue(), BitItem(), AttributeFlagsPickerViewModel()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): StaleOnlineFlagCensus.cs, StaleOnlineFlagCensus.cs, StaleOnlineFlagCensus(), Perpetuum.Services.Sessions, Report(), Stop(), Update(), Start()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, UnitProperty(), Perpetuum.Units, if(), foreach(), CalculateValue(), IsRelated()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TryAddLanguage(), TryAddKey(), Save(), RemoveSelected(), Perpetuum.AdminTool.ViewModels, Load(), TranslationsViewModel()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, OnUpdate(), DoDecay(), if(), ResetDecayTimer(), Perpetuum.Zones.Intrusion, OutpostDecay()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.25
Nodes (8): Coin.cs, PerpetuumException(), RemoveFromContainer(), Perpetuum.Services.ItemShop, CreateTMCoin(), AddInfoToDictionary(), CreateASICoin(), if()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, FindPositionWithinIsland(), Find(), while(), RandomPassablePositionFinder(), Perpetuum.Zones.Finders.PositionFinders, if()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, ZonePutPlant, using(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.25
Nodes (8): Npc.cs, IsHostile(), if(), EnqueueKill(), SearchForMissionOwnerAndSubmitKill(), Npc(), SetEP(), IsWalkable()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, TotalIn(), var(), Perpetuum.AdminTool.ViewModels, catch(), EconomyNicFlowViewModel(), CanRefresh(), RefreshAsync()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, return(), while(), IsNullOrEmpty(), default(), for(), action(), Perpetuum

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, FromRows(), foreach(), Empty(), ArgumentException(), if(), Perpetuum.Tests.Fakes.Data

### Community 653 - "Entity (Community 653)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestName(), OnDefinitionNameChanged(), BasicPanelViewModel(), LoadFromClone(), OnCategoryFlagsChanged(), SuggestDescriptionToken(), Perpetuum.AdminTool.NewItem

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, Convert(), CategoryFlagsDescriptionConverter, AttributeFlagsDescriptionConverter, ConvertBack(), Perpetuum.AdminTool.Common, if()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, PerpetuumException(), using(), ZoneDecorDelete, Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, catch(), Start(), foreach(), Perpetuum.Accounting, using(), Update(), Stop()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, UnitScannerModule, Perpetuum.Zones.Scanning.Modules, ScanItems(), OnTargetScanned(), if(), BuildScanResultPacket(), foreach()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, IPseudoThreatManager, AwardPseudoThreats(), AddOrRefreshExisting(), Remove(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitUnitLock(), VisitTerrainLock(), LockVisitor, ILockVisitor, VisitLock(), Perpetuum.Zones.Locking

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, TradeBegin(), Perpetuum.RequestHandlers.Trades, if(), CheckTradersAndThrowIfFailed(), catch(), HandleRequest()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, GetGenerators(), Generate(), ISplittableLootGenerator, ILootGenerator, Perpetuum.Services.Looting, GetInfos()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, RedeemableItemRedeem(), Perpetuum.RequestHandlers, using(), if(), HandleRequest(), foreach()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, using(), Perpetuum.RequestHandlers.Markets, MarketInsertAverageForCF(), foreach(), HandleRequest(), if()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, Equals(), AcceptVisitor(), Perpetuum.Zones.Locking.Locks, ToString(), UnitLock(), if()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, HandleRequest(), CheckUndockConditionsAndThrowIfFailed(), PerpetuumException(), Perpetuum.RequestHandlers, Undock, if()

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, return(), Perpetuum.Bootstrapper.Modules, switch(), NpcsModule, Load(), if()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, if(), RobotTemplateReader, GetAll(), Perpetuum.Items.Templates, CreateRobotTemplateFromRecord(), Get()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, foreach(), InterzonePresenceConfigReader, CreateIZGroupFromRecord(), GetAll(), CreatePresenceConfigurationFromRecord(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, SparkSetDefault(), using(), Perpetuum.RequestHandlers.Sparks, HandleRequest(), foreach(), if()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, CheckContainerType(), CheckFieldTerminalRange(), StackItems, using(), Perpetuum.RequestHandlers.Zone.Containers, HandleRequest()

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, WithRole(), ToString(), ChannelMember(), HasRole(), Perpetuum.Services.Channels, ToDictionary()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, PartRef(), ParsePartIds(), ExportAsync(), return(), while(), var(), Perpetuum.AdminTool.Export

### Community 651 - "Entity (Community 651)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, HasArtifacts(), while(), GenerateArtifacts(), FindArtifactPosition(), foreach(), GetNextArtifactType()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Extend(), Perpetuum.Timers, ToString(), Update(), TimeTracker(), Reset()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, Perpetuum.EntityFramework, LoadOrThrow(), foreach(), ForceUpdate(), DeleteTreeButNotRoot(), DeleteTree()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, if(), CalculateFinalResearchTimeSeconds(), CalculateMaterialAndTimeEfficiency(), EndResearch(), PerpetuumException(), return(), LoadItemAndResearchKit()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, ZoneDrawRamp, RampSample, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), MixValues(), PerpetuumException()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CollectComponentsFromIndustrialMissions(), OnInsertToDb(), SetTargetDefinition(), ToString(), ToDictionary(), SetComponentsFromRunningTargets()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, CreateSuccessBeam(), catch(), AcceptVisitor(), CreateInteractionBeam(), Perpetuum.Services.MissionEngine.MissionStructures, OnPeriodOver(), using()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, ILayer, GetArea(), GetValue(), SetValue(), Perpetuum.Zones.Terrains, SetArea()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Perpetuum.Network, Start(), ListenerHelper(), if(), AcceptSocketCallback(), catch()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, if(), HandleRequest(), GangSetLeader(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetEnablerExtensions(), GetCharacterDefaultExtensions(), Perpetuum.Services.ExtensionService, IExtensionReader, GetExtensions(), GetRobotComponentExtensionBonus()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, OnBalanceUpdating(), GetBalance(), CorporationWallet(), Perpetuum.Groups.Corporations, SetBalance(), OnCommited()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, GetDayState(), Perpetuum.Services.Daytime, if(), GameTimeInfo(), FromTime(), FromCurrentTime()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, InsuranceDescription, if(), ToString(), PayOut(), Perpetuum.Services.Insurance, InsurancePayOut()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, IProductionCostReader, GetProductionCostModByED(), GetProductionCostByED(), ProductionCost, ProductionCostReader(), Perpetuum.Services.ProductionEngine

### Community 727 - "Entity (Community 727)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, SendInsuranceListToCharacter(), return(), if(), DeleteInsurance(), DeleteAndInform(), IsInsured(), InsuranceHelper()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, HandleRequest(), GangDelete(), PerpetuumException(), using(), if(), Perpetuum.RequestHandlers.Gangs

### Community 711 - "Entity (Community 711)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, Perpetuum.Services.ProductionEngine.Facilities, return(), GetMaterialMultiplier(), GetFacilityInfo(), GetAdditiveComponent(), foreach(), GetMaterialExtensionBonus()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests(), Invoke(), TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception(), TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), PresenceWithNoFlocks(), Perpetuum.Tests.Regression

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, HasActivePresence(), Perpetuum.Zones.NpcSystem, INpcPresences, GetNextPresence(), GetAllActivePresences(), GetActivePresence()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, switch(), TeleportPlayerValidator(), if(), TeleportUse(), VisitTeleport(), VisitMobileTeleport(), ValidatePlayer()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TargetPoorestTile(), GetStrategy(), IndustrialTargetSelectionStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TryInvokeStrategy(), TargetRichestTile(), TargetRandomTile()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, if(), ActivityEvent(), HandleRequest(), using(), MarketBuyItem(), Perpetuum.RequestHandlers.Markets

### Community 700 - "Entity (Community 700)"
Cohesion: 0.25
Nodes (8): Effect.cs, OnTick(), EffectFactory(), EffectEventHandler(), AppendToStream(), ApplyTo(), Update(), Perpetuum.Zones.Effects

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, Min_returns_the_lower_of_the_two(), Clamp_int_bounds_the_value(), Max_returns_the_higher_of_the_two(), ValueTypeExtensionsTests, ToBool_is_true_only_above_zero(), Perpetuum.Tests.Unit

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, AddSetThresholdViewModel(), if(), foreach(), OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, MatchesFilter()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, Perpetuum.AdminTool.Views, OnOkClick(), RobotTemplateEditorWindow(), if(), InitializeComponent(), OnCancelClick()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, if(), foreach(), AddAutoMarketItemViewModel(), Perpetuum.AdminTool.ViewModels, MatchesFilter(), OnFilterTextChanged()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, Perpetuum.RequestHandlers.Gangs, PerpetuumException(), using(), HandleRequest(), GangKick(), if()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, GetTerminalPositionsFromZone(), GetRandomPointSpotsFromTargets(), foreach(), GenerateMissionSpotsFromPositions(), MissionSpot(), MissionSpotStat(), if()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, SendEndProgressBar(), Perpetuum.Players.ExtensionMethods, foreach(), SendStartProgressBar(), ToCharacters(), SendPacket()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, if(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), GetArtifactLoots(), CreateArtifactFromRecord(), GetArtifactInfo()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, PerpetuumException(), Perpetuum.Containers, LimitedCapacityContainer, CheckCapacityAndThrowIfFailed(), AddItem(), AcceptVisitor(), GetMaximalQuantity()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Perpetuum.Data, GetValue(), Commit(), SetValue(), Transactional, Prepare(), Rollback()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, DockAll(), foreach(), catch(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 618 - "Entity (Community 618)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, WeightInfo(), PickRandomItem(), Perpetuum.Items, LotteryItem(), AcceptVisitor(), if()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, GetHashCode(), ExtensionBonus(), Equals(), ToDictionary(), Perpetuum.Services.ExtensionService, if()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations, if(), CorporationVolunteerForCeo(), HandleRequest()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogger(), GetHistory(), Factory(), SetMemberRole(), WriteLogEventToDb()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, typeof(), Perpetuum.Bootstrapper.Modules, GetCommands(), foreach(), CommandsModule, Load()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, IsApproximatelyEqual(), Clamp(), if(), Mix(), return(), IsInRange(), IsZero()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, TimeKeeper(), Start(), Update(), Perpetuum.Timers, Reset(), SetStart()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, HunterDroneAI(), ToHunterRetreatAI(), ToHunterPatrolAI(), ToHunterSelfDestructAI(), ToHunterApproachAI()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ISafeSpawnPointsRepository, Update(), Delete(), Add(), GetAll()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, if(), GetNextState(), IsBlocking(), Perpetuum.Zones.Terrains.Materials.Plants, while(), PlantPhase, ToDictionary()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, Use(), Perpetuum.Services.MissionEngine.MissionStructures, CanUseAndCheckError(), CheckErrorAndOmitSwitchActive(), CreateInteractionBeam(), MissionSwitch(), GetUseResult()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, GetPlayersInSAPRange(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), RemovePlayerInfo(), Perpetuum.Zones.Intrusion, OnUpdate(), IncrementPlayerScore()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, RefreshOriginalFromCurrent(), PresenceSnapshot, PresenceRow(), CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Npc

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, CreateNew(), ApplySnapshot(), RobotTemplateRelationSnapshot, RefreshOriginalFromCurrent(), RobotTemplateRelationRow(), Perpetuum.AdminTool.Templates

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, CreateUnit(), catch(), Perpetuum.Zones.ZoneEntityRepositories, if(), ZoneUnitReader(), GetAll()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), AddPresenceRowWindow(), InitializeComponent(), foreach(), OnAddClick()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, AppendToPacket(), ToString(), LootItem(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, Perpetuum.RequestHandlers.FittingPreset, using(), if(), FittingPresetApply(), foreach(), HandleRequest()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.25
Nodes (8): ZoneExtensions.Beam.cs, for(), CreateSingleBeamToPositions(), CreateAlignedDebugBeam(), builderAction(), SendBeamsToPlayer(), foreach(), Perpetuum.Zones

### Community 790 - "Entity (Community 790)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUpdate(), Perpetuum.Zones.NpcSystem, OnEnterZone(), AddLock(), AcceptVisitor(), OnUnitTileChanged(), OnUnitEffectChanged()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, CreateOreNPCSpawn(), CreateNpcBossAddSpawn(), CreateFromRecord(), Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcements(), NpcReinforcementsRepository

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, Perpetuum.Zones.Intrusion, IncrementPlayerScore(), AppendTopScoresToPacket(), ActiveHackingSAP(), AppendPlayerTopScoresToPacket(), OnModuleUse()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, GetDestinationZones(), GetAll(), foreach(), MobileTeleportZoneMapCache(), Perpetuum.Zones.Teleporting, IMobileTeleportToZoneMap

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, Perpetuum.Common.Loggers, Format(), ChatLogFormatter, ChatLogEvent(), ChatLoggerFactory(), LogMessage()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, if(), BuildAndAddToZone(), SAPRelic, PopRelic(), SetOutpost(), Perpetuum.Services.Relics

### Community 838 - "Entity (Community 838)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, AcceptVisitor(), Perpetuum.Zones.Training, if(), GetTrainingCorporation(), return(), TrainingDockingBase()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, using(), ZonePlaceWall, Perpetuum.RequestHandlers.Zone, if(), for(), HandleRequest()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, OnMemberDead(), GetRespawnTime(), GetNextSpawnTime(), ToString(), Update(), ToDictionary(), Perpetuum.Zones.NpcSystem.Flocks

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, NamedParameter(), Perpetuum.Bootstrapper.Modules, Load(), InitItems(), EntitiesModule, foreach()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, Factory(), DoTeleportAsync(), DoTeleport(), Perpetuum.Zones.Teleporting.Strategies, if(), TeleportToAnotherZone()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, Update(), PerpetuumException(), Insert(), foreach(), Get(), Perpetuum.Zones.NpcSystem.Flocks, LoadAllConfig()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, OnPropertyChanged(), PBSEffectEmitter, Perpetuum.Zones.PBS.EffectNodes, OnApplyEffect(), GetTargetUnits(), CollectCoreConsumption(), foreach()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToPacket(), ToString(), ToDictionary(), Perpetuum.Zones.Scanning.Results, MineralScanResult(), ToItem()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, LogsToDictionary(), and(), ClearLog(), ContainerLogEntry, in(), SaveToDb(), Perpetuum.Containers

### Community 837 - "Entity (Community 837)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, if(), LoadPlantRulesWithOverrides(), foreach(), LoadRuleByName(), Perpetuum.Zones.Terrains.Materials.Plants, PlantRuleLoader()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, SubAmount(), Update(), AddAmount(), CentralBank, ICentralBank, Perpetuum.Common

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, if(), HandleRequest(), SendRobotTemplateListWhenTransactionCompleted(), using(), RobotTemplateAdd(), Perpetuum.RequestHandlers.RobotTemplates

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, Perpetuum.Zones.Effects, OnRemoved(), OnTick(), if(), GetTargets(), GangEffect

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Perpetuum.Zones.Movements, if(), Start(), Update(), SelectRandomDirection(), RandomMovement()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, ToActiveAI(), Update(), Perpetuum.Zones.NpcSystem.AI, AttackHostile(), Enter(), Exit(), SelectPrimaryTarget()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers, MineralScanResultDelete, if()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, Perpetuum.Modules.ModuleProperties, if(), OptimalRangeProperty(), AddEffectModifier(), ApplyEffectModifiers(), CalculateValue()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, Get(), CreatePresenceConfigurationFromRecord(), PresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences, if(), GetAll()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, SetCurrentWeather(), GetCurrentWeather(), IWeatherService, Perpetuum.Services.Weather, Perpetuum.Zones

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, InitializeComponent(), AddFlockRowWindow(), foreach(), Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, TeleportWithinZone(), Perpetuum.Zones.Teleporting.Strategies, if(), DoTeleportAsync(), catch(), Factory()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, AddTechTreeRow(), AddEnablerExtension(), AddResearchCost(), Perpetuum.AdminTool.NewItem, var(), LoadFromClone(), Initialize()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick(), if(), AddAutoMarketItemWindow(), InitializeComponent()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, _presenceFactory(), Update(), Perpetuum.Zones.NpcSystem.Presences, LoadAll(), GetPresences(), Factory(), OnPresenceExpired()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, OnAddClick(), Perpetuum.AdminTool.Views, NpcLootView(), InitializeComponent(), OnSaveClick(), while(), OnReloadClick()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, OnSpawned(), GrowthState(), GrowSpawnState(), for(), NPCBaseSpawnState(), NPCBaseGrowthState(), if()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, AddProperty(), AcceptVisitor(), TargetBlinderModule(), Perpetuum.Modules.EffectModules, SetupEffect(), if()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, SetupEffect(), MineDetectorModule(), Perpetuum.Modules.EffectModules, AddProperty(), AcceptVisitor(), if()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, GetAll(), Delete(), Perpetuum.Services.Channels, Insert(), Update(), IChannelRepository

### Community 736 - "Entity (Community 736)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, ModifyValueByReactorRadiation(), Perpetuum.Modules, EnergyDispersionModule(), EnergyDispersionEventArgs(), AddProperty(), if()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, if(), HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.TechTree, TechTreeDonate()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, while(), RecalculateAsync(), LoadPricesAsync(), LoadConfigAsync(), EconomyInsuranceRepository(), Perpetuum.AdminTool.Economy

### Community 805 - "Entity (Community 805)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, ClearVolunteer(), AddVolunteer(), catch(), TakeOverCeoRole(), using(), GetVolunteer(), Perpetuum.Groups.Corporations

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, if(), GenerateNoise(), foreach(), RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, while()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitGravelLayer(), VisitMineralLayer(), Execute(), GenerateMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, if()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, lock(), if(), LoadPlayerAndSendReply(), SendReplyCommand(), while(), ZoneEnterQueueService(), OnQueueChanged()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, ProduceDirection(), return(), SimpleTileTerraformingOperation(), if(), AcceptVisitor(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 809 - "Entity (Community 809)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Update(), NotImplementedException(), Perpetuum.Groups.Corporations, Get(), CreateVolunteerCEOFromRecord(), Delete(), Insert()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, RepathToTarget(), HunterSelfDestructAI(), Enter(), if()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, if(), AddProperty(), CreateAndConfigureRcu(), SetupEffect(), SupportRemoteControllerModule(), Perpetuum.Modules

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, if(), HandleRequest(), CorporationVoteCast, using(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, Receive(), Send(), TcpConnectionEventHandler(), ITcpConnection, Disconnect(), Perpetuum.Network

### Community 841 - "Entity (Community 841)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, SetValue(), OnAltitudeUpdated(), return(), Perpetuum.Zones.Terrains, OnAltitudeAreaUpdated(), if(), CalculateSlope()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, if(), GetRandomTargetPosition(), TeleportDescription, Perpetuum.Zones.Teleporting, ToDictionary(), IsValid()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, return(), SetFlags(), HasFlags(), Equals(), BlockingInfo(), Perpetuum.Zones.Terrains

### Community 783 - "Entity (Community 783)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, foreach(), ChangeModule(), EquipModule(), IsRobotNotAllowed(), return(), if(), InitModules()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, foreach(), BlurTerraformingOperation(), AcceptVisitor(), if()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, foreach(), ApplySetEffect(), Perpetuum.Robots.EquipmentSets, Update(), SetBonusEffectApplicator, if()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, while(), RobotTemplateRelationsView(), Perpetuum.AdminTool.Views, InitializeComponent(), OnReloadClick(), OnAddClick(), OnSaveClick()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, if(), foreach(), ExtensionRevert, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, switch(), IsAnyPrivilegeSet(), IsAny(), IsAdminOrGm(), return(), Perpetuum

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, CleanUp(), CharacterCleaner(), if(), MissionForceAbort(), ProductionAbort(), Perpetuum.Accounting.Characters

### Community 755 - "Entity (Community 755)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, FindQuaternionRotation(), DecorDescription, FindQuaternionRotationAndMirror(), GetServerPosition(), GetHomogeneousPosition(), Perpetuum.Zones.Decors, ToDictionary()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, Perpetuum.AdminTool.ViewModels, AutoMarketOrdersViewModel(), OnCategoryFilterChanged(), catch(), OnIsLoadingChanged(), Translate(), RefreshAsync()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, LoadZoneSpawnPicksAsync(), LoadAllAsync(), PresenceRepository(), PresenceLoad, while(), Perpetuum.AdminTool.Npc

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, EquipmentSetBonusResult(), Compute(), EquipmentSetBonusCalculator(), if(), Perpetuum.Robots.EquipmentSets, foreach()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, Visit(), TryActiveModule(), Update(), ModuleActivator(), if(), Perpetuum.Zones.NpcSystem.AI

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Get(), CharacterExtensions(), Clear(), Remove(), Perpetuum.Services.ExtensionService, if()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.25
Nodes (8): PathFindService.cs, Perpetuum.Services.PathFind, EnqueuePathFinding(), for(), Stop(), Update(), ProcessPathFindingQueue(), Start()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Update(), Insert(), Perpetuum.Zones.Terrains.Materials.Minerals, GetAll(), Delete(), IMineralNodeRepository

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, foreach(), CreateArtifactScanner(), BuildScanArtifactResultPacket(), using(), Visit(), Perpetuum.Zones.Scanning.Scanners

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, DoExtractMinerals(), AcceptVisitor(), Perpetuum.Modules, RemoteControlledDrillerModule(), OnAction(), if()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, Update(), TimerAction(), Perpetuum.Timers, if(), _action(), CreateWithRandom()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, PerpetuumException(), UpdatePositionById(), Visit(), if(), GetRaceSpecificCoinDefinition(), GetSolvableRandomMissionsAtLocation(), MissionLocation()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, SetRelatedExtensions(), ToDictionary(), Spark, foreach(), DeleteRelatedExtensions(), Perpetuum.Services.Sparks

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Factory(), AddKeys(), DeliveryHelper(), EnqueueProgressInfo(), if(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 735 - "Entity (Community 735)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, MissionHandler(), SignalParticipationAsync(), if(), EnqueueMissionEventInfoLocally(), CollectTargetsFromAllGangMembers(), EnqueueMissionEventInfo(), foreach()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, Perpetuum.Services.Social, foreach(), GetFriends(), GetFriendSocialState(), SetFriendSocialState(), ToDictionary(), RemoveFriend()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Update(), Start(), Stop(), Create(), AnonymousProcess(), Perpetuum.Threading.Process

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, SetupEffect(), TargetPainterModule(), AcceptVisitor(), AddProperty(), if(), Perpetuum.Modules.EffectModules

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationRentHangar(), PerpetuumException(), using()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Delete(), Add(), NpcSafeSpawnPointsRepository(), Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, GetAll()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, while(), Stop(), UpdateLoop(), Start(), Perpetuum.Threading.Process, AddProcess(), RemoveProcess()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, SpeedMaxProperty(), switch(), Perpetuum.Units.ItemProperties, if(), CalculateValue(), IsRelated()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, CreateNew(), ApplySnapshot(), NpcLootSnapshot, Perpetuum.AdminTool.Loot, RefreshOriginalFromCurrent(), NpcLootRow()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayAsMineral(), PayReward(), PayQuantityAndReward(), PayAsArtifact(), Log(), MissionTargetRewardCalculator(), if()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), AddSetThresholdWindow(), if(), OnAddClick()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, foreach(), CheckArguments(), Command(), Perpetuum, ToString(), if()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithDamage(), WithAttacker(), if(), WithSourcePosition(), WithFalloff(), WithOptimalRange(), WithExplosionRadius()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, DemobilizerEventArgs, DamageTakenEventArgs, CombatEventArgs, SensorDampenerEventArgs, Perpetuum.Zones.DamageProcessors, KillingBlowEventArgs

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, CreateAndConfigureRcu(), AddProperty(), SetupEffect(), Perpetuum.Modules, if(), IndustrialRemoteControllerModule()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, SetRenewRequired(), SetupEffect(), RegisterDamage(), Perpetuum.Modules.AdaptiveAlloy, while(), switch(), Unequip()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, var(), Perpetuum.AdminTool.ViewModels, ConnectionSettingsViewModel(), BuildSnapshot(), Save(), TestAsync()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent(), if(), AddLanguageWindow(), OnAddClick()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, foreach(), CanRefresh(), AutoMarketRawMaterialsViewModel(), catch(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, GetTierLabel(), CategoryFlagsMask(), BuildFilteredList(), return(), while(), MatchesAnyRoot(), Perpetuum.AdminTool.Packages

### Community 639 - "Entity (Community 639)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, ProcessEnquedAreas(), PBSHighwayHandler(), ProcessStuff(), Init(), if(), for(), foreach()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, LoginQueueService(), lock(), if(), DequeueAccountInfo(), while(), SignInInfo(), SendQueueInfoToWaitingClients()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, LineTo(), Perpetuum, GetAngle(), for(), IsInRange(), if()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, HandleRequest(), GateSetName, Perpetuum.RequestHandlers.Zone, PerpetuumException(), using(), if()

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), Perpetuum.Server, if(), DisplayException(), catch(), foreach()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, ListContainer, HandleRequest(), CheckContainerType(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers, using()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, SparkTeleportSet(), using(), if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Sparks

### Community 685 - "Entity (Community 685)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems(), using(), HandleRequest(), foreach(), Perpetuum.RequestHandlers, if()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, OnSpawned(), Log(), IRoamingPresence, Perpetuum.Zones.NpcSystem.Presences, OnUpdate(), RoamingPresence()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, UpdatePrimaryTarget(), while(), SetLock(), if(), BuildPath(), CombatDroneAI(), SetPrimaryUpdateDelay()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, Perpetuum.RequestHandlers.Missions, RecordToMissionHistory(), GetMissionLog(), HandleRequest(), MissionLogList, if()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, WriteRobotPrices(), Update(), MarketRobotPriceWriter(), if(), foreach(), Perpetuum.Services.MarketEngine

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Log(), Format(), GetHistory(), MarketTaxChangeLogger(), Perpetuum.Services.MarketEngine, LogEventFormatter()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers, using(), MineralScanResultMove, if()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, GetInfo(), AddInfoToDictionary(), TechTreeService(), Perpetuum.Services.TechTree, NodeUnlocked(), GetUnlockedNodes()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, Entry(), CategoryFlagsCatalog(), Describe(), Perpetuum.AdminTool.Entities, if(), foreach()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, HandleRequest(), GangLeave(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs, if()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, LoadAsync(), AutoMarketTradeListViewModel(), catch(), AddItem(), Remove(), Perpetuum.AdminTool.ViewModels, QueueSave()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, LoadCorporateInfo(), GetAnyInfoDictionary(), FlushCache(), Get(), ToDictionary(), Perpetuum.Groups.Corporations, RemoveFromCache()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, HandleRequest(), catch(), foreach(), Perpetuum.RequestHandlers.Markets, MarketGetInfo

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, Perpetuum.Zones.NpcSystem, NpcBossInfoBuilder(), if(), GetBossInfoByFlockID(), CreateBossInfoFromDB()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, AcceptVisitor(), if(), TerrainLock(), Equals(), Perpetuum.Zones.Locking.Locks

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, if(), CorporationDocumentOpen, HandleRequest(), Perpetuum.RequestHandlers.Corporations, foreach()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, Perpetuum.Services.MarketEngine, IsVisible(), GetAveragePriceByMarket(), InsertAveragePrice(), GetBaseEid(), CreateCollector()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, Perpetuum.Services.TechTree, NodeUnlocked(), GetUnlockedNodes(), AddInfoToDictionary(), ITechTreeService

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, CompositeArtifactGenerator(), AddGenerator(), Perpetuum.Zones.Artifacts.Generators, foreach(), GenerateArtifacts()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, The_insurance_prices_columns_have_the_types_the_code_reads_them_as(), The_insurance_prices_query_runs_and_returns_the_expected_columns(), InsuranceQueryTests, Perpetuum.Tests.Integration.Data, The_insurance_price_recalculation_procedure_exists()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, switch(), HandleRequest(), BaseListFacilities(), if(), Perpetuum.RequestHandlers

### Community 915 - "Entity (Community 915)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, Perpetuum.Modules, AddProperty(), OnError(), ModifyValueByReactorRadiation(), AcceptVisitor(), OnAction()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, lock(), catch(), NotifyListeners(), EventListenerService(), PublishMessage(), if()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, if(), Perpetuum.Zones, GetEnumDictionary(), foreach(), DistanceConstants

### Community 965 - "Entity (Community 965)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, SpreadAggro(), CleanupAllAttackers(), if(), NpcReinforcementSpawner(), foreach(), UpdateAggro()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, if(), CategoryFlagsPickerViewModel(), MatchesFilter(), OnFilterChanged()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, if(), foreach(), GetInvite(), RemoveInvitesByGang(), Perpetuum.Groups.Gangs

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, if(), Perpetuum.AdminTool.Common, ConvertBack(), Convert(), EnumIntConverter

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, Init(), GetThresholds(), GetSetIdsForDefinition(), IEquipmentSetRepository, Perpetuum.Robots.EquipmentSets

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Min(), Max(), Perpetuum, DivideTicks(), Average(), Divide()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Missions, using(), MissionDeliver()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, Create(), TryUseStrategy(), CombatPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategyBuilder()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository(), Insert(), GetAll(), Get(), Perpetuum.Robots.Fitting

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, Visit(), Perpetuum.Services.MarketEngine, if(), ProfitingOwnerSelector, GetProfitingOwner()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, AcceptVisitor(), ModifyValueByReactorRadiation(), Perpetuum.Modules, OnError(), OnAction(), AddProperty()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, CharacterDelete(), using(), if(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.29
Nodes (7): StaleOnlineFlagCensusTests.cs, The_census_takes_a_reading_as_soon_as_it_starts(), Perpetuum.Tests.Unit, Nothing_is_orphaned_while_every_flag_has_a_session_behind_it(), Two_flags_on_one_account_with_no_session_are_both_counted(), The_census_reports_every_cycle_so_a_quiet_server_is_told_apart_from_a_dead_census(), A_flag_whose_account_has_no_session_is_counted_as_orphaned()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, CreateFromRecord(), Perpetuum.Zones.NpcSystem.SapAttackers, SapAttackers(), CreateSapAttackersSpawn(), SapAttackersRepository

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, LoginWindow(), if(), InitializeComponent(), PwdBox_PasswordChanged(), Perpetuum.AdminTool.Views

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, SaveAs(), if(), Perpetuum.AdminTool.Export, CopyToClipboard(), ExportScriptViewModel()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, ProduceDirection(), LevelTerraformingOperation(), AcceptVisitor(), Perpetuum.Zones.Terrains.Terraforming.Operations, if()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), using()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, FieldTerminalInfo, HandleRequest(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, HandleRequest(), using(), RobotTemplateDelete(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates

### Community 876 - "Entity (Community 876)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveEnablerExtension(), foreach(), if(), RemoveTechTreeRow(), RemoveResearchCost(), HasDuplicatePointTypes()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, if(), HandleRequest(), PerpetuumException(), ZoneDecorSet, Perpetuum.RequestHandlers.Zone

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, MarketFlush(), HandleRequest(), Perpetuum.RequestHandlers.Markets, using(), foreach()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, PollAnswer, HandleRequest(), Perpetuum.RequestHandlers, if(), using()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, HandleRequest(), ProductionInsuranceBuy(), using(), Perpetuum.RequestHandlers.Production, if()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, using(), Perpetuum.RequestHandlers.Missions, MissionStart(), if(), HandleRequest()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileWorldTeleport(), Perpetuum.Zones.Teleporting, VisitMobileTeleport(), VisitMobileStrongholdTeleport(), VisitTeleport()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, if(), RefreshFilter(), RebuildPickItems(), OnPropertyChanged(), foreach(), catch()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, if(), Perpetuum.Services.Looting, foreach(), AddMany(), AddWithStack()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, HandleRequest(), using(), SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcSetSafeSpawnPoint

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.PBS, using(), PBSSetTerritoryVisibility

### Community 950 - "Entity (Community 950)"
Cohesion: 0.29
Nodes (7): LandMine.cs, if(), GetThis(), CheckDeploymentAndThrow(), IsDetected(), OnDead(), UpdateVisibility()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, Perpetuum.Services.Daytime, Subscribe(), Update(), OnSubscribe(), GetCurrentDayTime(), if()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, if(), Perpetuum.Items, Activate(), RespecToken, PerpetuumException()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, if(), HostStateService, OnStateChanged(), Perpetuum.Host, catch()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostResearchLab, Perpetuum.Services.ProductionEngine, OutpostRepair, OutpostMill, OutpostPrototyper, OutpostRefinery

### Community 913 - "Entity (Community 913)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, catch(), if(), DoHarvesting(), Perpetuum.Modules, LargeHarvesterModule(), CreateBeam()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetPrices(), GetGroupInfos(), GetNodes(), TechTreeInfoService, Perpetuum.Services.TechTree

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, UpdateActive(), Perpetuum.Zones.Teleporting, ITeleportDescriptionRepository, Insert(), GetAll()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, OnApplyingEffect(), AcceptVisitor(), CanApplyEffect(), AddProperty(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), if(), AccountDelete(), HandleRequest()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionReset(), if(), using()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, GetCalibrationDefaults(), if(), Perpetuum.Services.ProductionEngine.ResearchKits, RandomResearchKit(), IsMatchingWithItem()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, ToDictionary(), Perpetuum.Services.Relay, if(), for(), GoodiePack

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, Perpetuum.RequestHandlers.AdminTools, AccountOpenCreate(), HandleRequest(), if(), PerpetuumException()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, Perpetuum.ExportedTypes, SetFlag(), return(), HasFlag(), EntityAttributeFlags()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.52
Nodes (7): StaleOnlineFlagsTests.cs, StaleOnlineFlagsTests.cs, Perpetuum.Tests.Unit, Clearing_stale_flags_reports_how_many_it_cleared(), Clearing_stale_flags_says_nothing_when_none_were_set(), StaleOnlineFlagsTests(), Clearing_stale_flags_only_matches_rows_that_are_actually_set()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Perpetuum.Threading.Process, IProcess, Stop(), Update(), Start()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, if(), Perpetuum.Services.RiftSystem, OnRiftRemovedFromZone(), while(), RiftSpawnPositionFinder(), Update()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, AcceptVisitor(), OnUnitsFound(), UpdatePlayerVisibility(), ProximityProbe, Perpetuum.Zones.ProximityProbes, GetNoticedUnits()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), HandleRequest(), if(), AccountBan()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, GetPresences(), IPresenceManager, CreatePresence(), AddPresence(), Perpetuum.Zones.NpcSystem.Presences

### Community 941 - "Entity (Community 941)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.CombatDrones, Exit(), ToAggressorAI(), UpdateHostile(), ToRetreatCombatDroneAI(), Update()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, if(), Perpetuum.Zones.NpcSystem.AI, Visit(), ProcessNpcThreats(), BodyPullThreatHelper()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), PerpetuumException(), ZoneNpcFlockSet()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, using(), foreach(), ForceFactionStandings(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, HandleRequest(), foreach(), switch(), TryGetRobotFromZone(), using(), Perpetuum.RequestHandlers

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, HandleRequest(), Perpetuum.RequestHandlers, GetDefinitionConfigUnits(), GetDefinitionConfigDict(), return()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, HandleRequest(), ForceDockAdmin(), ForceDock, Perpetuum.RequestHandlers, using()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons, OnActivityTypeChanged(), OnTargetDefinitionIdChanged(), OnSelectedPackageChanged(), InitializeMaterialLists()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using(), if(), CorporationInviteReply()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, VisitGravelLayer(), VisitLiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, VisitOreLayer(), while(), CompareTo()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, CreateMemberInZone(), ModifyRespawnMultiplier(), NormalFlock(), RespawnAllDeadNpcs(), Log(), if()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, ForceRemove(), GangInviteInfo(), Perpetuum.Groups.Gangs, if(), Update()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, HandleRequest(), IntrusionSAPGetItemInfo, if(), PerpetuumException(), Perpetuum.RequestHandlers.Intrusion

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, OnCloseClick(), OnReloadClick(), Perpetuum.AdminTool.Views, PresenceFlocksWindow(), InitializeComponent()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, PackagesView(), InitializeComponent(), OnReloadClick(), Perpetuum.AdminTool.Views, if()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, catch(), foreach(), Perpetuum.AdminTool.ViewModels, ReloadAsync(), PresenceFlocksViewModel()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, PerpetuumException(), if(), GangInvite(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, GetHighScores(), UpdateHighScore(), Perpetuum.Services.HighScores, GetCharacterHighScores(), IHighScoreService

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, OnCancelClick(), AddTemplateRelationRowWindow(), OnAddClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, TryParseAdminCommand(), Perpetuum.Services.Channels.ChatCommands, IsAdminCommand(), IsAdmin(), commandMethod(), CommandDelegate()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, SendRobotTemplateListWhenTransactionCompleted(), SendRobotTemplateList(), RobotTemplateRequestHandler(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates

### Community 983 - "Entity (Community 983)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, ActiveEnergyState(), foreach(), PBSArmorRepairerNode(), if(), WarmUpEnergyState(), EnergyStateFactory()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ActivityTypeOption(), ValidateStep1(), ScoringModeOption(), foreach(), if(), OnPropertyChanged()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), NewTemplateWindow(), InitializeComponent(), OnCreateClick()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, AddNewEntityName(), Add(), Perpetuum.AdminTool.Editing, ChangeQueue, Clear()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, Perpetuum.Zones.Effects, OnTick(), SetCorePerTick(), if(), CoTEffect

### Community 857 - "Entity (Community 857)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, ToString(), FromDelta(), IsBetween(), GetHashCode(), Perpetuum, return()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, Perpetuum.AdminTool.Translations, TranslationRow, if(), HasValue(), OnPropertyChanged()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, InvalidOperationException(), Perpetuum.Tests.Integration.Infrastructure, DatabaseFixture(), OpenConnection(), if()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests, Perpetuum.Tests.Integration.Infrastructure, Writes_are_disabled_unless_explicitly_allowed(), The_connection_string_comes_from_perpetuum_ini(), The_database_accepts_a_connection()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, catch(), Perpetuum.Data, if(), FindUnsupportedKeywords(), foreach()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion, using(), IntrusionSetDefenseThreshold

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneItemShopList, PerpetuumException(), if()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, GetMaxRegisteredCount(), CharactersRegisterHelper(), Perpetuum.Zones.PBS, ReloadRegistration(), GetRegisteredCharacters()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, Perpetuum.Zones.Teleporting, ToDictionary(), GetTeleportDescriptions(), AcceptVisitor(), if()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): SessionDiagnostics.cs, SessionDiagnostics.cs, Perpetuum.Services.Sessions, Seconds(), DescribeStaleLogin(), DescribeClosing(), DescribeCensus()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, Position(), Perpetuum.EntityFramework, EntityDefaultOptions(), return(), ToGenxyString()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnSeasonCountChanged(), OnPropertyChanged(), Perpetuum.AdminTool.Packages, OnNameChanged(), OnItemCountChanged()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetStandingLimit

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.29
Nodes (7): Zone.cs, UpdateSessions(), UpdateUnits(), foreach(), if(), UpdatePlayerPresence(), MeasureUpdate()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, foreach(), DefaultZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories, if(), GetAll()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, using(), TransportAssignmentTake, Perpetuum.RequestHandlers.TransportAssignments, TakeTransportAssignment(), HandleRequest()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, if(), using(), DrawEnvironmentWithMirrorAndTurns(), CleanEnvironmentFromLayers(), CleanEnvironmentWithMirrorAndTurns(), foreach()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, while(), InitializeComponent(), OnBackClick(), Perpetuum.AdminTool.Views, SeasonDetailView()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, Arm(), Detonate(), Perpetuum.Zones.Effects, IsArmed(), if()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, Perpetuum.Groups.Gangs, GetInvites(), IGangInviteService, RemoveInvite(), AddInvite()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, if(), ZoneForceDeconstruct, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, for()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, Perpetuum.RequestHandlers.Zone, ZoneSetRuntimeZoneEntityName, using(), if(), HandleRequest()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), ProximityProbeRemove, using()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, GetAveragePrice(), Factory(), Perpetuum.Items, GetDefaultPrice(), LoadPrices(), GetAverageWorldPriceByComponents()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel(), Perpetuum.AdminTool.ViewModels, foreach(), LoadAsync(), Refresh()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, PerpetuumException(), CheckStanding(), GetAll(), if(), ItemShop(), UpdateGlobalPurchaseCount()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, while(), Update(), MiningLogEntry, Factory(), EnqueueMiningLog(), Perpetuum.Zones

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Contains(), Clear(), Remove(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IIndustrialValueManager

### Community 908 - "Entity (Community 908)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, if(), CreateTerrainDataFilename(), LayerFileIO(), foreach(), for(), while()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, DockingBaseHelper(), return(), UnitHelper(), if(), CreateUnit(), GetAllPublicDockingBases()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, return(), Perpetuum.RequestHandlers, GetMyKillReports, HandleRequest(), switch()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, using(), PBSRenameNode, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid(), Perpetuum.RequestHandlers.Zone, PerpetuumException(), HandleRequest(), if()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, ModifyCycleTime(), if(), AcceptVisitor(), IntrusionScannerAmmo()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, Perpetuum.RequestHandlers.Characters, catch(), if(), CharacterCheckNick(), HandleRequest()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Perpetuum.Threading, Create(), AnonymousDisposable(), if(), Dispose()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Sparks, SparkTeleportDelete(), if()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, SignInSteam(), PerpetuumException(), Perpetuum.RequestHandlers, LoadAccount(), if()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, Perpetuum.Modules, if(), CoreBoosterModule(), ConsumeAmmo(), OnAction()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, PerpetuumException(), if(), CorporationSearch, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick(), AddKeyWindow(), InitializeComponent()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, RemoveEffect(), IZoneEffectHandler, AddEffect(), Perpetuum.Zones.Effects.ZoneEffects, OnEnterZone()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, Perpetuum.Zones.Effects, if(), InvulnerableEffect, OnRemoved(), OnTick()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterPatrolAI(), ToHunterRetreatAI(), Enter(), ToHunterSelfDestructAI()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, HandleRequest(), CorporationDropRoles, Perpetuum.RequestHandlers.Corporations, using(), if()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, GetConstructionAmmoLootOnDead(), ComputeAmountOnDead(), ComputeAmountOnDeconstruct(), Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct(), GetByTargetDefinition()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, using(), Perpetuum.RequestHandlers, if(), HandleRequest(), RemoveAmmo()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange(), CheckCombatState(), CheckContainerType(), CheckActiveModules(), CheckPvpState()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, Stop(), foreach(), OnGangDisbanded(), GetInvites(), RemoveInvite(), Perpetuum.Groups.Gangs

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, HeuristicCalculator(), Perpetuum.PathFinders, Calculate(), _calculator(), Heuristic()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, CanApplyEffect(), OnError(), Perpetuum.Modules.EffectModules, AcceptVisitor(), SetupEffect(), OnApplyingEffect()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, SocialBlockFriend, using(), Perpetuum.RequestHandlers.Socials, if(), HandleRequest()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, if(), BuildStatusMessage(), OnFirst(), ExpiringPBSDockingBase(), using(), SendMailStatusAsync()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, IThreatManager, Contains(), Clear(), Perpetuum.Zones.NpcSystem.ThreatManaging, Remove()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.29
Nodes (7): IState.cs, IState, Create(), Perpetuum.StateMachines, _onUpdate(), _onEnter(), _onExit()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, Perpetuum.Common, LoadSettingsFromFile(), if(), foreach(), SettingsLoader()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint, AddSafeSpawnPoint(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 847 - "Entity (Community 847)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Prepare(), Perpetuum.Data, InDoubt(), _onCommit(), Commit(), Rollback()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint, HandleRequest(), AddSafeSpawnPoint(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, OnCreateClick(), OnCancelClick(), Perpetuum.AdminTool.Views, NewEntityWindow(), InitializeComponent()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, Create(), IndustrialPrimaryLockSelectionStrategyBuilder(), IndustrialPrimaryLockSelectionStrategySelector(), TryUseStrategy()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, Perpetuum.Zones.Teleporting, foreach(), if(), ToDictionary(), SelectMany()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, PerpetuumException(), if(), Perpetuum.RequestHandlers, ZoneGetZoneObjectDebugInfo(), HandleRequest()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, Perpetuum.Collections, CopyTo(), ContainsKey(), Clear(), Contains(), TryGetValue()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, ZoneArtifactRepository(), values(), InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifactLoots(), GetArtifactInfo(), GetArtifacts(), IArtifactReader

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, foreach(), ZoneDrawBlockingByDefinition(), if()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.29
Nodes (7): Logger.cs, Perpetuum.Log, DebugWarning(), DebugInfo(), Logger(), Error(), Exception()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, switch(), Log(), ColoredConsoleLogger(), lock(), Perpetuum.Log.Loggers

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, Perpetuum.AdminTool.Views, OnLoaded(), InitializeComponent(), EconomyInsuranceView(), if()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow(), OnCancelClick(), InitializeComponent(), OnOkClick(), Perpetuum.AdminTool.Views

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, GetFlockLootInfos(), GetIntrusionLootInfos(), GetNpcLootInfos(), ILootService, Perpetuum.Services.Looting

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent(), OnConfirmClick(), ConfirmSqlWindow()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule(), CreateDeployableItem(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, Perpetuum.RequestHandlers, if(), PBSSetReimburseInfo, using(), HandleRequest()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, RobotTemplateSlotViewModel(), CategoryFlagsMask(), OnModuleDefinitionChanged(), PopulateModulePicks(), Perpetuum.AdminTool.ViewModels, while()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, CylinderIntersection(), LOSResult, LineOfSight(), Perpetuum.Zones, GetAltitude(), for()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, ToAttackCombatDroneAI(), Update(), ToRetreatCombatDroneAI(), ToGuardCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, GetHighScores(), UpdateHighScore(), where(), HighScoreService, Perpetuum.Services.HighScores, GetCharacterHighScores()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, GetActivePresence(), HasActivePresence(), GetAllActivePresences(), ToString(), if(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, WithStrategy(), CombatPrimaryLockSelectionStrategyBuilder(), CombatPrimaryLockSelectionStrategySelector(), Build(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, PerpetuumException(), if(), Advance_SimpleTarget(), MissionTargetInProgress(), AdvanceTarget_WithQuantity(), WriteSuccessLog()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, Perpetuum.RequestHandlers.Channels, if(), foreach(), ChannelCreateForTerminals(), HandleRequest()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, ZoneStorage, Get(), GetNameByZoneId(), Perpetuum.Zones, return()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, TeleportDescriptionBuilder(), SetTargetZone(), SetSourceZone(), SetSourceTeleport(), SetTargetTeleport(), SetType()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, IEnvironmentHandler, CollectEnvironmentFromPosition(), Perpetuum.Zones.Environments, SampleEnvironment(), ListEnvironmentDescriptions()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, Perpetuum.Groups.Corporations, BuildCommand(), if(), CorporationTransactionLogger, values()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, SelectAndStartRandomMission(), PerpetuumException(), SelectAndStartConfigMission(), if(), TriggeredMissionStart(), GetFinishedAndLastMissions()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Perpetuum.Items, ServerWideEpBooster, AddProperty(), Activate(), Initialize()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, BeamBuilder(), WithDuration(), WithTargetPosition(), WithPosition(), if(), WithSourcePosition()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, Kiosk(), Perpetuum.Services.MissionEngine.MissionStructures, GetKioskInfo(), if(), AcceptVisitor()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, CreateEffect(), ShieldHardenerModule(), Perpetuum.Modules.EffectModules, UpdateAllProperties(), GetProperties()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, Log(), PerpetuumException(), if(), Perpetuum.Common.Loggers, BuildCommand()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, Build(), IndustrialPrimaryLockSelectionStrategyBuilder(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategySelector(), WithStrategy()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, TryCreate(), RegisterCreator(), if(), Factory, Perpetuum

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, ZoneDrawAllDecors, Perpetuum.RequestHandlers.Zone, catch(), foreach(), HandleRequest()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, PassiveHackingSAP(), UpdatePlayerScores(), if(), CheckPlayersInRange(), CheckInactivePlayers(), foreach()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, CorporationDocument(), DeleteAllRegistered(), ToDictionary(), foreach(), if(), CorporationDocumentConfig()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, using(), HandleRequest(), if(), CorporationHangarPayRent, Perpetuum.RequestHandlers.Corporations

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, Perpetuum.Items, Pack(), if(), foreach(), ItemPacker, PerpetuumException()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, CreateFlockConfigurationBuilder(), Perpetuum.Zones.NpcSystem.Presences, DirectPresence(), _flockConfigurationBuilderFactory(), LoadFlocks(), for()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, SendSafeSpawnPoints(), HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcDeleteSafeSpawnPoint, using()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, foreach(), Perpetuum.RequestHandlers.Zone, ZoneCleanBlockingByDefinition(), HandleRequest(), if()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, SendDrawFunctionFinished(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, GenerateRandomPointsOnly(), foreach(), PlaceOneType()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Insert(), Perpetuum.Zones.ZoneEntityRepositories, Update(), IZoneUnitRepository, Delete()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Delete(), DefaultZoneUnitRepository(), Perpetuum.Zones.ZoneEntityRepositories, Insert(), Update()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, Perpetuum.Modules.Weapons, GetDamageBuilder(), FirearmWeaponModule(), CheckAccuracy(), AddProperty()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, switch(), ReadMissionInProgressByRecord(), FindMyStructure(), if(), foreach(), for()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, GenerateLoot(), ArtifactLootItems(), if(), TrainingArtifactLootGenerator(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, DoTerraform(), Perpetuum.Zones.Terrains.Terraforming, TerrainDegradeOperation(), Prepare(), AcceptVisitor()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, SetupEffect(), AddProperty(), Perpetuum.Modules.EffectModules, CalculateCorePerTick(), StealthModule()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.29
Nodes (7): Module.cs, AddProperty(), if(), ApplyRobotPropertyModifiers(), Module(), foreach(), OnUpdateProperty()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, SparkHelper(), CreateSparksListMessage(), if(), SetSparkState(), CreateUnlockedSparkFromRecord(), UnlockSpark()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, AcceptVisitor(), Perpetuum.Modules.EffectModules, ArmorHardenerModule, if(), SetupEffect()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, AddProperty(), ArmorRepairModule(), ArmorRepairerBaseModule(), Perpetuum.Modules, AcceptVisitor(), UpdateProperty()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, CompositeLootGenerator(), Perpetuum.Services.Looting, Generate(), foreach(), GetInfos()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, ToBytes(), Perpetuum, ToString(), Message(), Parse()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, AutoMarketView(), if(), Perpetuum.AdminTool.Views, OnFirstLoaded(), InitializeComponent()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, ZoneSetLayerWithBitMap(), using()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, PerpetuumException(), MarketGetDefinitionAveragePrice(), if(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions, ExtensionBuyEpBoost()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, foreach(), catch(), ZoneDrawDecorEnvByDef

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, FittingPresetDelete, Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), HandleRequest(), using()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, OnPropertyChanged(), LoadAsync(), NewSeason(), ShowPackagesPanel(), NavigateToSeason(), catch()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, PopRelic(), SetAlive(), if(), incrementLifeSpan(), using(), SetLoots()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, if(), HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException(), AccountConfirmEmail()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.29
Nodes (7): Trade.cs, SendFinishCommand(), Perpetuum.Services.Trading, Factory(), GetItems(), TransferItems(), SetOffer()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, using(), Perpetuum, for(), action(), if()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountGet(), if(), PerpetuumException()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, PerpetuumException(), if(), Perpetuum.RequestHandlers.AdminTools, AccountUnban(), HandleRequest()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, Perpetuum.Zones.NpcSystem.Presences, if(), foreach(), RandomFlockSelector(), SelectRandomFlockByPresence()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, return(), InsuranceBuy(), InsuraceFacility(), GetInsurancePrice(), foreach(), if()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Repair(), ItemRepairer, foreach(), Perpetuum.Items, Visit()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Perpetuum.AdminTool.Settings, if(), Load(), Save(), AppSettingsStore

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, Perpetuum.Modules, CalculateEp(), GathererModule(), OnGathererMaterial(), if()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, GetCommon(), ISparkTeleportRepository, GetAllByCharacter(), GetAllByDockingBase(), Perpetuum.Services.Sparks.Teleports

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, Perpetuum.RequestHandlers.Production, using(), ProductionRemoveFacility(), if(), HandleRequest()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, using(), HandleRequest(), if(), ProductionLineSetRounds(), Perpetuum.RequestHandlers.Production

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), KioskInfo, HandleRequest()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, foreach(), OnAction(), NeuralyzerModule(), Perpetuum.Modules, if()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, if(), Argument(), Check(), PerpetuumException(), Perpetuum

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, if(), using(), ProximityProbeRegisterSet(), Perpetuum.RequestHandlers, HandleRequest()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, Perpetuum.RequestHandlers.Corporations, using(), foreach(), HandleRequest(), CorporationSetMembersNeutral()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, Execute(), if(), foreach(), ExecuteHelper(), DbQuery(), SetParameter()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, while(), Perpetuum.Zones, Update(), Factory(), EnqueueHarvestLog(), HarvestLogEntry

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, SetAlive(), PopRelic(), if(), ArenaRelic, Perpetuum.Services.Relics.Relics

### Community 890 - "Entity (Community 890)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetCharacters(), SendMessageToPlayers(), Perpetuum.Zones, ToPlayerOrGetOwnerPlayer(), GetPlayer(), GetPlayerOrThrow()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, CalculateBufferOffset(), FillBufferWithCurrentAltitude(), if(), return(), ExecuteTerraforming(), DisplaySlopesFromBuffer()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, Perpetuum.RequestHandlers.TechTree, TechTreeResearch, using(), HandleRequest(), foreach()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, OnCancelClick(), InitializeComponent(), AddNpcLootRowWindow(), OnAddClick(), Perpetuum.AdminTool.Views

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, Perpetuum.RequestHandlers.Socials, if(), HandleRequest(), using(), SocialDeleteFriend

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, IsActivePresence(), Perpetuum.Zones.NpcSystem, INpcPresence, SetActivePresence(), DeactivatePresence()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, Perpetuum.Services.TechTree, NodeUnlocked(), GetUnlockedNodes(), AddInfoToDictionary(), CachedTechTreeService()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, GetAccessLevel(), Get(), Perpetuum.Accounting, IAccountRepository, GetBySteamId()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, if(), AddOrRefreshExisting(), Update(), AwardPseudoThreats(), Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, NotImplementedException(), InsertMember(), if(), GangRepository(), foreach(), PerpetuumException()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, OnTakeOver(), IncrementNpcScore(), IncrementPlayerScore(), OnDamageTaken(), Perpetuum.Zones.Intrusion, foreach()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, foreach(), Add(), TimerList, Update(), Perpetuum.Timers

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, OfNullableLong(), Perpetuum.AdminTool.Editing, OfNullableInt(), Identifier(), Of()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, if(), foreach(), DiscordIntegrationMessage(), ChannelManager(), LeaveChannel(), UpdateChannel()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, if(), HandleRequest(), CharacterRename(), PerpetuumException(), Perpetuum.RequestHandlers.Characters

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, InsertToDb(), FromRecord(), Perpetuum.Services.MissionEngine.Missions, if(), MissionResolveInfo

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Production, ProductionInProgressCorporation()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, using(), ProductionLineStart(), Perpetuum.RequestHandlers.Production, if(), HandleRequest()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, EconomyNicFlowView(), InitializeComponent(), OnFirstLoaded(), Perpetuum.AdminTool.Views, await()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, DamageToPlantOnArea(), ClearPlantBlocking(), IsPassable(), if(), IsBlocked(), for()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, CoreFromEnergyWell(), ToDictionary(), GetDebugInfo(), FeedWithItems(), Perpetuum.Zones.PBS.Reactors, PBSActiveObjectAction()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, WriteToSql(), for(), Init(), Perpetuum.Services.ProductionEngine, Factory(), ToDictionary()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, if(), foreach(), Perpetuum.Accounting.Characters, ToCharacter(), GetCharacterIDs()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, if(), PerpetuumException(), HandleRequest(), BaseGetMyItems(), Perpetuum.RequestHandlers

### Community 996 - "Entity (Community 996)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, Delete(), FlockConfigurationRepository(), GetAll(), cast(), if(), GetAllByPresence()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, if(), HandleRequest(), foreach(), CharacterGetProfiles(), Perpetuum.RequestHandlers.Characters

### Community 952 - "Entity (Community 952)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, OnSpawning(), DoBeams(), CheckReinforcements(), DoSpawning(), if(), ExpireWave()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, ClearTrade(), AddTrade(), Perpetuum.Services.Trading, GetTrade(), ITradeService

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, Perpetuum.RequestHandlers, if(), ItemShopList(), HandleRequest(), PerpetuumException()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Perpetuum.Groups.Corporations.Applications, Convert(), DeleteFromDb(), Converter, GetAllByCharacter(), InsertToDb()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, GetWorldTargets(), TeleportWorldTargetHelper(), foreach(), if(), Perpetuum.Zones.Teleporting

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): HunterRemoteControllerModule.cs, HunterRemoteControllerModule.cs, AddProperty(), CreateAndConfigureRcu(), SetupEffect(), Perpetuum.Modules, HunterRemoteControllerModule()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, while(), Perpetuum.Threading, Update(), fixed(), if()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, Perpetuum.Zones.NpcSystem.Flocks, FromDictionary(), SetHomeRange(), Factory(), action(), WithIDGenerator()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, SendAllPresetsToCharacter(), FittingPresetSave(), HandleRequest(), Perpetuum.RequestHandlers.FittingPreset, using()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, using(), MissionFlush(), foreach()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, Perpetuum.IDGenerators, CreateIntIDGenerator(), LongIDGenerator(), IntIDGenerator(), CreateLongIDGenerator()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CreateCharacterWizardData(), CharacterWizardData(), LoadCwData()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), using(), CorporationHangarSetAccess

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, AnonymousObserver(), _onError(), _onCompleted(), _onNext(), Perpetuum.Reactive

### Community 925 - "Entity (Community 925)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnPresenceExpired(), OnSpawned(), foreach(), if(), OnUpdate()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, TechTreeGetLogs, if(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, LongToForegroundConverter, Perpetuum.AdminTool.Common, ConvertBack(), Convert()

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, InverseBoolConverter, Convert(), ConvertBack(), Perpetuum.AdminTool.Common

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, Node(), Perpetuum.Zones.NpcSystem.AI, CompareTo(), GetHashCode()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, foreach(), PBSGetTerritories, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, GenerateTerritoryDictionary()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, Perpetuum.Services, DoRefresh(), ArtifactRefresher, Update()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, Perpetuum.RequestHandlers.Production, using(), HandleRequest(), ProductionLineCalibrate()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, catch(), ProcessManager(), StopProcess(), if(), foreach()

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, LoadByPresenceAsync(), LoadAllAsync(), FlockLoad, FlockSummary, Perpetuum.AdminTool.Npc

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, GetArtifacts(), TrainingZoneArtifactReader, Perpetuum.Zones.Artifacts.Repositories, Artifact()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, InsertArtifact(), DeleteArtifact(), IArtifactRepository, Perpetuum.Zones.Artifacts.Repositories

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, foreach(), RebuildSlots(), LoadFromGenxy(), PopulatePicks(), if()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Unpack(), Visit(), Perpetuum.Items, ItemUnpacker

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, ProductionHistory, if(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, PseudoThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, Update(), RefreshThreat()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, Threat(), ToString(), Multiply()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, PresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences, DirectPresenceConfiguration(), ToString()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, Perpetuum.RequestHandlers.Production, using(), HandleRequest(), ProductionResearch()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Packet(), Perpetuum.Players, ErrorPacketBuilder(), Build()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, OnInsertToDb(), IsDefinitionDynamic(), GetDynamicTemplateDefinition(), CheckTargetForForgeAndThrowIfFailed(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, Reprocessor(), RealMaxSlotsPerCharacter(), if(), CollectReprocessSession(), ReprocessQuery()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, MissionStartFromZone(), HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, Perpetuum.Items.Templates, ToDictionary(), CreateFromDictionary(), OnBuild(), OnValidate()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, if(), AlarmSwitch(), foreach(), RegisteredPlayer(), OnPeriodOver()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, IPropertyModifierCollection, TryGetPropertyModifier(), GetPropertyModifier(), Perpetuum.Items

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, HandleRequest(), ProductionCancel(), using(), Perpetuum.RequestHandlers.Production

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, Destination(), GetById(), CustomRiftConfig(), if(), CustomRiftConfigReader()

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, if(), HandleRequest(), GetRifts, Perpetuum.RequestHandlers.Zone

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, TransportAssignmentSubmit, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, using()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, RobotSetup(), Perpetuum.Robots, if(), foreach()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, ContainerLogger(), AddLogEntry(), if(), foreach(), WriteLog()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Standings, ForceStanding()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, GoodiePackRedeem(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, ToDictionary(), Perpetuum.Items.Templates, Validate(), Build(), Create()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, using(), Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSpawnCPRG

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, ProductionReprocess(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, if(), OnFlockRemoved(), OnPresenceExpired(), InterzoneRoamingPresence(), InterzonePresence()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, Perpetuum.RequestHandlers.Zone, Dock, HandleRequest(), using()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, for(), foreach(), while(), Perpetuum.Collections.Spatial, Query()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, if(), UpdateVisibility(), GetThis(), CreateInfoDictionaryForProximityProbe(), GetVisibleUnits()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), SetRobotTint

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, foreach(), Perpetuum.Services.Sparks, SparkExtensionsReader, GetAllBySparkID()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationDocumentUpdateBody

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, AcceptVisitor(), Perpetuum.Zones.Teleporting, ToDictionary(), GetTeleportDescriptions(), Activate()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, if(), Perpetuum.EntityFramework, Create(), EntityFactory()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, HandleRequest(), EquipAmmo(), using(), Perpetuum.RequestHandlers

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.33
Nodes (6): HomingAI.cs, FillModuleActivators(), Perpetuum.Zones.NpcSystem.AI, Enter(), Update(), ToHomeAI()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, using(), UpdateControlInfoWithinRange(), if(), ProcessCircleHardEdge(), for()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationRename()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, for(), ToEnumerable(), return(), if(), GetNames()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, SparkTeleportRepository(), PerpetuumException(), CreateFromRecord(), if(), NotImplementedException()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, DefaultSystemContainer, return(), Create(), Perpetuum.Containers.SystemContainers

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetDelegates

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, CorporationHangarListAll(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, foreach()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, CompositeArtifactReader(), GetArtifacts(), AddReader()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, IsNullOrEmpty(), if(), foreach(), Perpetuum

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, using(), HandleRequest(), ProductionLineDelete(), Perpetuum.RequestHandlers.Production

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, using(), ProductionRepair(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, MassMailSend, using(), Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneItemShopBuy

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, HandleRequest(), TransportAssignmentGiveUp, Perpetuum.RequestHandlers.TransportAssignments, using()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, lock(), Install(), if(), Perpetuum.Tests.Infrastructure

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, Perpetuum.Services.EventServices.EventProcessors, if(), DiscordIntegrationHandler(), HandleMessage()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.33
Nodes (6): Wallet.cs, Wallet(), GetBalance(), OnCommited(), Perpetuum.Wallets, ToString()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Add(), Clear(), IBeamService, Perpetuum.Zones.Beams

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, SetDecor(), catch(), if(), DecorHandler(), return()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, WriteChar(), if(), WriteHexInteger(), GenxyWriter(), for()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, Perpetuum.Zones.Training.Reward, TrainingRewardBuilder(), Build(), if()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, HandleRequest(), MissionAdminListAll(), Perpetuum.RequestHandlers.Missions, foreach()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, HandleRequest(), if(), ZoneDrawBeam, Perpetuum.RequestHandlers.Zone

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, using(), Perpetuum.RequestHandlers.Extensions, ExtensionFreeLockedEp(), HandleRequest()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, catch(), using(), RecalculatePricesAndRenewOrders(), Init(), if()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, using(), MissionAdminTake(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, PerpetuumException(), if(), CanUse(), switch(), GenxyException()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, Perpetuum.Zones.NpcSystem.AI, Exit(), Update(), ToAggressorAI(), ReturnToHomePosition()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ExtensionInfo(), ToString(), ToDictionary(), Perpetuum.Services.ExtensionService

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, foreach(), Perpetuum.Units, Build(), UnitPropertiesUpdatePacketBuilder()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, using(), ExtensionTest(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), MineralScanResultUploadFromItem

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, if(), foreach(), ValidateMissionObjectLocations()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, HandleRequest(), PBSSetReinforceOffset, Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): FakeAccountRepository.cs, GetBySteamId(), FakeAccountRepository(), Insert(), Perpetuum.Tests.Fakes.Sessions, Update()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, foreach(), if(), OnOrderTypeFilterChanged(), CanRefresh(), ApplyFilter()

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, PBSNodeInfo, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, Activate(), Perpetuum.Items, CalibrationProgramCapsule(), CalibrationCapsuleRecord()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSFeedItemsHander, using()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, PerpetuumException(), Perpetuum.Items.Helpers, LoadItemOrThrow(), LoadItem(), if()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionEnabler(), HandleRequest(), foreach()

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, TransportAssignmentCancel, Perpetuum.RequestHandlers.TransportAssignments, using(), HandleRequest()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, GetBeamByDefinition(), if(), Perpetuum.Zones.Beams, GetBeamDelay()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, if(), Delete(), Perpetuum.Robots.Fitting, Update(), Insert()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, if(), YellowPagesSubmit(), HandleRequest()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, ISeasonService, OnCharacterLogin(), Perpetuum.Services.Seasons, RecordActivity()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.33
Nodes (6): SessionID.cs, if(), int(), ToString(), GetHashCode(), Perpetuum.Services.Sessions

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, MissionSpotPlace, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, using()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, GetLootItemBuilder(), RelicLoot(), RelicLootItems(), if(), RelicLootGenerator()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, SpawnRift(), PvpRiftSpawnPositionFinder(), FindSpawnPosition(), PveRiftSpawnPositionFinder(), RiftManager()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, for(), Perpetuum.RequestHandlers, HandleRequest(), ZoneCopyGroundType()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, Perpetuum.Services.ItemShop, ToDictionary(), CreateTargetItem(), RemoveFromContainer(), CheckGlobalLimit()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, return(), Perpetuum.Services.RiftSystem.StrongholdRifts, Update(), foreach(), if()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, AnonymousBuilder(), builder(), Perpetuum.Builders, Build()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, VolunteerCEO, ToDictionary(), ToString(), Perpetuum.Groups.Corporations

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, DelegateLogEventFormatter(), Perpetuum.Log.Formatters, Format(), _formater()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, HandleRequest(), using(), MineralScanResultCreateItem, Perpetuum.RequestHandlers

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToDictionary(), Artifact(), ToString(), Perpetuum.Zones.Artifacts

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, using(), Perpetuum.RequestHandlers.Mails, MailOpen, HandleRequest()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, Perpetuum.RequestHandlers.Mails, using(), HandleRequest(), MailDeleteFolder

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, using(), Perpetuum.RequestHandlers.Extensions, ExtensionReset, HandleRequest()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, using(), new(), if(), while(), AutoMarketRepository()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentTransfer, HandleRequest()

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, LoadAveragePrice(), MarketAveragePriceEntry(), if(), Perpetuum.Services.MarketEngine

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), SignOut

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateBuild(), using()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, GiftOpen(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, HandleRequest(), GetMarketState(), MarketStateRequestHandler(), Perpetuum.RequestHandlers.Markets

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, PBSActiveObjectAction(), Perpetuum.Zones.PBS, LazyInitCycleTime(), PBSActiveObject(), OnUpdate()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelCreate(), using()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, GetOrAddCorporation(), switch(), HandleCorporationCommand(), Perpetuum.Groups.Corporations, Factory()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, Perpetuum.Services.Mail, MassMail, ToDetailedDictionary(), ToSimpleDictionary()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, Perpetuum.RequestHandlers.Zone, if(), Visit(), UseItemVisitor()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, ActiveEnergyState(), PBSFacilityUpgradeNode(), WarmUpenergyState(), EnergyStateFactory(), if()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, Perpetuum.RequestHandlers, ItemCountOnZone(), HandleRequest(), if()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion, IntrusionUpgradeFacility

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, using(), JumpAnywhere(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, HandleRequest(), if(), StandingList(), Perpetuum.RequestHandlers.Standings

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, Init(), GetByPresence(), RandomFlockReader

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, PBSSetEffect, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), using()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcListSafeSpawnPoint, HandleRequest(), SendSafeSpawnPoints()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, HandleRequest(), AccountCreate(), Perpetuum.RequestHandlers.AdminTools, if()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, UnlockedSpark(), if(), Perpetuum.Services.Sparks, ToDictionary()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, HandleOffensivePVPCheck(), ItemScannerModule(), ScanItems(), Perpetuum.Zones.Scanning.Modules, BuildScanResultPacket()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, HandleRequest(), PBSFeedableInfo, Perpetuum.RequestHandlers.Zone.PBS, if()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, AddProperty(), ApplyFieldEffect(), GetTargetsByPosition(), if(), FieldReactorStabilizerEffectGenerator()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Perpetuum.Zones.NpcSystem.AI, Enter(), ToActiveAI(), TurretAI(), Update()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, ITeleportStrategy, Perpetuum.Zones.Teleporting.Strategies, ITeleportStrategyFactories, DoTeleport()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Perpetuum.Zones.Gates, GateDeployer(), Deploy(), CheckBlockingAndThrow()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, AppendTopScoresToPacket(), GetWinnerCorporationEid(), if(), OnDead(), DestructionSAP()

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, PBSBreakConnection, HandleRequest()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, TryGetPlayer(), Perpetuum.Zones, ZoneManager, IZoneManager, GetPlayer()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, GetStandingForDefaultCorporations(), GetStandingForDefaultAlliances(), GetStanding(), Perpetuum.Services.Standing, SendStandingToDefaultAlliances()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, using(), HandleRequest(), CorporationHangarFolderSectionCreate(), Perpetuum.RequestHandlers.Corporations

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, RecordingLoggerTests(), Perpetuum.Tests.Unit, Info_is_recorded(), Exception_is_recorded_as_an_exception_event()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, VisitLiquidLayer(), VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, MineralLayerVisitor, LayerVisitor

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, MailDelete, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationBulletinModerate()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, Contains(), Perpetuum.Collections, GetEnumerator(), LazyLookup()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), CorporationCeoTakeOverStatus()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), Update(), ToHunterRetreatAI(), ToHunterPatrolAI()

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, if(), Perpetuum.RequestHandlers.Production, ProductionInProgressHandler(), HandleRequest()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, OnAction(), CreateBeam(), ConsumeAmmo(), Perpetuum.Modules.Terraforming, using()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, using(), while(), HandleRequest(), foreach(), Perpetuum.RequestHandlers

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, Perpetuum.RequestHandlers, using(), ChangeModule(), HandleRequest()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, ToEscortCombatDroneAI(), Update(), ToRetreatCombatDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, StabilityBonusThreshold(), ToDictionary(), Perpetuum.Zones.Intrusion, ToString()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionFreeAllLockedEpByCommand(), using()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, AcceptVisitor(), CanApplyEffect(), OnAction(), Perpetuum.Modules.EffectModules, OnStateChanged()

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, Update(), Start(), AddInvite(), if(), GangInviteService()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, Perpetuum.RequestHandlers, BaseGetInfo(), if(), HandleRequest()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, Perpetuum.Containers, if(), LimitedBoxContainer, AcceptVisitor()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, CorporationVoteSetTopic, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Open(), LootInfo(), Perpetuum.Items, Gift()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, if(), ItemPriceHelper(), PriceCalculator(), Visit(), foreach()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, ProcessDamage(), lock(), OnRequipUnit(), DamageProcessor(), if()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, CreateZoneEffectFromRecord(), GetStaticZoneEffects(), Perpetuum.Zones.Effects.ZoneEffects, catch()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, Perpetuum.Zones.Terrains, CopyAreaToByteArray(), CopyFromStreamToArea(), IUpdateableLayer

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, DirectionalScannerAmmo, if()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, HandleRequest(), if(), CorporationDocumentDelete, Perpetuum.RequestHandlers.Corporations

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, Perpetuum.Services.Relay, SendStateToClient(), IRelayStateService, ConfigOnlyAllowAdmins()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, RedeemableItemList(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences, Get(), IPresenceConfigurationReader, GetAll()

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, GetLootItemBuilder(), Perpetuum.Zones.Artifacts, IArtifactLoot, ArtifactLoot()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, SetupEffect(), GangModule(), AddProperty(), Perpetuum.Modules

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationMyStandings()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, Update(), Perpetuum.StateMachines, FiniteStateMachine, ChangeState()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationVoteStart

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), EnableSelfTeleport()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, ToString(), GetBlockingHeight(), PlantRule(), CheckConsistency(), return()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, ProductionRefine(), Perpetuum.RequestHandlers.Production, using(), HandleRequest()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.33
Nodes (6): StackTo.cs, catch(), StackTo, Perpetuum.RequestHandlers, HandleRequest(), foreach()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionStructureTarget(), Visit_MissionTargetRunsOnZone(), Visit_MissionTarget(), Visit_RandomMissionTarget(), Visit_MissionTargetProduction()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, NullMovement, Start(), Update(), Perpetuum.Zones.Movements

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, if(), Perpetuum.RequestHandlers, PollGet, HandleRequest()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Ping, if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), SelectActiveRobot()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateList(), RobotTemplateList()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Start(), Stop(), Perpetuum.Threading.Process, catch(), if()

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, GetOrThrow(), Container, GetContainersWithItems(), return(), Perpetuum.Containers

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, HandleRequest(), FittingPresetList, Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter()

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, RobotEmpty, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, ToDictionary(), randomQuantity(), ToString(), Perpetuum.Items, GetHashCode()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, CalculateValue(), Perpetuum.Modules, TryGetMiningAmmoModifier(), ApplyMiningAmountModifier(), AddProperty()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, GetAggregateFields(), Perpetuum.RequestHandlers, LoadAggregateInfos(), HandleRequest()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, GetTeleportDescriptions(), Perpetuum.Zones.Teleporting, AcceptVisitor(), Activate(), ToDictionary()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, HandleRequest(), CorporationDocumentCreate, Perpetuum.RequestHandlers.Corporations, if()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, foreach(), PrintDebug(), IsInAssignment(), GetLootItems(), if()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, Perpetuum.RequestHandlers.Intrusion, if(), HandleRequest(), GetIntrusionMySitesLog

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, ToDictionary(), Perpetuum.EntityFramework, DefinitionConfig(), if()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo, if(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketInsertStats, using()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, DeliverMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, PerpetuumException(), GenerateDeliveryHelpers(), DeliverSingleMission()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, Perpetuum.Log.Loggers, _logger(), DelegateLogger(), Log()

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, RemoveMissionStructure, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, using()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneNpcFlockSetParameter

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, SendReimburseInfo(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, if(), LogExceptions(), catch(), Perpetuum

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), CheckCombatState(), CheckFieldTerminalRange(), CheckContainerType()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, TrashItems, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, return(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, ValidateMessage(), TryGetValidPosition()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Ground(), GetCenter(), GetRandomPosition(), Perpetuum, Point()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), foreach(), IsRelated(), AddEffectModifier()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, HandleRequest(), ZoneClearLayer, switch(), Perpetuum.RequestHandlers.Zone

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, AddNews, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, Perpetuum.Groups.Corporations, Update(), foreach(), VolunteerCEOProcessor()

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, if(), CalculateValue(), MaxLockedTargetsProperty(), Perpetuum.Zones.Locking.UnitProperties

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), SentryTurretIdleAI(), if()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, AdminCommandRouter(), ParseAdminCommand(), if(), WriteLogToDb(), TryInvokeCommand()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Perpetuum.Services.ExtensionService, Remove(), Get(), ICharacterExtensions

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetConnectionWeight, HandleRequest()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, ZoneKillNPlants, HandleRequest(), Perpetuum.RequestHandlers.Zone, if()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, DateTimeOffset(), Clear(), HandleRemovedCacheItem(), Perpetuum, foreach()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, IsGroundTypeFilled(), Perpetuum.RequestHandlers.Zone, PickRandom(), ZoneFillGroundTypeRandom, HandleRequest()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, foreach(), Perpetuum.RequestHandlers, EpForActivityDailyLog, HandleRequest()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, PBSGetReimburseInfo, HandleRequest(), SendReimburseInfo(), Perpetuum.RequestHandlers

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, if(), HandleRequest(), MissionResolveTest(), Perpetuum.RequestHandlers.Missions

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarSetName, using()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, Perpetuum.Zones.Blobs, IBlobHandler, ApplyBlobPenalty(), UpdateBlob()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, Update(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToEscortIndustrialDroneAI(), Enter()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, Perpetuum.AdminTool.ViewModels, Translate(), RefreshAsync(), AutoMarketStatisticsViewModel(), CanRefresh()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Perpetuum.Services.Looting, GetInfos(), NullLootGenerator, Generate()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, BaseSelect

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, using(), Perpetuum.RequestHandlers.Gangs, HandleRequest(), GangCreate()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Perpetuum.Converters, _converter(), Convert(), DelegateConverter()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, Perpetuum.RequestHandlers.Gangs, HandleRequest(), if(), GangInfo()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationPayOut

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, using(), ZoneDrawDecorEnvironment, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, HandleRequest(), CorporationHangarFolderSectionDelete(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, ItemInfo(), Perpetuum.Zones.Terrains.Materials, MaterialInfo, ToItem()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, AcceptVisitor(), if(), Perpetuum.Zones.Scanning.Ammos, TileScannerAmmo()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, ZoneDecorLock, Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, LoadAsync(), for(), Perpetuum.AdminTool.NewItem, IN(), LoadCloneExtendedAsync()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, Perpetuum.Modules.ModuleProperties, switch(), CalculateValue(), ApplyEffectModifiers(), GetValueByPlantType()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, HandleRequest(), CharacterIsOnline(), if(), Perpetuum.RequestHandlers.Characters

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, CreatePresence(), AddPresence(), PresenceManager(), if(), foreach()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, CharacterNickHistory, Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, Perpetuum.Services.Weather, _onNext(), WeatherMonitor(), WeatherEventListener()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, HandleRequest(), MissionAbort(), using(), Perpetuum.RequestHandlers.Missions

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlope(), UpdateSlopeByArea(), for(), CheckSlope(), SlopeLayer()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, foreach(), Perpetuum.RequestHandlers.Zone, ZoneMakeGotoXY(), HandleRequest()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, IRoamingPathFinder, Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindNextRoamingPosition(), FindSpawnPosition()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, CheckAllowedTypesForAddAndThrowIfFailed(), if(), return(), HasAccess(), foreach()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, var(), while(), LoadCategoryRowsAsync(), LoadAutoMarketRowsAsync(), Perpetuum.AdminTool.Economy

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, Visit(), Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), if()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, Perpetuum.Bootstrapper.Modules, if(), Load(), RelicsModule

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, CheckEnablerEffect(), DrillerModule(), foreach(), if(), DoExtractMinerals()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, if(), MailUsedFolders, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, RequestStarterRobot, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, Init(), OnSave(), Perpetuum.Zones.PBS.ProductionNodes, OnConnectionCreated(), AddToDictionary()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Factory(), Perpetuum.Zones.Scanning.Scanners, Scanner(), OnMineralScanned()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), DeleteArtifact(), TrainingZoneArtifactRepository

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, Create(), CommandArgs(), AdminCommandData, Perpetuum.Services.Channels.ChatCommands

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, if(), foreach(), OnPropertyChanged(), catch(), TryAdd()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, Dispose(), catch(), PlayerMoveCheckQueue(), if(), PlayerMoveChecker()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.33
Nodes (6): Observer.cs, Observer, Dispose(), OnError(), Subscribe(), Perpetuum.Reactive

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionScaleComponentsAmount(), using()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, Perpetuum.RequestHandlers, RedeemableItemActivate(), using(), HandleRequest()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, GetGroupInfos(), Perpetuum.Services.TechTree, ITechTreeInfoService, GetNodes()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, Perpetuum.Zones.Finders.PositionFinders, RandomWalkableOnCircle(), GetRandomPos(), CheckResult()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, GetCharacterSocial(), Perpetuum.Services.Social, SocialService, if()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, catch(), SetKeepAlive(), fixed(), Perpetuum.Network

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentDeliver

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, return(), GetValue(), GetAltitude(), Perpetuum.Zones.Terrains, IAltitudeLayer

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, ProductionUnrepairItem, HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneUploadScanResult(), using()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, Perpetuum.AdminTool.ViewModels, MatchesFilter(), AddSetMemberViewModel(), foreach(), OnFilterTextChanged()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.33
Nodes (6): LoggersModule.cs, ChannelLogger(), Perpetuum.Bootstrapper.Modules, LoggersModule, LoggerCache(), Load()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, HandleRequest(), using(), CorporationVoteDelete, Perpetuum.RequestHandlers.Corporations

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, using(), ProductionCPRGForge(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Grid, CalculateGridSize(), Perpetuum.Collections.Spatial, Size()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, PBSObjectSaver(), Perpetuum.Zones.PBS, Update(), if()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, GetRandomPos(), FindClosestWalkable(), CheckResult(), Find(), Perpetuum.Zones.Finders.PositionFinders

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, ArtifactScannerAmmo(), Perpetuum.Zones.Scanning.Ammos, if(), AcceptVisitor()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, InitializeComponent(), ExportScriptWindow(), OnCloseClick(), Perpetuum.AdminTool.Views

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, Perpetuum.RequestHandlers.Characters, CharacterSearch, if(), HandleRequest()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterTransferCredit

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, ToRetreatCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToEscortCombatDroneAI(), Update(), Enter()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, Perpetuum.AdminTool.AutoMarket, OnCreateBuybackOrdersChanged(), OnAmountChanged(), OnCreateSellOrdersChanged()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, MissionGetOptions(), if(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), GetExtensionHistory(), ExtensionHistory()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Build(), GetWreckBeamType(), Perpetuum.Units, WreckBeamBuilder()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, GlobalTimer(), if(), Perpetuum.Timers, IsPassed()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, CompositeLogger(), foreach(), Perpetuum.Log.Loggers, Log()

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, ToInactiveAI(), InactiveAI(), Perpetuum.Zones.NpcSystem.AI, Enter()

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, TransactionLogEventBuilder(), Builder(), TransactionLogEvent, Perpetuum.Common.Loggers.Transaction

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, AcceptVisitor(), if(), Perpetuum.Zones.Scanning.Ammos, OneTileScannerAmmo

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, using(), Perpetuum.RequestHandlers.Zone, ZoneSampleEnvironment, HandleRequest()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, WriteLog(), GetHashCode(), PBSConnection(), AddWeight(), if()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, foreach(), Perpetuum.Zones, ZoneExtensions, FindContainerOrThrow(), FindContainer()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, toDictionary(), Perpetuum.Services.Mail, if(), TrackedMail

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Characters, CharacterSetNote

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, HandleRequest(), MarketCleanUp(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, using(), HandleRequest(), MailMoveToFolder, Perpetuum.RequestHandlers.Mails

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, ProximityProbeSetName(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, Perpetuum.Tests.Fakes, Log(), Clear(), lock()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Update(), ServerInfoService(), Perpetuum.Services.Relay, if()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, using(), Perpetuum.RequestHandlers, RequestInfiniteBox, HandleRequest()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, Perpetuum.RequestHandlers.Intrusion, using(), IntrusionSAPSubmitItem, HandleRequest()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, if(), HandleRequest(), GetNews, Perpetuum.RequestHandlers

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, using(), MassMailDelete

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, HandleRequest(), using(), CorporationSetColor, Perpetuum.RequestHandlers.Corporations

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, Init(), ProductionDecalibration(), ProductionComponent(), Perpetuum.Services.ProductionEngine, ItemResearchLevelFilter()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, Perpetuum.RequestHandlers, HandleRequest(), TransferData(), if()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, using(), TransportAssignmentRetrieve

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneHealAllWalls

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, ApplyFieldEffect(), GetTargetsByPosition(), FieldEccmEffectGenerator(), AddProperty(), if()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), foreach(), CorporationCreate()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, Perpetuum.RequestHandlers.Characters, CharacterList(), foreach(), HandleRequest()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, HandleRequest(), ZoneSampleDecorEnvironment, using(), Perpetuum.RequestHandlers.Zone

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), ZoneNpcFlockDelete()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, IRequestHandler, RequestHandlerProfiler(), Perpetuum.Host.Requests, HandleRequest()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, SetupEffect(), AddProperty(), Perpetuum.Modules.EffectModules, DetectionModule()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, PerpetuumException(), Perpetuum.Deployers, if(), CanDeploy(), CreateDeployableItem()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, AreaBombDeployer(), CanDeploy(), Perpetuum.Deployers, if()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, HandleRequest(), using(), CorporationForceInfo, Perpetuum.RequestHandlers.Corporations

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, using(), IntrusionSiteSetEffectBonus

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, HandleRequest(), foreach(), ZoneDisplayMissionRandomPoints(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, if(), foreach(), PBSEnergyWell(), return(), SaveToDb()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, CharacterTransactionLogger, BuildCommand(), Perpetuum.Accounting.Characters, if()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, if(), Init(), using(), EPBonusEventService(), Dispose()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI(), ToGatheringIndustrialDroneAI(), Update(), Enter()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Perpetuum.Units, ITaggable, Tag(), GetTagger()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, GetAll(), Perpetuum.Robots.Fitting, Get(), CorporationFittingPresetRepository()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, CorporationDeleteApplication, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, Initialize(), AddProperty(), Perpetuum.Zones.RemoteControl, RemoteControlledUnit

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, return(), FromLength(), GetHashCode(), Perpetuum, ToString()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, SelectSpawnPosition(), Visit(), UndockSpawnPositionSelector, Perpetuum.Units.DockingBases

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.33
Nodes (6): PathFindService.cs, catch(), lock(), if(), while(), PathFindService()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GenerateRandomMissionOptions(), GetFinishedAndLastMissions(), GetOptionsByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateConfigMissionOptions()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, if(), WallHealerDeployer(), InitMedicine(), return(), DecreaseMedicineAmount()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, Perpetuum.Accounting.Characters, SetCredit(), ICharacterCreditService, GetCredit()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, HandleRequest(), MarketTaxChange, using(), Perpetuum.RequestHandlers.Markets

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingRewardRepository(), Perpetuum.Zones.Training.Reward, GetAllRewards(), TrainingReward()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), UpdateNews

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, Shutdown(), if(), Perpetuum.AdminTool, OnStartup()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, if(), HandleRequest(), CharacterSetAvatar, Perpetuum.RequestHandlers.Characters

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, while(), Build(), Perpetuum.Zones.Terrains, Generate(), IsPassable()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, while(), ToEnumerable(), return(), Perpetuum.Data

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, TradeRetractOffer(), Perpetuum.RequestHandlers.Trades, lock(), HandleRequest()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, Perpetuum.Zones.Terrains, ITerrain, GetMaterialLayer(), GetLayerByType()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, ToString(), Perpetuum.Services.Social, ToDictionary(), FriendInfo()

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, SetComponents(), if(), CollectComponentsFromMission(), foreach(), RandomCalibrationProgram()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionPrototypeStart(), using()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, TrainingKillSwitch, UseItem(), Perpetuum.Zones.Training, if()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToEscortIndustrialDroneAI(), ToRetreatIndustrialDroneAI(), Update()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogClear

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, Perpetuum.Zones.NpcSystem.Reinforcements, CreateNpcBossAddSpawn(), INpcReinforcementsRepository, CreateOreNPCSpawn()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceDelete()

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): PlantRuleTests.cs, PlantRuleTests.cs, PlantRule_Devrinol_ConcreteLayer_Has50kEffectiveHealth(), Perpetuum.Tests.Unit, PlantRuleTests, PlantRule_Health_ClampedToByteRange()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, IsValidPosition(), for(), Perpetuum.Zones.Terrains, if()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, LayerUpdated(), Perpetuum.Zones.Terrains, INotifyLayerUpdated, LayerAreaUpdated()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, using(), MissionSpotUpdate, HandleRequest()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, DoGiveExtensionPointsToAccounts(), WasExtensionPointsCheckToday(), Update(), GiveExtensionPointsService, Perpetuum.Services.ExtensionService

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, Perpetuum.Services.ProductionEngine.Facilities, OnPBSStopFacility(), catch(), OnPBSStartFacility(), using()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, ZoneSOS(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationBulletinEntryDelete(), HandleRequest()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, Create(), ItemPropertyModifier(), Modify(), if(), switch()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, NpcEgg, OnSummonSuccess(), Initialize(), Perpetuum.Zones.NpcSystem

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.33
Nodes (6): Behavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, Create(), switch(), RemoteControlledTurretBehavior(), AggressiveBehavior()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationHangarLogSet

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, Perpetuum.Containers, IContainerAccessChecker, CheckDockedState(), Create(), switch()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, if(), IndustrialTurret(), EjectCargo(), Kill(), IsHostile()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnUpdating(), Layer(), OnAreaUpdated(), for(), OnUpdated()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, SetID(), With(), WithDefinition(), Build(), FlockConfigurationBuilder()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, GrowingNPCBasePresence(), WithinRangeOfNPCBase(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, InitStateMachine()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, HandleMessage(), TryGetGameTimeMessage(), GetEffect(), TryGetWeatherMessage(), Perpetuum.Services.EventServices.EventProcessors

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, OnError(), OnAction(), Perpetuum.Modules, AcceptVisitor(), AddProperty()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, ExtensionCategoryList(), Perpetuum.RequestHandlers.Extensions, LoadExtensionCategories(), HandleRequest()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, Perpetuum.RequestHandlers.Mails, using(), MassMailOpen, HandleRequest()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, if(), AffectOutpostStability(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, Perpetuum.AdminTool.EquipmentSets, LoadThresholdsAsync(), LoadMembersAsync(), LoadAggregateFieldsAsync(), LoadAllSetsAsync()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, using(), HandleRequest(), StackSelection, Perpetuum.RequestHandlers

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, MissionArtifactGenerator(), Perpetuum.Zones.Artifacts.Generators, if(), GenerateArtifacts()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, if(), ExtensionReader(), GetCharacterDefaultExtensions(), GetAllRaceExtensions(), GetEnablerExtensions()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, if(), EffectPacketBuilder(), Build(), Perpetuum.Zones.Effects

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, Perpetuum.Services.TechTree, GetGroupInfos(), CachedTechTreeInfoService(), GetNodes()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, HandleRequest(), ChannelLeave(), if(), Perpetuum.RequestHandlers.Channels

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, LoadAllAsync(), NpcLootRepository(), Perpetuum.AdminTool.Loot, while()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, Perpetuum.Items.Templates, GetAll(), Init(), CachedRobotTemplateReader()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, Perpetuum.AdminTool.Settings, if(), BuildConnectionString(), ConnectionSettings

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, CharacterCreditService, Perpetuum.Accounting.Characters, SetCredit(), GetCredit()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLine(), using()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetPlayerKiller(), NpcMessage(), GetMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, LoadMaterials(), GetMaterialInfo(), Perpetuum.Zones.Terrains.Materials, MaterialHelper()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper(), Perpetuum.Zones.Teleporting, foreach(), GetStrongholdTargets()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneConfigDictionary(), Perpetuum.RequestHandlers, HandleRequest(), GetZoneInfo()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, Perpetuum.Accounting, Account, ToDictionary(), ForceConfirmEmail()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, Perpetuum.RequestHandlers.Zone, if(), ZoneClearWalls, HandleRequest()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.33
Nodes (6): Channel.cs, GetMember(), Channel(), SendToAll(), if(), SendToOne()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, RobotTemplatesModule, CachedRobotTemplateReader(), Perpetuum.Bootstrapper.Modules, Load()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, Perpetuum.AdminTool.Templates, LoadAllAsync(), while(), RobotTemplateRelationRepository()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSettingsGet, if()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader, Init(), Perpetuum.Items, GetByDefinition()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationTransfer, using()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailNewCount

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, HandleRequest(), TeleportQueryWorldChannels, Perpetuum.RequestHandlers.Zone

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, SetupEffect(), EffectModule(), if(), OnApplyingEffect()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), Extension(), using()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetMyItems()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder(), Build(), Perpetuum.Units

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, AcceptVisitor(), AddProperty(), OnAction(), Perpetuum.Modules

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), CharactersOnline()

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, return(), CombineHashCodes(), Perpetuum

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.40
Nodes (5): IntRange.cs, Perpetuum, if(), GetHashCode(), return()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, if(), StartRetreatPath(), FleeAI(), foreach()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, AmmoProperty(), CalculateValue(), Perpetuum.Items.Ammos

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Activate(), Perpetuum.Items, EPBoost

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, ToDictionary(), EpForActivityLogEvent(), Perpetuum.Accounting

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, HandleRequest(), ServerShutDownState(), Perpetuum.RequestHandlers

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, HandleRequest(), ProductionGetInsurance, Perpetuum.RequestHandlers.Production

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.40
Nodes (5): Creature.cs, UpdateVisibility(), OnUnitTileChanged(), if(), SelectOptimalLockIndustrialTargetFor()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, HandleRequest(), AllianceGetDefaults(), Perpetuum.RequestHandlers

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentLog

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, Perpetuum.RequestHandlers, RelayClose(), HandleRequest()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, HandleRequest(), RelayOpen(), Perpetuum.RequestHandlers

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Beam.cs, CreateBeam(), if(), CreateBeams(), CreateDebugBeam()

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, ServerShutDown(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerMessage

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), foreach(), using()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, Perpetuum.RequestHandlers, SetMaxUserCount(), HandleRequest()

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, TransportAssignmentRunning, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, Perpetuum.RequestHandlers.Characters, foreach(), HandleRequest(), GetJoinChannelData()

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, MissionGetSupply, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, Perpetuum.IDGenerators, LongIDGenerator, GetNextID()

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, HandleRequest(), TransportAssignmentContainerInfo, Perpetuum.RequestHandlers.TransportAssignments

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, Perpetuum.RequestHandlers.Production, ProductionLineList(), HandleRequest()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, Perpetuum.RequestHandlers, MtProductPriceList(), HandleRequest()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawEntriesOnBitmap(), foreach(), DrawAllTargetsOnZone(), if()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, Perpetuum.RequestHandlers.Zone, TriggerMissionStructure, HandleRequest()

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, for(), DrawRamp(), foreach(), if()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, Perpetuum.RequestHandlers.Production, GetResearchLevels(), HandleRequest()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, Perpetuum.RequestHandlers, HandleRequest(), MineralScanResultList

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, HandleRequest(), MarketSetState(), Perpetuum.RequestHandlers.Markets

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, Perpetuum.RequestHandlers.Extensions, ExtensionGetAll(), HandleRequest()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionLearntList

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, SpawnPortalMessage(), ToString(), Perpetuum.Services.EventServices.EventMessages

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, CorporationDocumentConfig(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, RawSqlChange(), Build(), StripPartRefKeys(), Perpetuum.AdminTool.NewRobot

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, SendOnlineStateToFriends(), Perpetuum.Services.Social, FilterWhoBlockedMe()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, ConsumeAmmo(), if(), OnAction(), Perpetuum.Zones.PBS

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneServerMessage

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, Perpetuum.Network, OnProcessOutputPacketData(), for(), OnProcessReceivedRawData()

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, Perpetuum.RequestHandlers, ZoneDebugLOS, HandleRequest()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, HandleRequest(), CorporationHangarRentPrice, Perpetuum.RequestHandlers.Corporations

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, IRobotTemplateRepository, DeleteByID(), Perpetuum.Items.Templates

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarClose()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer(), CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, for(), Perpetuum, return()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService, Perpetuum.Services.ExtensionService, Update()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Build(), Robot, GetOrThrow(), Perpetuum.Robots

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, HandleRequest(), ChannelList(), Perpetuum.RequestHandlers.Channels

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.40
Nodes (5): Terrain.cs, GetLayerByType(), Terrain, Perpetuum.Zones.Terrains, GetMaterialLayer()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, EpForActivityLogger, BuildCommand(), Perpetuum.Accounting

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, ProductionSpawnComponents(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, HandleRequest(), StandingHistory(), Perpetuum.RequestHandlers.Standings

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.40
Nodes (5): Hostile.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, return(), CompareTo(), AddThreat()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor(), OreLayer()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Load(), EffectsModule, Perpetuum.Bootstrapper.Modules

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, TeleportList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, if(), foreach(), Perpetuum.Items.Templates, OnBuild()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, CorporationCancelLeave(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionReloadCache()

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems(), GenerateLoot(), foreach()

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, ChannelMyList(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterRemoveFromCache

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinEntry()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, ToDictionary(), StandingLogEntry, Perpetuum.Services.Standing

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, ICustomDictionary, catch(), GetDictionary(), Perpetuum

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, _onRollback(), Create(), _onCompleted(), AnonymousEnlistmentNotification()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.40
Nodes (5): Chat.cs, catch(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, Perpetuum.Services.Sparks.Teleports, ToDictionary(), SparkTeleport

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, Perpetuum.RequestHandlers, FreshNewsCount, HandleRequest()

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, ZoneCreateGarder, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateIsland, HandleRequest()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, using(), HandleRequest_old()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, ZoneEntityChangeState, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, Perpetuum.Deployers, ItemDeployerHelper(), GetDeployerItemDefinition()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, IConvertible, Perpetuum.Converters, ConvertTo()

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, ToInsertString(), Perpetuum, Remove(), return()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, IConverter, Convert()

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, GetTargets(), Perpetuum.Zones.Effects, NoxEffect

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, GetUnitInfo(), Perpetuum.Zones.CombatLogs, CombatLogHelper()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, ToDictionary(), EffectInfo(), Perpetuum.Zones.Effects

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Request, ZoneRequest(), Perpetuum.Host.Requests

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, OnSelectedPickItemChanged(), if(), Perpetuum.AdminTool.Packages

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, Perpetuum.Zones.PunchBags, PunchBag, ToDictionary()

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, LoadAllPackagesAsync(), Perpetuum.AdminTool.Packages, LoadSeasonUsageAsync(), LoadPackageItemsAsync()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, ItemTemplate(), if(), OnValidate(), OnBuild()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, ILogEventFormatter, Format(), Perpetuum.Log

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Log(), Perpetuum.Log, ILogger

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, CharacterSetBlockTrades, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, Perpetuum.Items.Templates, Create(), OnValidate(), OnBuild()

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, SendPackets(), Perpetuum.Zones, foreach()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, if(), GetZone(), foreach(), ContainsZone()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, Update(), getWeatherState(), CreateUpdatePacket(), Perpetuum.Services.Weather

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, ToDictionary(), TechTreeGroupInfo, Perpetuum.Services.TechTree

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, ISmartCreatureGroup, AddDebugInfoToDictionary(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, Perpetuum.Services.Daytime, IGameTimeService, GetCurrentDayTime()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), Update()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, OnNext(), GameTimeObserver(), Perpetuum.Services.Daytime

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, ToDictionary(), Perpetuum.Services.HighScores, HighScore()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, if(), ConfigOnlyAllowAdmins(), SendStateToClient(), Perpetuum.Services.Relay

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, ILoginQueueService, EnqueueAccount(), Perpetuum.Services.Relay

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, AddChassisBonusAsync(), if(), AddRobotTemplateMergeAsync(), foreach()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ToDictionary(), Perpetuum.Services.ProductionEngine, ProductionItemInfo()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, HandleRequest(), Perpetuum.RequestHandlers, GetMyHighScores()

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, Points(), ToDictionary(), Perpetuum.Services.TechTree

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, MineralExtractor(), MineralDistance(), if(), for()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, AlarmStart, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, SafeSpawnPoint, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ToDictionary()

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, Perpetuum.Groups.Corporations, ToDictionary(), CorporationMember

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, HandleRequest(), GetIntrusionLog(), Perpetuum.RequestHandlers.Intrusion

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, HandleRequest(), BaseGetOwnershipInfo, Perpetuum.RequestHandlers.Intrusion

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, NewItemRepository(), if(), while(), using()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketRawMaterialsView(), InitializeComponent()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, HandleRequest(), ProductionCPRGForgeQuery(), Perpetuum.RequestHandlers.Production

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, Perpetuum.AdminTool.Views, OnAddItemClick(), AutoMarketTradeListView()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, Perpetuum, LoggerCache(), ILoggerCache

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, Perpetuum.RequestHandlers.Characters, CharacterClearHomeBase, HandleRequest()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, _characterFactory(), Perpetuum.RequestHandlers.Characters, CreateNewCharacter(), HandleRequest()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, ChannelTalk(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, HandleRequest(), MarketGlobalAveragePrices(), Perpetuum.RequestHandlers.Markets

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, if(), Perpetuum.Host, Stop(), Update()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationApply()

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, ZoneSwitchDegrade, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, HandleRequest(), ProductionRefineQuery(), Perpetuum.RequestHandlers.Production

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Load(), PbsModule, Perpetuum.Bootstrapper.Modules

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, GetEnumerator(), LazyDictionary(), Remove(), Add()

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, AddProperty(), CalculateValue(), Perpetuum.Zones.Scanning.Ammos, GeoScannerAmmo()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelRemoveBan()

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, SendUpdateToOwner(), if(), CheckParentRobot(), CheckParentRobotAndThrowIfFailed()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, Perpetuum.Units.UnitProperties, CalculateValue(), DetectionStrengthProperty()

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Perpetuum.Services.Sessions, Contains(), ISessionManager, Get()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionPrototypeQuery()

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, MtProductsModule

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, Get(), GetAll(), DeleteById(), CreateRobotFittingPresetFromRecord()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, OnUpdating(), Perpetuum.Zones.Terrains, if(), for()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor(), LiquidLayer()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.40
Nodes (5): Turret.cs, if(), LockHostile(), IsHostile(), Turret()

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, OnPropertyChanged(), TotalOut(), foreach(), OnIsLoadingChanged()

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, IZoneRequest, Perpetuum.Host.Requests, IRequest

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetAveragePrices

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, IArgument, Check(), Perpetuum

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, OnAction(), Perpetuum.Modules, SiegeHackModule()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, Perpetuum.RequestHandlers.Markets, using(), PerpetuumException(), HandleRequest()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, OnUpdate(), Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitterUnit

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, SendWelcomeMail(), MailEventReport(), SendMail(), if()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, IArtifactScanner, Scan(), Perpetuum.Zones.Artifacts.Scanners

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, InitSelector(), Perpetuum.Zones.NpcSystem.AI, SentryTurretCombatAI()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, IArtifactGenerator

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, if(), TagHelper, Perpetuum.Units

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, Perpetuum.Units, GetLineOfSight(), IUnitVisibility

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, Perpetuum.Units, RechargeCore(), ICoreRecharger

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, OnAction(), GetProbability(), if(), OnTargetScanned()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, Perpetuum, GetCallStack(), if()

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, Node(), if(), FreeRoamingPathFinder(), catch()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, GetPlayerByCharacterId(), TryGetPlayer(), if(), GetPrimaryLockedTileOrThrow()

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Perpetuum.RequestHandlers, Quit, HandleRequest()

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.40
Nodes (5): FakeSessionManager.cs, Perpetuum.Tests.Fakes.Sessions, Get(), Add(), Contains()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Cell(), Perpetuum.Collections.Spatial, ToString()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, GetMessage(), EventMessageSimple(), Perpetuum.Services.EventServices.EventMessages

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, ProductionFacilityDescription(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, if(), GetDecalibration(), foreach(), ProductionDataAccess()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationTransactionHistory

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceGetMyInfo

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, CorporationDocumentRent, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, catch(), foreach(), if(), SetStatus()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, MarketGetState(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetAvailablePoints()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionGetPointParameters()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, Perpetuum.Zones.NpcSystem.AI, Update(), SetPrimaryDwellTime(), InitSelector()

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, CharacterTransactionHistory, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.40
Nodes (5): Trade.cs, TransferCredit(), foreach(), if(), Trade()

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, Get(), foreach(), CreateSparkFromRecord(), Perpetuum.Services.Sparks

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, OnPropertyChanged(), if(), TryAdd(), catch()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, if(), SiegeItem(), SendProgressToPlayer(), SpecimenProcessingSAP()

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, UseItem(), Perpetuum.Zones, IUsableItem

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionListAgents()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, HandleRequest(), PBSGetLog, Perpetuum.RequestHandlers

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, HandleRequest(), Perpetuum.RequestHandlers, NewsCategory()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, HandleRequest(), CorporationListApplications, Perpetuum.RequestHandlers.Corporations

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentUnmonitor

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, GetWithItems(), ContainerHelper(), GetFromStructure(), if()

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesDelete(), HandleRequest()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, SocialGetMyList, HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneGetBuildings

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, TechTreeInfo()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, Perpetuum.RequestHandlers.Production, ProductionFacilityOnOff(), HandleRequest()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, ChannelBan(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, SetPauseInFacility(), foreach(), if(), NotifyClient()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, WeightedCollection, Perpetuum.Collections, GetRandom(), Add()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Perpetuum.Services.EventServices, Upsert(), IDiscordPinStateRepository

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, WriteHarvestLogToSql(), if(), foreach(), HarvestLogHandler()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetQueueLength

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarListOnBase, HandleRequest()

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetReputation()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, HandleRequest(), CorporationGetMyInfo, Perpetuum.RequestHandlers.Corporations

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, SignIn(), Perpetuum.RequestHandlers, LoadAccount()

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, Perpetuum.RequestHandlers, HandleRequest(), ProximityProbeList()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, switch(), Perpetuum.RequestHandlers.Socials, HandleRequest(), SocialFriendRequest

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, Perpetuum.RequestHandlers, HandleRequest(), ServerShutDownCancel()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, using(), SendRobotTemplateListWhenTransactionCompleted()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, UpdatePoints(), Perpetuum.Services.TechTree, AddAvailablePointsToDictionary(), GetAvailablePoints()

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, Perpetuum.RequestHandlers.Markets, MarketCreateGammaPlasmaOrders(), HandleRequest()

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, LoadFromClone(), RobotTemplateRelationData(), Perpetuum.AdminTool.NewRobot

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, HandleRequest(), EPBonusEvent(), Perpetuum.RequestHandlers

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, Perpetuum.AdminTool.Editing, ToSql(), RawSqlChange()

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, using(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Extensions

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionComponentsList()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, DoSummon(), PBSEgg(), SetStartCore(), if()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, GetAllByAccount(), Perpetuum.Accounting.Characters, ICharacterProfileRepository

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditPayments(), ProcessCreditQueue(), if(), AccountCreditHandler()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, if(), Perpetuum.AdminTool.Entities, BuildRoots(), while()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Update(), Factory(), Perpetuum.Zones.Terrains, Stop()

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, Perpetuum.AdminTool.NewRobot, LoadChassisBonusesAsync(), RobotTemplateRelationData(), if()

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitLock(), Perpetuum.Zones.Locking, BuildPacket(), VisitUnitLock()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, Perpetuum.AdminTool.NewItem, public(), CloneExtendedData

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, Perpetuum.Services.MissionEngine, TestOne(), catch(), for()

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, IntrusionsModule

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, if(), Perpetuum, foreach()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, Perpetuum.Services.MissionEngine.MissionTargets, IsDefinitionMatching(), MissionEventInfo()

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, if(), GetCapacityInfo(), IsEnoughCapacity(), ToDictionary()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, CorporationDocumentList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, Perpetuum.RequestHandlers.Corporations, CorporationCharacterInvite(), HandleRequest()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, CharacterForceDeselect(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, HandleRequest(), CharacterCorrectNick(), Perpetuum.RequestHandlers.Characters

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, Perpetuum.Services.Social, GetCharacterSocial(), ISocialService

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, ZoneSetPlantsMode, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValue(), ToString()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, HandleRequest(), ChangeSessionPassword(), Perpetuum.RequestHandlers.AdminTools

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, return(), AddIndustrialValue(), CompareTo()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, HandleRequest(), ServerInfoSet(), Perpetuum.RequestHandlers.AdminTools

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetCredit

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NpcReinforcements(), NotImplementedException(), GetNextPresence(), for()

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, EntityAttributeFlags(), RobotTemplateEditorEntity, Perpetuum.AdminTool.Templates

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, GetSuppliedItem(), foreach(), ItemSupply(), if()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, if(), return(), Set(), SetWithAbsoluteExpiration()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, IZoneUnitReader, GetAll(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, foreach(), Perpetuum.Zones.Scanning.Results, Build(), Create()

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetPlantSpeed

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, HandleRequest(), ProductionGetCPRGFromLineQuery(), Perpetuum.RequestHandlers.Production

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, Perpetuum.Accounting.Characters, CharacterProfile, ToDictionary()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketListFacilities()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, NodeAttackedEventArgs(), Perpetuum.Zones.PBS, PBSEventArgs()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, Perpetuum.Zones.Locking.Locks, TerrainLockParametersPacketBuilder(), Build()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, LockingTimeProperty(), CalculateValue()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, MaxTargetingRangeProperty(), CalculateValue()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEnums

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneUpdateStructure, HandleRequest()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, Perpetuum.RequestHandlers.Production, ProductionRepairQuery(), HandleRequest()

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketItemList()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, Perpetuum.Zones.Environments, ConvertTilesToList(), LoadEnvironmentSql(), EntityEnvironmentDescription()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, Perpetuum.Zones.Environments, ToDictionary(), EntityEnvironmentDescription

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, DeclareIdVar(), IfNotExistsInsert(), Perpetuum.AdminTool.Export

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, ProductionDecalibration(), DistortionMultiplier(), Perpetuum.Services.ProductionEngine

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, Perpetuum.Zones.NpcSystem, GetEpForNpc(), if()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture(), Perpetuum.Tests.Infrastructure, Dispose()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DisplaySpots(), DrawResultOnBitmap()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.40
Nodes (5): FakeAccountRepository.cs, GetAccessLevel(), Get(), Delete(), GetAll()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, GetPropertyModifiers(), Perpetuum.Items, DefaultItemPropertyModifiers()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationRoleHistory()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, CalculateValue(), Perpetuum.Items, InfoProperty()

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, Perpetuum.RequestHandlers.Corporations, CorporationVoteList, HandleRequest()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, return(), NormalRoamingPathFinder(), if(), Node()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, ChannelSetPassword(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, ICorePumpHandler, AddToDictionary(), TransferToConnections(), Perpetuum.Zones.PBS

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, ChannelListAll(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, Perpetuum.Zones.PBS, HandlePBSEvent(), IPBSEventHandler

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), ProximityProbeGetRegistrationInfo()

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, CountPlants(), foreach()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): PathFindInfo.cs, PathFindInfo.cs, Perpetuum.Services.PathFind, HomePathFindInfo(), PathFindInfo()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, AnonymousObservable(), Perpetuum.Reactive, _onSubscribe()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.70
Nodes (5): IPathFindService.cs, IPathFindService.cs, EnqueuePathFinding(), IPathFindService, Perpetuum.Services.PathFind

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnNext(), OnDispose(), Create(), OnCompleted()

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, ToBytes(), IMessage, Perpetuum

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Perpetuum, Find(), IFinder

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionFacilityInfo()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, ZoneRemoveObject(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, for(), ZoneEnvironmentHandler(), CollectEnvironmentFromPosition(), if()

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetMoodMessage

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, GetNonPersistentArtifactIds(), GenerateArtifacts(), foreach(), Perpetuum.Zones.Artifacts.Generators

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Log(), Perpetuum.Log.Loggers, NullLogger

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader(), GetArtifacts()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, if(), foreach(), catch(), OnIsLoadingChanged()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, ToMaterialType(), Perpetuum.Zones.Terrains.Materials, GetName()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RequestHandlersModule

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, AutoActivatedTypesModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, GetNext(), ISelector, Perpetuum.Selectors

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Perpetuum.Bootstrapper.Modules, ChannelTypesModule, Load()

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, HandleRequest(), SystemInfo, Perpetuum.RequestHandlers

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, The_recalculation_runs_inside_a_transaction(), Both_statements_run_and_in_order(), Perpetuum.Tests.Regression, The_cache_reload_runs_outside_any_transaction()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, foreach(), Perpetuum.RequestHandlers.TechTree, HandleRequest(), using()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, HandleRequest(), CharacterGetMyProfile, Perpetuum.RequestHandlers.Characters

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, CharacterListNpcDeath, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterGetNote

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionPrerequireList()

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterForceDisconnect()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, CharacterCorporationHistory, HandleRequest(), Perpetuum.RequestHandlers

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorHarvestingAmountProperty(), CalculateValue()

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, DeliverMissionByTargetList(), if(), LookUpContainerForMissionDeliverItems(), foreach()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, if(), Perpetuum, while()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), foreach(), switch()

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, HandleRequest(), CharacterSettingsSet, Perpetuum.RequestHandlers.Characters

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Perpetuum.Log.Formatters, DefaultLogEventFormatter, Format(), switch()

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, if(), return(), Perpetuum

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, Perpetuum.RequestHandlers, GetCommands, HandleRequest()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, NotOfTypeHolder(), GetEnumerator(), if(), foreach()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, GetIntrusionPublicLog, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Visit(), Perpetuum.EntityFramework, IEntityVisitor

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, HandleRequest(), ProductionServerInfo(), Perpetuum.RequestHandlers.Production

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceList

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, DeleteById(), IFittingPresetRepository, Perpetuum.Robots.Fitting

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, ChannelSetTopic(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, CharacterGetZoneInfo, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, if(), Perpetuum.Data, foreach()

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, Perpetuum.Data, DataRecordStepper(), IDataRecordStepper

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, Perpetuum.Services.ProductionEngine, ProductionRefreshInfo, ToString()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Reset(), Update(), Perpetuum.Timers, if()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, HandleRequest(), ChannelKick(), Perpetuum.RequestHandlers.Channels

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, GetExpiredVolunteers(), SendVolunteerStatusToMembers(), VolunteerCEOService(), if()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionStabilityLog()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, FieldStealthEffectGeneratorDeployer(), CreateDeployableItem()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, Perpetuum.Zones.Effects.ZoneEffects, GetZoneEffects(), IZoneEffectRepository

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, IDynamicProperty, Perpetuum.EntityFramework, Clear()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect, OnRemoved(), Perpetuum.Zones.Effects

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AccountEpForActivityHistory()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, HandleRequest(), AccountGetTransactionHistory(), Perpetuum.RequestHandlers

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountList()

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, using(), OnGathererMaterial(), foreach(), GenerateHeat()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Perpetuum.Network, using(), Post()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, Perpetuum.RequestHandlers.Zone, ZoneGetQueueInfo, HandleRequest()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, ZoneListPresences, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, VolunteerCEORepository(), if(), PerpetuumException(), GetAll()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetStabilityBonusThresholds

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, BuildConstructionAmmoLoot(), GetByLevel(), if(), return()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, ISapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers, CreateSapAttackersSpawn()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, Perpetuum.RequestHandlers.Sparks, SparkTeleportList(), HandleRequest()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException(), using()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, HandleRequest(), GetStandingForDefaultCorporations(), Perpetuum.RequestHandlers.Standings

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, ZoneGetPlantsMode, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, Perpetuum.RequestHandlers.Gangs, using(), PerpetuumException(), HandleRequest()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, ConvertTo(), ToDictionary(), CorporationApplication(), GetAllByCorporation()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, MiningLogHandler(), WriteMiningLogToSql(), if(), foreach()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinDelete()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Diagonal(), Position(), ToArea(), Contains()

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, CorporationAcceptApplication, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, OnPropertyChanging(), if(), Perpetuum.EntityFramework, Clear()

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Log(), Dispose(), BufferedLogger(), Perpetuum.Log.Loggers

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter, WriteRobotPrices(), Perpetuum.Services.MarketEngine

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, Perpetuum.Log.Loggers, Log(), ConsoleLogger()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, Perpetuum.Groups.Gangs, if(), IsMember()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, HandleRequest(), CorporationInfoFlushCache, Perpetuum.RequestHandlers.Corporations

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationListMyApplications

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationLogHistory

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarLogList, HandleRequest()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.40
Nodes (5): IState.cs, Update(), Exit(), AnonymousState(), Enter()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Compute(), Perpetuum.Robots.EquipmentSets, IEquipmentSetBonusCalculator

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, ProductionForceEnd(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneNpcFlockNew()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, ZoneNpcFlockKill, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, ZoneMoveUnit(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, IMineralNodeGenerator, Generate(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, FeedWithItems(), Perpetuum.Zones.PBS.EffectNodes, PBSMiningTower

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetInvolvedCorporation(), SetContainer(), SetCorporation(), SetItem()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, ILayerAction, Execute()

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, DeleteMineralNode(), Execute()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionSetPauseTime

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, Perpetuum.Accounting, AccountTransactionLogger, BuildCommand()

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, Perpetuum.RequestHandlers, HandleRequest(), ItemCount()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, Perpetuum.Services.ProductionEngine, ToDictionary(), ItemResearchLevel

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, ToSql(), IPendingChange, Perpetuum.AdminTool.Editing

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, NextRoundProduction(), Perpetuum.Services.ProductionEngine, DoNextRound()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, CorporationBulletinDetails(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, IIDGenerator

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, SparkList(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, SaveMineralNode(), Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), MissionsModule

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, ChannelGetBannedMembers(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, if(), MiningAmmo(), MiningAmmoModifier(), MiningCycleTimeModifierProperty()

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, PerpetuumException(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, IPlantHarvester, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, HarvestPlant()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, GetNext(), Perpetuum.Selectors, ModuloBasedSelector()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, Visit(), ContainerAccessChecker(), CheckAccess(), if()

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, GetNominalExtensionPoints(), ExtensionPoints, Perpetuum.Services.ExtensionService

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, GetAll(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, IInterzonePresenceConfigurationReader

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, Perpetuum.Services.MarketEngine, MarketTaxChangeLogEvent(), ToDictionary()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, SelectRandomFlockByPresence(), IRandomFlockSelector, Perpetuum.Zones.NpcSystem.Presences

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, Perpetuum.RequestHandlers.Channels, ChannelGetMutedCharacters, HandleRequest()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, ChannelJoin(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, GetByPresence(), IRandomFlockReader, Perpetuum.Zones.NpcSystem.Presences

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, AddProperty(), ExplosionRadiusProperty(), if(), MissileWeaponModule()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, CreateMessageToClient(), Perpetuum.RequestHandlers.Socials, HandleRequest()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, GetAllRewards(), Perpetuum.Zones.Training.Reward, ITrainingRewardRepository

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Build(), Perpetuum.Builders, ProxyBuilder()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetHomeBase

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, Perpetuum.Groups.Alliances, AllianceDescription, ToDictionary()

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Perpetuum.Builders, IBuilder, Build()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, AnonymousDisposable(), _dispose(), Perpetuum.Threading

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, ChannelGlobalMute, HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, GetTradeInfo(), ToDictionary(), Perpetuum.Services.Trading, ItemTradeInfoBuilder

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, Perpetuum.Data, OnCommited(), if(), catch()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCancelEnterQueue

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, UseItem, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, CorporationDocumentMonitor, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, if(), GetResearchLevel(), foreach(), GetCalibrationDefault()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, HandleRequest(), GetDistances

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, MissionListRunning(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, GetEffects(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, Perpetuum.RequestHandlers, HandleRequest(), GetHighScores()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, Perpetuum.Services.Insurance, ToDictionary(), InsurancePrice

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, HighScore(), if(), SendHighScoreToPlayer(), CreateHighScoreFromRecord()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfigurationRepository, GetAllByPresence()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, GetDecalibration(), Perpetuum.Services.ProductionEngine, IProductionDataAccess

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.ProximityProbes, ProximityProbeDeployer()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, AttackHostile(), Exit(), WriteLog(), ToInactiveAI()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, ToString(), FlockConfiguration()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorDamageProperty()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, IsPresenceInSpawningState(), Update(), GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, CharacterDeselect(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, GetCommandByText(), Perpetuum, Commands()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, ServerInfoGet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, AllianceRoleHistory, HandleRequest(), Perpetuum.RequestHandlers

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, PinToString(), Perpetuum.Services.Looting, Roll()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, Perpetuum.RequestHandlers.Missions, MissionData(), HandleRequest()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, OnPropertyChanging(), Perpetuum.Units.UnitProperties, CalculateValue(), CalculateArmorByPercentage()

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, UnitOptionalProperty(), Perpetuum.Units, PropertyOnPropertyChanged()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, Perpetuum.Units.UnitProperties, ArmorMaxProperty(), OnAfterPropertyChanging()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, return(), Perpetuum.AdminTool.Data, catch()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, Perpetuum.Services.Sparks, ToDictionary(), SparkExtension

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, HasFreeSlot(), Perpetuum.Services.Sessions, DeselectCharacter()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, ISparkExtensionsReader, GetAllBySparkID(), Perpetuum.Services.Sparks

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Perpetuum.Items.Extensions, Combine(), PropertyModifierCollection()

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, HandleRequest(), CorporationBulletinList(), Perpetuum.RequestHandlers.Corporations

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Paint(), Perpetuum.Items, Activate()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesGet(), HandleRequest()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, Perpetuum.RequestHandlers.TechTree, HandleRequest(), SendInfoToCorporation()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentList

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, HandleRequest(), Perpetuum.RequestHandlers, DecorCategoryList

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, TransportAssignmentListContent, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, ProductionSetInsurance, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, ReloadStandingForCharacter()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, HandleRequest(), CorporationInfo, Perpetuum.RequestHandlers.Corporations

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, if(), Collect(), Factory(), Perpetuum.Services.ProductionEngine

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.40
Nodes (5): Mill.cs, if(), return(), EndMassProduction(), foreach()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, MailList, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, foreach(), using()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), TradeCancel()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, CheckTradersAndThrowIfFailed(), HandleRequest(), Perpetuum.RequestHandlers.Trades

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, MassMailList, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailNewCount

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, Perpetuum.RequestHandlers.Zone, TeleportToZoneObject, HandleRequest()

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, HandleRequest(), MailSend, Perpetuum.RequestHandlers.Mails

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, CalculateValue(), RemoteCommandTranslatorArmorMaxProperty(), Perpetuum.Modules.ModuleProperties

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): StaleOnlineFlags.cs, StaleOnlineFlags.cs, ClearForAccount(), if(), Perpetuum.Services.Sessions

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Update(), IRiftManager, Perpetuum.Services.RiftSystem

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, if(), Perpetuum.Modules, SetupEffect(), CreateAndConfigureRcu()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsCommandBotPrimaryLock(), if(), IsHostile(), CombatDrone()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, using(), return(), if(), EconomyRepository()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, if(), SetupEffect(), Perpetuum.Modules, CreateAndConfigureRcu()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, GenerateLoot(), IArtifactLootGenerator, Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, Perpetuum.AdminTool.Editing, ChangeApplier(), ExecuteAsync()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, NullArtifactGenerator

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, BeamPacketBuilder(), Build(), Perpetuum.Zones.Beams

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, ZonePBSTest, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionQueryLineNextRound()

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory, Create(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Load(), SeasonModule, Perpetuum.Bootstrapper.Modules

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, Perpetuum.IDGenerators, IntIDGenerator(), GetNextID()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, CreateInstanceCore(), Perpetuum.AdminTool.Common, BindingProxy

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Perpetuum.Zones.CombatLogs, Save(), ICombatLogSaver

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.40
Nodes (5): Effect.cs, Effect(), if(), OnRemoved(), foreach()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, HandleRequest(), ProductionCPRGInfo(), Perpetuum.RequestHandlers.Production

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), PerpetuumException()

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, Perpetuum.RequestHandlers, ZoneSelfDestruct(), HandleRequest()

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, ParentOf(), ContainsOrEquals(), Perpetuum.AdminTool.Entities, CategoryFlagsNode

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, GetAlliedTurretsByPlayers(), foreach(), GetGangMembersByGangId(), Perpetuum.Zones

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, Perpetuum.Zones.Intrusion, ToString(), SAPInfo()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, GetThresholds(), Init(), GetSetIdsForDefinition(), Perpetuum.Robots.EquipmentSets

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, Perpetuum.RequestHandlers, GoodiePackList(), HandleRequest()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, AcceptVisitor(), SetupEffect(), if(), Perpetuum.Modules.EffectModules

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDecorAdd()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionGetPauseTime

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Remove(), QuadTreeItem(), Perpetuum.Collections.Spatial

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationNameHistory

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, return(), Perpetuum, if()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.40
Nodes (5): ConnectionActivity.cs, Touch(), ConnectionActivity(), IsSilentForLongerThan(), Perpetuum.Network

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, Perpetuum.AdminTool.ViewModels, CanRefresh(), EconomyMoneySupplyViewModel(), RefreshAsync()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, Perpetuum.RequestHandlers.Markets, MarketTaxLogList, HandleRequest()

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, DoSelectNpcsFromPool(), CreateAndAddFlock(), if(), DoStrictDefinitionFlocks()

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.40
Nodes (5): Behavior.cs, RemoteControlledDroneBehavior(), Behavior(), NeutralBehavior(), PassiveBehavior()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, AttackCombatDroneAI(), ReturnToHomePosition(), WriteLog(), if()

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, switch(), OnRepair(), OnAction(), if()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, ProductionReprocessQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionResearchQuery()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, ProductionInsuranceQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, Perpetuum.Zones.PBS, PBSDeployer(), CreateDeployableItem()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, foreach(), GiveExtensionPointsToAccounts(), InformAffectedCharacters(), if()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, ToDictionary(), AccountTransactionLogEvent(), Perpetuum.Accounting

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute(), Perpetuum.Tests.Integration.Infrastructure, if()

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, Init(), Perpetuum.Modules, GetModifiers(), if()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, CorporationBulletinStart(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, Perpetuum.Accounting.Characters, SetInvolvedCharacter(), SetCharacter()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, LoadAccount(), HandleRequest(), SignInRequestHandler(), Perpetuum.RequestHandlers

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, CorporationAlias(), Perpetuum.Groups.Corporations, ToDictionary()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, foreach(), Perpetuum.Zones.Movements, Update(), Start()

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, Perpetuum.AdminTool.Editing, StringEqualsNullSafe(), ComputeChanges(), ComputeDeleteChanges()

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, GetAccountsWithCharacters()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, HandleRequest(), ChannelSetMemberRole(), Perpetuum.RequestHandlers.Channels

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, foreach(), CleanExpiredThreats(), PseudoThreatManager(), lock()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, Perpetuum.Robots, Build(), foreach()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, Perpetuum.Robots.EquipmentSets, SetBonusThreshold()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, if(), ModuleProperty(), ApplyEffectModifiers()

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, IBlobableUnit, Perpetuum.Zones.Blobs

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, Perpetuum.Robots, RobotHead()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Find(), Perpetuum.Zones.Finders.PositionFinders, while()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, GetAll(), if(), SparkRepository()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, action(), IsPassed(), ShiftedConsumerTimer()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, Multiply(), if(), ToHumanTimeString()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageUsageRow(), while(), PackageRepository()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, OnPropertyChanged(), if(), RefreshAvailableMaterials()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, ReloadAsync(), catch(), if()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, foreach(), if(), catch()

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, catch(), foreach(), OnIsLoadingChanged()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, foreach(), RefreshDerivedAsync(), if()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, while(), FlockRepository(), LoadPresencePicksAsync()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddNpcLootRowViewModel()

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Load(), RiftsModule, Perpetuum.Bootstrapper.Modules

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, WallBuilderModule(), if(), ForceGrowWall()

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, GenxyString(), if(), Equals()

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, AggressiveBehavior()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, if(), Perpetuum

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, GetChannelMemberRoleByCorporationRole(), CreateAndJoinChannel(), Perpetuum.Services.Channels

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, MissionStructureNameGenerator, Perpetuum.Services.MissionEngine.MissionStructures, Generate()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, TrainingZone(), Perpetuum.Zones

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Perpetuum.Zones.Movements, Update(), Start()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.83
Nodes (4): IPathFindInfo.cs, IPathFindInfo.cs, Perpetuum.Services.PathFind, IPathFindInfo

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, if(), ActiveAI(), foreach()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, AbortMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, OnFlushing(), if(), Flush()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Perpetuum.Comparers, GetHashCode(), Equals()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, StationaryCombatAI(), FindHostiles(), if()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, WriteLog(), if(), EscortCombatDroneAI()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, WriteLog(), if(), RetreatIndustrialDroneAI()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, PassiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, NeutralBehavior()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateUniversalCoin(), CreateICSCoin(), Coin()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitUnitLock(), Perpetuum.Zones.Locking, VisitTerrainLock()

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, Perpetuum.Services.MarketEngine, MarketInfoService()

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, PerpetuumException(), if(), ItemShopEntry()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.AutoMarket

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, using(), PerpetuumException(), CreateMessageToClient()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, if(), ExtensionRemoveLevel(), foreach()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneFixPBS

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, for(), SetGroundTypeWithCircle(), if()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection, Perpetuum.Tests.Infrastructure

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.50
Nodes (4): ContentInvariantTests.cs, EXISTS(), new(), COUNT()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, HarvestingIndustrialTurretAI()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, if(), OnEffectRemoved(), GetTargetsByPosition()

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, Perpetuum.Zones.RemoteControl, AcceptVisitor(), if()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, if(), WriteNPCStateAnnouncerLog(), NpcStateAnnouncer()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, Perpetuum.AdminTool.NewItem, ExtensionPickItem()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, while(), NewRobotRepository(), ChassisBonusRow()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, Perpetuum.EntityFramework, IEntity

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, BuildInsert(), if(), RawSqlChange()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, PackageItemPickItem(), foreach(), if()

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Build(), foreach(), Perpetuum.AdminTool.Editing

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, IEntityFactory, IEntityServices, Perpetuum.EntityFramework

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, TechTreeGroupPickItem(), Perpetuum.AdminTool.NewItem

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, Select(), CorporationData(), if()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, Perpetuum.AdminTool.Settings, AppSettings

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, CorporationDescription, Perpetuum.Groups.Corporations, ToDictionary()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, IMtProductRepository, Perpetuum.Accounting

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, ContainerFinder(), if(), Visit()

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, IMaterialLayer, Perpetuum.Zones.Terrains.Materials

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, Perpetuum.Services.MissionEngine.TransportAssignments, ToDictionary()

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, AddProperty(), SensorDampenerModule(), if()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSGetNetwork

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, TechTreeUnlock(), PerpetuumException(), if()

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, Perpetuum.Accounting, IAccountWallet

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, AcceptVisitor(), Perpetuum.Modules, OnAction()

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, RandomMissionItem, Perpetuum.Services.MissionEngine

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.50
Nodes (4): FakeSessionManager.cs, GetByCharacter(), IsOnline(), GetByAccount()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, IRobotTemplateRelations, Perpetuum.Items.Templates

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, if(), ConfirmRetreat(), AddProperty()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Dispose(), AddError(), Perpetuum.Items

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, Perpetuum.Items, TryGetPropertyModifier(), GetPropertyModifier()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, RobotComponentTemplate(), if(), foreach()

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Equals(), RemoteChannelEventHandler(), Perpetuum.Zones.RemoteControl

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, foreach(), if(), RobotTemplate()

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, Perpetuum.Items.Templates, IRobotTemplateServices

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, Perpetuum.Items, SparkTeleportDevice

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, TrySetPrimaryLock(), if(), TargetMostHated()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderRow

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, DoConstruct(), CreateBeam(), ConstructionModule()

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketRawMaterialRow

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow, Perpetuum.AdminTool.AutoMarket

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, Perpetuum.Host, GetLastOnline()

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): GZip.cs, Decompress(), fixed(), Perpetuum

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, CalibrationDefault(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, if(), CreateArtifactScanner(), Perpetuum.Zones.Artifacts.Scanners

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, IBlobEmitter, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, for(), if(), MineralScanResultBuilder()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, TechTreeNode(), Equals(), if()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, Perpetuum.Zones.PBS.ControlTower, PBSControlTower

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, Perpetuum.Zones.Finders, IAreaFinder

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, if(), LoadFromDb(), CharacterSocial()

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Kernel, Perpetuum.Services.TechTree

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView(), Perpetuum.AdminTool.Views

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, Perpetuum.Services.Sparks, ISparkRepository

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, AutoMarketConfigView(), Perpetuum.AdminTool.Views

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, WriteToStream(), TryGetOptionalPropertiesForLooting(), Perpetuum.Units

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, CalculateBarrier(), BarrierInfo(), TerraformableAltitude()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, Perpetuum.Zones.Effects.ZoneEffects, GetHashCode(), if()

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, ToString(), OnPropertyChanged(), DynamicProperty()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, Perpetuum.AdminTool.Common, PresencePickItem

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, OnUpdated(), if(), GetOrAdd()

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, LogTransaction(), Deploy(), ItemDeployer()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.50
Nodes (4): Logger.cs, Warning(), Log(), Info()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, Perpetuum.AdminTool.Economy, EconomyListingAgeBuckets

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Perpetuum.EntityFramework, RandomIDGenerator, Fix()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, CorePumpHandler(), foreach(), if()

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, ILogEvent, Perpetuum.Log

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, Perpetuum.AdminTool.Common, ZoneSpawnPickItem

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, RebuildAvailableFields(), if(), foreach()

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, while(), if(), foreach()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, EconomyPriceIndexRow, Perpetuum.AdminTool.Economy

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, if(), UpdateStatus(), catch()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, Equals(), if(), DateTimeRange()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, if(), DynamicCalibrationProgram(), ToDictionary()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, Perpetuum.AdminTool.AutoMarket, LabelMeta()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, Perpetuum.Zones, StrongHoldZone()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, CorporationLogEvent, Perpetuum.Groups.Corporations.Loggers

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, MobileStrongholdTeleport(), if(), CheckDeploymentAndThrow()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, Perpetuum.AdminTool.AutoMarket, AddAutoMarketItemPickItem

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, Perpetuum.Zones, AddDynamicPresenceToPosition()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): SessionID.cs, Equals(), SessionID(), New()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketGatherRow

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, Perpetuum.AdminTool.Economy, LabelMeta()

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, NpcReinforcementsMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, WeightedEntry(), Perpetuum.Collections

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, Perpetuum.AdminTool.ViewModels, ConfirmSqlViewModel()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordPinnableMessage()

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, Perpetuum.RequestHandlers, if(), catch()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), using()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming, HandleRequest()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Standings

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, if(), CreateNewSteamAccount(), SteamListAccounts()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, Perpetuum.RequestHandlers.Sparks, using(), HandleRequest()

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): NewRobotDialog.xaml.cs, PickAttributeLeg_Click(), PickAttributeInventory_Click(), if()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, CreateAccountFromRecord(), Get(), if()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, Perpetuum.Bootstrapper, TeleportStrategyFactories

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, EntityAggregateServices, Perpetuum.Bootstrapper

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, HandleRequest(), GetItemSummary, Perpetuum.RequestHandlers

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, while(), Clear(), if()

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, PerpetuumException(), CharacterSelect(), if()

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, foreach(), if(), CustomDictionary()

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetByAccountTransactionType(), GetProductInfos(), Perpetuum.Accounting

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, EnlistVolatile(), OnCompleted(), action()

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, BaseReown(), if(), ReownDefaultStructure()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.50
Nodes (4): Transactional.cs, InDoubt(), if(), Enlist()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, Perpetuum, CorporationConfiguration

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, Perpetuum.AdminTool.Entities, EntitiesSnapshot

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, ZoneCreateTeleportColumn, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, Perpetuum.AdminTool.Entities, StatRow()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.50
Nodes (4): NewItemDialog.xaml.cs, PickPrototypeAttribute_Click(), PickCalibrationAttribute_Click(), if()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), HandleRequest()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, HandleRequest(), NPCCheckCondition, Perpetuum.RequestHandlers.Zone

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, PBSSetOnline, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, IEventMessage, Perpetuum.Services.EventServices.EventMessages

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, SaveLayer(), if(), IntervalLayerSaver()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, if(), AddEffectModifier(), HarvestingAmountModifierProperty()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, Perpetuum.AdminTool.EquipmentSets, AggregateFieldPickItem

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, EquipmentSetMemberRow, Perpetuum.AdminTool.EquipmentSets

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, while(), if(), for()

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, InterlockedAddWithOverflowCheck(), if(), ItemPropertyModifier()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, CheckForBrokenLinks(), if(), RandomMission()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveToDb(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveLog()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, switch(), ZoneMissionInProgress(), if()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, WriteLog(), RetreatCombatDroneAI(), if()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, ToAttackCombatDroneAI(), if(), GuardCombatDroneAI()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, Perpetuum.AdminTool, AppSession

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, OnPropertyChanged(), if(), catch()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, EconomyNicFlowRow, Perpetuum.AdminTool.Economy

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView(), Perpetuum.AdminTool.Views

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, Perpetuum.AdminTool.NewItem, NewItemLookups

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, Perpetuum.AdminTool.NewRobot, OnNameChanged()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMoneySupplyView()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, EconomyWealthRow, Perpetuum.AdminTool.Economy

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, WriteLog(), if(), EscortIndustrialDroneAI()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): ConnectionActivity.cs, if(), SilentFor(), while()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Update(), Perpetuum.Players, while()

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, ScorcherModule(), GetAffectedTargetsRecursively(), if()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, QuadTree(), if(), Add()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, RepathToTarget(), if(), HunterApproachAI()

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, HomingAI(), if(), ToAggressorAI()

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), if()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, IMarketInfoService, Perpetuum.Services.MarketEngine

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, if(), ProductionDescription(), foreach()

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): Lock.cs, OnChanged(), if(), Equals()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, WebberModule(), if(), OnError()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, IndustrialTarget(), if(), OnIndustrialValueUpdated()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, MissionFilter(), if(), foreach()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, ApplyEffectModifiers(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IRandomStaticPresence

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, Perpetuum.Services.HighScores, UpdateHighScoreAsync()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetHomePosition(), Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, if(), ToAggressorAI(), StationaryIdleAI()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, GameTimeService(), RefreshCurrentDayTime(), SendDayTimeNotification()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, Perpetuum.AdminTool.Seasons, MaterialPickItem()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, if(), foreach(), AppendPartStats()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, GetStandingServerEntityToPlayerHierarchy(), if(), SendStandingToDefaultCorps()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView(), Perpetuum.AdminTool.Views

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, if(), ReprocessSessionMember(), foreach()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, PerpetuumException(), if(), GetRobotInfo()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, RelayStateService(), SendStateToAll(), CreateStateMessageBuilder()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, foreach(), if(), Perpetuum.Services.ExtensionService

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, if(), HybridRobotBuilder(), return()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfiguration

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, SupportModuleActivator(), Update(), Perpetuum.Zones.NpcSystem.AI

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, NullGenerator

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged()

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, Perpetuum.AdminTool.Seasons, TodaysDailyObjectiveRow()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, Perpetuum.AdminTool.ViewModels, EconomyViewModel()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.50
Nodes (4): Chat.cs, _chatLoggerFactory(), GetChatLogger(), Chat()

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, foreach(), TranslationStore(), if()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, OnPropertyChanged(), QueueSave(), if()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, if(), Equals(), CellCoord()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, Visit(), AddItemTradeInfo(), TradeItem()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceConfiguration

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, if(), ArgumentOutOfRangeException(), CorporationHandler()

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, RandomSpawningExpiringPresence(), ResetDynamicDespawnTimer(), InitStateMachine()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SetAmmo(), if(), SendAmmoUpdatePacketToPlayer()

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, InsurancePriceRow, Perpetuum.AdminTool.Economy

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, IsPresenceInSpawningState(), GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, Perpetuum.AdminTool.Economy, EconomySinkData

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesSearch, HandleRequest()

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationSetInfo

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, WeatherEventMessage()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, ExcavatorModule(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), GuardIndustrialDroneAI(), if()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, OnApplyingEffect(), AddProperty(), SensorBoosterModule()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, StandingInfo(), Perpetuum.Services.Standing

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, GlobalConfiguration, Perpetuum

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, PresenceFactory(), Perpetuum.Zones.NpcSystem.Presences

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, while(), Perpetuum.AdminTool.Templates, LoadAllAsync()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, IVolunteerCEORepository, Perpetuum.Groups.Corporations

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, ProductionComponentCollector(), Visit(), CollectProductionComponents()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, EconomyView(), Perpetuum.AdminTool.Views

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, MtProduct, Perpetuum.Accounting

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, RobotTemplateServices, Perpetuum.Bootstrapper

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, Perpetuum.AdminTool.EquipmentSets, SetMemberPickItem

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, foreach(), RebuildAmmoPicks(), if()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, if(), SensorJammerEventArgs(), SensorJammerModule()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, foreach(), Build(), Perpetuum.Groups.Gangs

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, if(), Perpetuum.Zones.Teleporting, CreateDeployableItem()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, CheckDeploymentAndThrow(), if(), MobileWorldTeleport()

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, PerpetuumException(), if(), CharacterCreate()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, if(), EnvironmentalEffectHandler(), OnStateChange()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, ZoneEnterInfo(), Perpetuum.Zones

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, if(), GetGangMembers(), SendPacketToGang()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, PerpetuumException(), ExtensionResetCharacter(), if()

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, PunchBagDeployer(), Perpetuum.Zones.PunchBags

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, PveZone(), Perpetuum.Zones

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): Hostile.cs, OnThreatUpdated(), if(), Hostile()

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, GetMostHatedHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, Perpetuum.Zones, PvpZone()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, Perpetuum.RequestHandlers.Sparks, using(), HandleRequest()

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, if(), AddReactorInfo(), PBSReactor()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, Visit(), UnitScanner(), AddScannedItem()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): IntRange.cs, Equals(), ToString(), IntRange()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnRemoveStatClick(), OnPickAttributeClick(), if()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, ICharacterTransactionLogger, Perpetuum.Accounting.Characters

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, return(), ItemHelper(), CreateItem()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, Perpetuum.Services.Channels, SendWelcomeMessageExitTutorial(), SendNewPlayerTutorialMessage()

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, ItemInfo(), if(), Equals()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, IHostStateService, Perpetuum.Host

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, if()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, Perpetuum.AdminTool.Common, TemplatePickItem

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, Perpetuum.AdminTool.Common, EntityPickItem

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty(), Perpetuum.Units

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, VisitTerrainLock(), LockPacketBuilder(), AppendTo()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged, Perpetuum.Units

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.50
Nodes (4): Wallet.cs, if(), SetBalance(), OnBalanceUpdating()

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, CoreRecharger, Perpetuum.Units, NullCoreRecharger

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, Perpetuum.Wallets, IWallet

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, SetupEffect(), ApplyEffectToTargets(), if()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, WriteEnvironmentToSql(), ConvertFromString(), if()

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, for(), RandomWalkableAroundPositionFinder(), if()

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, if(), for(), foreach()

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CreateDeployableItem(), CanDeploy(), Perpetuum.Zones.LandMines

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, PersistentArtifactGenerator(), if(), ArtifactSpawnRate()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, OnDebugLOS(), IsInLineOfSight(), if()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, Perpetuum.AdminTool.Entities, AggregateFieldInfo

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow, Perpetuum.AdminTool.Economy

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, Perpetuum.AdminTool.Economy, EconomyMoneySupplyData

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, NpcStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.Economy

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordIntegrationMessage()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, SeasonRepository(), if(), SendMessageToAll()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, RobotInventoryTemplate(), OnValidate(), Create()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, AccountWalletFactory(), Perpetuum.Accounting

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, TryLoad(), Perpetuum.Tests.Integration.Infrastructure, catch()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, if(), UpdateUnitVisibility(), OnUnitVisibilityUpdated()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, ArtifactScanResult, Perpetuum.Zones.Artifacts.Scanners

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, IRobotTemplateReader, Perpetuum.Items.Templates

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, foreach(), return(), if()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, IRobotTemplateRelation, Perpetuum.Items.Templates

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, Create(), if(), ModuleTemplate()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, Perpetuum.Tests.Integration.Infrastructure, DatabaseCollection

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitOreLayer(), VisitLayer(), VisitMineralLayer()

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, SpawnAll(), StrongholdRiftManager(), SpawnRift()

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, WeatherInfo(), ToString(), if()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, DynamicCalibrationTemplate()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSCheckDeployment, HandleRequest()

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, OnSpawned(), IsInRange()

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, IsOnline(), GetByAccount(), GetByCharacter()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, Perpetuum.AdminTool.Economy, EconomySnapshotRow

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, EconomyVelocityRow, Perpetuum.AdminTool.Economy

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, Perpetuum.AdminTool.Economy, EconomySinkRow

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, RobotTemplateUpdate(), PerpetuumException(), if()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, LootGeneratorItemInfo(), Perpetuum.Services.Looting

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Perpetuum.Threading, Dispose()

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, Perpetuum.Units, ExpiringLosHolder()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, if(), foreach(), PassableMapBuilder()

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, ProcessDecorator(), Update(), TimedProcess()

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, GetPresenceOrThrow(), Perpetuum.Zones.NpcSystem.Presences

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, TimeRange(), Equals(), if()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, INotifyPresenceExpired, Perpetuum.Zones.NpcSystem.Presences

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, RobotLeg(), Perpetuum.Robots

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, Perpetuum.Robots, RobotChassis()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, Perpetuum.Services.EventServices.EventMessages, GameTimeMessage()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, Perpetuum.AdminTool.ViewModels, AddLanguageViewModel()

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockInfo

### Community 2696 - "Entity (Community 2696)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, RobotInfoPacketBuilder(), AppendRobotProperties()

### Community 2680 - "Entity (Community 2680)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, MarketRemoveItems(), if()

### Community 2686 - "Entity (Community 2686)"
Cohesion: 1.00
Nodes (3): Relic.cs, Relic.cs, Perpetuum.Services.Relics.Relics

### Community 2676 - "Entity (Community 2676)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, Perpetuum.ExportedTypes, ExtensionNames.cs

### Community 2675 - "Entity (Community 2675)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, if(), SetIntrusionSiteMessage()

### Community 2693 - "Entity (Community 2693)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, RobotComponentType.cs, Perpetuum.Robots

### Community 2678 - "Entity (Community 2678)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, EnergyTransfererModule(), if()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (3): TierType.cs, TierType.cs, Perpetuum.ExportedTypes

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, if(), OnRemoveClick()

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, Perpetuum.Modules, SlotFlags.cs

### Community 2674 - "Entity (Community 2674)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, SelfDestructModule(), if()

### Community 2683 - "Entity (Community 2683)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, ModulePropertyModifiersReader(), foreach()

### Community 2679 - "Entity (Community 2679)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2695 - "Entity (Community 2695)"
Cohesion: 1.00
Nodes (3): Perpetuum, ErrorCodes.cs, ErrorCodes.cs

### Community 2682 - "Entity (Community 2682)"
Cohesion: 1.00
Nodes (3): Perpetuum.Reactive, ObservableExtensions.cs, ObservableExtensions.cs

### Community 2685 - "Entity (Community 2685)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, AccountUpdate(), if()

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, CorporationSetMemberRole(), if()

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, TechTreeGroup.cs, Perpetuum.ExportedTypes

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, AggregateField.cs, Perpetuum.ExportedTypes

### Community 2687 - "Entity (Community 2687)"
Cohesion: 1.00
Nodes (3): TransactionType.cs, TransactionType.cs, Perpetuum.Common.Loggers.Transaction

### Community 2694 - "Entity (Community 2694)"
Cohesion: 1.00
Nodes (3): Perpetuum, EpForActivityType.cs, EpForActivityType.cs

### Community 2691 - "Entity (Community 2691)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, Perpetuum.ExportedTypes, EffectCategory.cs

### Community 2673 - "Entity (Community 2673)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, GetAllInZone(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 2518 - "Entity (Community 2518)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, ServerMessageType.cs, Perpetuum.Services.Relay

### Community 2504 - "Entity (Community 2504)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs

### Community 2507 - "Entity (Community 2507)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, SparkUnlock(), if()

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, foreach(), if()

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs, PlantType.cs

### Community 2508 - "Entity (Community 2508)"
Cohesion: 1.00
Nodes (3): PlantScannerMode.cs, PlantScannerMode.cs, Perpetuum.Zones.Terrains.Materials.Plants

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, foreach(), if()

### Community 2512 - "Entity (Community 2512)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, if(), RechargeCore()

### Community 2509 - "Entity (Community 2509)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, InvokeRefresh(), Issue039InsuranceTransactionTests()

### Community 2511 - "File (Community 2511)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2516 - "Entity (Community 2516)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, Perpetuum.Zones, ZoneCommand.cs

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): CharacterSocialExtensions.cs, Perpetuum.Services.Social, CharacterSocialExtensions.cs

### Community 2510 - "Entity (Community 2510)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories

### Community 2506 - "Entity (Community 2506)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitUpdateTypes.cs, UnitUpdateTypes.cs

### Community 2551 - "Entity (Community 2551)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 1.00
Nodes (3): DamageType.cs, DamageType.cs, Perpetuum.Modules.Weapons

### Community 2542 - "Entity (Community 2542)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, PresetChannelRoles.cs, Perpetuum.Services.Channels

### Community 2539 - "Entity (Community 2539)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2540 - "Entity (Community 2540)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections

### Community 2543 - "Entity (Community 2543)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2538 - "Entity (Community 2538)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, LootContainerType.cs, Perpetuum.Services.Looting

### Community 2537 - "Entity (Community 2537)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2546 - "Entity (Community 2546)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, Perpetuum.Zones.Scanning, MaterialProbeType.cs

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs, ReinforcementType.cs

### Community 2549 - "Entity (Community 2549)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountState.cs, AccountState.cs

### Community 2536 - "Entity (Community 2536)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, HunterRetreatAI(), if()

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, if(), ClosestWalkablePositionFinder()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, Perpetuum.Accounting, AccountTransactionType.cs

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, NpcSpecialType.cs, Perpetuum.Zones.NpcSystem

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, return(), if()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcTemplateType.cs, NpcTemplateType.cs

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): EnablerExtensionRow.cs, EnablerExtensionRow.cs, Perpetuum.AdminTool.NewItem

### Community 2479 - "Entity (Community 2479)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, Perpetuum.ExportedTypes, ArtifactType.cs

### Community 2483 - "Entity (Community 2483)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, Visit(), PackItem()

### Community 2486 - "Entity (Community 2486)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs, DefinitionConfigRow.cs

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, Create(), CreateWithRandomEID()

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): GangRole.cs, Perpetuum.Groups.Gangs, GangRole.cs

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): HostState.cs, Perpetuum.Host, HostState.cs

### Community 2478 - "Entity (Community 2478)"
Cohesion: 1.00
Nodes (3): BeamState.cs, BeamState.cs, Perpetuum.Zones.Beams

### Community 2482 - "Entity (Community 2482)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, if(), PathMovement()

### Community 2476 - "Entity (Community 2476)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, CombatLogType.cs, Perpetuum.Units

### Community 2477 - "Entity (Community 2477)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, if(), CorporationLeave()

### Community 2475 - "Entity (Community 2475)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2473 - "Entity (Community 2473)"
Cohesion: 1.00
Nodes (3): MailType.cs, MailType.cs, Perpetuum.Services.Mail

### Community 2484 - "Entity (Community 2484)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationRole.cs, CorporationRole.cs

### Community 2480 - "Entity (Community 2480)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AttributeFlags.cs, AttributeFlags.cs

### Community 2472 - "Entity (Community 2472)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2490 - "Entity (Community 2490)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2501 - "Entity (Community 2501)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, ProcessData(), EncryptedTcpConnection()

### Community 2502 - "Entity (Community 2502)"
Cohesion: 1.00
Nodes (3): LockState.cs, LockState.cs, Perpetuum.Zones.Locking

### Community 2495 - "Entity (Community 2495)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEventType.cs, PBSEventType.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, OnPropertyChanged(), if()

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking.Locks, TerraformDirection.cs, TerraformDirection.cs

### Community 2497 - "Entity (Community 2497)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2498 - "Entity (Community 2498)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, RawSqlChange(), BuildDeleteLeaderboardReward()

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewRobot, NewBonusRow.cs, NewBonusRow.cs

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine, MissionEnums.cs, MissionEnums.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, ZoneSaveLayer(), SaveZoneLayers()

### Community 2492 - "Entity (Community 2492)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, ResearchCostRow.cs, ResearchCostRow.cs

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewStatRow.cs, NewStatRow.cs

### Community 2614 - "Entity (Community 2614)"
Cohesion: 1.00
Nodes (3): Perpetuum, AccessLevel.cs, AccessLevel.cs

### Community 2624 - "Entity (Community 2624)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, NameOf(), Perpetuum.AdminTool.Translations

### Community 2609 - "Entity (Community 2609)"
Cohesion: 1.00
Nodes (3): LayerType.cs, Perpetuum.Zones.Terrains, LayerType.cs

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Services.TechTree

### Community 2627 - "Entity (Community 2627)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, if(), CycleTimeProperty()

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2623 - "Entity (Community 2623)"
Cohesion: 0.67
Nodes (3): StaleOnlineFlagCensusTests.cs, StaleOnlineFlagCensusTests(), StaleOnlineFlagCensus()

### Community 2621 - "Entity (Community 2621)"
Cohesion: 1.00
Nodes (3): Perpetuum.Collections.Spatial, GridDistricts.cs, GridDistricts.cs

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, GroundType.cs, GroundType.cs

### Community 2617 - "Entity (Community 2617)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationProgramBase.cs

### Community 2611 - "Entity (Community 2611)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, ZoneType.cs, Perpetuum.Zones

### Community 2607 - "Entity (Community 2607)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2620 - "Entity (Community 2620)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, Perpetuum.Services.Seasons, SeasonScoringMode.cs

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): Perpetuum, Stubs.cs, Stubs.cs

### Community 2618 - "Entity (Community 2618)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.RemoteControl, TurretType.cs, TurretType.cs

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs

### Community 2622 - "Entity (Community 2622)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, DefinitionNames.cs, DefinitionNames.cs

### Community 2615 - "Entity (Community 2615)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem

### Community 2626 - "Entity (Community 2626)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, if(), foreach()

### Community 2568 - "Entity (Community 2568)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, Faction.cs, Faction.cs

### Community 2559 - "Entity (Community 2559)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs, EquipmentSetRow.cs

### Community 2561 - "Entity (Community 2561)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, if(), BaseSetDockingRights()

### Community 2560 - "Entity (Community 2560)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountExtensionPenaltyType.cs, AccountExtensionPenaltyType.cs

### Community 2562 - "Entity (Community 2562)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, if(), foreach()

### Community 2563 - "Entity (Community 2563)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelNotify.cs, ChannelNotify.cs

### Community 2567 - "Entity (Community 2567)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, if(), MarketPriceCollector()

### Community 2564 - "Entity (Community 2564)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, AddProperty(), TacticalRemoteControllerModule()

### Community 2554 - "Entity (Community 2554)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, MarketCreateSellOrder(), if()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelType.cs, ChannelType.cs

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): PreMadeChatMessageNames.cs, Perpetuum.Services.Channels, PreMadeChatMessageNames.cs

### Community 2556 - "Entity (Community 2556)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 1.00
Nodes (3): InsuranceType.cs, InsuranceType.cs, Perpetuum.Services.Insurance

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs

### Community 2566 - "Entity (Community 2566)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AssaultRemoteControllerModule(), AddProperty()

### Community 2553 - "Entity (Community 2553)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, PBSEnergyState.cs, Perpetuum.Zones.PBS

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): SocialState.cs, SocialState.cs, Perpetuum.Services.Social

### Community 2658 - "Entity (Community 2658)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2665 - "Entity (Community 2665)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, MtProductHelper(), GetAllProducts()

### Community 2666 - "Entity (Community 2666)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, Perpetuum.Units, UpdatePacketControl.cs

### Community 2659 - "Entity (Community 2659)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2651 - "Entity (Community 2651)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitStateFlags.cs, UnitStateFlags.cs

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, if(), SparkChange()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, foreach(), SortChildren()

### Community 2667 - "Entity (Community 2667)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, SeasonActivityType.cs, Perpetuum.Services.Seasons

### Community 2654 - "Entity (Community 2654)"
Cohesion: 0.67
Nodes (3): LoggersModule.cs, return(), if()

### Community 2657 - "Entity (Community 2657)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, if(), foreach()

### Community 2670 - "Entity (Community 2670)"
Cohesion: 0.67
Nodes (3): Program.cs, Perpetuum.ServerService2, Program

### Community 2653 - "Entity (Community 2653)"
Cohesion: 1.00
Nodes (3): Perpetuum, Keywords.cs, Keywords.cs

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, Perpetuum.Containers, ContainerAccess.cs

### Community 2650 - "Entity (Community 2650)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2656 - "Entity (Community 2656)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, foreach(), Perpetuum

### Community 2672 - "Entity (Community 2672)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, PresetCorporationRoles.cs, Perpetuum.Groups.Corporations

### Community 2671 - "Entity (Community 2671)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations.Loggers, CorporationLogType.cs, CorporationLogType.cs

### Community 2661 - "Entity (Community 2661)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, Perpetuum.Converters, ConverterExtensions.cs

### Community 2664 - "Entity (Community 2664)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, CorporationRemoveMember(), if()

### Community 2668 - "Entity (Community 2668)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2660 - "Entity (Community 2660)"
Cohesion: 0.67
Nodes (3): GZip.cs, Compress(), using()

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, Perpetuum.Accounting.Characters, CharacterConstants.cs

### Community 2447 - "Entity (Community 2447)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2455 - "Entity (Community 2455)"
Cohesion: 1.00
Nodes (3): Perpetuum.EntityFramework, EntityDbState.cs, EntityDbState.cs

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, if(), GangUpdatePacketBuilder()

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, if(), NonPersistentArtifactGenerator()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): Perpetuum.GenXY, GenxyToken.cs, GenxyToken.cs

### Community 2446 - "Entity (Community 2446)"
Cohesion: 1.00
Nodes (3): ITerraformHandler.cs, Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs

### Community 2444 - "Entity (Community 2444)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.CombatLogs, CombatEventHandler.cs, CombatEventHandler.cs

### Community 2456 - "Entity (Community 2456)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, if(), using()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 1.00
Nodes (3): MessageConstants.cs, Perpetuum, MessageConstants.cs

### Community 2451 - "Entity (Community 2451)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, ArtifactLootGenerator(), if()

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, OnPropertyChanged(), if()

### Community 2454 - "Entity (Community 2454)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, if(), ItemErrorNotifier()

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, Equals(), ZoneEffect()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, Perpetuum.ExportedTypes, CategoryFlags.cs

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, FixIDGenerator(), GetNextID()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Alliances, AllianceRole.cs, AllianceRole.cs

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, if(), Position()

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, if(), ZoneArtifactReader()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, ZonePositionFinder(), Perpetuum.Zones.Finders

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2435 - "Entity (Community 2435)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailFolder.cs, MailFolder.cs

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, GangInviteReply(), if()

### Community 2439 - "Entity (Community 2439)"
Cohesion: 1.00
Nodes (3): TechTreePlacementRow.cs, TechTreePlacementRow.cs, Perpetuum.AdminTool.NewItem

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2597 - "Entity (Community 2597)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs

### Community 2595 - "Entity (Community 2595)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2601 - "Entity (Community 2601)"
Cohesion: 1.00
Nodes (3): Perpetuum, AccessRoles.cs, AccessRoles.cs

### Community 2598 - "Entity (Community 2598)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, if(), TechTreePointsHandler()

### Community 2588 - "Entity (Community 2588)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, CopyToPointer(), Perpetuum

### Community 2590 - "Entity (Community 2590)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, foreach(), if()

### Community 2603 - "Entity (Community 2603)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2591 - "Entity (Community 2591)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, BlockingFlags.cs, BlockingFlags.cs

### Community 2602 - "Entity (Community 2602)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, ConnectColumns(), TeleportConnectColumns()

### Community 2594 - "Entity (Community 2594)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2599 - "Entity (Community 2599)"
Cohesion: 1.00
Nodes (3): RelayState.cs, Perpetuum.Services.Relay, RelayState.cs

### Community 2593 - "Entity (Community 2593)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, Perpetuum.Services.Channels, ChannelMemberRole.cs

### Community 2605 - "Entity (Community 2605)"
Cohesion: 1.00
Nodes (3): IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs

### Community 2589 - "Entity (Community 2589)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, Perpetuum.Zones.Intrusion, StabilityBonusType.cs

### Community 2592 - "Entity (Community 2592)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, if(), foreach()

### Community 2706 - "Entity (Community 2706)"
Cohesion: 1.00
Nodes (3): PinSlot.cs, PinSlot.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2710 - "Entity (Community 2710)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, using(), if()

### Community 2703 - "Entity (Community 2703)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, UnitDataType.cs, Perpetuum.Units

### Community 2708 - "Entity (Community 2708)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, if(), using()

### Community 2707 - "Entity (Community 2707)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, SapState.cs, SapState.cs

### Community 2702 - "Entity (Community 2702)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2704 - "Entity (Community 2704)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, foreach(), if()

### Community 2709 - "Entity (Community 2709)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, ExtensionGive(), if()

### Community 2705 - "Entity (Community 2705)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2700 - "Entity (Community 2700)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2701 - "Entity (Community 2701)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, if(), OnRemoveClick()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, NpcState.cs, NpcState.cs

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreePointType.cs, TechTreePointType.cs

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Trading, TradeState.cs, TradeState.cs

### Community 2574 - "Entity (Community 2574)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, Perpetuum.Common, GenxyVersion.cs

### Community 2571 - "Entity (Community 2571)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2575 - "Entity (Community 2575)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, Perpetuum.Services.Channels, ChannelCommand.cs

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, Perpetuum.AdminTool.NewItem, NewComponentRow.cs

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, SeasonServiceLocator.cs, Perpetuum.Services.Seasons

### Community 2576 - "Entity (Community 2576)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials, MaterialType.cs, MaterialType.cs

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (3): NewEntityViewModel.cs, Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, PortalSpawner(), if()

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): Perpetuum.PathFinders, PathFinderNodeType.cs, PathFinderNodeType.cs

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, SendMessage(), using()

### Community 2572 - "Entity (Community 2572)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, if(), MiningProbeRangeProperty()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, JoinChannel(), SetMemberRole()

### Community 2577 - "Entity (Community 2577)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, GetAltitudeAsDouble(), AltitudeLayer()

### Community 2569 - "Entity (Community 2569)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2578 - "Entity (Community 2578)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, if(), EnergyNeutralizerModule()

### Community 2583 - "Entity (Community 2583)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, MiningAmountModifierProperty(), AddEffectModifier()

### Community 2528 - "Entity (Community 2528)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, if(), EnergyVampireModule()

### Community 2532 - "Entity (Community 2532)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, if(), StaticExpiringFlock()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, RoamingFlock(), if()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, IntrusionEvents.cs, IntrusionEvents.cs

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, ApplyMode.cs, Perpetuum.AdminTool.Settings

### Community 2519 - "Entity (Community 2519)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, ServerMessageRecipient.cs, Perpetuum.Services.Relay

### Community 2524 - "Entity (Community 2524)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2521 - "Entity (Community 2521)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, RemoteChannel(), if()

### Community 2525 - "Entity (Community 2525)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, if(), FalloffProperty()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, CoreAcceptHandler.cs, Perpetuum.Zones.PBS

### Community 2520 - "Entity (Community 2520)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, OneLocationTest(), if()

### Community 2530 - "Entity (Community 2530)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 2533 - "Entity (Community 2533)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices, EventType.cs, EventType.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS

### Community 2645 - "Entity (Community 2645)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, if(), CheckRoamingConditions()

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainCondition.cs, TerrainCondition.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, Perpetuum.Zones, ZoneEnterType.cs

### Community 2640 - "Entity (Community 2640)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, if(), OnPropertyChanged()

### Community 2647 - "Entity (Community 2647)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, if(), PerpetuumException()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainControlFlags.cs, TerrainControlFlags.cs

### Community 2646 - "Entity (Community 2646)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2644 - "Entity (Community 2644)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host.Requests, RequestHandlerFactory.cs, RequestHandlerFactory.cs

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, Perpetuum.Services.ProductionEngine, ProductionEnums.cs

### Community 2639 - "Entity (Community 2639)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, BasicPanelMode.cs, Perpetuum.AdminTool.NewItem

### Community 2648 - "Entity (Community 2648)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, if(), TeleportGetChannelList()

### Community 2643 - "Entity (Community 2643)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2638 - "Entity (Community 2638)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, PBSProductionFacilityNodeHelper(), if()

### Community 2635 - "Entity (Community 2635)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSLogType.cs, PBSLogType.cs

### Community 2637 - "Entity (Community 2637)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2649 - "Entity (Community 2649)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, if(), SetStanding()

### Community 2630 - "Entity (Community 2630)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, GetFacilityType(), PBSResearchKitForgeEnablerNode

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs, ThreatType.cs

### Community 2641 - "Entity (Community 2641)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2628 - "Entity (Community 2628)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2460 - "Entity (Community 2460)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, Perpetuum.Services.Mail, PreMadeMailNames.cs

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2461 - "Entity (Community 2461)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, MarketCancelItem(), if()

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, ExtensionBuyForPoints(), if()

### Community 2464 - "Entity (Community 2464)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, if(), Get()

### Community 2466 - "Entity (Community 2466)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2469 - "Entity (Community 2469)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, if(), PropertyModifierCollection()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, Perpetuum.Groups.Corporations, CorporationDocumentType.cs

### Community 2468 - "Entity (Community 2468)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, AggressorAI(), if()

### Community 2458 - "Entity (Community 2458)"
Cohesion: 1.00
Nodes (3): BeamType.cs, BeamType.cs, Perpetuum.ExportedTypes

### Community 2470 - "Entity (Community 2470)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, BuildFileName(), if()

### Community 2471 - "Entity (Community 2471)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AggregateFormula.cs, AggregateFormula.cs

### Community 2720 - "Entity (Community 2720)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2723 - "Entity (Community 2723)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2712 - "Entity (Community 2712)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2717 - "Entity (Community 2717)"
Cohesion: 1.00
Nodes (2): StreamExtensions.cs, if()

### Community 2711 - "Entity (Community 2711)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2714 - "Entity (Community 2714)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2719 - "Entity (Community 2719)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2716 - "Entity (Community 2716)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2722 - "Entity (Community 2722)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2725 - "Entity (Community 2725)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2715 - "Entity (Community 2715)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2726 - "Entity (Community 2726)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2727 - "Entity (Community 2727)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2718 - "Entity (Community 2718)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2721 - "File (Community 2721)"
Cohesion: 1.00
Nodes (2): LogType.cs, Perpetuum.Log

### Community 2724 - "Entity (Community 2724)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2713 - "Entity (Community 2713)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

