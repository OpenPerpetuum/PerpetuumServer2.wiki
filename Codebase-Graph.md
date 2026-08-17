# Graph Report - src  (2026-08-17)

## Summary
- 20802 nodes · 35121 edges · 2742 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `LootItemRepository` - 3 edges
2. `PackItems` - 3 edges
3. `SeasonRepository` - 3 edges
4. `IWeatherService` - 3 edges
5. `UnstackAmount` - 3 edges
6. `ILootItemRepository` - 3 edges
7. `SetItemName` - 3 edges
8. `RelocateItems` - 3 edges
9. `ListContainer` - 3 edges
10. `Perpetuum.AdminTool.Views` - 2 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, MovePlayer(), ListRifts(), ZoneAddBlockingToLockedTiles(), UnSecure(), UnlockAllEP(), Unknown(), TestMissions() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, OnRemovedFromZone(), OnPropertyChanging(), OnPropertyChanged(), OnUpdated(), OnUpdate(), RemoveFromZone() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, AddParticipant(), AddToSelectedLocations(), AddToSelectedItems(), AddToSelectedTargets(), AddToSelectedPlantMinerals(), CollectCompletedTargets(), CalculateEp() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, ReloadContainerOnZone(), ReferenceEquals(), Perpetuum.Accounting.Characters, CheckNickAndThrowIfFailed(), CheckNextAvailableUndockTimeAndThrowIfFailed(), CompareTo(), CleanGameRelatedData() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, ReloadContainer(), Player(), Perpetuum.Players, OnUpdateToDb(), OnUpdate(), return(), RemoveSelfTeleportEnablerEffect() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, CheckMineralAsPrimaryDefinition(), CheckPrimaryQuantityAndThrow(), DrillMineralRandomTarget(), DealWithCPRGGenerators(), foreach(), FindArtifactRandomTarget() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, GetMaximumRegisteredProbesAmount(), GetLogger(), GetMembersByRole(), GetMember(), GetMemberRole(), GetMembersWithAnyRoles() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, Build(), AddLoots(), using(), Update(), AddLoot() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, GetArtifactType(), foreach(), FindArtifactZoneTarget(), GetRange(), GetCurrentProgress(), GetPosition() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, DateTime(), Area(), ParseArea(), GenxyReader(), if(), ParseHexNumber() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, AccountTransactionLogEvent(), AccountManager(), AddExtensionPointWithBoosting(), AddExtensionPointsSpent(), FreeLockedEp(), foreach() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, HandleGetMyRobotInfo(), HandleGetLootList(), HandleGetModuleInfo(), Factory(), EnqueueLayerUpdates(), HandleControlCommand(), foreach() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, LockUnitRandomTarget(), LockUnitMissionTarget(), KillRandomTarget(), PopNpcMissionTarget(), MassproduceRandomTarget(), Perpetuum.Services.MissionEngine.MissionTargets (+37 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, LookUpSecondaryDefinitionOrSelectItem(), LookupPrimaryDefinitionOrSetFromPools(), AcceptVisitor(), CheckPrimaryQuantityAndThrow(), CheckIfLinksAreScaled(), CheckMineralAsPrimaryDefinition(), CreateTargetInProgress() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, GetAdditiveComponentForPoints(), foreach(), GetAdditiveComponent(), GetPointExtensionBonus(), GetFacilityPoint(), GetMaterialExtensionBonus() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.05
Nodes (44): Outpost.cs, GetMessageChangeLog(), GetIntrusionStabilityPublicLog(), GetIntrusionStabilityLog(), GetIntrusionSiteInfo(), GetIntrusionProductionLog(), GetIntrusionEffectLog(), GetInfoDictionary() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, Update(), using(), return(), RecordToRoleHistoryEntry(), RemoveInvite(), Perpetuum.Groups.Corporations (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, CheckWallPlantingAndThrow(), CreatePBSDockingBase(), CollectFacilityNodeLevelFromInComingConnections(), GetCapsuleDefinitionByPBSObject(), DeletePBSDockingBase(), DropLootToZoneFromBase(), GetLootFromCapsule() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, PrototypeQuery(), ProcessProductions(), RefineQuery(), QueryCPRGForge(), Refine(), FacilityOnOff(), EnqueueNextRoundProduction() (+36 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, WriteSuccessInfo(), SendTargetStatusToGangAsync(), SetSuccessInfo(), SendTargetStatusToGangOnCommitted(), AddToInsertList(), AdvanceTarget_KillDefinition_IncreaseOnly(), AdvanceTarget_KillDefinition() (+35 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, OnOrphanedStateChanged(), OnSave(), OnUnitDamageTaken(), GetReinforceDetails(), foreach(), GetReinforceCounterMax() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, CacheMissionData(), CreateSlimMissionInfo(), CreateLocationsDictionary(), CreateLocationInfo(), GetRequiredMissions(), GetPossibleMineralDefinitions(), GetRequiredExtensions() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_RND_spawn_item(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_find_artifact(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget_RND_kill_definition(), Visit_MissionTarget_RND_drill_mineral() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, PerpetuumException(), Perpetuum.Services.MarketEngine, MarketTaxChangeLogger(), IsVisible(), AddOtherStuffToGammaMarket(), AddCategoryToMarket(), AddDevItemsToMarket() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, foreach(), DoExplosion(), AcceptVisitor(), DoCleanUpWork(), GetNetworkNodeRange(), GetDebugInfo() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, ForceIdleState(), Exit(), Finish(), ActiveModule, if(), HandleException() (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.05
Nodes (37): Position.cs, ToVector3(), TotalDistance3D(), ToVector2(), IsEqual2D(), GetWorldPosition(), GetTwentyFourNeighbours(), GetPositionTowards2D() (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): Robot.cs, FullCoreRecharge(), FindModuleByCategoryFlag(), FullArmorRepair(), EmptyRobot(), OnLockError(), OnDamageTaken(), OnEnterZone() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, WriteParticipant(), TrySnapToPeviousMissionStructureTarget(), SumRewardsFromTargets(), WriteFailure(), AddParticipantsToInfo(), WriteSuccessLogToSqlAllTargets(), SubtractFetchItemsFromComponents() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, SessionEventHandler(), SessionConnection(), Session(), SendMessage(), OnDataReceived(), OnCharacterSelected() (+26 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, Read(), Perpetuum.Tests.Fakes.Data, IndexOutOfRangeException(), IsDBNull(), NextResult(), GetChars() (+25 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, GetInConnectionsMax(), if(), GetOutConnectionsMax(), GetConnections(), GetConnectionByObject(), foreach() (+25 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, AnnounceDailyPool(), catch(), AnnounceLeaderboard(), DeliverObjectiveReward(), DeliverLeaderboardReward(), DailyPool() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, switch(), ZoneDrawStatMap(), CreateMineralsToNormalizedBitmap(), CreateNewFlagsMap(), CreateMissionTargetsMap(), DrawLayers(), CreateWallPlaces() (+24 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, FilterWork(), CreateTargetInProgress(), Filter(), DeleteByStrucureEid(), UpdatePositionById(), ToString(), ToDictionary() (+24 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, UseItem(), StrongholdExitRift(), TryActivate(), RiftNpcGroupInfo, RiftActivator, Rift() (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, OnEffectChanged(), LookingForHarvestingTargets(), OnDamageTaken(), LookingForMiningTargets(), GetSupportCandidates(), GetActiveHostiles(), GetLockByPosition() (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, GetTimeMultiplier(), GetOrCreateCalibrationProgram(), GetTimeEfficiencyPercentage(), GetLinesByCharacter(), ExtractCalibrationProgram(), Factory(), GetCalibrationTemplateDefinition() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, GetPublicCorporationHangarStorage(), if(), IsDockingAllowed(), TryJoinChannel(), ToDictionary(), LeaveChannel() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): Mill.cs, OnRemoveFromGame(), OnDeleteFromDb(), Perpetuum.Services.ProductionEngine.Facilities, DecalibrateLine(), CancelProduction(), CreateWithRandomEID(), catch() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, GetTiers(), GetSetMemberDefinitions(), GetPackageItems(), GetParticipantRankings(), GetActivityRates(), EXISTS(), foreach() (+23 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, ReadUtf8String(), ReadToEnd(), ReadUShort(), Skip(), ReadPosition(), ReadInt(), ReadLong() (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): Outpost.cs, DeploySAP(), CheckIntrusionStartTimeAsync(), CleanUpIntrusionProductionStack(), DegradeIntrusionProductionStack(), InformAllPlayers(), foreach(), if() (+22 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, SendMessageToProductionEngineOnConnection(), ToDictionary(), SetProductionFacilityNodeHelper(), PostCoreSubtract(), Perpetuum.Zones.PBS.ProductionNodes, PBSProductionFacilityNode() (+21 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, SetConnected(), ToString(), ReturnReservedItems(), RemoveStorage(), RealMaxSlotsPerCharacter(), LoadParentEntity(), LoadIsOnTrainingZone() (+21 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, ResearchMissionTarget(), ScanMineralMissionTarget(), ScanContainerMissionTarget(), KillDefinitionMissionTarget(), LockUnitMissionTarget(), HarvestPlantMissionTarget() (+20 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, OnOwnerPropertyChanged(), Perpetuum.Zones.Locking, ProcessNewLocks(), GetLockByUnit(), GetLockByEid(), GetLockByPositionString() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, values(), UpdateQuantity(), Get(), GetAllByDefinition(), GetAll(), IMarketOrderRepository (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, ManualDeliverTransportAssignment(), GetTransportStorageEid(), Perpetuum.Services.MissionEngine.TransportAssignments, GetAdvertisedTransportAssignments(), DeliverTransportAssignmentAsync(), DockingBaseKilled(), Get() (+20 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, RemoveMember(), Perpetuum.Groups.Corporations, PayOut(), OnMemberRemoved(), GetVote(), GetInfoDictionaryForMember(), GetOrThrow() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, lock(), GetTargetInProgress_and_missionInProgressByTargetType(), if(), GetTargetInProgress_and_missionInProgress(), ProcessTargetAdvancementLocked(), ProcessOneAdvancedTarget() (+19 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, IPBSAcceptsCore, if(), ICoreAcceptHandler, GetReinforceDetails(), IPBSFeedable, IPBSCorePump (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, using(), SendStartLogoutPacket(), Update(), UpdateLogout(), SendCancelLogoutPacket(), PerpetuumException(), SendBeam() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, Perpetuum.Zones.ProximityProbes, OnInsertToDb(), OnUpdate(), OnUpdateToDb(), ICharactersRegistered, GetThis(), HasAccess() (+19 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): Zone.cs, OnGangMemberRemoved(), OnGangCreate(), OnGangMemberJoined(), OnGangDisbanded(), profiler(), RemoveUnit(), ProcessUpdatedUnits() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, GetEntryOwner(), GetBulletin(), GetBulletinList(), GetBulletinEntries(), if(), IBulletinHandler (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.08
Nodes (26): Container.cs, SetLogging(), SelectDamagedItems(), SetItemName(), RemoveItemFromTree(), RemoveItemByDefinition(), RemoveChild(), RebuildTree() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, UnBan(), while(), DeleteChannel(), CreateChannel(), Announcement(), Talk(), SetTopic() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, CreateWithRandomEID(), CalculatePrototypePrice(), CalculatePrototypeTimeSeconds(), CancelProduction(), RemoveStorage(), PerpetuumException() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, GenxyConverter(), CreateDoubleConverter(), Deserialize(), ConvertDecimalArray(), ConvertDateTime(), ConvertDecimal(), ConvertPosition() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): Character.cs, SetExtension(), PerpetuumException(), RemoveAccountIdFromCache(), LogTransaction(), GetSocial(), GetWallet(), if() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, GetRegistered(), GetMyDocumentsToDictionary(), GetMyCorporationDocuments(), AddViewer(), OnDocumentTransfer(), RegisterCharacterToDocument() (+18 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): SAP.cs, SAP(), Perpetuum.Zones.Intrusion, RemoveFromZone(), RemovePlayerInfo(), GetCorporationScores(), AppendPlayerTopScoresToPacket(), BuildSAPInfoPacket() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, ScaleNpcAmount(), ScaleMineralAmount(), ProcessMyQuantity(), PerpetuumException(), SetDefinitionAsMineralFromPool(), ScaleQuantityWithMissionLevel(), ScalePrimaryQuantityByType() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, WriteLog(), TryWithdrawCredit(), ToString(), GetResultingAmount(), GetCorporationPaidProductionsByCharacter(), GetCorporationPaidProductionsByFacililtyAndCharacter(), GetReservedItems() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, HandleBossOutpostDeath(), GetHashCode(), HandleBossOutpostAggro(), GetNextSpawnTime(), Perpetuum.Zones.NpcSystem, OnSafeDespawn() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, OnCurrentStepChanged(), Next(), Finish(), _onComplete(), RemoveLeaderboardRow(), Perpetuum.AdminTool.ViewModels, OnStartTimeTextChanged() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): Entity.cs, GetFullTree(), ClearChildren(), AddManyChild(), EnlistTransaction(), Perpetuum.EntityFramework, OnLoadFromDb(), OnInsertToDb() (+17 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, UpdatePrimaryTarget(), Update(), ToRetreatIndustrialDroneAI(), UpdateIndustrialTarget(), SetPrimaryUpdateDelay(), RunModules() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, if(), AcceptVisitor(), DoExplosion(), GetDebugInfo(), OnConnectionDeleted(), OnEnterZone() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, Update(), Stop(), switch(), Start(), FullMapScan(), GetInfoDictionary() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, SeasonDetailViewModel(), SaveGeneral(), Deactivate(), AddObjective(), CanExport(), AddTier(), OnObjectivePropertyChanged() (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, StartMission(), TryCreateMission(), Update(), FindMissionInProgressByMissionGuid(), CollectRunningGangMissions(), DecreaseBonus(), Factory() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, ThrowIfZero_int_passes_on_non_zero(), ThrowIfZero_double_rejects_values_within_epsilon_of_zero(), ThrowIfZero_long_throws_on_zero(), ThrowIfZero_int_throws_on_zero(), if(), GuardTests (+16 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, CleanUpOneSpot(), ArgumentOutOfRangeException(), CheckConditionsAroundPosition(), AccuracyInfo, IsKeepDistance(), if() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, MissionNew(), MissionAdvanceGroupOrder(), IsMissionTargetLoadedForPositionAndDefinition(), InitMissions(), SubmitItemToKiosk(), Perpetuum.Services.MissionEngine, ResetMissionHandler() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, GetAllChannels(), Announcement(), CreateChannel(), DeleteChannel(), GetPublicChannels(), GetChannelNameByDiscordId() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, SpawnState(), RunTask(), SetSpawnDelay(), SpawnFlocks(), OnSpawned(), NullRoamingState() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, ChangeModuleOrThrow(), AddChild(), CanChangeModule(), CanEquipModule(), GetOrThrow(), GetPropertyModifier(), EquipModuleOrThrow() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, VisitLock(), switch(), using(), UpdateProperty(), AddProperty(), AcceptVisitor() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, Enter(), BuildCombatModuleActivators(), GetPrimaryOrMostHatedHostile(), FindNewAttackPositionAsync(), GetPrimaryHostile(), foreach(), SetPrimaryDwellTime() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, VoteEntry, VoteHandler, CreateVoteDescriptionFromRecord(), CastVote(), cast(), GetVoteEntries() (+15 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, UpdateRelatedProperties(), Unequip(), Update(), UpdateAllProperties(), OnError(), LOSCheckAndCreateBeam(), LockChangedHandler() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, OnUpdateToDb(), OnOnlineStatusChanged(), OnWarmUpCycle(), OnUpdate(), OnEnterZone(), GetDebugInfo(), GetTargetUnits() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, AddLogEntry(), catch(), AcceptVisitor(), AddItem(), CorporateHangar, CollectHangarRentAsync(), CollectHangarRent() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, Update(), for(), DecreaseValue(), Equals(), MineralNode(), HasValue() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, SendEmptyCorporationInsuranceList(), RemoveAll(), Perpetuum.Services.Insurance, select(), GetInsurance(), GetInsuranceEndDates(), GetCorporationInsurances() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, HandleInsertAveragePrice(), HandleGetWorldAveragePriceByTrades(), GetWorldAveragePriceByTrades(), HandleGetAveragePriceByMarket(), GetTrainingMarketEid(), Perpetuum.Services.MarketEngine (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, RemoveFacilityFromCache(), PerpetuumException(), ProductionProcessor(), ProcessProductionsAsync(), CheckProductions(), AddToRunningProductions(), catch() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): Player.cs, SendError(), ResurrectAndLoseCargo(), RemoveInvulnerableEffect(), SaveCombatLog(), Reload(), foreach(), OnCombatEvent() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, ReturnReservedItems(), StartResearch(), ResearchQuery(), GetAdditiveComponentForTimeWithLevelDifference(), GetAdditiveComponent(), GetAdditiveComponentForTime(), EndProduction() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, AddUpdateInfo(), CreateUpdatePacket(), AreaUpdateInfo(), OnLayerUpdated(), OnAreaUpdated(), Notify() (+14 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): Item.cs, BuildPropertiesDictionary(), AcceptVisitor(), AddProperty(), while(), UpdateRelatedProperties(), UnstackAll(), StackToOrThrow() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, SeasonRepository(), EconomyMoneySupplyRepository(), CommitAsync(), EconomyInsuranceRepository(), EconomyMarketHealthRepository(), PackageRepository(), OnCurrentModeChanged() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, var(), while(), return(), Perpetuum.AdminTool.Export, ExportAsync(), CollectSetMemberDefsAsync() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, updater(), while(), GetAvailableMineralTypes(), CountPlantsInArea(), ForEachAll(), DamageToPlant(), ForEachAreaInclusive() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, ActiveCoreUserNodeState(), IEnergyStateFactory, GetCycleTimeMs(), ICoreUseHandler, IEnergyState, WarmUpRawCoreState(), WarmUpCoreUserNodeState() (+13 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, GetRewardMultiplierByLevel(), CalculateReward(), Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_harvest_plant() (+13 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.19
Nodes (21): NewRobotDialog.xaml.cs, NewRobotDialog.xaml.cs, PickPrototypeCategory_Click(), PickPrototypeAttribute_Click(), PickAttributeChassis_Click(), NewRobotDialog(), InitializeComponent(), Perpetuum.AdminTool.Views (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, AddToDictionary(), ModifyConstructionLevel(), IsNodeOrphaned(), lock(), IsConstructionUp(), DropLootToZoneFromBase(), DropLootToZone() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, CheckBonusExpire(), catch(), CacheRunningMissions(), AdministrateNewMission(), AddNewMissionInProgress(), SetMissionBonus(), RemoveCollector() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, GetPeriodicMissions(), GetAmountPerCycleByMineralDefinition(), GetMissionById(), foreach(), for(), InitMissionConstants(), if() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, Perpetuum.Accounting, InsertPenaltyPoint(), LogTransaction(), PackageGenerateAll(), GetActiveCharactersCount(), GetEPData() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, GetTransmitRadius(), GetTransferEfficiency(), IsPlaceableOutsideOfDockingbaseRange(), IsCoreFull(), GetCoreTransferred(), GetCycleTimeMs(), GetCoreConsumption() (+13 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, PerpetuumException(), PayCollateralToPrincipal(), PayOutReward(), Perpetuum.Services.MissionEngine.TransportAssignments, ToString(), UpdateToDb(), ToPrivateDictionary() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.10
Nodes (20): Channel.cs, IsOnline(), CreateNotificationMessage(), Equals(), foreach(), SendMessageToAll(), SendJoinedToMember(), SendAddMemberToAll() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, Perpetuum.Robots, IsInLockingRange(), IsLocked(), InitLockHander(), SetPrimaryLock(), UnsubscribeLockEvents() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, Init(), InsertDynamicArtifacts(), GetStandingData(), GenerateMissionAtLocationReport(), UpdateMissionStructure(), RenumberDisplayOrders(), using() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, FillModuleActivators(), Enter(), Update(), ToEscortCombatDroneAI(), ToGuardCombatDroneAI(), ToRetreatCombatDroneAI(), WriteLog() (+12 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, GetDebugInfo(), CreateWarmUpEnergyState(), DoExplosion(), GetCoreMinimumFromModules(), TakeOver(), ToDictionary(), TryCollectCoreConsumption() (+12 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, GetContainer(), CheckPvpState(), EquipChange(), DoChange(), BuildMessage(), CheckFieldTerminalRange() (+11 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, OnUpdate(), OnDead(), OnEnterZone(), OnOnlineStatusChanged(), OnConnectionDeleted(), IsGoodHighwayTarget(), GetOutgoingLiveSegments() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, Perpetuum.Groups.Gangs, GetOnlineMembers(), IsMember(), HasRole(), if(), CanSetRole() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, Perpetuum.Zones.RemoteControl, GetRemoteChannelByUnit(), HasFreeBandwidthFor(), if(), OnRemoteChannelDeactivated(), while() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, SteamEncryptedAppTicket_GetUserVariableData(), SteamEncryptedAppTicket_GetTicketAppID(), SteamEncryptedAppTicket_GetTicketIssueTime(), SteamEncryptedAppTicket_GetTicketSteamID(), SteamEncryptedAppTicket_BUserIsVacBanned(), SteamEncryptedAppTicket_BDecryptTicket() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, CorrectOnly(), Clone(), CheckKillDistance(), Commit(), Perpetuum.Zones.Terrains, GrowPlantOnTile(), GetPlantTypeCountFromRange() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, DeletePortMapAsync(), catch(), CreatePortMapAsync(), UpnpNatDevice(), while(), UnregisterMapping() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, WritePBSLog(), using(), WaitForLootGenerator(), while(), PushPlayersFromPosition(), InsertPBSLog(), if() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, catch(), AddProperty(), CalculateEp(), AcceptVisitor(), Perpetuum.Modules, if() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, CreatePlasmaBuyOrdersOnExistingGammaBases(), CashInMarketFee(), CheckBuyOrderCounts(), CheckSellOrderCounts(), if(), GetMarketOrdersCount() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.11
Nodes (19): Mission.cs, CheckRequiredStandingsToOtherAlliances(), CheckConsistency(), AcceptVisitor(), CheckPeriodicMissions(), MatchStandingToLevel(), GetTypeRelatedExtensionBonus(), GetPossibleSuccessorMissionIds() (+11 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, CorporationMessageSender(), SendToAccount(), ProcessMessageQueue(), SendByCorporationRole(), Perpetuum, MessageInfo (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, Repair(), PackMany(), Initialize(), Pack(), Perpetuum.Items, UnpackMany() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, if(), HasAccess(), FieldContainer(), CanRemoveIfEmpty(), foreach() (+11 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, Init(), if(), GetRandom(), GetId(), IInterzoneGroup, AddConfigs() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, GetAttachedDisplayOrderForContainer(), DropLootFromSecondaryDefinition(), CanHandleMissionEvent(), AttachToNpc(), AddToDictionary(), Log(), OnTargetComplete() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithSapEntityID(), WithOverrideRelations(), WithSapDefinition(), WithPoints(), StabilityAffectingEvent, StabilityAffectBuilder() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.11
Nodes (18): Npc.cs, Tag(), Perpetuum.Zones.NpcSystem, return(), ShouldFlee(), GetTagger(), foreach(), GetDebugInfo() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, BuildChatAnnouncement(), for(), BuildTopicFromState(), Abbreviate(), HandleMessage(), GetOutpostName() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, Send(), FromRequest(), Factory(), Perpetuum, BuildData(), Build(), WithException() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, Update(), HasEffectOrPending(), if(), IUnitDespawnHelper, Perpetuum.Units, DespawnStrategy() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, transaction(), UpdatePlayerState(), using(), OnPlayerEnterZone(), IStrongholdPlayerStateManager, OnPlayerAddToZone() (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, BuildPartItems(), InitializeAsync(), Cancel(), BuildSummary(), CanSave(), SaveAsync(), OnCloneLegChanged() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, SplitIntoChunks(), Ratio(), RotateLeft(), RotateRight(), CosineInterpolate(), Min(), Normalize() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Update(), Get(), DeleteAll(), Delete(), Add() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, Exit(), Enter(), BaseAI(), Perpetuum.Zones.NpcSystem.AI, GetPrimaryTerrainLock(), foreach() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, MissionBonus(), Perpetuum.Services.MissionEngine.MissionBonusObjects, return(), Init(), GetBonusTimeSeconds(), FromRecrod() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, AddTechTreeAsync(), AddTechTreeNodePricesAsync(), foreach(), ExportAsync(), AddAggregateValuesAsync(), Perpetuum.AdminTool.Export (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, IsWallInLastFewStates(), HealPlant(), if(), IsHealthOnMaximum(), IsPlantOnMaximumState(), SetGroundType() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, CreateDirectory(), AppendAllLines(), AppendAllText(), if(), FileSystem(), Exists() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, for(), AcceptVisitor(), CreateNode(), IsNPCSpawningOre(), GetNodesWithinRange(), GetNode(), HasMineral() (+10 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, Get(), Delete(), DeleteAll(), CreateLootItemFromRecord(), LootItemRepository (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, Update(), LoadTree(), Load(), LoadByOwner(), LoadRawTree(), GetChildByDefinition() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, ScoreCandidate(), IsValidSupportPosition(), Perpetuum.Zones.NpcSystem.AI, RunModules(), FindNewSupportPositionAsync(), FindSupportPosition(), HasLineOfSight() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, MatchesFilter(), ExportEntityAsync(), foreach(), EntitiesViewModel(), OnSelectedCategoryNodeChanged(), OnSelectedRowChanged(), OpenNewRobotDialogAsync() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, CalculateReward(), CollectStandingChanges(), foreach(), if(), Perpetuum.Services.MissionEngine.Missions, MissionRewardItemSelector() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, ConsumeAmmo(), AcceptVisitor(), AddProperty(), CloseAllChannels(), RemoteControllerModule(), Perpetuum.Modules (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, HandleRequest(), HandlePaint(), HandleLottery(), HandleEPBoost(), Perpetuum.RequestHandlers, using() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, PublicAPIAttribute(), Perpetuum, StringFormatMethodAttribute(), UsedImplicitlyAttribute(), ContractAnnotationAttribute(), AspMvcControllerAttribute() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, for(), ITerraformingOperation, GetSlopeFromBuffer(), CheckOneTileForSlope(), CalculateSlopeByAltitude(), CalculateBufferOffset(), VisitLevelTerraformingOperation() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (17): Container.cs, using(), Save(), CreateAndAddItem(), AddLogEntry(), AddItem(), catch(), ReloadItems() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, RepairItems(), return(), Repair, catch(), GetRepairPrice(), GetFacilityInfo() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, SearchForAvailableComponents(), CheckReprocessCondition(), FindResearchKitDefinitionByLevel(), DeleteAllComponentsFromSql(), DeleteComponentFromSql(), ReserveComponents_noSQL(), ProcessComponentRequirement() (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, WarmUpCycleWork(), ToActiveState(), PostCoreSubtract(), ToWarmUpState(), Enter(), CoreUseHandler(), ActiveCycleWork() (+9 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, while(), ToString(), OnPathFinderDebug(), if(), HasPath(), Node() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.12
Nodes (17): Market.cs, using(), SeasonActivityEvent(), RecordWeeklyRawMatPurchase(), Market(), PayOutToSeller(), MarketTaxHelper(), AddCentralBank() (+9 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, WriteLog(), Perpetuum.Zones.PBS.EffectNodes, Update(), GetTargetUnits(), Exit(), CollectCoreConsumption() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, GetIntrusionLootInfos(), CreateNpcLootInfoFromRecord(), GetFlockLootInfos(), foreach(), IntrusionLootInfo(), if() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, VolumeWrapperContainer, SetItemName(), ToDictionary(), SetRandomName(), ClearAssignmentId(), AddItem(), AcceptVisitor() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, OnAction(), DrillMineralEventInfo(), Extract(), GenerateHeat(), using(), switch(), Perpetuum.Modules (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, IsAffectsAverage(), GetMarket(), GetValidModifyInfo(), if(), ToString(), GetBaseEid() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, Open.Nat.Utils, LogError(), LogInfo(), LogWarn(), WhenAll(), string(), return() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, Perpetuum.Zones.RemoteControl, UpdateUnitVisibility(), SentryTurret(), UpdateVisibility(), OnUpdate(), Kill() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, Create(), AsDamaged(), AsRepackaged(), Build(), LootItem() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, WriteAllBytes(), WriteAllLines(), AppendAllLines(), ReadAllLines(), MoveFile(), Perpetuum.IO (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, ResetDynamicDespawnTimer(), if(), foreach(), ExpiringPresence(), DynamicPresenceExtended(), OnUpdate() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_drill_mineral(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionStructureTarget(), Visit_MissionTarget_RND_fetch_item(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_scan_mineral() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.12
Nodes (16): Flock.cs, Update(), ToDictionary(), switch(), ToString(), SpawnAllMembers(), Perpetuum.Zones.NpcSystem.Flocks, OnMemberDead() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, FindSpawnPosition(), ComputeFieldPercentConsumed(), CleanupAllAttackers(), ExpireWave(), if(), GetHomePos() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, GetTerminalSpotsFromZone(), FromRecord(), GetStaticObjectsFromZone(), GetMissionSpotsFromUnitsOnZone(), GetAmountByType(), CreateFromSpot(), CountSelectableSpots() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, RemoveExpiredOrphansFromZone(), SessionlessPlayerTimeout(), RemoveFromZone(), Update(), GetHashCode(), DoUpdate() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, DrawPassableInGreen(), CreateTeleportDecorMaps(), DrawNpcPresencesOnGraphic(), DrawNpcFlocksOnGraphic(), RegisterCreator(), GenerateNewFlagsMap(), DrawStringTopLeft() (+8 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, IsHostileFor(), IndustrialDrone(), IsHostile(), if(), EjectCargo(), catch() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, NextLong(), NextFloat(), NextInt(), NextDouble(), if(), FastRandom() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, UpdateOwnerToSql(), SetBody(), Rent(), SetRegistration(), Perpetuum.Groups.Corporations, OnCreate(), IsRegistered() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, while(), Perpetuum.Modules, OnGathererMaterial(), using(), if(), foreach() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, MakeRelic(), GetNextRelicType(), foreach(), if(), FindRelicPosition(), DoGetRelicListDictionary() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, SendRunningMissionList(), SendRunningMissionListAsync(), Start(), ServerAddsParticipant(), FindMissionInProgress(), catch() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, CleanPlantOnTile(), Check(), if(), for(), GrowPlants(), ForEachInCube(), SetPlantInfo() (+8 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildInsert(), BuildDeactivate(), BuildDeleteObjective(), BuildDeleteTier(), BuildUpsertActivityRate(), Perpetuum.AdminTool.Seasons, BuildUpdateTier() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, if(), EntityRepository(), foreach(), while(), Perpetuum.AdminTool.Entities, GetFirstLevelChildren_() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, ApplyEffect(), CheckDeploymentAndThrow(), FieldStealthEffectGenerator(), ApplyFieldEffect(), SetDespawnTime(), OnEnterZone() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels, RemoveRow(), ReloadAsync(), CanExport(), OnIsLoadingChanged(), ExportTemplateAsync() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, GetCostFromSparkTeleports(), GetCommon(), GetAllSparkTeleports(), GetCostFromDescriptions(), Perpetuum.Services.Sparks.Teleports, SparkTeleportHelper() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, Update(), while(), Stop(), return(), ProductionManager(), RefreshPBSFacility() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, if(), GetAll(), AddDefaultUnit(), AddUnit(), AddUserUnit(), RemoveUserUnit() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, LoadTerminalPositions(), if(), Init(), InsertChunk(), FlushLogInfos(), FlushInsertList() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, OnFlockAdded(), foreach(), LoadFlocks(), if(), RandomPresence(), OnUpdate() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, TryDoOperationAndCheckAffectedBySlope(), HandleRequest(), HandleRequest_real(), lock(), Perpetuum.RequestHandlers.Zone, AreaTestProgramCodeSourceMethod(), while() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, AcceptVisitor(), OnAction(), if(), OnError(), ConsumeAmmo(), switch() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadParticipantCountAsync(), LoadObjectivesAsync(), LoadObjectiveCompletionAsync(), LoadTierDistributionAsync(), LoadAllSeasonsAsync(), LoadLeaderboardRewardsAsync(), LoadEquipmentSetsAsync() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, LoadDefinitionConfigs(), LoadAll(), Init(), GetEnablerAndRequiredExtensions(), GetByEid(), TryGet() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, GetStateMessage(), GetNpcName(), IsUpdatable(), HandleMessage(), switch(), Strip(), UpdateState() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, SapAttackerSpawner(), if(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, ExpireWave(), CheckReinforcements(), CleanupAllAttackers() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, if(), Perpetuum.Zones, Packet(), CreatePacketHeader(), AppendTarget(), AppendInt() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, OnRowPropertyChanged(), FlocksViewModel(), MatchesFilter(), OnFilterTextChanged(), SuggestNextPresenceId(), TryAddNew(), ResolvePresenceName() (+7 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.13
Nodes (15): Gate.cs, GetDebugInfo(), AcceptVisitor(), OnRemovedFromZone(), IsHostileFor(), OnEnterZone(), OnDamageTaken(), IsVisible() (+7 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), ThrowIfZero(), ThrowIfTrue(), return(), Perpetuum, ThrowIfError() (+7 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, GetLines(), if(), IsEmail(), Clamp(), IsAttributeName(), RemoveSpecialCharacters() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteULong(), WriteToken(), WriteString(), Dispose(), WritePosition(), WriteFloatBytes(), WriteLong() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, if(), GetLayerTypes(), HasFlag(), for(), SetMany(), while() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, FindRelicPosition(), catch(), Update(), Stop(), RollNextSpawnTime(), IsValidPos(), MakeRelic() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, GetSpark(), ConvertCharacterWizardSparkIdToSpark(), GetActiveSparkId(), DeactivateSpark(), PerpetuumException(), GetUnlockedSparkData(), Perpetuum.Services.Sparks (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, SetCooldownInterval(), ToDictionary(), SetDespawnTime(), CheckDeploymentAndThrow(), AcceptVisitor(), ApplyTeleportCooldownEffect() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, while(), RobotTemplatesView(), OnValidateClick(), OnReloadClick(), OnStructuredEditClick(), OnSaveClick() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, AbstractRelic, BuildAndAddToZone(), UpdatePlayerVisibility(), Init(), GetPosition(), GetLifeSpan(), GetRelicInfo() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, A_keyword_no_list_could_have_predicted_is_reported(), Perpetuum.Tests.Unit, Every_rejected_keyword_is_reported_in_one_pass(), Keywords_that_still_carry_meaning_are_reported_too(), Keyword_matching_ignores_case(), The_keyword_the_installer_writes_is_reported() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, Subscribe(), Perpetuum.Services.Weather, SetCurrentWeather(), SendWeatherUpdate(), WeatherInfo(), WeatherService() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, UpdateSinkWarning(), RecalculateNowAsync(), OnIsRecalculatingChanged(), QueueSave(), Perpetuum.AdminTool.ViewModels, if() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, Apply(), AddEffect(), GetEffectsByCategory(), ContainsOrPending(), GetEffectByToken(), EffectPropertyUpdateHelper, RemoveEffectsByType() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, Factory(), EnableModifiers(), WithRadius(), WithDurationModifier(), WithCorporationEid(), WithPropertyModifiers(), SetType() (+7 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.14
Nodes (14): Area.cs, ContainsInInnerCircle(), GetHashCode(), FromRectangle(), AddBorder(), ForEachXY(), Point(), IntersectsWith() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonRedeliverLeaderboard(), SeasonAddTier(), SeasonInfo(), SeasonForceEnd(), SeasonDeactivate(), SeasonCreate(), var() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, Perpetuum.Units.FieldTerminals, if(), GetPublicContainer(), OnRemovedFromZone(), GenerateName(), GetFieldTerminalInfo() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, GravelLayer(), if(), GravelRepository(), Insert(), GravelConfiguration() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, Insert(), Update(), IsMember(), if(), Perpetuum.Services.Channels, ChannelMember() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, SetRedeemed(), Perpetuum.Services.Relay, RedeemPackBySelection(), LoadRedeemableItemById(), RedeemableItem(), Activate(), GetNonRedeemedCampaignIds() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, CalculateVolume(), Perpetuum.EntityFramework, TryGet(), ToString(), ToDictionary(), Get() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, MoveToFolderById(), values(), Perpetuum.Zones.Scanning.Results, CreateFromRecord(), InsertOrThrow(), Get() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, DrawDecorEnvironment(), DeleteDecor(), DeleteDecorSql(), DecorObjectsToDictionary(), UpdateDecorSql(), SpreadDecorDelete() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, RelicSpawnInfoRepository(), RelicSpawnInfoReader(), RelicSpawnInfo(), GetRelicInfo(), if(), HasPosition() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, if(), USING(), SeasonRepository, public(), INSERT(), LeaderboardEntryRow(), ObjectiveCompletionRow() (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, GetEffects(), AddEffect(), CanApplyEffect(), if(), foreach(), RemoveEffect() (+6 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, GetTerraformingOperation(), ConsumeAmmo(), CreateBeam(), BlurTerraformingOperation(), if(), OnAction() (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, ApplyCurrentEffect(), ActiveEnergyState(), ActiveWork(), Init(), OnApplyEffect(), EnergyStateFactory(), if() (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, WeaponAmmo, UpdateCleanDamages(), Perpetuum.Modules.Weapons, Initialize(), if(), ModifyOptimalRange() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, if(), GetByCorporation(), DefaultAlliance, GetCharacterMembers(), GetOrThrow(), Perpetuum.Groups.Alliances (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, Update(), SelectScreenFriendly(), Point(), ToHomeAI(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, IsAtScreenTarget() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, Init(), GetMaxLevelForPresence(), if(), IEscalatingFlocksReader, IEscalatingPresenceFlockSelector, GetFlocksForPresenceLevel() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, PathFinderDebugHandler(), FindPathAsync(), OnProcessNode(), OnPathFinderDebug(), GetHashCode(), return() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, KeepOutDist(), IsKeepOutMaterial(), IsValid(), IsInRangeOfBaseOrTeleports(), GenerateNoise(), Generate(), CreateMineralNode() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.14
Nodes (14): Egg.cs, ClearSummoners(), CheckSummoners(), AcceptVisitor(), Validate(), UseItem(), StartProgressBar(), RemoveSummoner() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, Perpetuum.Units.DockingBases, GetStationService(), GetPublicContainer(), GetTrainingDockingBase(), LoadUnit(), GetPublicCorporationHangarStorage(), GetProductionFacilities() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, CreateDelayState(), CreatePortalState(), Perpetuum.Zones.NpcSystem.Presences, SpawnFlock(), OnUpdate(), if() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, CreateStandingInfoFromRecord(), GetStandingLogs(), foreach(), GetAll(), DeleteNeutralStandings(), GetStandingForCharacter() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, ToDictionary(), SetPosition(), GetByNameFromDB(), CreateRelicInfoFromRecord(), GetByIDFromDB(), Perpetuum.Services.Relics (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, OnChassisDefinitionChanged(), CategoryFlagsMask(), ModuleData, for(), ToInt(), OnLegDefinitionChanged(), RobotTemplateEditorViewModel() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, CreateAndAddFlock(), ClearFlocks(), OnPresenceExpired(), LoadFlocks(), OnWaveSpawn(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetListable(), SetDescription(), SetActive(), SetId(), SetLandingSpot(), SetTargetRange(), UseTimeout() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, MatchesFilter(), catch(), RemoveSelected(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), OnSelectedRowChanged() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, WriteStandingLog(), TryGetStanding(), ToDictionary(), ReloadStandingForCharacter(), StandingInfo(), Remove(), Perpetuum.Services.Standing (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, OnAddKeyClick(), InitializeComponent(), foreach(), OnRemoveSelectedClick(), OnLanguagesChanged(), OnDataContextChanged(), OnAddLanguageClick() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, using(), Start(), SteamManager(), switch(), TerrainFactory(), TryInitUpnp(), Perpetuum.Bootstrapper (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, JoinMember(), GangManager(), Finish(), if(), DisbandGang(), RemoveMember() (+6 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, Perpetuum.AdminTool.ViewModels, OnRowPropertyChanged(), OnFilterTextChanged(), OnSelectedRowChanged(), MatchesFilter(), SaveAll(), ResolveEntityName() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, return(), switch(), IsFreelancerCorporation(), Perpetuum.Groups.Corporations, if(), GetDockingBaseEid() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, Timeout_is_propagated_to_the_command(), Execute_on_no_rows_returns_an_empty_list(), A_null_parameter_value_is_sent_as_DBNull(), DbQueryTests(), Db_Query_with_command_text_is_the_same_as_setting_it_afterwards(), The_command_type_is_inferred_from_whether_the_text_contains_a_space() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, RemoveThreshold(), RenameSet(), RemoveMember(), DeleteSet(), AddMember(), AddThreshold(), CreateSet() (+6 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, CalculateValue(), ConsumeAmmo(), AddProperty(), AddEffectModifier(), switch(), if() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, Perpetuum.Network, ReceiveCallback(), OnDisconnected(), OnProcessOutputPacketData(), OnProcessOutputRawData(), StartSending(), switch() (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.15
Nodes (13): Area.cs, Area(), FromRadius(), Distance(), for(), Equals(), Contains(), Intersect() (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.15
Nodes (13): SessionManager.cs, Start(), switch(), using(), Contains(), OnSessionRsaKeyReceived(), IsOnline(), OnSessionDisconnected() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, HostShutDownManager(), CancelShutdown(), CreateShutdownTask(), StopShutDown(), StateToDictionary(), SendToAll() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, OnInsertToDb(), if(), LookUpTargetFromConfig(), CalibrationProgram(), IsBetterThanOther(), CheckTargetForForgeAndThrowIfFailed() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, TrainingExitStrategy(), HardcodedLookUp(), Perpetuum.Zones.Teleporting.Strategies, switch(), if(), CharacterWizardInfo() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, CategoryFlagsExtensions(), IsCategoryExists(), GetCategoryFlagsTree(), IsAny(), IsCategory(), GetCategoryFlagsMask() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, var(), while(), Perpetuum.AdminTool.Economy, LoadMarketDataAsync(), LoadPriceIndexAsync(), LoadBasketAsync() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, DeletePackage(), NewPackage(), LoadAsync(), BuildEnglishNameMap(), LoadSelectedDetailAsync(), OnSelectedPackageChanged(), Perpetuum.AdminTool.ViewModels (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, ToDictionary(), SpawnRequiredComponentsAdmin(), UpdateUsedComponents(), ToString(), SearchForAvailableComponents(), ProcessComponentRequirement(), ScaleComponents() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, SaveAll(), ReloadAsync(), ResolveSpawnName(), PresencesViewModel(), RemoveSelected(), OnSelectedRowChanged(), MatchesFilter() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, Update(), Perpetuum.Zones.Terrains, TerrainUpdateNotifier(), if(), GetVisibleArea(), foreach() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, AddOverheatEffect(), Decrease(), if(), Increase(), Perpetuum.Robots, OverheatHandler() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, Init(), PopRelic(), Perpetuum.Services.Relics, IsAlive(), IRelic, GetPosition() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess(), CollectMissionSpots(), ArgumentOutOfRangeException(), Start(), if(), foreach() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, AddBodyPullThreat(), AddThreat(), CallingForHelp(), RemovePseudoThreat(), LookingForHostiles(), RecalculateMaxCombatRange(), RecalculateOptimalCombatRange() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, GetAllianceEidByCorporationEid(), GetByAlliance(), GetAllianceName(), Perpetuum.Groups.Corporations, LoadAll(), GetPureCorporationFromAllianceByPostFix(), GetMegaCorporationEids() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, Cancel(), BuildSummary(), SeedTranslations(), SaveAsync(), Perpetuum.AdminTool.ViewModels, OnCloneSourceChanged(), NewItemDialogViewModel() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetNextWave(), OnPresenceExpired(), NpcSpawnEventHandler(), HandleMessage(), foreach(), CheckState() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, Update(), LoadByOwner(), Perpetuum.EntityFramework, LoadRawTree(), LoadTree(), GetName(), GetChildByDefinition() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, FakeDbCommand(), CreateParameter(), Dispose(), ExecuteNonQuery(), ExecuteReader(), IndexOf() (+5 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, WriteMailToTargets(), WriteToOutbox(), Perpetuum.Services.Mail, NewMassMailCount(), ListFolder(), OpenMail() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, LoadOrdersAsync(), LoadDerivedMaterialsAsync(), LoadNicFlowAsync(), LoadGatherBreakdownAsync(), LoadCoveredMaterialsAsync(), switch(), LoadTradeListAsync() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, if(), foreach(), Create(), Subscribe(), OnNext(), OnError() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, AddProperty(), AcceptVisitor(), SetupEffect(), RemoteCommandTranslatorModule(), OnStateChanged(), ItemPropertyModifier() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, while(), AnalyseReceivedResponse(), CloseUdpClients(), catch(), Receive(), if() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, Perpetuum.Zones, if(), GetZ(), IsWalkableForNpc(), IsWalkable(), GetPosition() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, while(), GetItemInfo(), AppendPlayerTopScoresToPacket(), AppendTopScoresToPacket(), GenerateSpecimenProcessingItemList(), UpdateOrDeleteItem(), PlayerItemProgress (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.15
Nodes (13): Position.cs, GetRandomPositionInRange2D(), Equals(), for(), DirectionTo(), TotalDistance2D(), while(), IsInRangeOf2D() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, DecompressNodeValues(), CompressNodeValues(), using(), Update(), GetAll(), foreach() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, Start(), Perpetuum.Zones.Terrains.Materials.Minerals, ProcessLayerActions(), RunAction(), if(), lock() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, builderAction(), Perpetuum.Zones, SendBeamsToPlayer(), if(), for(), CreateBeams() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, GetAllRoles(), foreach(), GetAllianceInfo(), AllianceRoleHistory(), GetAllianceEidByFractionString(), IsAnyRole() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, ZoneSetTilesControl(), SendMessageToAll(), SwitchZoneDegrade(), using(), LockOrUnlockZoneLayers(), if(), CheckRequiredArgLength() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, Perpetuum.AdminTool.ViewModels, if(), foreach(), OnIsLoadingChanged(), EconomyMarketHealthViewModel(), RemoveBasketItem() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, CheckCombatState(), CheckActiveModules(), Perpetuum.RequestHandlers.Zone.Containers, while(), InRange(), GetFieldTerminal() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, AnyMissionOfCategotryRunning(), AddMissionInProgress(), AnyMissionFromTheListRunning(), AnyMissionOfCategotryAndLevelRunning(), MissionInProgressCollector, Perpetuum.Services.MissionEngine.AdministratorObjects (+5 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.29
Nodes (13): NewItemDialog.xaml.cs, NewItemDialog.xaml.cs, Perpetuum.AdminTool.Views, NewItemDialog(), Close(), InitializeComponent(), if(), PickPrototypeAttribute_Click() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, DoAoeDamage(), CheckLinearPath(), ToWorldPosition(), UpdateCorporation(), using(), Perpetuum.Zones, IsTerrainConditionsMatchInRange() (+5 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, foreach(), DiscoverDeviceAsync(), DiscoverAsync(), DiscoverDevicesAsync(), ReleaseAll(), NatDiscoverer (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, DeleteDecorSql(), DecorObjectsToDictionary(), DeleteDecor(), UpdateDecorSql(), SpreadDecorDelete(), SpreadDecorChanges(), Perpetuum.Zones.Decors (+5 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, Perpetuum.Zones.PBS, Init(), NetworkMapVisibility(), PBSTerritorialVisibilityHelper(), OnSave(), DockingBaseMapVisibility() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, Visit(), AddEntityInfo(), InfoBuilder(), catch(), HandleRequest(), if() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, FloodFill(), if(), GetCell(), foreach(), GetCellCoordIndex(), GetCells() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, CreateActiveEnergyState(), AcceptVisitor(), OnUpdate(), IsContributing(), GetLevelIncrease(), GetDebugInfo(), OnEnterZone() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, return(), Refinery, Refine(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialMultiplier(), RealMaxSlotsPerCharacter() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, ChangeLeader(), JoinMember(), GetGangByMember(), GetGang(), IGangManager, DisbandGang() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, Get(), Exists(), IEntityDefaultReader, GetByCategoryFlags(), GetDefinitionsByCategoryFlag(), GetByName() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, Perpetuum.Items.Ammos, ModifyFalloff(), GetParentRobot(), if(), ModifyCycleTime(), GetParentModule() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, if(), catch(), using(), Update(), Start(), Refresh() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, MissionStandingChange(), Perpetuum.Services.MissionEngine.Missions, MissionProgressUpdate, MissionReward(), MissionStandingRequirement(), FromRecord() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, WallHealer, OnUpdate(), Initialize(), OnEnterZone(), Kill(), IsMedicineLeft(), GetWallHealerCycleTime() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, ResumeProduction(), if(), ProductionInProgressRepository(), ProductionInProgress(), PauseProduction(), ToDictionary(), switch() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, GetServerInfo(), Deserialize(), SaveServerInfoToDb(), Perpetuum.Services.Relay, PostCurrentServerInfoToWebService(), if() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, ToString(), if(), foreach(), ReadAll(), MineralConfigurationReader, IMineralConfigurationReader (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, ListMails(), DeleteMail(), DeleteFolder(), SendWelcomeMailExitTutorial(), using(), SendWelcomeMailBeginTutorial(), NewMailCount() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, TypedParameter(), return(), Map(), ReleaseAllUpnp(), InitRelayManager(), InitGame(), InitContainer() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, if(), GetSpecificMappingAsync(), ReleaseAll(), Open.Nat, RegisterMapping(), for(), GetAllMappingsAsync() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetExtensionByName(), Extension(), GetExtensionByID(), GetRequiredExtensions(), GetExtensionName(), GetPrerequiredExtensionsOf(), GetExtensionsByAggregateField() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, GetNonDiagonalNeighbours(), IsInRange(), Perpetuum, GetNearestPoint(), OffsetInDirection(), while(), ToVector2() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, GetActivePresence(), for(), Perpetuum.Zones.NpcSystem.SapAttackers, HasActivePresence(), NotImplementedException(), GetNextPresence() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, Update(), SetSpawnDelay(), IsValidSpawnPosition(), NextWaveReady(), RunTask(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, IsLocalRadiusClearForBase() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, FilterByMissionLevel(), Perpetuum.Items.Templates, if(), GetRelatedTemplateOrDefault(), GetRandomDummyDecoyOthers(), GetRandomIndustrialNpc() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, RecordToDictionary(), IsDBNull(), Perpetuum.Data, RecordsToDictionary(), GetValue(), valueFactory(), GetStepper() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, MissionAgent(), if(), GetConfigMissionsByCategoryAndLevel(), Init(), FromRecord(), CollectMyMissions() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.17
Nodes (12): Presence.cs, ClearFlocks(), AddDebugInfoToDictionary(), Update(), ToString(), RemoveFlock(), LoadFlocks(), OnFlockNpcCreated() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, SendHandshakeAsync(), SendAsync(), OnReceived(), Perpetuum.Network, Send(), if() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, ICorporationMessageSender, SendToOnlineCharacters(), SendToClient(), SendToCharacters(), SendByCorporationRole(), SendToCharacter() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, GetDestinations(), GetDestination(), foreach(), TrySpawnRift(), ToString(), Perpetuum.Services.RiftSystem, IN() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, SetDespawnTime(), SendDeviceDead(), ReloadRegistration(), IsAllProbesVisible(), OnDeviceDead(), OnUnitsFound(), if() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, AddItem(), AcceptVisitor(), SetLogging(), if(), CreateCorporateHangarFolder(), Perpetuum.Groups.Corporations (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, LoadAllBalancesAsync(), EconomyMoneySupplyRepository(), while(), LoadTop10CorpAsync(), LoadTop10Async(), LoadTotalNicAsync() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage(), ToDictionary(), Perpetuum.Containers, GetCorporationHangarRentInfo(), CorporationHangarRentInfo, if() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, CreateInteractionBeam(), AcceptVisitor(), CanUseAndCheckError(), catch(), Use(), GetUseResult(), IsInAlarmSwitchRange() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, BuildDeleteSet(), BuildDeleteMember(), SetIdExpr(), RawSqlChange(), BuildInsertSet(), BuildUpsertThreshold() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, if(), CheckContainerType(), CheckFieldTerminalRange(), CheckPvpState(), HandleRequest(), using() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, Corporation, Create(), values(), Perpetuum.Groups.Corporations, GetMaximumProbeAmount(), GetLandMineEids() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, GetUnitsWithinRange2D(), foreach(), UpdateVisibility(), UpdateVisibilityOf(), UpdatePlayerVisibility(), IsDetected(), Perpetuum.Units (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, Clear(), Push(), OnStateChanged(), if(), Perpetuum.StateMachines, Pop() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, GetStaticUnits(), GetBuildingsDictionaryForCharacter(), Perpetuum.Zones, UpdateUnitRelations(), IsUnitWithCategoryInRange(), GetUnitsWithinRange2D(), IsOverlappingWithCategory() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, if(), HandleRequest(), UnstackAmount, using(), Perpetuum.RequestHandlers (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, RemoveEffect(), if(), OnApplyingEffect(), Perpetuum.Modules.EffectModules, CanApplyEffect(), SetupEffect() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, AddOrUpdateIndustrialTargetWithValue(), IndustrialValueManager, foreach(), if(), GetMostValuableTarget(), Contains() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, SendBeamIfVisible(), NullZoneSession, Perpetuum.Zones, SendBeam(), ResetLogoutTimer(), EnqueueLayerUpdates() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, Perpetuum.Zones.RemoteControl, OnAggression(), OnUnitLockStateChanged(), OnUpdate(), IsHostilePlayer(), UpdateVisibility(), IsDetected() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, HandleRequest(), if(), ChangeAmmo(), using(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, ToString(), UpdateWeightToSql(), return(), GetAsUnit(), Perpetuum.Zones.PBS.Connections, InsertToDb(), GetDisplayType() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, IBeamBuilder, Build(), Beam(), WithType(), WithSlot(), WithTarget(), WithState() (+4 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, SetFlag(), if(), return(), Perpetuum.Units, OnArmorChanged(), UnitStates() (+4 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, Perpetuum.AdminTool.Views, OnReloadClick(), OnShowFlocksClick(), OnRemoveClick(), OnSaveClick(), InitializeComponent() (+4 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, UpdateIfRelated(), foreach(), AppendToPacket(), AddToDictionary(), ToPropertyModifier(), Perpetuum.Items, ToDictionary() (+4 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.17
Nodes (12): Damage.cs, Perpetuum.Modules.Weapons, DamageInfo(), DamageBuilder, IDamageBuilder, foreach(), Damage(), CalculatePlantDamages() (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, SendPacket(), ResetLogoutTimer(), SendBeamIfVisible(), SendBeam(), Perpetuum.Zones, EnqueueLayerUpdates() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, VisitTerraformingOperation(), VisitLevelTerraformingOperation(), Update(), VisitBlurTerraformingOperation(), using(), switch(), Perpetuum.Zones.Terrains.Terraforming (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, ValidateSelectedPoints(), TargetSelectionValidator(), IsTargetSelectionValid(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, LoadAllValidators(), ITargetSelectionValidator (+4 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, DrawOneCategory(), DrawMissionTargetLog(), DrawEllipseOnPoint(), ArgumentOutOfRangeException(), switch(), MissionTargetSuccessLogEntry, SendDrawFunctionFinished() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, OnRemovedFromZone(), Perpetuum.Zones.PBS, OnEnterZone(), OnSummonSuccess(), OnDead(), using(), PerpetuumException() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, using(), HandleRequest(), if(), RelocateItems, Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, Update(), RemovePlayer(), QueueItem, GetQueueInfoDictionary(), ProcessQueue(), ProcessQueueAsync(), Perpetuum.Zones (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, CompareTo(), CalculateCost(), FindSpawnPosition(), IsRoamingPosition(), GetHashCode(), for(), Perpetuum.Zones.NpcSystem.Presences.PathFinders (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, EconomySnapshotService, catch(), TakeSnapshot(), Start(), Perpetuum.Services.Economy, Stop() (+4 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, ServerStart(), StartServer(), PerpetuumServerService2(), StopServer(), while(), Perpetuum.ServerService2 (+3 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, if(), Perpetuum.Services.ExtensionService, GetLevel(), SelectById(), TryGet(), CharacterExtensionCollection() (+3 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.18
Nodes (11): Egg.cs, Update(), OnSummonSuccess(), if(), Enter(), Summoner(), foreach(), Exit() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Insert(), HasMembers(), Get(), GetAllByCharacter(), IChannelMemberRepository, Update() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, PerpetuumException(), Perpetuum.Accounting, GetAll(), GetBySteamId(), Insert(), Update(), AccountRepository (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, Perpetuum.Zones.Environments, CollectBlockingHeight(), CollectEnvironmentData(), ListEnvironmentDescriptions(), FromDictionary(), Tile, ToPosition() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, TryGetStanding(), WriteStandingLog(), SetStanding(), Perpetuum.Services.Standing, GetStandingLogs(), GetStandingsList() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, ToCompositeProcess(), ToAsync(), while(), TimedProcess(), Perpetuum.Threading.Process, AsTimed() (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, DrawWorstSpotsMap(), ArgumentOutOfRangeException(), DrawEllipseOnPoint(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, WriteReportByType(), switch() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Add(), Subscribe(), foreach(), Remove(), if(), OnSubscribe() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, if(), foreach(), CalculateHashCode(), Update(), ToDictionary(), Perpetuum.Data (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, using(), IntrusionHelper, GetMySitesLog(), DoSiegeCorporationSharePayOut(), catch(), DoSiegeCorporationSharePayOutAsync() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, IsInRange(), ModifyValueByOptimalRange(), SendModuleStateToPlayer(), SendModuleErrorToPlayer(), ActiveModule(), CreateBeam(), HandleOffensivePVPCheck() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, return(), GetStorage(), if(), InitConnected(), OnRemoveFromGame(), GetPricePerSecond(), CheckFacilitySlots() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, Multiply(), AddToDictionary(), Add(), ArgumentOutOfRangeException(), AppendToPacket(), ResetToDefaultValue(), ToString() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, Perpetuum.Tests.Integration.Schema, Every_documented_function_exists(), DocumentedNames(), Every_documented_stored_procedure_exists(), for(), StoredProcedureConformanceTests (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, if(), GetEnumerator(), Add(), GetUpdatedProperties(), Get(), OptionalPropertyCollection (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, Perpetuum.AdminTool.NewItem, Initialize(), HasDuplicateIngredients(), LoadFromClone(), if(), AddComponent() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, Perpetuum, FromDbDataRecord(), Extension(), if(), GetHashCode(), ToDictionary() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, Perpetuum.AdminTool.Views, OnDeleteEntityClick(), OnDiscardClick(), OnSaveClick(), OnPickCategoryClick(), FindParentEntitiesVm(), InitializeComponent() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, PrivateCorporation(), GetMemberRole(), if(), PerpetuumException(), LogTransaction(), CanPayOut(), CancelAllCorporationOrders() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, ZoneRiftConfigReader(), ZoneRiftConfig(), ZoneRiftConfigRepository(), Perpetuum.Services.RiftSystem, GetZoneConfig(), CreateZoneRiftConfigFromRecord() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, lock(), foreach(), if(), Install(), RowsAffectedFor(), Record() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Packages, foreach(), BuildInsertPackageWithItems(), BuildInsertPackage(), BuildDeletePackageItem() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, PerpetuumException(), while(), using(), return(), GetTargetPlantType(), Perpetuum.Zones.PlantTools, CountNonDiagonalPlants() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, EconomySinkRepository(), LoadRawmatLast30Async(), LoadInsuranceCoverageAsync(), LoadAsync(), LoadNicOutLast30Async(), LoadActivePlayerCountAsync() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, OnAddClick(), FlocksView(), InitializeComponent(), if(), OnSaveClick(), OnRemoveClick() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, Perpetuum.Services.Relics, GetTimeSpan(), GetMax(), GetZoneConfig(), GetZoneRelicConfiguration(), RelicZoneConfigRepository() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, TopicChanged(), MemberJoin(), MemberLeft(), Log(), Perpetuum.Services.Channels, IChannelLogger (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, AddIfChanged(), RawSqlChange(), Perpetuum.AdminTool.Editing, foreach(), BuildStatChanges(), BuildInsertEntityWithStats() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, Remove(), ToDebugString(), ThreatManager, Perpetuum.Zones.NpcSystem.ThreatManaging, GetOrAddHostile(), Contains() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, ToDictionary(), OnEnterZone(), OnUpdate(), PostCoreSubtract(), Perpetuum.Zones.PBS.ArmorRepairers, GetChargeAmount(), CreateActiveEnergyState() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, Get(), GetAll(), DeleteMember(), GetGangIDByMember(), Insert(), UpdateMemberRole(), UpdateLeader() (+3 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, if(), CreateSocketsAndAddGateways(), foreach(), catch(), Discover(), Open.Nat.Pmp (+3 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, TeleportColumn(), OnEnterZone(), OnRemovedFromZone(), GetTeleportDescriptions(), Perpetuum.Zones.Teleporting, if() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, OnTestClick(), InitializeComponent(), OnCancelClick(), OnSaveClick(), ConnectionSettingsWindow(), if() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, GetHighestContainerAccess(), CleanUpCharacterPBSRoles(), CleanUpHangarAccess(), ClearRole(), IsAnyRole(), SetRole(), Perpetuum.Groups.Corporations (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, ToDictionary(), Perpetuum.Items.Templates, ModulesFromDictionary(), ItemScoreSum(), CreateFromDictionary(), BuildComponents(), OnBuild() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, SerializeObject(), if(), switch(), foreach(), ConvertLong(), converter(), ConvertIntArray() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, DeleteNeutralStandings(), Delete(), Perpetuum.Services.Standing, InsertStandingLog(), GetStandingLogs(), GetAll() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, ToString(), ToDictionary(), Perpetuum.Services.MissionEngine.MissionStructures, FromRecord(), Init(), Insert(), GetIssuerCorporationByCategory() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, Factory(), BoundingArea(), SubmitMore(), Perpetuum.Zones.PBS, IsPointWithinRange(), Start(), HighwaySegmentInfo (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, UpdateIndustrialTarget(), WriteLog(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, if(), ReturnToHomePosition() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, Update(), ToAggressorAI(), ShouldStopFleeing(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, ComputeRetreatDistance(), ComputeRetreatDestination() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, TryGetMinSlope(), while(), FindNextRoamingPosition(), CompareTo(), ToString(), FindSpawnPosition(), foreach() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, UpnpNatDeviceInfo(), lock(), Open.Nat.Upnp, switch(), ReadXmlResponse(), IsValidControllerService(), CreateUdpClients() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Save(), Update(), Perpetuum.Zones.CombatLogs, Factory(), Log(), if() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.18
Nodes (11): SAP.cs, if(), ExtendTimerOnce(), BroadcastSAPInfoPacket(), AppendTopScoresToPacket(), foreach(), SendSAPPlayerInfoPacketToPlayer(), OnTakeOver() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.18
Nodes (11): Module.cs, Unequip(), ParentIsPlayer(), Perpetuum.Modules, ToDictionary(), SimulateRobotPropertyModifiers(), BuildModuleInfoPacket(), GetPropertyModifier() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, Perpetuum.Zones.Scanning.Modules, ScanItems(), if(), Visit(), OnTargetScanned(), ContainerScanner() (+3 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, Update(), Stop(), _updater(), Perpetuum.Threading.Process, AnonymousProcess(), CompositeProcess() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, FindRelicPosition(), for(), RollNextSpawnTime(), MakeRelic(), RefreshBeam(), Perpetuum.Services.Relics (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Stop(), Perpetuum.Threading.Process, RemoveFirstProcess(), Start(), RemoveProcess(), if() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, ToString(), IsNeighbouring(), Perpetuum.Collections.Spatial, GetNeighbours(), ToArea(), FromXY(), Area() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, PlantHarvester(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, PerpetuumException(), if(), HarvestPlant(), Factory() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, Scoop(), SetCommandRobot(), SetBandwidthUsage(), RemoveFromZone(), OnUpdate(), IsHostilePlayer(), AddThreat() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, GetHashCode(), CompareTo(), Equals(), ToString(), TierInfo(), Perpetuum.EntityFramework (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, HunterDrone(), GetVisibleUnits(), UpdateUnitVisibility(), IsDetected(), Perpetuum.Zones.RemoteControl, IsQualifyingTarget() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, HandleMissionEvent(), foreach(), AttachToUnit(), DropLootFromSecondaryDefinitionToZone(), ZoneMissionTarget(), OnHandleMissionEvent(), ToString() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, Update(), UpdateBlobLevel(), UpdateBlob(), if(), ApplyBlobPenalty(), CalculateValue() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, for(), SplittableLootGenerator(), LootGenerator(), GetGenerators(), if(), GetInfos() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, OnAction(), OnError(), NoxModule(), Perpetuum.Modules, if(), AddProperty() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), CharacterTechTreeLogger(), CorporationTechTreeLogger(), GetLogEventRecords(), Perpetuum.Services.TechTree (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, Update(), Remove(), if(), RemoveEffects(), OnEffectChanged(), foreach(), EffectHandler() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetClosest(), GetStrategy(), CombatTargetSelectionStrategy(), primaryLockSelectionStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TargetWithinOptimal(), TryInvokeStrategy() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.18
Nodes (11): Presence.cs, OnUpdate(), OnFlockRemoved(), OnFlockAdded(), Presence(), Log(), CreateAndAddFlock(), CreateAndAddFlocks() (+3 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): Flock.cs, Log(), CreateMemberInZone(), if(), AddMember(), Flock(), RemoveMember(), OnNpcCreated() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, InvalidOperationException(), while(), TryAddLanguage(), Load(), Perpetuum.AdminTool.Translations, RemoveRow(), TryAddKey() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, GetWinnerPlantTypeBasedOnFertility(), GetSpreadingBasedWinnerPlantType(), GetPlantRule(), Perpetuum.Zones.Terrains.Materials.Plants, if(), GetPlantInfoForClient() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, Save(), IsHostileFor(), foreach(), OnBeforeRemovedFromZone(), OnUpdate(), Perpetuum.Zones.RemoteControl, using() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, DeleteFromDb(), GetLocalPublicContainer(), if(), TransportAssignment(), PaybackReward(), PaybackHalfCollateral(), ReturnToLocalPublicContainer() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, Perpetuum.AdminTool.Views, OnFirstLoaded(), EquipmentSetsView(), if(), OnAddThresholdClick(), OnAddMemberClick() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonObjective, Season, SeasonCharacterPoints, SeasonActivityRate, SeasonLeaderboardReward, Perpetuum.Services.Seasons (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, using(), UnpackItems(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers, Perpetuum.RequestHandlers (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, AddProperty(), OnAction(), ModifyValueByReactorRadiation(), GetDamageBuilder(), foreach(), OnError(), AcceptVisitor() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, Write(), if(), ReadLock(), Perpetuum.Threading, Read(), TimeoutException() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, OnCommited(), if(), AccountWallet(), OnBalanceUpdating(), GetBalance(), PerpetuumException() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, using(), TradeAccept(), HandleRequest(), if(), CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, while(), Traverse(), ToDictionary(), Extension(), GetEnablerExtension(), Perpetuum.Services.TechTree, CreateFromDataRecord() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, Perpetuum, return(), switch(), IsPublic(), if(), GetDefaultValue() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, HandleRequest(), SetItemName, using(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, if(), BackgroundProcess(), foreach(), HandleRequest(), catch(), Perpetuum.RequestHandlers.Markets (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, foreach(), StrongholdPlayerStateManager(), Perpetuum.Bootstrapper.Modules, Load(), if(), ZonesModule (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnPropertyChanged(), OnSaveToDb(), OnEnlistTransaction(), OnRollbackTransaction(), if(), BaseInfoToDictionary(), foreach() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, TeleportDescriptionRepository(), if(), GetAll(), Insert(), Perpetuum.Zones.Teleporting, in() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, RemoveConfigRow(), foreach(), LoadFromClone(), Perpetuum.AdminTool.NewItem, if(), HasDuplicateConfigColumns() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, Perpetuum.Modules, UnequipAmmoToContainer(), VisitAmmo(), InitAmmo(), ConsumeAmmo(), GetAmmo(), CheckLoadableAmmo() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, AffectedTile(), DequeueTerraformingOperations(), EnqueueTerraformingOperation(), ProcessAffectedPositions(), while(), SendAffectedPositions(), TerraformHandler() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, ZoneExtensions, Perpetuum.Zones, DrawEnvironmentForDecor(), CleanEnvironmentByUnit(), DrawBlockingByDefinition(), DrawEnvironmentByUnit(), BlockingInfo() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, GetUnit(), IZone, Perpetuum.Zones, RemoveUnit(), GetPlayer(), Enter() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, Perpetuum.Zones.Beams, Start(), NewBuilder(), Dispose(), Beam(), BeamExpiredCallback() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, CreditActivator(), Activate(), SparkActivator(), if(), Ice(), ExtensionPointActivator() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, GetRunningMissionsSql(), CreateFromRecord(), foreach(), CreateFromProgressUpdate(), SetCurrentTargetOrder(), LoadZoneTargets(), ToString() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, ExecuteNonQuery(), DbConnectionFactory(), CommandText(), using(), Timeout(), return(), SetParameters() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, UpdateProperty(), ShieldGeneratorModule(), switch(), Perpetuum.Modules.EffectModules, AddProperty(), if() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, CheckMessage(), OnSpawning(), ExpireWave(), FindSpawnPosition(), GetNextWave(), CheckState(), GetActiveReinforcments() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Perpetuum, IReadOnlyRepository, IRepository, Update(), GetAll(), Get() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, OnFlockAllMembersDead(), foreach(), OnUpdate(), OnSpawned(), OnFlockAdded(), ResetDynamicDespawnTimer() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, InitializeComponent(), EntitiesView(), OnReloadClick(), Perpetuum.AdminTool.Views, OnNewEntityClick(), OnShowAllCategoriesClick(), while() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule(), OnError(), SetupEffect(), Perpetuum.Modules.EffectModules, OnApplyingEffect(), if() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, ActiveBonuses(), ToDictionary(), GetBonusWithConditions(), Perpetuum.Services.MissionEngine.MissionBonusObjects, foreach(), RemoveBonus() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, Vector2(), ToPosition(), SqrDistance(), Point(), for(), foreach(), if() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, IsDeconstructAllowed(), foreach(), AuthorizedCorpOfficers(), OnEnterZone(), SetDeconstructionRight(), Perpetuum.Zones.PBS.DockingBases, OnUpdate() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, GetArtifacts(), DeleteArtifact(), ArtifactRepository(), GetArtifactInfo(), DeleteArtifactsByMissionGuid(), GetArtifactLoots() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, SetLockForHostile(), UpdatePrimaryTarget(), SetPrimaryUpdateDelay(), UpdateHostiles(), while(), CombatAI(), BuildPath() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, ToString(), RegisterMapping(), UnregisterMapping(), PmpNatDevice(), catch(), GetAllMappingsAsync(), GetSpecificMappingAsync() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, IsWallConditionsMatch(), CheckNonConcreteAndThrow(), for(), if(), IsWallAmountMatch(), IsPositionValidForPlantingOrThrow(), PutPlantOrThrow() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, SetCorporationEid(), OnTick(), Perpetuum.Zones.Effects, SetupEffect(), GetTargets(), if() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, for(), Clear(), HandleRequest(), ZoneCreateTerraformLimit, Perpetuum.RequestHandlers.Zone, SetRadiusOnTeleports() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, TcpConnection(), while(), Disconnect(), if(), OnHandleSocketException(), catch(), OnProcessReceivedRawData() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, RelayInfoBuilder(), Factory(), if(), Perpetuum.Services.Relay, RelayInfo, ConfigOnlyAllowAdmins() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, RealMaxSlotsPerCharacter(), GetInsuranceDays(), Perpetuum.Services.ProductionEngine.Facilities, InsuranceQuery(), GetTimeExtensionBonus(), GetSlotExtensionBonus(), GetFeeExtensionBonus() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Update(), while(), Stop(), foreach(), Start(), OnMessageReceived(), Perpetuum.Services.EventServices (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, AcceptVisitor(), foreach(), AreaBomb, if(), Initialize(), Perpetuum.Zones.Eggs (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, using(), PackItems, HandleRequest(), Perpetuum.RequestHandlers, CheckFieldTerminalRange() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, ActivityTypeOption(), OnPropertyChanged(), catch(), foreach(), if(), ObjectiveFilterOption(), IsCategoryMatch() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, TransactionScope(), CreateTransactionAsync(), DbQueryFactory(), Perpetuum.Data, Query(), CreateTransaction() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, Update(), UserZoneUnitRepository(), Insert(), GetAll(), foreach() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, for(), Perpetuum, return(), Profiler, if(), CreateUpdateProfiler() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.20
Nodes (10): Item.cs, AddPropertiesToDictionary(), StackTo(), CheckOwnerOnlyCharacterAndThrowIfFailed(), foreach(), if(), CanStackTo(), GetBasePropertyModifier() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, IsHostileCorporation(), WarmUpCoreState(), IsHostile(), PBSTurret(), OnUpdate(), if(), Enter() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Get(), GetAll(), Perpetuum.Items.Templates, Insert(), DeleteByID() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Perpetuum, Rc4(), Rc4InitializeByte(), lock(), Encrypt(), Crypt() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, UpdateRelatedProperties(), Perpetuum.Robots, GetPropertyModifier(), CamouflageBonus(), CheckPowerGridForModule(), BuildPropertiesDictionary(), CamouflageUpdate() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, BuildIntrusionPacket(), CalculateTime(), BuildReinforcePacket(), Perpetuum.Zones.Scanning.Scanners, Visit(), if() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, InitializeComponent(), OnOpenSettingsClick(), MainWindow(), OnLogoutClick(), Perpetuum.AdminTool.Views, OnCommitClick() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, AppendLong(), BinaryStream(), AppendByte(), AppendGuid(), AppendInt(), AppendByteArray(), ReadBytes() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, DoGetRelicListDictionary(), if(), foreach(), AddRelicToZone(), SpawnRelic(), using(), while() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SetOnlineStatus(), SetToDeconstruct(), OnOrphanedStateChanged(), SendAttackAlert(), OnOnlineStatusChanged(), SendNodeUpdate(), ForceDeconstruct() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, while(), foreach(), Flush(), Perpetuum.Log.Loggers, FileLogger(), if() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, Stop(), StopAndDispose(), Start(), Perpetuum.Players, IsUpdateValid(), EnqueueMove(), Create() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Perpetuum.Services.Sparks.Teleports, GetAllByCharacter(), GetAllByDockingBase(), Insert(), GetCommon(), GetAll(), Get() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, LoadFromClone(), Initialize(), RemoveModPropertyRow(), RemoveAggModRow(), Perpetuum.AdminTool.NewItem, foreach() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, AddToWallet(), CharacterWalletHelper(), Perpetuum.Accounting.Characters, if(), GetWallet(), walletFactory() (+2 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, ApplySnapshot(), OnPropertyChanged(), RobotTemplateSnapshot, Perpetuum.AdminTool.Templates, RefreshOriginalFromCurrent(), RobotTemplateRow() (+2 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, TryDecrypt(), using(), ZoneTicket(), if(), Encrypt(), GetCharacterFromEncryptedTicket() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, ApplySnapshot(), RefreshOriginalFromCurrent(), OnIsQueuedChanged(), EntityDefaultRow(), EntityDefaultSnapshot, Perpetuum.AdminTool.Entities (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, CorporationFittingPresetRepository(), CharacterFittingPresetRepository(), GetFittingPresetRepository(), HandleRequest(), Sender(), SendAllPresetsToCharacter() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, GetItems(), for(), if(), Perpetuum.Collections.Spatial, QuadTreeNode(), TryAdd() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, foreach(), catch(), CleanUp(), Perpetuum.Services.MarketEngine, using(), Update() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, ZoneConfigurationReader(), ToDictionary(), foreach(), GetAll(), GetStorage(), Perpetuum.Zones (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, if(), while(), LoadAllAsync(), Perpetuum.AdminTool.Templates, ToLong(), ToIntArray() (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, PickClosestMissionLocation(), GenerateFakeInfoForArtifact(), if(), MissionTargetSuccessInfoGenerator(), GenerateFakeInfoByChoosenPosition(), GenerateFakeInfoWithSearchOriginAndRandom(), GenerateFakeInfoForFetch() (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, GetSuccessfullyFinishedMissions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetFinishedPeriodicMissions(), ResetFinishedMissionsOnServer(), if(), FinishedMissionsClearCache() (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, LoadByProductionId(), CreateFromRecord(), CalculateDecalibrationPenalty(), GetDecalibratedEfficiencies(), if(), IsActive(), return() (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, LoadRobot(), IsSelected(), GetOrLoadRobotForCharacter(), GetRobot(), if(), RobotHelper() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, GetVolunteer(), Perpetuum.Groups.Corporations, IVolunteerCEOService, TakeOverCeoRole(), SendVolunteerStatusToMembers(), ClearVolunteer() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, ZoneSectorList(), if(), LoadAll(), ToDictionary(), Perpetuum.RequestHandlers, HandleRequest() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetResultingDefinitionFromCalibrationDefinition(), GetPrototypePair(), Perpetuum.Services.ProductionEngine, IsItemResearchable(), GetProductionPriceModifier(), IsPrototypeDefinition(), GetOriginalDefinitionFromPrototype() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Set(), Perpetuum.AdminTool.Entities, if(), AttributeFlagsCatalog(), foreach(), Bit() (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, FakeDbConnection(), Open(), Perpetuum.Tests.Fakes.Data, CreateCommand(), Dispose(), ChangeDatabase() (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, HasDuplicates(), RemoveRow(), LoadFromClone(), Initialize(), Perpetuum.AdminTool.NewRobot, ExtensionPickItem() (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.20
Nodes (10): Layer.cs, Perpetuum.Zones.Terrains, SetValue(), SetArea(), GetValue(), GetArea(), fixed(), CopyFromStreamToArea() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, using(), if(), switch(), SocialConfirmPendingFriendRequest, Perpetuum.RequestHandlers.Socials, PerpetuumException() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, SetOnlineStatus(), ToDictionary(), Perpetuum.Zones.PBS.EnergyWell, OnUpdateToDb(), ExtractWithinRange(), OnLoadFromDb(), OnInsertToDb() (+2 more)

### Community 616 - "Entity (Community 616)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, using(), foreach(), OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners, Visit(), if() (+1 more)

### Community 617 - "Entity (Community 617)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, Perpetuum.Zones.PBS.ProductionNodes, PBSMillEnablerNode, PBSPrototyperEnablerNode, PBSRepairEnablerNode, PBSRefineryEnablerNode, PBSResearchLabEnablerNode, PBSReprocessEnablerNode (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, Perpetuum.AdminTool.ViewModels, catch(), AutoMarketConfigViewModel(), foreach(), if(), LoadAsync() (+1 more)

### Community 620 - "Entity (Community 620)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, ToString(), Perpetuum.Zones.PBS, IStandingController, AddStandingInfoToDictonary(), IHaveStandingLimit, if() (+1 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, if(), HandleRequest(), foreach(), catch(), using(), Perpetuum.RequestHandlers.Zone.PBS (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, TerrainControlInfo, Perpetuum.Zones.Terrains, HasFlags(), ClearAllConcrete(), Equals(), SetFlags() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, HandleRequest(), foreach(), if(), Perpetuum.RequestHandlers, ContainerFinder(), using() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, foreach(), ReprocessSession(), Perpetuum.Services.ProductionEngine, GetQueryDictionary(), Factory(), AddMember() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, FittingPreset(), CreateFrom(), Perpetuum.Robots.Fitting, ToGenxyString(), ToDictionary(), if() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, RemoveFriend(), SetFriendSocialState(), ToDictionary(), Perpetuum.Services.Social, ICharacterSocial, GetFriends() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetExtensions(), GetAllSparkExtensions(), GetRobotComponentExtensionBonus(), Perpetuum.Services.ExtensionService, GetAllMajorExtensions(), foreach(), GetAllCorporationExtensions() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, ShowSeasons(), OnShowPackagesChanged(), SeasonsViewModel(), OnIsInDetailChanged(), if(), Perpetuum.AdminTool.ViewModels, BackToList() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, FromObject(), FromDictionary(), ToString(), IsEmpty(), Perpetuum.GenXY, ToDictionary(), string() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, using(), Perpetuum.Services.EventServices, NpcChatEcho(), HandleMessage(), ChatEcho(), DirectMessenger() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, Perpetuum.Zones.FieldEffectGenerators, CheckDeploymentAndThrow(), OnUpdate(), foreach(), OnEnterZone(), GetTargetUnits(), ApplyEffect() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, foreach(), DeleteRegisteredMembers(), ClearMembersFromSql(), WriteRegistersToDb(), Perpetuum.Zones.ProximityProbes, PBSRegGetEidsByRegisteredCharacter() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, SeasonsView(), RequestBack(), OnLoaded(), Perpetuum.AdminTool.Views, InitializeComponent(), if() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, GetAll(), Perpetuum.Accounting.Characters, Remove(), GetAllByAccount(), NotImplementedException(), CachedCharacterProfileRepository() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, GenerateRareMaterials(), if(), foreach(), CreateFromDbDataRecord(), RareMaterialInfo(), RareMaterialHandler() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, if(), foreach(), AdministerDelivery(), catch(), SendCommandWithTransportAssignmentsAndContainer(), using(), TransportAssignment() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, RefreshAsync(), catch(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), EconomySinkEffectivenessViewModel(), foreach() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, NotImplementedException(), OnNext(), OnCompleted(), OnError(), Perpetuum.Services.EventServices.EventProcessors, IEventProcessor (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, if(), Perpetuum.RequestHandlers.Markets, switch(), HandleRequest(), MarketAddCategory(), using() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, IsCorporationDefault(), LoadAllianceInfo(), SelectOpposingAlliance(), if(), GetAllDefaultCorporationEid(), GetIndustrialCorpByAlliance(), GetAllianceEidByRace() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, if(), CategoryFlagsPickerWindow(), OnOkClick(), Perpetuum.AdminTool.Views, OnCancelClick(), OnDoubleClick() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, SaveBitmapHelper(), CreateBitmap(), SaveBitmap(), if(), Perpetuum.Zones, CreatePassableBitmap() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, Perpetuum.Zones.Scanning.Results, MineralScanResultItem(), ToScanResult(), return(), ToDictionary(), Create() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, FillBufferWithCurrentAltitude(), AcceptVisitor(), DoTerraform(), Prepare(), return(), VisitTerraformingOperation(), ProcessAreaHelper() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, Perpetuum.Services.ProductionEngine.ResearchKits, ResearchKit(), IsMatchingWithItem(), GetCalibrationDefaults(), if(), GetResearchLevelByDefinition() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, if(), AcceptVisitor(), Perpetuum.Modules, RemoteArmorRepairModule(), OnRepair(), OnAction() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, UnicastAddresses(), Open.Nat.Utils, IPAddressesProvider, DnsAddresses(), IPAddresses(), GatewayAddresses() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, Start(), SetEvent(), EndEvent(), GetBonus(), Perpetuum.Services.EventServices, GetTimeRemained(), Stop() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, SetBalance(), OnBalanceUpdating(), GetBalance(), CharacterWallet(), OnCommited(), Perpetuum.Accounting.Characters (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, Perpetuum.Groups.Corporations.Applications, ToDictionary(), GetCorporationApplications(), GetApplicationsByCharacter(), GetApplications(), DeleteAll() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, Update(), Stop(), Perpetuum.Threading.Process, while(), catch(), AsyncProcess() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.22
Nodes (9): Mission.cs, InitIssuer(), ArgumentOutOfRangeException(), if(), GenerateMissionFromRecord(), GetSlimInfo(), Mission(), switch() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, ToString(), if(), foreach(), PerpetuumException(), Perpetuum, SetData() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, while(), RefreshTemplatesAsync(), RefreshAllAsync(), RefreshEntitiesAsync(), LookupCache, foreach() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, PlayerDeathLogger(), GetHistory(), if(), Perpetuum.Players, NpcDeathLogEvent, Write() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, ChannelLogger(), LoggerCache(), return(), LoggersModule, Perpetuum.Bootstrapper.Modules, if() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, Perpetuum.AdminTool.Data, ToSha1(), if(), AuthenticateAsync(), AuthOutcome, catch() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, TensionedEaseInEaseOut(), Vector2(), ReverseTensionedEaseInEaseOut(), DistanceFromLineSegment(), DirectionTo(), DistanceFalloff(), DirectionToVector() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, switch(), if(), ArgumentOutOfRangeException(), foreach(), Perpetuum.Bootstrapper.Modules, Load() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest(), PerpetuumException(), if(), SparkTeleportUse() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, AuraEffect, GetTargets(), ToString(), OnTick(), Perpetuum.Zones.Effects, OnRemoved(), EffectTargetSelector() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, ReferenceEquals(), Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcementWave(), ToString(), SetActivePresence(), DeactivatePresence() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, foreach(), UpdateMovement(), if(), while(), SupportAI(), RunSupportModules(), EnsureLock() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, if(), CreateReportData(), CombatLogSaver(), foreach(), SaveParticipantsToDb(), Save() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, UpdateMemberRole(), GetGangIDByMember(), InsertMember(), Perpetuum.Groups.Gangs, DeleteMember(), IGangRepository (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, if(), Perpetuum.RequestHandlers, CreateItem(), CreateItemRequestHandler(), HandleRequest(), GetTargetContainer() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnUnitScaleChanged(), if(), OnPropertyChanged(), GetEffectiveRateLabel(), OnActivityTypeChanged(), OnPointsPerUnitChanged() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, StandingsHolder(), OnStandingUpdated(), StandingHandler(), SetStanding(), if(), SendStandingDataChangedToHosts(), foreach() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, MappingException(), InternalCreatePortMapAsync(), while(), if(), NotSupportedException(), DeletePortMapAsync(), CreatePortMapListen() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, IsExistingIndex(), CheckConsistency(), AcceptVisitor(), CoinQuantity(), foreach(), ToString(), Perpetuum.Services.MissionEngine.Missions (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, values(), CreateLogEventFromRecord(), if(), GetLogEventRecords(), Perpetuum.Services.TechTree, GetAll() (+1 more)

### Community 618 - "Entity (Community 618)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, Perpetuum.Services.ItemShop, CreateItemShopEntryFromRecord(), Buy(), ItemShopEntry(), foreach(), EntriesToDictionary(), GetEntry() (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, CreateWithRandomEID(), AcceptVisitor(), Perpetuum.Containers, return(), PublicContainer, if() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, Perpetuum.Zones.Artifacts, ToString(), if(), ArtifactInfo(), DynamicArtifactInfo(), GenerateArtifactInfo() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectInfosDictionary(), foreach(), GetEffectDefaultModifiers(), GetEffectDefaultModifiersDictionary(), EffectHelper(), GetEffectInfo() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, RawSqlChange(), foreach(), if(), BuildInsert(), ComputeBulkChanges(), Perpetuum.AdminTool.Editing (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, RawSqlChange(), if(), foreach(), Perpetuum.AdminTool.Editing, BuildInsert(), BuildDelete() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.22
Nodes (9): ContentInvariantTests.cs, The_shape_these_invariants_use_really_does_detect_a_dangling_reference(), Invariant(), foreach(), Every_documented_content_invariant_holds(), if(), ContentInvariantTests, FROM() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, ToDictionary(), if(), HandleCombatEvent(), switch(), Factory(), Perpetuum.Zones.CombatLogs (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, ApplyEffectModifiers(), AcceptVisitor(), GetDamageBuilder(), CheckAccuracy(), switch(), Perpetuum.Modules.Weapons, UpdateProperty() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, RefreshNow(), Perpetuum.AdminTool.ViewModels, LoadAsync(), AutoMarketViewModel(), catch(), CanRefreshNow() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, ToDictionary(), PBSCoreTransmitter(), GetDebugInfo(), AcceptVisitor(), PBSActiveObjectAction(), if() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, RemoveSelectedStat(), EntityDetailViewModel(), Perpetuum.AdminTool.ViewModels, OnRowChanged(), Discard(), EnqueueDelete(), AddStat() (+1 more)

### Community 619 - "Entity (Community 619)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, Perpetuum.Services.MissionEngine.MissionStructures, AcceptVisitor(), CreateSuccessBeam(), CanUseAndCheckError(), if(), Use() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, UnBan(), UnBanAll(), IChannelBanRepository, Perpetuum.Services.Channels, IsBanned(), Ban() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, BuildDelete(), BuildInsert(), ComputeBulkChanges(), foreach(), if(), RawSqlChange() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, CheckItemEnablerExtensions(), CheckExtensions(), Check(), Perpetuum.Items, Visit(), if() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, Update(), CalculateValue(), OnPropertyChanged(), OnAfterPropertyChanging(), if(), NullProperty(), SetValue() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, Perpetuum.Services.Relics, foreach(), IRelicLoot, HasValidLoots(), GetRelicLoots(), GenerateLoot(), RelicLootReader (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.22
Nodes (9): LandMine.cs, OnUnitsFound(), UpdateUnitVisibility(), Perpetuum.Zones.LandMines, OnUpdate(), LandMine, GetNoticedUnits(), AcceptVisitor() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, ToAggressorAI(), Update(), ToHomeAI(), if(), Enter(), IdleAI() (+1 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, BuildPacket(), if(), OnMineralScanned(), Visit(), Perpetuum.Zones.Scanning.Scanners, RandomizeDirection() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, CreateFromRecord(), if(), RedeemDone(), RedeemableItemInfo(), GoodiePackHandler(), Redeem(), for() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, Perpetuum.AdminTool.Editing, BuildInsert(), ComputeBulkChanges(), BuildDelete(), if(), foreach() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, RawSqlChange(), Build(), if(), foreach(), Perpetuum.AdminTool.NewItem, FormatConfigValue() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, IsBanned(), Ban(), ChannelBanRepository, GetBannedCharacters(), UnBan(), UnBanAll() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, ClearPlantsCircle(), ClearConcreteCircle(), action(), foreach(), SetTerrafomProtectionCircle(), SetConcreteCircle(), Perpetuum.Zones.Terrains (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, ToCorporation(), SetCommand(), ToCharacters(), SetupMessageSender(), SetData(), MessageBuilder(), WithError() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.22
Nodes (9): Lock.cs, Start(), Perpetuum.Zones.Locking.Locks, Update(), switch(), LockEventHandler(), Lock(), Cancel() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, ArtifactScanner(), Scan(), Perpetuum.Zones.Artifacts.Scanners, if(), foreach(), SpawnNpcs() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, Perpetuum.Zones, LoadPlayerAndSendReply(), RemovePlayer(), SendReplyCommand(), GetQueueInfoDictionary(), EnqueuePlayer() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, Start(), Perpetuum.Services.Relics, IRelicManager, ForceSpawnRelicAt(), GetRelicListDictionary(), Stop() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneMiningAmount(), AcceptVisitor(), ModifyDroneHarvestingAmount(), ModifyDroneArmorMax(), Initialize(), ModifyDroneDamage(), Perpetuum.Items.Ammos (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, RefreshQueue(), Start(), Stop(), Update(), EnqueueAccount(), catch(), Perpetuum.Services.Relay (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, CoveringAI(), BuildPath(), WriteLog(), if(), PruneInactiveHostiles(), UpdateMovement(), foreach() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, Perpetuum.Zones.FieldEffectGenerators, SetDespawnTime(), OnUpdate(), GetTargetUnits(), ApplyEffect(), foreach(), CheckDeploymentAndThrow() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, CreateTeleportStrategy(), VisitMobileWorldTeleport(), HandleRequest(), VisitMobileStrongholdTeleport(), using(), Perpetuum.RequestHandlers.Zone, GetTeleportDescription() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, GetAll(), Init(), RobotTemplateRelations(), Perpetuum.Items.Templates, foreach(), CreateRobotTemplateRelationFromRecord() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.22
Nodes (9): Gate.cs, OpenOrClose(), using(), UseGateWithCharacter(), if(), Gate(), for(), DeleteAndCleanUp() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), if(), HunterPatrolAI(), Update(), ToHunterRetreatAI() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone, if(), using() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, GetProperties(), EccmModule(), CreateEffect(), UpdateAllProperties(), OnAction(), Perpetuum.Modules.EffectModules (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, Reset(), Update(), IsPassed(), action(), IntervalTimer(), if() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Channel(), Insert(), Update(), Perpetuum.Services.Channels, GetAll(), ChannelRepository() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, Start(), ConsolidateStatisticsAsync(), ConsolidateStatistics(), MarketAutoOrdersManager, Perpetuum.Services.MarketEngine, RecalculatePricesAndRenewOrdersAsync(), Update() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, foreach(), MembersCount(), GetFlockOrThrow(), Perpetuum.Zones.NpcSystem.Flocks, SpawnAllMembers(), GetMembers() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, RefreshAll(), PBSHighwayNode(), WarmUpEnergyState(), foreach(), ActiveEnergyState(), Enter(), EnergyStateFactory() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, foreach(), CalculateBufferOffset(), Perpetuum.RequestHandlers.Zone, if(), ZoneSmooth, return() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, ToString(), Perpetuum.Zones.NpcSystem.SapAttackers, ReferenceEquals(), SetActivePresence(), IsActivePresence(), SapAttackerPresence() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, switch(), ProductionLiveComponent, ProductionComponent(), ToDictionary(), Perpetuum.Services.ProductionEngine, IsSkipped() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, ToGenxyString(), Remove(), Perpetuum.EntityFramework, Set(), EntityDynamicProperties, return(), Clear() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, if(), IsBeamPublic(), Perpetuum.Services.MissionEngine.MissionStructures, CreateSuccessBeam(), MissionStructure(), AcceptVisitor() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, SeasonRow(), SeasonSnapshot, RefreshOriginalFromCurrent(), ApplySnapshot(), CreateNew(), if() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, TryGetNode(), WriteLog(), if(), foreach(), AddNode(), GenerateNewNode(), GetNodesByArea() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, Get(), ToDictionary(), Perpetuum.Zones.Intrusion, IntrusionSiteInfo(), if(), SetOwner() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetTransactionType(), TransactionLogEventBuilder, SetInvolvedCharacter(), SetCreditBalance(), SetCharacter(), Perpetuum.Common.Loggers.Transaction, Build() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, SimulateFitting(), if(), CalculateValue(), foreach(), DecayChanceProperty(), CpuProperty(), AddProperty() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, Perpetuum.Services.MissionEngine, IsRandomMissionAvailable(), IsMissionRunningWithThisCategory(), CheckTutorialMissions(), IsConfigMissionAvailable(), IsCollectorAvailable(), GetConfigMissionsByCategoryAndLevel() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.22
Nodes (9): Creature.cs, UpdatePlayerVisibility(), OnUnitLockStateChanged(), SelectOptimalLockTargetFor(), switch(), OnUnitVisibilityUpdated(), Perpetuum.Zones.NpcSystem, UpdateUnitVisibility() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, LoadFromClone(), HasDuplicateFields(), foreach(), AddRow(), Initialize(), RemoveRow() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, Equals(), EffectToken(), if(), GetHashCode(), NewToken(), ToString() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, lock(), AddTrade(), if(), ClearTrade(), GetTrade(), TradeService (+1 more)

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, Perpetuum.Network, ITcpConnection, Disconnect(), Send(), TcpConnectionEventHandler(), Receive()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Update(), ToString(), Reset(), Perpetuum.Timers, Extend(), TimeTracker()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, SetLock(), BuildPath(), CombatDroneAI(), if(), while(), UpdatePrimaryTarget(), SetPrimaryUpdateDelay()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations, CorporationVoteCast, HandleRequest(), if()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.25
Nodes (8): Robot.cs, CheckEnergySystemAndThrowIfFailed(), foreach(), if(), GetRobotComponent(), ResetTimer(), StopAllModules(), InitComponents()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, return(), switch(), NpcsModule, Load(), if(), Perpetuum.Bootstrapper.Modules

### Community 727 - "Entity (Community 727)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, PBSEffectEmitter, Perpetuum.Zones.PBS.EffectNodes, OnApplyEffect(), foreach(), GetTargetUnits(), CollectCoreConsumption(), OnPropertyChanged()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, AcceptVisitor(), AddProperty(), if(), TargetBlinderModule(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, MatchesFilter(), if(), foreach(), AddAutoMarketItemViewModel(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, RoamingPresence(), Perpetuum.Zones.NpcSystem.Presences, OnUpdate(), OnSpawned(), IRoamingPresence, Log()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, foreach(), EquipmentSetBonusResult(), Compute(), EquipmentSetBonusCalculator(), Perpetuum.Robots.EquipmentSets, if()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), AddSetMemberWindow(), if(), InitializeComponent(), OnCancelClick()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, TeleportUse(), if(), TeleportPlayerValidator(), switch(), VisitTeleport(), VisitMobileTeleport(), ValidatePlayer()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, GetAll(), Delete(), Add(), NpcSafeSpawnPointsRepository()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, GetMaterialExtensionBonus(), foreach(), GetAdditiveComponent(), GetFacilityInfo(), Perpetuum.Services.ProductionEngine.Facilities, return(), GetMaterialMultiplier()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, ToString(), LootItem(), AppendToPacket(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, Empty(), foreach(), FromRows(), ArgumentException(), if(), Perpetuum.Tests.Fakes.Data

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, ZoneUnitReader(), if(), GetAll(), CreateUnit(), catch()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, GetByAccount(), GetByCharacter(), if(), SessionManager(), Add(), OnSessionAdded(), Stop()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, Perpetuum.Tests.Unit, Clamp_int_bounds_the_value(), Max_returns_the_higher_of_the_two(), Min_returns_the_lower_of_the_two(), ValueTypeExtensionsTests, ToBool_is_true_only_above_zero()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, using(), if(), HandleRequest(), GateSetName, PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 772 - "Entity (Community 772)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, RefreshAsync(), CanRefresh(), EconomyNicFlowViewModel(), Perpetuum.AdminTool.ViewModels, catch(), var(), TotalIn()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, while(), RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, if(), GenerateNoise(), foreach()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, if(), AcceptVisitor(), DoHarvesting(), RemoteControlledHarvesterModule(), Perpetuum.Modules, OnAction()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Update(), Stop(), foreach(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceManager(), Start()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, HandleRequest(), foreach(), catch(), DockAll(), Perpetuum.RequestHandlers, using()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Update(), TimeKeeper(), Start(), Reset(), Perpetuum.Timers, SetStart()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, Use(), Perpetuum.Services.MissionEngine.MissionStructures, CreateInteractionBeam(), GetUseResult(), CanUseAndCheckError(), CheckErrorAndOmitSwitchActive(), MissionSwitch()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, LoadConfigAsync(), EconomyInsuranceRepository(), LoadPricesAsync(), Perpetuum.AdminTool.Economy, while(), RecalculateAsync()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, LoadOrThrow(), DeleteTree(), foreach(), ForceUpdate(), DeleteTreeButNotRoot(), Perpetuum.EntityFramework

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, HandleRequest(), if(), CreateCorporationHangarStorage(), Perpetuum.RequestHandlers.Corporations, using(), PerpetuumException()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, IProductionCostReader, GetProductionCostModByED(), GetProductionCostByED(), ProductionCostReader(), Perpetuum.Services.ProductionEngine, ProductionCost

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Perpetuum.Services.Channels, Update(), IChannelRepository, Delete(), GetAll(), Insert()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, Perpetuum.Timers, _action(), CreateWithRandom(), if(), Update(), TimerAction()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, Perpetuum.Services.MissionEngine.MissionStructures, using(), OnPeriodOver(), CreateSuccessBeam(), catch(), AcceptVisitor(), CreateInteractionBeam()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, InitializeComponent(), Close(), if(), SeasonWizardWindow(), OnFinishOrNextClick(), Perpetuum.AdminTool.Views

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), Perpetuum.Server, foreach(), DisplayException(), catch(), if()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, AcceptVisitor(), if(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, SimpleTileTerraformingOperation(), return()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, using(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), if(), SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateAdd()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, if(), GrowthState(), for(), GrowSpawnState(), OnSpawned(), NPCBaseSpawnState(), NPCBaseGrowthState()

### Community 659 - "Entity (Community 659)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, using(), TakeOverCeoRole(), Perpetuum.Groups.Corporations, ClearVolunteer(), AddVolunteer(), catch(), GetVolunteer()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, HandleRequest(), if(), foreach(), using(), Perpetuum.RequestHandlers, ReturnCorporationOwnderItems()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, ToString(), ToDictionary(), SetTargetDefinition(), CollectComponentsFromIndustrialMissions(), SetComponentsFromRunningTargets(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, Get(), CreatePresenceConfigurationFromRecord(), Perpetuum.Zones.NpcSystem.Presences, PresenceConfigurationReader, if(), GetAll()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, PerpetuumException(), ItemShopBuy, if(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, OnCancelClick(), foreach(), InitializeComponent(), OnAddClick(), AddFlockRowWindow(), Perpetuum.AdminTool.Views

### Community 674 - "Entity (Community 674)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, ProcessEnquedAreas(), ProcessStuff(), Init(), foreach(), if(), for(), PBSHighwayHandler()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, Perpetuum.Zones.Decors, GetHomogeneousPosition(), FindQuaternionRotation(), FindQuaternionRotationAndMirror(), GetServerPosition(), DecorDescription, ToDictionary()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, MatchesFilter(), AddSetThresholdViewModel(), if(), foreach(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Update(), Perpetuum.Groups.Corporations, NotImplementedException(), CreateVolunteerCEOFromRecord(), Insert(), Get(), Delete()

### Community 658 - "Entity (Community 658)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, and(), LogsToDictionary(), ClearLog(), ContainerLogEntry, in(), Perpetuum.Containers, SaveToDb()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, OnOkClick(), OnCancelClick(), if(), InitializeComponent(), RobotTemplateEditorWindow(), Perpetuum.AdminTool.Views

### Community 684 - "Entity (Community 684)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, while(), switch(), Perpetuum.Modules.AdaptiveAlloy, SetRenewRequired(), SetupEffect(), RegisterDamage(), Unequip()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, CreateNew(), ApplySnapshot(), RobotTemplateRelationRow(), RobotTemplateRelationSnapshot, RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Templates

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Stop(), AnonymousProcess(), Create(), Perpetuum.Threading.Process, Update(), Start()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, OutpostDecay(), DoDecay(), OnUpdate(), if(), ResetDecayTimer(), Perpetuum.Zones.Intrusion

### Community 691 - "Entity (Community 691)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestName(), Perpetuum.AdminTool.NewItem, OnDefinitionNameChanged(), OnCategoryFlagsChanged(), LoadFromClone(), BasicPanelViewModel(), SuggestDescriptionToken()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, Perpetuum.AdminTool.Npc, ApplySnapshot(), CreateNew(), PresenceSnapshot, RefreshOriginalFromCurrent(), PresenceRow()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, Factory(), DoTeleport(), DoTeleportAsync(), Perpetuum.Zones.Teleporting.Strategies, TeleportToAnotherZone(), if()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs, HandleRequest(), GangDelete(), if()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, SetValue(), SetArea(), ILayer, GetArea(), GetValue(), Perpetuum.Zones.Terrains

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, GameTimeInfo(), FromTime(), FromCurrentTime(), Perpetuum.Services.Daytime, GetDayState(), if()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, RobotInventory, SendUpdateToOwnerAsync(), ReloadItems(), AcceptVisitor(), AddItem(), Perpetuum.Robots, RelocateItem()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, GetAll(), Get(), CreateRobotTemplateFromRecord(), Perpetuum.Items.Templates, RobotTemplateReader, if()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, TeleportWithinZone(), Perpetuum.Zones.Teleporting.Strategies, Factory(), catch(), DoTeleportAsync(), if()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, NotImplementedException(), GetAll(), CachedReadOnlyRepository(), Get(), Remove(), Perpetuum

### Community 720 - "Entity (Community 720)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, return(), PartRef(), ParsePartIds(), Perpetuum.AdminTool.Export, ExportAsync(), var(), while()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, catch(), foreach(), Stop(), Start(), Perpetuum.Accounting, using(), Update()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, RemoveFriend(), foreach(), GetFriendSocialState(), Perpetuum.Services.Social, GetFriends(), ToDictionary(), SetFriendSocialState()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitGravelLayer(), VisitMineralLayer(), if(), GenerateMineralNode(), Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, if(), AcceptVisitor(), Create(), Perpetuum.Containers, return(), InfiniteBoxContainer

### Community 650 - "Entity (Community 650)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, using(), Perpetuum.RequestHandlers.Markets, if(), foreach(), HandleRequest(), MarketInsertAverageForCF()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, switch(), SpeedMaxProperty(), IsRelated(), if(), CalculateValue(), Perpetuum.Units.ItemProperties

### Community 670 - "Entity (Community 670)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, MissionLocation(), GetRaceSpecificCoinDefinition(), if(), GetSolvableRandomMissionsAtLocation(), Visit(), UpdatePositionById(), PerpetuumException()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, TeleportDescription, ToDictionary(), Perpetuum.Zones.Teleporting, IsValid(), if(), GetRandomTargetPosition()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, WriteRobotPrices(), MarketRobotPriceWriter(), if(), foreach(), Update(), Perpetuum.Services.MarketEngine

### Community 843 - "Entity (Community 843)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, OnCommited(), CorporationWallet(), OnBalanceUpdating(), GetBalance(), SetBalance(), Perpetuum.Groups.Corporations

### Community 842 - "Entity (Community 842)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, Update(), WriteSessionCountToDb(), Stop(), SessionCountWriter(), Perpetuum.Services.Sessions, Start()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, public(), DiscordPinStateRepository, if(), Perpetuum.Services.EventServices, return(), Upsert()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), AddLanguageWindow(), OnAddClick(), InitializeComponent(), if()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, KillingBlowEventArgs, DamageTakenEventArgs, DemobilizerEventArgs, CombatEventArgs, Perpetuum.Zones.DamageProcessors, SensorDampenerEventArgs

### Community 676 - "Entity (Community 676)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, while(), using(), StartMission(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, AdminMissionStartByRequest(), MissionStartForRequest(), StartAsync()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, Invoke(), Issue033EmptyFlockTests(), Perpetuum.Tests.Regression, TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception(), PresenceWithNoFlocks()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Start(), Update(), SelectRandomDirection(), RandomMovement(), if(), Perpetuum.Zones.Movements

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, if(), foreach(), HandleRequest(), ExtensionRevert, Perpetuum.RequestHandlers.Extensions, using()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, HandleRequest(), CheckContainerType(), CheckFieldTerminalRange(), using(), Perpetuum.RequestHandlers.Zone.Containers, StackItems

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, Format(), ChatLogEvent(), ChatLoggerFactory(), ChatLogFormatter, LogMessage(), Perpetuum.Common.Loggers

### Community 714 - "Entity (Community 714)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, SetTargetPosition_ConfigTarget(), switch(), ResetMyDictionary(), CheckTargetConsistency(), if(), Log(), PerpetuumException()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, BlurTerraformingOperation(), foreach(), if(), AcceptVisitor(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 716 - "Entity (Community 716)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, while(), ZoneEnterQueueService(), SendReplyCommand(), OnQueueChanged(), LoadPlayerAndSendReply(), if(), lock()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, Perpetuum.Zones.Locking, LockVisitor, ILockVisitor, VisitUnitLock(), VisitTerrainLock(), VisitLock()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, if(), Equals(), AcceptVisitor(), ToString(), UnitLock(), Perpetuum.Zones.Locking.Locks

### Community 686 - "Entity (Community 686)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, while(), Perpetuum.AdminTool.Views, OnReloadClick(), NpcLootView(), OnAddClick(), InitializeComponent(), OnSaveClick()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, while(), RandomPassablePositionFinder(), Perpetuum.Zones.Finders.PositionFinders, if(), FindPositionWithinIsland(), Find()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, while(), SignInInfo(), DequeueAccountInfo(), if(), lock(), LoginQueueService(), SendQueueInfoToWaitingClients()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, MoveToTrash(), Get(), IsItemTrashed(), Trashcan, Perpetuum.Containers.SystemContainers, return()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, Perpetuum.AdminTool.Entities, if(), Entry(), Describe(), foreach(), CategoryFlagsCatalog()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, GetMissionLog(), if(), HandleRequest(), MissionLogList, RecordToMissionHistory(), Perpetuum.RequestHandlers.Missions

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, if(), GetArtifactInfo(), GetArtifactLoots(), GetArtifacts(), CreateArtifactFromRecord(), Perpetuum.Zones.Artifacts.Repositories

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, OnAddClick(), if(), AddSetThresholdWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, Visit(), using(), foreach(), BuildScanArtifactResultPacket(), CreateArtifactScanner(), Perpetuum.Zones.Scanning.Scanners

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, TestAsync(), Save(), Perpetuum.AdminTool.ViewModels, BuildSnapshot(), ConnectionSettingsViewModel(), var()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, ToDictionary(), Perpetuum.Groups.Corporations, FlushCache(), GetAnyInfoDictionary(), Get(), LoadCorporateInfo(), RemoveFromCache()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, CalculateValue(), ApplyEffectModifiers(), AddEffectModifier(), Perpetuum.Modules.ModuleProperties, OptimalRangeProperty(), if()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, using(), SparkTeleportSet(), Perpetuum.RequestHandlers.Sparks, if(), HandleRequest(), PerpetuumException()

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, AcceptVisitor(), Perpetuum.Modules.EffectModules, AddProperty(), if(), TargetPainterModule(), SetupEffect()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, HandleRequest(), ListContainer, using(), CheckFieldTerminalRange(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, Perpetuum.RequestHandlers.Gangs, HandleRequest(), GangLeave(), if(), PerpetuumException(), using()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, if(), CreateAndConfigureRcu(), AddProperty(), SupportRemoteControllerModule(), SetupEffect(), Perpetuum.Modules

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, Perpetuum.Accounting.Characters, GetAll(), CreateCharacterProfileFromRecord(), CharacterProfileRepository, Get(), GetAllByAccount()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, ResetLineOfSight(), UnitVisibility(), if(), GetLineOfSight(), ExpiringLosHolder(), Perpetuum.Units

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, IPseudoThreatManager, AwardPseudoThreats(), AddOrRefreshExisting(), Update(), Remove()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, OnCancelClick(), AddAutoMarketItemWindow(), if(), OnAddClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 736 - "Entity (Community 736)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, Insert(), Get(), foreach(), LoadAllConfig(), Perpetuum.Zones.NpcSystem.Flocks, Update(), PerpetuumException()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, AddProperty(), if(), EnergyDispersionModule(), EnergyDispersionEventArgs(), Perpetuum.Modules, ModifyValueByReactorRadiation()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, OnAltitudeUpdated(), CalculateSlope(), if(), OnAltitudeAreaUpdated(), SetValue(), Perpetuum.Zones.Terrains, return()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, while(), return(), MatchesAnyRoot(), CategoryFlagsMask(), BuildFilteredList(), GetTierLabel(), Perpetuum.AdminTool.Packages

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, CreateOreNPCSpawn(), NpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements, CreateNpcBossAddSpawn(), CreateFromRecord(), NpcReinforcements()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, SendSafeSpawnPoints(), if(), AddSafeSpawnPoint(), HandleRequest(), Sender(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 751 - "Entity (Community 751)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUnitEffectChanged(), AcceptVisitor(), OnEnterZone(), AddLock(), OnUpdate(), Perpetuum.Zones.NpcSystem, OnUnitTileChanged()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, Perpetuum.Zones.Intrusion, OnModuleUse(), IncrementPlayerScore(), ActiveHackingSAP(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, Perpetuum.Common, CentralBank, ICentralBank, AddAmount(), Update(), SubAmount()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Remove(), Clear(), CharacterExtensions(), Get(), if(), Perpetuum.Services.ExtensionService

### Community 738 - "Entity (Community 738)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TargetRandomTile(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TargetPoorestTile(), IndustrialTargetSelectionStrategy(), GetStrategy(), TargetRichestTile(), TryInvokeStrategy()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, SetOutpost(), Perpetuum.Services.Relics, BuildAndAddToZone(), if(), SAPRelic, PopRelic()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, NpcLootRow(), ApplySnapshot(), CreateNew(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Loot, NpcLootSnapshot

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, WeightInfo(), PickRandomItem(), LotteryItem(), AcceptVisitor(), if(), Perpetuum.Items

### Community 812 - "Entity (Community 812)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithOptimalRange(), WithSourcePosition(), WithExplosionRadius(), WithDamage(), WithAttacker(), if(), WithFalloff()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, MissionForceAbort(), if(), CharacterCleaner(), CleanUp(), ProductionAbort(), Perpetuum.Accounting.Characters

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, while(), TryDequeue(), PriorityQueue(), if(), Enqueue(), Perpetuum.Collections

### Community 840 - "Entity (Community 840)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, if(), Get(), Perpetuum.Accounting, MtProductRepository, GetAll(), CreateMtProductFromRecord()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, PerpetuumException(), MixValues(), RampSample, Perpetuum.RequestHandlers.Zone, ZoneDrawRamp, using(), HandleRequest()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, Cancel(), Perpetuum.AdminTool.ViewModels, OpenSettings(), switch(), LoginViewModel(), LoginAsync()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, HasActivePresence(), GetNextPresence(), Perpetuum.Zones.NpcSystem, INpcPresences, GetActivePresence(), GetAllActivePresences()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, Perpetuum.RequestHandlers.Sparks, if(), foreach(), HandleRequest(), using(), SparkSetDefault()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayQuantityAndReward(), PayReward(), PayAsMineral(), PayAsArtifact(), Log(), MissionTargetRewardCalculator(), if()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, if(), ExtensionBonus(), GetHashCode(), Equals(), ToDictionary(), Perpetuum.Services.ExtensionService

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, GetAll(), Delete(), Add(), Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ISafeSpawnPointsRepository

### Community 783 - "Entity (Community 783)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, Perpetuum, action(), IsNullOrEmpty(), for(), default(), return(), while()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVolunteerForCeo(), if()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, if(), CheckArguments(), foreach(), Command(), ToString(), Perpetuum

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, lock(), catch(), HandleRequest(), CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades, TradeSetOffer()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, ZoneDecorDelete, using(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), PerpetuumException()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, Perpetuum.Zones.Terrains.Materials.Plants, IsBlocking(), if(), GetNextState(), while(), ToDictionary(), PlantPhase

### Community 729 - "Entity (Community 729)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, while(), Perpetuum.Zones.Artifacts.Generators, HasArtifacts(), GetNextArtifactType(), FindArtifactPosition(), foreach(), GenerateArtifacts()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, BitItem(), AttributeFlagsPickerViewModel(), ComposeValue(), foreach(), if()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, MissionSpotStat(), GetTerminalPositionsFromZone(), GenerateMissionSpotsFromPositions(), GetRandomPointSpotsFromTargets(), foreach(), MissionSpot(), if()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterApproachAI(), HunterDroneAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterSelfDestructAI(), ToHunterPatrolAI(), ToHunterRetreatAI()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.25
Nodes (8): Effect.cs, Update(), OnTick(), AppendToStream(), EffectEventHandler(), ApplyTo(), EffectFactory(), Perpetuum.Zones.Effects

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, if(), HandleRequest(), for(), ZonePlaceWall, using(), Perpetuum.RequestHandlers.Zone

### Community 824 - "Entity (Community 824)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, RenewMapping(), RenewMappings(), ReleaseMapping(), CreatePortMapAsync(), foreach(), catch(), DeletePortMapAsync()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, if(), GangSetLeader(), HandleRequest(), using(), Perpetuum.RequestHandlers.Gangs, PerpetuumException()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, HandleRequest(), CheckTradersAndThrowIfFailed(), catch(), TradeBegin(), Perpetuum.RequestHandlers.Trades, if()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToString(), ToPacket(), ToItem(), ToDictionary(), MineralScanResult(), Perpetuum.Zones.Scanning.Results

### Community 834 - "Entity (Community 834)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, OnAction(), if(), DoExtractMinerals(), AcceptVisitor(), RemoteControlledDrillerModule(), Perpetuum.Modules

### Community 821 - "Entity (Community 821)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, Perpetuum.AdminTool.NewItem, var(), LoadFromClone(), AddEnablerExtension(), AddResearchCost(), Initialize(), AddTechTreeRow()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, if(), foreach(), CalculateValue(), UnitProperty(), Perpetuum.Units, IsRelated()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, while(), ProcessFirstDamage(), CalculateKersValue(), Perpetuum.Zones.DamageProcessors, CalculateAbsorbedDamage(), foreach(), TakeDamage()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Transactional, GetValue(), Prepare(), Perpetuum.Data, Commit(), SetValue(), Rollback()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Update(), _presenceFactory(), LoadAll(), OnPresenceExpired(), Factory(), GetPresences(), Perpetuum.Zones.NpcSystem.Presences

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Perpetuum.Network, Start(), catch(), if(), AcceptSocketCallback(), ListenerHelper()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, WithRole(), ToDictionary(), ChannelMember(), Perpetuum.Services.Channels, HasRole(), ToString()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, SendEndProgressBar(), Perpetuum.Players.ExtensionMethods, foreach(), ToCharacters(), SendStartProgressBar(), SendPacket()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, Perpetuum.Zones.NpcSystem.AI, if(), ModuleActivator(), Visit(), Update(), TryActiveModule()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, IWeatherService, GetCurrentWeather(), SetCurrentWeather(), Perpetuum.Zones, Perpetuum.Services.Weather

### Community 794 - "Entity (Community 794)"
Cohesion: 0.25
Nodes (8): Mapping.cs, Open.Nat, Equals(), IsExpired(), GetHashCode(), ToString(), switch(), ShoundRenew()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, OnCancelClick(), InitializeComponent(), AddPresenceRowWindow(), foreach(), OnAddClick(), Perpetuum.AdminTool.Views

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, RedeemableItemRedeem(), using(), if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, IMobileTeleportToZoneMap, GetAll(), foreach(), GetDestinationZones(), Perpetuum.Zones.Teleporting, MobileTeleportZoneMapCache()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, SignalParticipationAsync(), MissionHandler(), foreach(), EnqueueMissionEventInfoLocally(), EnqueueMissionEventInfo(), CollectTargetsFromAllGangMembers(), if()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, MineralScanResultMove, HandleRequest(), foreach(), if(), Perpetuum.RequestHandlers, using()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, Perpetuum.AdminTool.Common, if(), ConvertBack(), Convert(), CategoryFlagsDescriptionConverter, AttributeFlagsDescriptionConverter

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, HandleRequest(), CheckUndockConditionsAndThrowIfFailed(), if(), Perpetuum.RequestHandlers, Undock, PerpetuumException()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, IMineralNodeRepository, Delete(), GetAll(), Update(), Perpetuum.Zones.Terrains.Materials.Minerals, Insert()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, IExtensionReader, Perpetuum.Services.ExtensionService, GetRobotComponentExtensionBonus(), GetExtensions(), GetCharacterDefaultExtensions(), GetEnablerExtensions()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, FlockSnapshot, CreateNew(), FlockRow(), ApplySnapshot(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Npc

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, SetRelatedExtensions(), DeleteRelatedExtensions(), Perpetuum.Services.Sparks, foreach(), Spark, ToDictionary()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, TrainingDockingBase(), if(), AcceptVisitor(), GetTrainingCorporation(), return(), Perpetuum.Zones.Training

### Community 711 - "Entity (Community 711)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, Perpetuum.Zones.Scanning.Modules, BuildScanResultPacket(), if(), foreach(), OnTargetScanned(), UnitScannerModule, ScanItems()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, LoadPlantRulesWithOverrides(), foreach(), if(), PlantRuleLoader(), Perpetuum.Zones.Terrains.Materials.Plants, LoadRuleByName()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TryAddLanguage(), TryAddKey(), Save(), RemoveSelected(), Load(), Perpetuum.AdminTool.ViewModels, TranslationsViewModel()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, Open.Nat.Upnp, MappingException(), BuildMessageBody(), catch(), BuildHttpWebRequest(), foreach(), GetXmlDocument()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, Perpetuum.RequestHandlers.Markets, using(), HandleRequest(), if(), MarketBuyItem(), ActivityEvent()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, return(), IsZero(), if(), IsApproximatelyEqual(), Clamp(), IsInRange(), Mix()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), KioskSubmitItem, using(), PerpetuumException()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.25
Nodes (8): Coin.cs, Perpetuum.Services.ItemShop, AddInfoToDictionary(), if(), CreateASICoin(), CreateTMCoin(), RemoveFromContainer(), PerpetuumException()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, SetFlags(), BlockingInfo(), return(), Perpetuum.Zones.Terrains, Equals(), HasFlags()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, Perpetuum, IsInRange(), for(), if(), GetAngle(), LineTo()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, GetRespawnTime(), ToString(), Perpetuum.Zones.NpcSystem.Flocks, GetNextSpawnTime(), ToDictionary(), Update(), OnMemberDead()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, Update(), SetBonusEffectApplicator, ApplySetEffect(), if(), Perpetuum.Robots.EquipmentSets, foreach()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, return(), SystemContainer(), if(), AcceptVisitor(), GetByName(), Perpetuum.Containers.SystemContainers

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Log(), GetHistory(), Format(), MarketTaxChangeLogger(), Perpetuum.Services.MarketEngine, LogEventFormatter()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, Perpetuum.RequestHandlers.FittingPreset, using(), HandleRequest(), foreach(), FittingPresetApply(), if()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, Perpetuum.AdminTool.ViewModels, AddItem(), LoadAsync(), catch(), AutoMarketTradeListViewModel(), Remove(), QueueSave()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, NamedParameter(), EntitiesModule, Load(), InitItems(), foreach(), Perpetuum.Bootstrapper.Modules

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, TechTreeService(), NodeUnlocked(), GetInfo(), GetUnlockedNodes(), AddInfoToDictionary(), Perpetuum.Services.TechTree

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, Perpetuum.Zones.Effects, OnRemoved(), GetTargets(), if(), GangEffect, OnTick()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.25
Nodes (8): Npc.cs, Npc(), IsWalkable(), if(), IsHostile(), EnqueueKill(), SetEP(), SearchForMissionOwnerAndSubmitKill()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, AcceptVisitor(), AddProperty(), if(), MineDetectorModule(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 682 - "Entity (Community 682)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, while(), OnSaveClick(), OnAddClick(), InitializeComponent(), OnReloadClick(), RobotTemplateRelationsView(), Perpetuum.AdminTool.Views

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, CreateIZGroupFromRecord(), foreach(), CreatePresenceConfigurationFromRecord(), InterzonePresenceConfigReader, GetAll()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), foreach(), GetCommands(), CommandsModule, typeof()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, HunterSelfDestructAI(), if(), Enter(), Update(), RepathToTarget()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, OnUpdate(), IncrementPlayerScore(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), GetPlayersInSAPRange(), RemovePlayerInfo(), Perpetuum.Zones.Intrusion

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, using(), Perpetuum.RequestHandlers.TechTree, foreach(), HandleRequest(), if(), TechTreeDonate()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, Start(), Perpetuum.Threading.Process, RemoveProcess(), AddProcess(), UpdateLoop(), while(), Stop()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationRentHangar(), using(), PerpetuumException()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, if(), GangKick(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, using(), PerpetuumException()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZonePutPlant, using()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, if(), AddKeys(), DeliveryHelper(), Factory(), EnqueueProgressInfo(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, InsurancePayOut(), InsuranceDescription, if(), ToString(), Perpetuum.Services.Insurance, PayOut()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, return(), PerpetuumException(), if(), CalculateFinalResearchTimeSeconds(), EndResearch(), CalculateMaterialAndTimeEfficiency(), LoadItemAndResearchKit()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, SendInsuranceListToCharacter(), InsuranceHelper(), DeleteAndInform(), DeleteInsurance(), if(), return(), IsInsured()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, ILootGenerator, Generate(), GetInfos(), GetGenerators(), Perpetuum.Services.Looting, ISplittableLootGenerator

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, if(), AddProperty(), CreateAndConfigureRcu(), SetupEffect(), Perpetuum.Modules, IndustrialRemoteControllerModule()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, Perpetuum.Containers, PerpetuumException(), GetMaximalQuantity(), CheckCapacityAndThrowIfFailed(), AddItem(), AcceptVisitor(), LimitedCapacityContainer

### Community 777 - "Entity (Community 777)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, RefreshAsync(), catch(), Perpetuum.AdminTool.ViewModels, OnCategoryFilterChanged(), AutoMarketOrdersViewModel(), OnIsLoadingChanged(), Translate()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, PresenceLoad, LoadAllAsync(), LoadZoneSpawnPicksAsync(), Perpetuum.AdminTool.Npc, while(), PresenceRepository()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, Perpetuum.AdminTool.ViewModels, CanRefresh(), foreach(), catch(), OnIsLoadingChanged(), AutoMarketRawMaterialsViewModel(), RefreshAsync()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, SelectPrimaryTarget(), AttackHostile(), Exit(), Perpetuum.Zones.NpcSystem.AI, Enter(), Update(), ToActiveAI()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, return(), IsRobotAllowed(), InitModules(), foreach(), if(), EquipModule(), ChangeModule()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, Perpetuum.RequestHandlers, MineralScanResultDelete, foreach(), if(), HandleRequest(), using()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, if(), GangSetRole(), HandleRequest(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, SetMemberRole(), Perpetuum.Groups.Corporations.Loggers, GetHistory(), CorporationLogger(), Factory(), WriteLogEventToDb()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, Perpetuum, IsAdminOrGm(), IsAnyPrivilegeSet(), IsAny(), return(), switch()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, if(), EffectBuilder(), Build(), foreach(), WithOwner(), WithPropertyModifier(), WithDuration()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, OnCreateClick(), NewTemplateWindow(), OnCancelClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, OnReloadClick(), PackagesView(), Perpetuum.AdminTool.Views, if(), InitializeComponent()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, NeuralyzerModule(), OnAction(), Perpetuum.Modules, if(), foreach()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnItemCountChanged(), OnNameChanged(), OnSeasonCountChanged(), Perpetuum.AdminTool.Packages, OnPropertyChanged()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Perpetuum.AdminTool.Editing, OfNullableInt(), Identifier(), Of(), OfNullableLong()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, Perpetuum.Modules.EffectModules, AddProperty(), CanApplyEffect(), AcceptVisitor(), OnApplyingEffect(), SetupEffect()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, using(), SocialBlockFriend, if(), HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 866 - "Entity (Community 866)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostResearchLab, Perpetuum.Services.ProductionEngine, OutpostRefinery, OutpostRepair, OutpostPrototyper, OutpostMill

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick(), InitializeComponent(), AddNpcLootRowWindow()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, OnAddClick(), OnCancelClick(), InitializeComponent(), AddKeyWindow(), Perpetuum.AdminTool.Views

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, if(), HasActivePresence(), GetAllActivePresences(), GetActivePresence(), ToString(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, OnFirst(), if(), SendMailStatusAsync(), using(), BuildStatusMessage(), ExpiringPBSDockingBase()

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, FirearmWeaponModule(), CheckAccuracy(), AddProperty(), Perpetuum.Modules.Weapons, GetDamageBuilder()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, SetLoots(), SetAlive(), using(), incrementLifeSpan(), if(), PopRelic()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, GetAll(), Insert(), Get(), CharacterFittingPresetRepository(), Perpetuum.Robots.Fitting

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, Position(), EntityDefaultOptions(), Perpetuum.EntityFramework, ToGenxyString(), return()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule(), CreateDeployableItem(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 847 - "Entity (Community 847)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, foreach(), PassiveHackingSAP(), UpdatePlayerScores(), if(), CheckPlayersInRange(), CheckInactivePlayers()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, LoadAsync(), foreach(), SeasonStatisticsViewModel(), Refresh(), Perpetuum.AdminTool.ViewModels

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, GoodiePack, ToDictionary(), if(), for(), Perpetuum.Services.Relay

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.29
Nodes (7): Trade.cs, SendFinishCommand(), Perpetuum.Services.Trading, Factory(), GetItems(), TransferItems(), SetOffer()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository, Insert(), Perpetuum.Zones.Teleporting, GetAll(), UpdateActive()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, ReadMissionInProgressByRecord(), if(), foreach(), for(), FindMyStructure(), switch()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, SendRobotTemplateList(), RobotTemplateRequestHandler(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, using(), HandleRequest(), if(), MissionDeliver(), Perpetuum.RequestHandlers.Missions

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, SaveAs(), ExportScriptViewModel(), if(), Perpetuum.AdminTool.Export, CopyToClipboard()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateDelete(), using(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Production, ProductionInProgressCorporation()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneNpcFlockSet(), PerpetuumException()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, using(), Perpetuum.RequestHandlers.Zone, ZoneForceDeconstruct, HandleRequest(), if()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, Perpetuum.Zones.Intrusion, OnTakeOver(), foreach(), IncrementNpcScore(), OnDamageTaken(), IncrementPlayerScore()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, Perpetuum.Accounting, GetAccessLevel(), IAccountRepository, GetBySteamId(), Get()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, MissionStart(), if(), HandleRequest(), Perpetuum.RequestHandlers.Missions, using()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, MarketFlush(), Perpetuum.RequestHandlers.Markets, using(), HandleRequest(), foreach()

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, HasFlag(), EntityAttributeFlags(), return(), SetFlag(), Perpetuum.ExportedTypes

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, InvalidOperationException(), if(), OpenConnection(), Perpetuum.Tests.Integration.Infrastructure, DatabaseFixture()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneSetLayerWithBitMap(), using()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, Perpetuum.RequestHandlers.Zone, ZoneSetRuntimeZoneEntityName, using(), if(), HandleRequest()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, WithIDGenerator(), action(), FromDictionary(), Factory(), SetHomeRange(), Perpetuum.Zones.NpcSystem.Flocks

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, SetActivePresence(), Perpetuum.Zones.NpcSystem, IsActivePresence(), DeactivatePresence(), INpcPresence

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, GetAllByCharacter(), DeleteFromDb(), Converter, Convert(), Perpetuum.Groups.Corporations.Applications, InsertToDb()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, foreach(), catch(), RefreshFilter(), RebuildPickItems(), OnPropertyChanged(), if()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, foreach(), DrawEnvironmentWithMirrorAndTurns(), using(), CleanEnvironmentFromLayers(), if(), CleanEnvironmentWithMirrorAndTurns()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, GetHighScores(), Perpetuum.Services.HighScores, HighScoreService, where(), UpdateHighScore(), GetCharacterHighScores()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, ProcessNpcThreats(), Perpetuum.Zones.NpcSystem.AI, BodyPullThreatHelper(), if(), Visit()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, while(), LayerFileIO(), if(), foreach(), for(), CreateTerrainDataFilename()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, GetHashCode(), IsBetween(), ToString(), Perpetuum, return(), FromDelta()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, if(), FromRecord(), Perpetuum.Services.MissionEngine.Missions, MissionResolveInfo, InsertToDb()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, foreach(), AddMany(), AddWithStack(), if(), Perpetuum.Services.Looting

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException(), AccountConfirmEmail()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, LoadSettingsFromFile(), foreach(), if(), Perpetuum.Common, SettingsLoader()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), PerpetuumException(), if(), AccountDelete()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, CalculateBufferOffset(), FillBufferWithCurrentAltitude(), return(), ExecuteTerraforming(), if(), DisplaySlopesFromBuffer()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, Perpetuum.Zones.NpcSystem.SapAttackers, CreateFromRecord(), SapAttackersRepository, SapAttackers(), CreateSapAttackersSpawn()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, using(), Perpetuum.RequestHandlers.TechTree, TechTreeResearch, HandleRequest(), foreach()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, SendAllPresetsToCharacter(), using(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), FittingPresetDelete

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, DockingBaseHelper(), CreateUnit(), UnitHelper(), if(), return(), GetAllPublicDockingBases()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, foreach(), Repair(), ItemRepairer, Perpetuum.Items, Visit()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, BaseGetMyItems(), if(), Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, Perpetuum.Services.MarketEngine, ProfitingOwnerSelector, GetProfitingOwner(), Visit(), if()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, if(), BeamBuilder(), WithTargetPosition(), WithSourcePosition(), WithPosition(), WithDuration()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, foreach(), if(), GangRepository(), PerpetuumException(), NotImplementedException(), InsertMember()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcDeleteSafeSpawnPoint, HandleRequest(), using()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, ZoneItemShopList, PerpetuumException(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, using(), ProximityProbeRemove, if(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, ZoneArtifactRepository(), Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), values(), DeleteArtifact()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, for(), DamageToPlantOnArea(), ClearPlantBlocking(), IsPassable(), IsBlocked(), if()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, using(), ProductionRemoveFacility(), if(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, DoBeams(), CheckReinforcements(), if(), ExpireWave(), OnSpawning(), DoSpawning()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, Build(), CombatPrimaryLockSelectionStrategyBuilder(), WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategySelector()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, Perpetuum.Modules.EffectModules, AcceptVisitor(), CanApplyEffect(), OnApplyingEffect(), OnError(), SetupEffect()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, LongIDGenerator(), Perpetuum.IDGenerators, IntIDGenerator(), CreateIntIDGenerator(), CreateLongIDGenerator()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, catch(), ShowPackagesPanel(), OnPropertyChanged(), LoadAsync(), NavigateToSeason(), NewSeason()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): HunterRemoteControllerModule.cs, HunterRemoteControllerModule.cs, CreateAndConfigureRcu(), SetupEffect(), Perpetuum.Modules, HunterRemoteControllerModule(), AddProperty()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, Factory(), Init(), Perpetuum.Services.ProductionEngine, ToDictionary(), WriteToSql(), for()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, ConsumeAmmo(), CoreBoosterModule(), OnAction(), Perpetuum.Modules, if()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, OnEnterZone(), IZoneEffectHandler, AddEffect(), Perpetuum.Zones.Effects.ZoneEffects, RemoveEffect()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, LeaveChannel(), UpdateChannel(), if(), ChannelManager(), foreach(), DiscordIntegrationMessage()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder(), IndustrialPrimaryLockSelectionStrategySelector(), Build(), Perpetuum.Zones.NpcSystem.TargettingStrategies, WithStrategy()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, PBSActiveObjectAction(), Perpetuum.Zones.PBS.Reactors, CoreFromEnergyWell(), ToDictionary(), GetDebugInfo(), FeedWithItems()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.29
Nodes (7): IState.cs, Perpetuum.StateMachines, IState, Create(), _onUpdate(), _onEnter(), _onExit()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.29
Nodes (7): LandMine.cs, if(), GetThis(), UpdateVisibility(), OnDead(), IsDetected(), CheckDeploymentAndThrow()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, Perpetuum.Accounting.Characters, if(), GetCharacterIDs(), foreach(), ToCharacter()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, Perpetuum.Groups.Gangs, RemoveInvite(), GetInvites(), IGangInviteService, AddInvite()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, AcceptVisitor(), ModifyValueByReactorRadiation(), OnError(), AddProperty(), OnAction(), Perpetuum.Modules

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), FittingPresetSave(), HandleRequest(), using()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, using(), Perpetuum.RequestHandlers, ForceDockAdmin(), HandleRequest(), ForceDock

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, PerpetuumException(), if(), MarketGetDefinitionAveragePrice()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, Add(), Update(), TimerList, foreach(), Perpetuum.Timers

### Community 850 - "Entity (Community 850)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, TryGetValue(), ContainsKey(), CopyTo(), Clear(), Contains(), Perpetuum.Collections

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, using(), if(), CorporationHangarSetAccess, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, OnFirstLoaded(), Perpetuum.AdminTool.Views, if(), InitializeComponent(), AutoMarketView()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, using(), CorporationHangarPayRent, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, Perpetuum.Items, LoadPrices(), GetDefaultPrice(), GetAverageWorldPriceByComponents(), GetAveragePrice(), Factory()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, Perpetuum.PathFinders, _calculator(), HeuristicCalculator(), Heuristic(), Calculate()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, if(), AccountGet(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, Perpetuum.Robots.EquipmentSets, Init(), GetThresholds(), IEquipmentSetRepository, GetSetIdsForDefinition()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Start(), IProcess, Stop(), Perpetuum.Threading.Process, Update()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, if(), HandleRequest(), using(), PBSRenameNode, Perpetuum.RequestHandlers.Zone.PBS

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, ItemShop(), UpdateGlobalPurchaseCount(), PerpetuumException(), GetAll(), if(), CheckStanding()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, GetAll(), foreach(), DefaultZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories, if()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, Delete(), Update(), Insert(), DefaultZoneUnitRepository()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, Perpetuum.IO, ReadLayerAsByteArray(), CreatePath(), CreateLayerPath(), MoveLayerFile()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, PerpetuumException(), if(), Perpetuum.RequestHandlers.AdminTools, AccountUnban(), HandleRequest()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, using(), ProductionLineSetRounds(), if(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, using(), Perpetuum.RequestHandlers, PBSSetReimburseInfo, HandleRequest(), if()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, HandleRequest(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, ZoneDrawBlockingByEid()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, UpnpSearcher(), if(), Exception(), catch(), Discover(), foreach()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, foreach(), ZoneDrawBlockingByDefinition(), if(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, LoadAccount(), if(), PerpetuumException(), Perpetuum.RequestHandlers, SignInSteam()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, _flockConfigurationBuilderFactory(), Perpetuum.Zones.NpcSystem.Presences, LoadFlocks(), DirectPresence(), for(), CreateFlockConfigurationBuilder()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, using(), if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetReinforceCounter

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, Perpetuum.RequestHandlers.Intrusion, using(), IntrusionSetDefenseThreshold, HandleRequest(), if()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetNodes(), GetGroupInfos(), TechTreeInfoService, GetPrices(), Perpetuum.Services.TechTree

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, foreach(), CompositeArtifactGenerator(), GenerateArtifacts(), AddGenerator(), Perpetuum.Zones.Artifacts.Generators

### Community 929 - "Entity (Community 929)"
Cohesion: 0.29
Nodes (7): Module.cs, Module(), if(), OnUpdateProperty(), ApplyRobotPropertyModifiers(), AddProperty(), foreach()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, PerpetuumException(), Perpetuum.Items, Activate(), if(), RespecToken

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Perpetuum.Groups.Gangs, if(), Update(), GangInviteInfo(), ForceRemove()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, HandleRequest(), using(), PBSSetStandingLimit, Perpetuum.RequestHandlers.Zone.PBS, if()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Update(), Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, if(), AddOrRefreshExisting(), AwardPseudoThreats()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogger, BuildCommand(), Perpetuum.Groups.Corporations, values(), if()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, GetProperties(), UpdateAllProperties(), ShieldHardenerModule(), Perpetuum.Modules.EffectModules, CreateEffect()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, using(), RemoveAmmo(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, using(), if(), HandleRequest(), SparkTeleportDelete(), Perpetuum.RequestHandlers.Sparks

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, foreach(), Perpetuum.Items, ItemPacker, PerpetuumException(), Pack(), if()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, foreach(), GetWorldTargets(), TeleportWorldTargetHelper(), if(), Perpetuum.Zones.Teleporting

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, while(), VisitLiquidLayer(), VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, VisitOreLayer(), CompareTo()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, GetCommon(), Perpetuum.Services.Sparks.Teleports, GetAllByDockingBase(), ISparkTeleportRepository, GetAllByCharacter()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), BaseListFacilities(), switch()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, foreach(), EnergyStateFactory(), WarmUpEnergyState(), PBSArmorRepairerNode(), if(), ActiveEnergyState()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, GetConstructionAmmoLootOnDead(), Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct(), GetByTargetDefinition(), ComputeAmountOnDeconstruct(), ComputeAmountOnDead()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, GetTeleportDescriptions(), AcceptVisitor(), Perpetuum.Zones.Teleporting, ToDictionary(), if()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Characters, catch(), CharacterCheckNick()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, SeasonDetailView(), while(), InitializeComponent(), OnBackClick(), Perpetuum.AdminTool.Views

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, HandleRequest(), PerpetuumException(), if(), Perpetuum.RequestHandlers.Characters, CharacterRename()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, InvulnerableEffect, if(), Perpetuum.Zones.Effects, OnTick(), OnRemoved()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCloseClick(), PresenceFlocksWindow(), OnReloadClick(), InitializeComponent()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, Factory(), MiningLogEntry, Perpetuum.Zones, Update(), EnqueueMiningLog(), while()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, Perpetuum.Modules, if(), LargeHarvesterModule(), CreateBeam(), catch(), DoHarvesting()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, foreach(), Generate(), Perpetuum.Services.Looting, GetInfos(), CompositeLootGenerator()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, if(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Zone, KioskInfo

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, Convert(), if(), Perpetuum.AdminTool.Common, ConvertBack(), EnumIntConverter

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, Perpetuum.RequestHandlers.Corporations, CorporationSetMembersNeutral(), HandleRequest(), foreach(), using()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, NotifyListeners(), PublishMessage(), lock(), EventListenerService(), catch(), if()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, if(), TerrainLock(), AcceptVisitor(), Equals(), Perpetuum.Zones.Locking.Locks

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, SampleEnvironment(), Perpetuum.Zones.Environments, ListEnvironmentDescriptions(), CollectEnvironmentFromPosition(), IEnvironmentHandler

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, foreach(), Perpetuum.RequestHandlers.Characters, CharacterGetProfiles(), HandleRequest(), if()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, Execute(), foreach(), ExecuteHelper(), DbQuery(), if(), SetParameter()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, Prepare(), TerrainDegradeOperation(), AcceptVisitor(), Perpetuum.Zones.Terrains.Terraforming, DoTerraform()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, switch(), using(), TryGetRobotFromZone(), Perpetuum.RequestHandlers, HandleRequest(), foreach()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), NpcPlaceSafeSpawnPoint, AddSafeSpawnPoint(), using()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Perpetuum, Min(), Average(), Divide(), Max(), DivideTicks()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, HandleRequest(), GetDefinitionConfigUnits(), GetDefinitionConfigDict(), return(), Perpetuum.RequestHandlers

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, IThreatManager, Contains(), Remove(), Clear()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetPlayerOrThrow(), GetPlayer(), GetCharacters(), ToPlayerOrGetOwnerPlayer(), Perpetuum.Zones, SendMessageToPlayers()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, IntrusionScannerAmmo(), if(), Perpetuum.Zones.Scanning.Ammos, AcceptVisitor(), ModifyCycleTime()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileWorldTeleport(), VisitMobileTeleport(), VisitMobileStrongholdTeleport(), Perpetuum.Zones.Teleporting, VisitTeleport()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, IPresenceManager, CreatePresence(), GetPresences(), AddPresence(), Perpetuum.Zones.NpcSystem.Presences

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo(), Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest(), if()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, HandleRequest(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Intrusion, IntrusionSAPGetItemInfo

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, LevelTerraformingOperation(), AcceptVisitor(), if(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, SocialDeleteFriend, if(), HandleRequest(), Perpetuum.RequestHandlers.Socials, using()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Insert(), Delete(), IZoneUnitRepository, Perpetuum.Zones.ZoneEntityRepositories, Update()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, LoadCwData(), CreateCharacterWizardData(), CharacterWizardData(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, SetupEffect(), AcceptVisitor(), Perpetuum.Modules.EffectModules, ArmorHardenerModule, if()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckActiveModules(), CheckFieldTerminalRange(), CheckPvpState(), Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType(), CheckCombatState()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, foreach(), if(), Perpetuum.Zones.Teleporting, SelectMany(), ToDictionary()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, catch(), Perpetuum.RequestHandlers.Markets, MarketGetInfo, foreach(), HandleRequest()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, using(), ProductionInsuranceBuy(), HandleRequest(), Perpetuum.RequestHandlers.Production, if()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, TakeTransportAssignment(), using(), TransportAssignmentTake, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, AnalyseReceivedResponse(), Receive(), Open.Nat.Discovery, ISearcher, Search()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, if(), HandleRequest(), CorporationInviteReply(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, CreateMemberInZone(), ModifyRespawnMultiplier(), Log(), if(), NormalFlock(), RespawnAllDeadNpcs()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, Update(), if(), fixed(), while(), Perpetuum.Threading

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, if(), catch(), HostStateService, Perpetuum.Host, OnStateChanged()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged(), OnTargetDefinitionIdChanged(), OnSelectedPackageChanged(), OnActivityTypeChanged(), InitializeMaterialLists()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, HandleRequest(), CorporationDocumentOpen, foreach(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, GetNoticedUnits(), UpdatePlayerVisibility(), Perpetuum.Zones.ProximityProbes, ProximityProbe, OnUnitsFound(), AcceptVisitor()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Activate(), Perpetuum.Items, Initialize(), ServerWideEpBooster, AddProperty()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, Update(), ToHomeAI(), Enter(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, FillModuleActivators()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, AddInfoToDictionary(), GetUnlockedNodes(), Perpetuum.Services.TechTree, NodeUnlocked(), ITechTreeService

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, ToRetreatCombatDroneAI(), Exit(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, UpdateHostile(), Update()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, ILootService, GetIntrusionLootInfos(), GetNpcLootInfos(), GetFlockLootInfos(), Perpetuum.Services.Looting

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneCleanBlockingByDefinition(), foreach()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, Perpetuum.RequestHandlers.Zone.PBS, if(), HandleRequest(), using(), PBSSetTerritoryVisibility

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Clear(), Remove(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Contains(), IIndustrialValueManager

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, RandomFlockSelector(), SelectRandomFlockByPresence(), foreach(), if(), Perpetuum.Zones.NpcSystem.Presences

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, ZoneStorage, GetNameByZoneId(), Perpetuum.Zones, Get(), return()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, OnCancelClick(), OnCreateClick(), InitializeComponent(), Perpetuum.AdminTool.Views, NewEntityWindow()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, PwdBox_PasswordChanged(), LoginWindow(), Perpetuum.AdminTool.Views, InitializeComponent(), if()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, InsuranceBuy(), if(), InsuraceFacility(), return(), GetInsurancePrice(), foreach()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, foreach(), GetEnumDictionary(), if(), Perpetuum.Zones, DistanceConstants

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator(), Perpetuum.Zones.Artifacts.Generators.Loot, if(), GenerateLoot(), ArtifactLootItems()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), CorporationDropRoles

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, using(), if(), HandleRequest(), CharacterDelete(), Perpetuum.RequestHandlers.Characters

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, SetupEffect(), CalculateCorePerTick(), StealthModule(), Perpetuum.Modules.EffectModules, AddProperty()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, Perpetuum.Tests.Integration.Data, The_insurance_price_recalculation_procedure_exists(), InsuranceQueryTests, The_insurance_prices_query_runs_and_returns_the_expected_columns(), The_insurance_prices_columns_have_the_types_the_code_reads_them_as()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, if(), Dispose(), AnonymousDisposable(), Create(), Perpetuum.Threading

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), PerpetuumException(), FieldTerminalInfo

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, OnPropertyChanged(), HasValue(), if(), TranslationRow, Perpetuum.AdminTool.Translations

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, Perpetuum.Tests.Integration.Infrastructure, The_database_accepts_a_connection(), Writes_are_disabled_unless_explicitly_allowed(), The_connection_string_comes_from_perpetuum_ini(), EnvironmentDiscoveryTests

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, SelectAndStartRandomMission(), SelectAndStartConfigMission(), PerpetuumException(), GetFinishedAndLastMissions(), if(), TriggeredMissionStart()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, for(), ZoneRestoreOriginalGamma, if()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.29
Nodes (7): Logger.cs, Perpetuum.Log, DebugWarning(), Error(), DebugInfo(), Exception(), Logger()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, ArenaRelic, PopRelic(), Perpetuum.Services.Relics.Relics, SetAlive(), if()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, GetArtifactInfo(), GetArtifacts(), IArtifactReader, GetArtifactLoots(), Perpetuum.Zones.Artifacts.Repositories

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, ITradeService, Perpetuum.Services.Trading, AddTrade(), GetTrade(), ClearTrade()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, AcceptVisitor(), ModifyValueByReactorRadiation(), AddProperty(), OnAction(), Perpetuum.Modules, OnError()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, OnFilterChanged(), MatchesFilter(), if(), Perpetuum.AdminTool.ViewModels, CategoryFlagsPickerViewModel()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, catch(), Perpetuum.Data, FindUnsupportedKeywords(), if(), foreach()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, if(), for(), action(), Perpetuum, using()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, CorporationSearch, Perpetuum.RequestHandlers.Corporations, if(), PerpetuumException(), HandleRequest()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, HasDuplicatePointTypes(), RemoveResearchCost(), RemoveEnablerExtension(), if(), RemoveTechTreeRow(), foreach()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, Perpetuum.RequestHandlers, HandleRequest(), ItemShopList(), if(), PerpetuumException()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, RemoveInvitesByGang(), Perpetuum.Groups.Gangs, GetInvite(), foreach(), if()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, GathererModule(), Perpetuum.Modules, OnGathererMaterial(), if(), CalculateEp()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, catch(), ReloadAsync(), PresenceFlocksViewModel(), Perpetuum.AdminTool.ViewModels, foreach()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, RobotTemplateSlotViewModel(), CategoryFlagsMask(), OnModuleDefinitionChanged(), PopulateModulePicks(), Perpetuum.AdminTool.ViewModels, while()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Add(), Perpetuum.AdminTool.Editing, Clear(), ChangeQueue, AddNewEntityName()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetType(), SetTargetZone(), TeleportDescriptionBuilder(), SetSourceTeleport(), SetTargetTeleport(), SetSourceZone()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, InsertAveragePrice(), GetBaseEid(), GetAveragePriceByMarket(), CreateCollector(), Perpetuum.Services.MarketEngine, IsVisible()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, MissionFlush(), Perpetuum.RequestHandlers.Missions, using(), foreach(), HandleRequest()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, if(), CoTEffect, OnTick(), SetCorePerTick(), Perpetuum.Zones.Effects

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, if(), OnLoaded(), EconomyInsuranceView(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, Perpetuum.AdminTool.Views, await(), OnFirstLoaded(), InitializeComponent(), EconomyNicFlowView()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ActivityTypeOption(), if(), ValidateStep1(), foreach(), ScoringModeOption(), OnPropertyChanged()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, cast(), GetAll(), FlockConfigurationRepository(), Delete(), GetAllByPresence(), if()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Save(), Load(), Perpetuum.AdminTool.Settings, AppSettingsStore, if()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, PerpetuumException(), Perpetuum.Common.Loggers, BuildCommand(), Log(), if()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, Stop(), RemoveInvite(), Perpetuum.Groups.Gangs, OnGangDisbanded(), foreach(), GetInvites()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, foreach(), CleanupAllAttackers(), if(), SpreadAggro(), NpcReinforcementSpawner(), UpdateAggro()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, using(), AddSafeSpawnPoint(), NpcAddSafeSpawnPoint, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, if(), using(), ProximityProbeRegisterSet(), HandleRequest(), Perpetuum.RequestHandlers

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, ProductionLineStart(), HandleRequest(), if(), Perpetuum.RequestHandlers.Production, using()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, UnlockSpark(), CreateSparksListMessage(), SetSparkState(), CreateUnlockedSparkFromRecord(), if(), SparkHelper()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost(), using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Extensions

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, Perpetuum.Zones, Factory(), EnqueueHarvestLog(), HarvestLogEntry, while(), Update()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, foreach(), PlaceOneType(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, SendDrawFunctionFinished(), GenerateRandomPointsOnly()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, HandleRequest(), if(), PerpetuumException(), AccountBan(), Perpetuum.RequestHandlers.AdminTools

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, PerpetuumException(), HandleRequest(), AccountOpenCreate(), if(), Perpetuum.RequestHandlers.AdminTools

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, ReloadRegistration(), CharactersRegisterHelper(), GetMaxRegisteredCount(), Perpetuum.Zones.PBS, GetRegisteredCharacters()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder(), IndustrialPrimaryLockSelectionStrategySelector(), Create()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, PerpetuumException(), Perpetuum.RequestHandlers.Zone, ZoneDecorSet, if(), HandleRequest()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, Perpetuum.Zones, CylinderIntersection(), LineOfSight(), GetAltitude(), for(), LOSResult

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, Perpetuum.RequestHandlers.Gangs, PerpetuumException(), GangInvite(), if(), HandleRequest()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, foreach(), catch(), ZoneDrawAllDecors, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 940 - "Entity (Community 940)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, Enter(), ToRetreatCombatDroneAI(), ToAttackCombatDroneAI(), ToGuardCombatDroneAI(), Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, foreach(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, if(), OnSpawned(), OnPresenceExpired()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, Perpetuum.Zones.NpcSystem, if(), NpcBossInfoBuilder(), GetBossInfoByFlockID(), CreateBossInfoFromDB()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TryUseStrategy(), CombatPrimaryLockSelectionStrategyBuilder(), Create()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), HandleRequest(), NpcSetSafeSpawnPoint

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, if(), Factory, Perpetuum, RegisterCreator(), TryCreate()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, IsAdmin(), Perpetuum.Services.Channels.ChatCommands, IsAdminCommand(), TryParseAdminCommand(), CommandDelegate(), commandMethod()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, GetMyKillReports, Perpetuum.RequestHandlers, HandleRequest(), return(), switch()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow(), OnOkClick(), OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, _onNext(), AnonymousObserver(), Perpetuum.Reactive, _onCompleted(), _onError()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, ToString(), Perpetuum, Message(), ToBytes(), Parse()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, foreach(), ChannelCreateForTerminals(), if(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 883 - "Entity (Community 883)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, RiftSpawnPositionFinder(), Perpetuum.Services.RiftSystem, while(), Update(), OnRiftRemovedFromZone(), if()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, NodeUnlocked(), CachedTechTreeService(), Perpetuum.Services.TechTree, AddInfoToDictionary(), GetUnlockedNodes()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, Perpetuum.Zones.Effects, if(), Arm(), IsArmed(), Detonate()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, Perpetuum.AdminTool.Views, ConfirmSqlWindow(), InitializeComponent(), OnConfirmClick(), OnCancelClick()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow(), InitializeComponent(), OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, GetHighScores(), GetCharacterHighScores(), Perpetuum.Services.HighScores, IHighScoreService, UpdateHighScore()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, if(), GetCurrentDayTime(), Subscribe(), Perpetuum.Services.Daytime, OnSubscribe(), Update()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, Perpetuum.Services.ProductionEngine.ResearchKits, GetCalibrationDefaults(), if(), IsMatchingWithItem(), RandomResearchKit()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Commit(), Prepare(), InDoubt(), Perpetuum.Data, _onCommit(), Rollback()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, HandleRequest(), if(), MissionReset(), using(), Perpetuum.RequestHandlers.Missions

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, using(), ForceFactionStandings(), HandleRequest(), Perpetuum.RequestHandlers.Standings, foreach()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, Perpetuum.Services.MissionEngine.MissionStructures, Kiosk(), GetKioskInfo(), AcceptVisitor(), if()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, Check(), if(), Argument(), Perpetuum, PerpetuumException()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Zone, catch(), ZoneDrawDecorEnvByDef

### Community 892 - "Entity (Community 892)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, IIPAddressesProvider, Open.Nat.Utils, GatewayAddresses(), DnsAddresses(), UnicastAddresses()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, PollAnswer, using(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, Enter(), Update(), ToHunterPatrolAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterRetreatAI(), ToHunterSelfDestructAI()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, if(), CorporationDocument(), CorporationDocumentConfig(), foreach(), DeleteAllRegistered(), ToDictionary()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, Advance_SimpleTarget(), MissionTargetInProgress(), PerpetuumException(), AdvanceTarget_WithQuantity(), if(), WriteSuccessLog()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, ArmorRepairerBaseModule(), ArmorRepairModule(), UpdateProperty(), AcceptVisitor(), Perpetuum.Modules, AddProperty()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, using(), if(), InvokeAsync(), SoapClient(), GetWebResponse()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateList(), RobotTemplateList()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, if(), Shutdown(), Perpetuum.AdminTool, OnStartup()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), EnableSelfTeleport()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToSimpleDictionary(), MassMail, ToDetailedDictionary(), Perpetuum.Services.Mail

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, EPBonusEventService(), Dispose(), using(), Init(), if()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Update(), ToEscortIndustrialDroneAI(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, GetAggregateFields(), LoadAggregateInfos(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, AutoMarketStatisticsViewModel(), CanRefresh(), Translate(), Perpetuum.AdminTool.ViewModels, RefreshAsync()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), FittingPresetList, HandleRequest()

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, HandleRequest(), ExtensionFreeAllLockedEpByCommand(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, if(), GangInviteService(), AddInvite(), Start(), Update()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, Update(), ToHunterPatrolAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterRetreatAI()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, using(), MailDelete

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, AddPresence(), if(), PresenceManager(), CreatePresence(), foreach()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockReader, Init(), GetByPresence()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, Perpetuum.Zones.NpcSystem.Reinforcements, INpcReinforcementsRepository, CreateNpcBossAddSpawn(), CreateOreNPCSpawn()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, ToString(), DirectPresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences, PresenceConfiguration()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.33
Nodes (6): Observer.cs, Dispose(), OnError(), Observer, Subscribe(), Perpetuum.Reactive

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, foreach(), return(), Update(), if(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, Perpetuum, IsNullOrEmpty(), if(), foreach()

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetCharacterDefaultExtensions(), GetEnablerExtensions(), GetAllRaceExtensions(), if(), ExtensionReader()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, foreach(), HasAccess(), if(), CheckAllowedTypesForAddAndThrowIfFailed(), return()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, Perpetuum.Services, DoRefresh(), ArtifactRefresher, Update()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, GetStaticZoneEffects(), CreateZoneEffectFromRecord(), catch(), Perpetuum.Zones.Effects.ZoneEffects

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), if(), MaxLockedTargetsProperty()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Size(), Perpetuum.Collections.Spatial, Grid, CalculateGridSize()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.33
Nodes (6): StackTo.cs, Perpetuum.RequestHandlers, HandleRequest(), StackTo, foreach(), catch()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, ApplyBlobPenalty(), UpdateBlob(), Perpetuum.Zones.Blobs, IBlobHandler

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, Perpetuum.AdminTool.AutoMarket, OnCreateBuybackOrdersChanged(), OnCreateSellOrdersChanged(), OnAmountChanged()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, RequestHandlerProfiler(), IRequestHandler, HandleRequest(), Perpetuum.Host.Requests

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, PrintDebug(), IsInAssignment(), if(), GetLootItems(), foreach()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, HandleRequest(), using(), MissionStartFromZone(), Perpetuum.RequestHandlers.Zone

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, Reprocessor(), ReprocessQuery(), RealMaxSlotsPerCharacter(), CollectReprocessSession(), if()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Standings, StandingList()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, using(), HandleRequest(), ForceStanding(), Perpetuum.RequestHandlers.Standings

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, foreach(), AlarmSwitch(), RegisteredPlayer(), OnPeriodOver(), if()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, using(), TransportAssignmentSubmit, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLootItems(), if(), RelicLootGenerator(), RelicLoot(), GetLootItemBuilder()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, IArtifactRepository, Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), DeleteArtifact()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, GetNodes(), Perpetuum.Services.TechTree, GetGroupInfos(), CachedTechTreeInfoService()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, FlockSummary, FlockLoad, Perpetuum.AdminTool.Npc, LoadByPresenceAsync(), LoadAllAsync()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using(), PBSSetEffect

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, PBSGetTerritories, Perpetuum.RequestHandlers.Zone.PBS, GenerateTerritoryDictionary(), foreach(), HandleRequest()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetReinforceOffset

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), PBSSetConnectionWeight, HandleRequest()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSFeedItemsHander, using(), HandleRequest()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), CorporationDocumentCreate

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, using(), RobotTemplateBuild(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, GateDeployer(), CheckBlockingAndThrow(), Deploy(), Perpetuum.Zones.Gates

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, if(), CheckEnablerEffect(), DrillerModule(), DoExtractMinerals(), foreach()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, TryGetMiningAmmoModifier(), Perpetuum.Modules, AddProperty(), ApplyMiningAmountModifier(), CalculateValue()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, OnPBSStartFacility(), catch(), using(), Perpetuum.Services.ProductionEngine.Facilities, OnPBSStopFacility()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, HandleRequest(), TransportAssignmentGiveUp, Perpetuum.RequestHandlers.TransportAssignments, using()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, TryAdd(), OnPropertyChanged(), foreach(), catch(), if()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, ApplyEffectModifiers(), switch(), CalculateValue(), Perpetuum.Modules.ModuleProperties, GetValueByPlantType()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, using(), TransportAssignmentDeliver, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, while(), using(), HandleRequest(), foreach(), Perpetuum.RequestHandlers

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, GetStanding(), GetStandingForDefaultCorporations(), SendStandingToDefaultAlliances(), Perpetuum.Services.Standing, GetStandingForDefaultAlliances()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.33
Nodes (6): Zone.cs, MeasureUpdate(), UpdateSessions(), if(), UpdateUnits(), foreach()

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, ToDictionary(), UnlockedSpark(), if(), Perpetuum.Services.Sparks

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, PseudoThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, Update(), RefreshThreat()

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter(), ToRetreatIndustrialDroneAI(), ToGatheringIndustrialDroneAI(), Update()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, if(), toDictionary(), TrackedMail, Perpetuum.Services.Mail

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, OnCloseClick(), InitializeComponent(), Perpetuum.AdminTool.Views, ExportScriptWindow()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Generate(), Perpetuum.Zones.Terrains, IsPassable(), while(), Build()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, switch(), ColoredConsoleLogger(), Perpetuum.Log.Loggers, Log()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, ToDictionary(), Perpetuum.Services.ItemShop, CheckGlobalLimit(), CreateTargetItem(), RemoveFromContainer()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, RemoveMissionStructure

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, ZoneCopyGroundType(), for(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterList(), foreach()

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository(), while(), LoadAllAsync(), Perpetuum.AdminTool.Templates

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationHangarSetName

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, AcceptVisitor(), LimitedBoxContainer, Perpetuum.Containers, if()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionUpgradeFacility, using(), HandleRequest()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, using(), IntrusionSAPSubmitItem

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, PlantRule(), CheckConsistency(), GetBlockingHeight(), ToString(), return()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, CustomRiftConfigReader(), CustomRiftConfig(), Destination(), if(), GetById()

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, foreach(), Perpetuum.Services.Sparks, SparkExtensionsReader, GetAllBySparkID()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, Perpetuum.Services.Social, ToString(), ToDictionary(), FriendInfo()

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, using(), ProductionLineCalibrate(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, SpawnRift(), FindSpawnPosition(), PvpRiftSpawnPositionFinder(), RiftManager(), PveRiftSpawnPositionFinder()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, CorporationDocumentDelete, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, DefinitionConfig(), Perpetuum.EntityFramework, ToDictionary(), if()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, IRelayStateService, ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay, SendStateToClient()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, GetInfos(), Generate(), Perpetuum.Services.Looting, NullLootGenerator

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, IsHostile(), Kill(), IndustrialTurret(), EjectCargo(), if()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, AnonymousBuilder(), Build(), Perpetuum.Builders, builder()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, AcceptVisitor(), TileScannerAmmo(), if(), Perpetuum.Zones.Scanning.Ammos

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, OneTileScannerAmmo, Perpetuum.Zones.Scanning.Ammos, AcceptVisitor(), if()

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.33
Nodes (6): Channel.cs, if(), GetMember(), Channel(), SendToAll(), SendToOne()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.33
Nodes (6): Layer.cs, Layer(), OnAreaUpdated(), OnUpdating(), OnUpdated(), for()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, using(), Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelCreate()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, MatchesFilter(), AddSetMemberViewModel(), foreach(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentCancel, HandleRequest(), using()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, Perpetuum.RequestHandlers.Characters, foreach(), HandleRequest(), CharacterNickHistory

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, if(), HandleRequest(), CorporationDeleteMyApplication, Perpetuum.RequestHandlers.Corporations

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Delete(), Perpetuum.Robots.Fitting, if(), Update(), Insert()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, SlopeLayer(), for(), CheckSlope(), UpdateSlopeByArea(), UpdateSlope()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, VisitLiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, LayerVisitor, MineralLayerVisitor, VisitGravelLayer()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, HandleMessage(), DiscordIntegrationHandler(), Perpetuum.Services.EventServices.EventProcessors, if()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, GetEffect(), Perpetuum.Services.EventServices.EventProcessors, TryGetGameTimeMessage(), HandleMessage(), TryGetWeatherMessage()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, Perpetuum.RequestHandlers.Markets, MarketStateRequestHandler(), HandleRequest(), GetMarketState()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, using(), CorporationTransfer, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, CorporationSetColor, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, LootInfo(), Perpetuum.Items, Gift(), Open()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, if(), foreach()

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, ToDictionary(), ToString(), randomQuantity(), Perpetuum.Items, GetHashCode()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update(), Enter(), ToEscortIndustrialDroneAI(), ToRetreatIndustrialDroneAI()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, Perpetuum.Zones.Intrusion, StabilityBonusThreshold(), ToString(), ToDictionary()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Validate(), ToDictionary(), Build(), Perpetuum.Items.Templates, Create()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, HandleRequest(), YellowPagesSubmit(), if(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, HandleRequest(), CharacterIsOnline(), if(), Perpetuum.RequestHandlers.Characters

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, HandleRequest(), CorporationRename(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, MissionSpotUpdate

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, Perpetuum.RequestHandlers, using(), BaseSelect, HandleRequest()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, using(), HandleRequest(), EquipAmmo(), Perpetuum.RequestHandlers

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, Perpetuum.RequestHandlers.Corporations, CorporationCreate(), foreach(), HandleRequest()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, RunTask(), Update(), FindNextRoamingPosition(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, IsAllNotIdle()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneNpcFlockSetParameter

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, PBSFeedableInfo, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, if()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, Perpetuum.Items.Templates, CachedRobotTemplateReader(), Init(), GetAll()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), Ping

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, HandleRequest(), CorporationVoteStart, using(), Perpetuum.RequestHandlers.Corporations

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader, Perpetuum.Items, GetByDefinition(), Init()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools, AccountCreate()

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, AcceptVisitor(), if(), DirectionalScannerAmmo, Perpetuum.Zones.Scanning.Ammos

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, Perpetuum.RequestHandlers.Characters, CharacterSettingsGet, if(), HandleRequest()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ProductionDecalibration(), ProductionComponent(), Init(), ItemResearchLevelFilter(), Perpetuum.Services.ProductionEngine

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, DecorHandler(), catch(), SetDecor(), return(), if()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, catch(), if(), Stop(), Perpetuum.Threading.Process, Start()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, Perpetuum.Modules, AddProperty(), OnAction(), OnError(), AcceptVisitor()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, EffectPacketBuilder(), if(), Perpetuum.Zones.Effects, Build()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, AddProperty(), Perpetuum.Zones.RemoteControl, RemoteControlledUnit, Initialize()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, GetTargetsByPosition(), if(), FieldReactorStabilizerEffectGenerator(), AddProperty(), ApplyFieldEffect()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), ProximityProbeSetName()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.33
Nodes (6): Behavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, Create(), RemoteControlledTurretBehavior(), switch(), AggressiveBehavior()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, GetOrAddCorporation(), HandleCorporationCommand(), Perpetuum.Groups.Corporations, switch(), Factory()

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, if(), MissionArtifactGenerator(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, GetCredit(), ICharacterCreditService, SetCredit(), Perpetuum.Accounting.Characters

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, MissionGetOptions(), Perpetuum.RequestHandlers.Missions, if(), HandleRequest()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, WallHealerDeployer(), return(), InitMedicine(), if(), DecreaseMedicineAmount()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, ToString(), Perpetuum.Zones.NpcSystem.ThreatManaging, Threat(), Multiply()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, ProcessDamage(), lock(), OnRequipUnit(), if(), DamageProcessor()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, if(), ZoneClearWalls, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, using(), ExtensionReset

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, CanDeploy(), AreaBombDeployer(), Perpetuum.Deployers, if()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ToDictionary(), ForceConfirmEmail(), Perpetuum.Accounting, Account

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadAggregateFieldsAsync(), Perpetuum.AdminTool.EquipmentSets, LoadThresholdsAsync(), LoadAllSetsAsync(), LoadMembersAsync()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, while(), ToEnumerable(), Perpetuum.Data, return()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, LoadAllAsync(), while(), Perpetuum.AdminTool.Loot, NpcLootRepository()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, GetBeamDelay(), GetBeamByDefinition(), Perpetuum.Zones.Beams, if()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, DeleteArtifact(), TrainingZoneArtifactRepository, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, GetValue(), Perpetuum.Zones.Terrains, IAltitudeLayer, GetAltitude(), return()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, using(), HandleRequest(), GiftOpen(), Perpetuum.RequestHandlers

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), GetZoneConfigDictionary(), GetZoneInfo()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, GetNews, HandleRequest(), Perpetuum.RequestHandlers, if()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, Perpetuum.RequestHandlers.Characters, if(), CharacterTransferCredit, HandleRequest()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, HandleRequest(), CorporationBulletinModerate(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, NullMovement, Update(), Perpetuum.Zones.Movements, Start()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneMakeGotoXY(), foreach()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, Perpetuum.RequestHandlers.Zone, ZoneKillNPlants, HandleRequest(), if()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, if(), foreach(), SaveToDb(), return(), PBSEnergyWell()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, HandleRequest(), ZoneSampleDecorEnvironment, using(), Perpetuum.RequestHandlers.Zone

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), AddReader(), CompositeArtifactReader()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, if(), HandleRequest(), ProductionHistory, Perpetuum.RequestHandlers.Production

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti(), HandleRequest(), using(), Perpetuum.RequestHandlers.Production

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, DelegateLogEventFormatter(), Format(), Perpetuum.Log.Formatters, _formater()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.33
Nodes (6): Guard.cs, Open.Nat.Utils, IsTrue(), ArgumentNullException(), IsInRange(), IsNotNull()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Perpetuum.Units, UnitPropertiesUpdatePacketBuilder(), foreach(), Build()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionUnrepairItem

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, DoGiveExtensionPointsToAccounts(), Update(), WasExtensionPointsCheckToday(), Perpetuum.Services.ExtensionService, GiveExtensionPointsService

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, ITaggable, GetTagger(), Tag(), Perpetuum.Units

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, HandleRequest(), PBSBreakConnection, using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, Perpetuum.RequestHandlers, HandleRequest(), ItemCountOnZone(), if()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, if()

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), ToRetreatCombatDroneAI(), ToEscortCombatDroneAI()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, MissionSpotPlace

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, if(), foreach(), Perpetuum.Robots, RobotSetup()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, MailUsedFolders, Perpetuum.RequestHandlers.Mails, if(), HandleRequest()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), MineralScanResultUploadFromItem

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, MassMailDelete, HandleRequest(), Perpetuum.RequestHandlers.Mails, using()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, Perpetuum.RequestHandlers.Markets, foreach(), MarketCleanUp(), HandleRequest()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, Exit(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), ReturnToHomePosition(), Update()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), GetRifts

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Perpetuum.Services.Relay, Update(), ServerInfoService(), if()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo, if(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionEnabler(), HandleRequest(), foreach()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, if(), Perpetuum.Bootstrapper.Modules, Load(), RelicsModule

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, HandleRequest(), CorporationHangarFolderSectionCreate(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationHangarLogClear, HandleRequest()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, RedeemableItemActivate(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, AddProperty(), GangModule(), Perpetuum.Modules, SetupEffect()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, Perpetuum.RequestHandlers.Production, ProductionRefine(), HandleRequest(), using()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionStructureTarget(), Visit_MissionTarget(), Visit_MissionTargetRunsOnZone(), Visit_RandomMissionTarget(), Visit_MissionTargetProduction()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, Perpetuum.RequestHandlers.Production, using(), ProductionRepair(), HandleRequest()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, WithinRangeOfNPCBase(), InitStateMachine(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, GrowingNPCBasePresence()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, Perpetuum.RequestHandlers.Zone, Dock, HandleRequest(), using()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarListAll()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelLeave()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, HandleRequest(), BaseGetInfo(), Perpetuum.RequestHandlers, if()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Gangs, GangInfo()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, Perpetuum.RequestHandlers.Characters, CharacterSetNote, if(), HandleRequest()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.33
Nodes (6): Wallet.cs, GetBalance(), OnCommited(), Perpetuum.Wallets, Wallet(), ToString()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, HandleRequest(), Perpetuum.RequestHandlers, EpForActivityDailyLog, foreach()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve, Perpetuum.RequestHandlers.TransportAssignments, using(), HandleRequest()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, using(), HandleRequest(), StackSelection, Perpetuum.RequestHandlers

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Enter(), ToActiveAI(), TurretAI(), Update(), Perpetuum.Zones.NpcSystem.AI

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, foreach(), Perpetuum.Groups.Corporations, Update(), VolunteerCEOProcessor()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationHangarLogSet, HandleRequest()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, UpdateControlInfoWithinRange(), ProcessCircleHardEdge(), using(), for(), if()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, if(), Perpetuum.Zones.PBS, PBSObjectSaver(), Update()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, LongToForegroundConverter, ConvertBack(), Convert(), Perpetuum.AdminTool.Common

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, Perpetuum.RequestHandlers.Production, ProductionReprocess(), HandleRequest(), using()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Perpetuum.Players, Build(), ErrorPacketBuilder(), Packet()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, IN(), LoadAsync(), Perpetuum.AdminTool.NewItem, LoadCloneExtendedAsync(), for()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, Perpetuum.RequestHandlers.Mails, using(), MassMailOpen, HandleRequest()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, Perpetuum.RequestHandlers, if(), ZoneSOS(), HandleRequest()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, switch(), GenxyException(), CanUse(), PerpetuumException(), if()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, ICharacterExtensions, Get(), Remove(), Perpetuum.Services.ExtensionService

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, using(), RedeemableItemList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, Perpetuum.RequestHandlers, HandleRequest(), RequestStarterRobot, using()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, FindContainerOrThrow(), Perpetuum.Zones, foreach(), FindContainer(), ZoneExtensions

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, HandleRequest(), using(), ZoneSampleEnvironment, Perpetuum.RequestHandlers.Zone

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, TrainingRewardBuilder(), Build(), Perpetuum.Zones.Training.Reward, if()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingRewardRepository(), TrainingReward(), Perpetuum.Zones.Training.Reward, GetAllRewards()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, GetGroupInfos(), Perpetuum.Services.TechTree, ITechTreeInfoService, GetNodes()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, TransferData(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, ToInactiveAI(), InactiveAI(), Enter(), Perpetuum.Zones.NpcSystem.AI

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, ZoneItemShopBuy, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, if(), ZoneHealAllWalls, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, Perpetuum.Zones.Terrains, ITerrain, GetLayerByType(), GetMaterialLayer()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, fixed(), Perpetuum.Network, catch(), SetKeepAlive()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, OnConnectionCreated(), OnSave(), Perpetuum.Zones.PBS.ProductionNodes, AddToDictionary(), Init()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, GetTeleportDescriptions(), ToDictionary(), Activate(), AcceptVisitor(), Perpetuum.Zones.Teleporting

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, Perpetuum.Services.Social, GetCharacterSocial(), SocialService, if()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, if(), WriteLogToDb(), ParseAdminCommand(), TryInvokeCommand(), AdminCommandRouter()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetMessage(), Perpetuum.Services.EventServices.EventMessages, NpcMessage(), GetPlayerKiller()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, using(), SelectActiveRobot(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, FiniteStateMachine, ChangeState(), Update(), Perpetuum.StateMachines

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, HandleRequest(), TrashItems(), using(), Perpetuum.RequestHandlers

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, ProductionPrototypeStart(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, PBSActiveObjectAction(), LazyInitCycleTime(), OnUpdate(), PBSActiveObject(), Perpetuum.Zones.PBS

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, if(), Perpetuum.RequestHandlers.Production, ProductionInProgressHandler(), HandleRequest()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, Perpetuum.Zones.Terrains, LayerAreaUpdated(), INotifyLayerUpdated, LayerUpdated()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, return(), Create(), DefaultSystemContainer, Perpetuum.Containers.SystemContainers

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, if(), Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), Visit()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, if(), BuildConnectionString(), ConnectionSettings, Perpetuum.AdminTool.Settings

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, CharacterTransactionLogger, BuildCommand(), if(), Perpetuum.Accounting.Characters

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, for(), WriteHexInteger(), WriteChar(), GenxyWriter(), if()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, Perpetuum.Log.Loggers, foreach(), CompositeLogger(), Log()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, if(), for(), IsValidPosition(), Perpetuum.Zones.Terrains

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactReader, Artifact()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, OnStateChanged(), OnAction(), AcceptVisitor(), CanApplyEffect(), Perpetuum.Modules.EffectModules

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, ProductionSpawnCPRG, using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, SetupEffect(), DetectionModule(), AddProperty(), Perpetuum.Modules.EffectModules

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, IPresenceConfigurationReader, Get(), Perpetuum.Zones.NpcSystem.Presences, GetAll()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails, MailOpen

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, if(), UseItemVisitor(), Perpetuum.RequestHandlers.Zone, Visit()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Convert(), _converter(), Perpetuum.Converters, DelegateConverter()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, Contains(), Perpetuum.Collections, GetEnumerator(), LazyLookup()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, if(), Perpetuum.Services.MarketEngine, MarketAveragePriceEntry(), LoadAveragePrice()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, IRoamingPathFinder, FindNextRoamingPosition(), FindSpawnPosition()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, if(), PopulatePicks(), RebuildSlots(), foreach(), LoadFromGenxy()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, Perpetuum.RequestHandlers.Mails, MailMoveToFolder, using(), HandleRequest()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, if(), IsPassed(), Perpetuum.Timers, GlobalTimer()

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionTest()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, using(), SetRobotTint, Perpetuum.RequestHandlers, HandleRequest()

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToString(), ExtensionInfo(), ToDictionary(), Perpetuum.Services.ExtensionService

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Build(), GetWreckBeamType(), Perpetuum.Units, WreckBeamBuilder()

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, Perpetuum.RequestHandlers.Extensions, ExtensionHistory(), GetExtensionHistory(), HandleRequest()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, using(), Perpetuum.RequestHandlers.Zone, ZoneDecorLock, HandleRequest()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, if(), AcceptVisitor(), ArtifactScannerAmmo()

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, Perpetuum.RequestHandlers, using(), UpdateNews, HandleRequest()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, using(), ZoneUploadScanResult(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, HandleRequest(), GoodiePackRedeem(), using(), Perpetuum.RequestHandlers

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionAbort(), using()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, GetThis(), GetVisibleUnits(), UpdateVisibility(), if(), CreateInfoDictionaryForProximityProbe()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, Find(), CheckResult(), Perpetuum.Zones.Finders.PositionFinders, GetRandomPos(), FindClosestWalkable()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, CalculateValue(), IsRelated(), Perpetuum.Modules.ModuleProperties, foreach(), AddEffectModifier()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Perpetuum.Items, Unpack(), ItemUnpacker, Visit()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Perpetuum.Zones.Scanning.Scanners, Factory(), Scanner(), OnMineralScanned()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, MineralScanResultCreateItem, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, DelegateLogger(), Log(), Perpetuum.Log.Loggers, _logger()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, Perpetuum.Items, TryGetPropertyModifier(), IPropertyModifierCollection, GetPropertyModifier()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, using(), Init(), catch(), if(), RecalculatePricesAndRenewOrders()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, Log(), lock(), Clear(), Perpetuum.Tests.Fakes

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, TechTreeGetLogs, Perpetuum.RequestHandlers.TechTree, if(), HandleRequest()

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, WarmUpenergyState(), ActiveEnergyState(), EnergyStateFactory(), if(), PBSFacilityUpgradeNode()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), SendReimburseInfo(), PBSGetReimburseInfo

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, Activate(), GetTeleportDescriptions(), Perpetuum.Zones.Teleporting, AcceptVisitor(), ToDictionary()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, using(), Perpetuum.RequestHandlers.Gangs, GangCreate(), HandleRequest()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus, Perpetuum.RequestHandlers.Intrusion, using(), HandleRequest()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, using(), JumpAnywhere(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, WriteLog(), PBSConnection(), if(), GetHashCode(), AddWeight()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, ItemScannerModule(), HandleOffensivePVPCheck(), BuildScanResultPacket(), ScanItems(), Perpetuum.Zones.Scanning.Modules

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, foreach(), ZoneDisplayMissionRandomPoints()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, Perpetuum.Units.DockingBases, UndockSpawnPositionSelector, Visit(), SelectSpawnPosition()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Point(), Perpetuum, GetRandomPosition(), GetCenter(), Ground()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, catch(), StopProcess(), if(), ProcessManager(), foreach()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckPvpState(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType(), CheckCombatState()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, Perpetuum.Items, CalibrationProgramCapsule(), Activate(), CalibrationCapsuleRecord()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, Exception_is_recorded_as_an_exception_event(), RecordingLoggerTests(), Info_is_recorded(), Perpetuum.Tests.Unit

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, CopyAreaToByteArray(), Perpetuum.Zones.Terrains, CopyFromStreamToArea(), IUpdateableLayer

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, PerpetuumException(), if(), SparkTeleportRepository(), CreateFromRecord(), NotImplementedException()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Add(), IBeamService, Clear(), Perpetuum.Zones.Beams

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Perpetuum.Robots.Fitting, CorporationFittingPresetRepository(), Get(), GetAll()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, ChangeModule(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, if(), Perpetuum.RequestHandlers, PollGet, HandleRequest()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, Perpetuum.Accounting.Characters, CharacterCreditService, SetCredit(), GetCredit()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, MissionResolveTest(), if(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, OnValidate(), ToDictionary(), OnBuild(), CreateFromDictionary(), Perpetuum.Items.Templates

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionFreeLockedEp()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, MarketInsertStats, HandleRequest(), using(), Perpetuum.RequestHandlers.Markets

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, HandleRequest(), AddNews, using(), Perpetuum.RequestHandlers

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, MissionAdminListAll(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Missions

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, Dispose(), PlayerMoveCheckQueue(), if(), catch(), PlayerMoveChecker()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, SetComponents(), RandomCalibrationProgram(), CollectComponentsFromMission(), if(), foreach()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, ToEnumerable(), return(), for(), GetNames(), if()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, LogExceptions(), if(), Perpetuum, catch()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, TrainingKillSwitch, Perpetuum.Zones.Training, if(), UseItem()

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionCategoryList(), LoadExtensionCategories()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, HandleRequest(), PBSNodeInfo, Perpetuum.RequestHandlers.Zone.PBS, if()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.33
Nodes (6): SessionID.cs, int(), GetHashCode(), if(), ToString(), Perpetuum.Services.Sessions

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, using(), MissionAdminTake(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, Perpetuum.RequestHandlers.Production, using(), HandleRequest(), ProductionResearch()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), ZoneDrawDecorEnvironment

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, LoadAutoMarketRowsAsync(), LoadCategoryRowsAsync(), while(), var(), Perpetuum.AdminTool.Economy

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, Perpetuum.Zones.Terrains.Materials, ToItem(), ItemInfo(), MaterialInfo

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, CorporationDocumentTransfer, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, HandleRequest(), CorporationForceInfo, Perpetuum.RequestHandlers.Corporations, using()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, ITeleportStrategyFactories, Perpetuum.Zones.Teleporting.Strategies, DoTeleport(), ITeleportStrategy

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, using(), CorporationPayOut, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, HandleRequest(), using(), ProductionCancel(), Perpetuum.RequestHandlers.Production

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, ItemPropertyModifier(), switch(), if(), Create(), Modify()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, using(), HandleRequest(), MarketTaxChange, Perpetuum.RequestHandlers.Markets

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, AffectOutpostStability(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), if()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, MassMailSend, Perpetuum.RequestHandlers.Mails, using(), HandleRequest()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, Create(), IContainerAccessChecker, switch(), Perpetuum.Containers, CheckDockedState()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationVoteSetTopic, HandleRequest()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, CheckTargetForForgeAndThrowIfFailed(), GetDynamicTemplateDefinition(), IsDefinitionDynamic(), OnInsertToDb(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, ConsumeAmmo(), using(), Perpetuum.Modules.Terraforming, CreateBeam(), OnAction()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, GetStrongholdTargets(), foreach(), Perpetuum.Zones.Teleporting, StrongholdTeleportTargetHelper()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, Builder(), TransactionLogEventBuilder(), Perpetuum.Common.Loggers.Transaction, TransactionLogEvent

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, using(), CorporationHangarFolderSectionDelete(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, CorporationGetDelegates, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, if(), Perpetuum.Items.Helpers, PerpetuumException(), LoadItemOrThrow(), LoadItem()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, Node(), Perpetuum.Zones.NpcSystem.AI, CompareTo(), GetHashCode()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, foreach(), DateTimeOffset(), Clear(), Perpetuum, HandleRemovedCacheItem()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, if(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinEntryDelete(), HandleRequest()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, HandleRequest(), CharacterSetAvatar, Perpetuum.RequestHandlers.Characters, if()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToString(), Perpetuum.Zones.Artifacts, Artifact(), ToDictionary()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, if(), EntityFactory(), Create(), Perpetuum.EntityFramework

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, while(), AutoMarketRepository(), if(), using(), new()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, HandleRequest(), ZoneClearLayer, Perpetuum.RequestHandlers.Zone, switch()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, ProductionLineDelete(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailDeleteFolder, using()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceDelete()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, RecordActivity(), ISeasonService, Perpetuum.Services.Seasons, OnCharacterLogin()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, using(), ProductionCPRGForge(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, if(), Perpetuum.Tests.Infrastructure, lock(), Install()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, HandleRequest(), ZoneRemoveByDefinition, foreach(), Perpetuum.RequestHandlers.Zone

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, HandleRequest(), CorporationVoteDelete, Perpetuum.RequestHandlers.Corporations, using()

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus(), Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, if(), GetWinnerCorporationEid(), DestructionSAP(), AppendTopScoresToPacket(), OnDead()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, return(), GetHashCode(), Perpetuum, FromLength(), ToString()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, _onNext(), WeatherMonitor(), WeatherEventListener(), Perpetuum.Services.Weather

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, ArtifactLoot(), IArtifactLoot, Perpetuum.Zones.Artifacts, GetLootItemBuilder()

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, PickRandom(), IsGroundTypeFilled(), Perpetuum.RequestHandlers.Zone, ZoneFillGroundTypeRandom, HandleRequest()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, SentryTurretIdleAI(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), if()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, Convert(), InverseBoolConverter, ConvertBack(), Perpetuum.AdminTool.Common

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, return(), ValidateMessage(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, TryGetValidPosition()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterSearch

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, ToEscortCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), Update(), ToRetreatCombatDroneAI()

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, CommandArgs(), Create(), Perpetuum.Services.Channels.ChatCommands, AdminCommandData

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, MaterialHelper(), LoadMaterials(), GetMaterialInfo(), Perpetuum.Zones.Terrains.Materials

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), RobotEmpty

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, foreach(), WriteLog(), ContainerLogger(), if(), AddLogEntry()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, ZoneManager, IZoneManager, TryGetPlayer(), Perpetuum.Zones, GetPlayer()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, if(), FieldEccmEffectGenerator(), AddProperty(), ApplyFieldEffect(), GetTargetsByPosition()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, NpcEgg, Perpetuum.Zones.NpcSystem, Initialize(), OnSummonSuccess()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, CorporationDeleteApplication, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, SignOut

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, RobotTemplatesModule, Perpetuum.Bootstrapper.Modules, Load(), CachedRobotTemplateReader()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, DeliverSingleMission(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, DeliverMissionByRequest(), GenerateDeliveryHelpers(), PerpetuumException()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateConfigMissionOptions(), GetFinishedAndLastMissions(), GetOptionsByRequest(), GenerateRandomMissionOptions()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, Perpetuum.Collections.Spatial, Query(), while(), foreach(), for()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), lock(), TradeRetractOffer()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, foreach(), ItemPriceHelper(), PriceCalculator(), Visit(), if()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, HandleRequest(), Perpetuum.RequestHandlers, SendReimburseInfo(), if()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, Perpetuum.Containers, GetOrThrow(), GetContainersWithItems(), return(), Container

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, RandomWalkableOnCircle(), CheckResult(), GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationMyStandings(), if()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, ZoneDrawBeam, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, Perpetuum.Deployers, if(), CreateDeployableItem(), CanDeploy(), PerpetuumException()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete(), Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, foreach(), OnOrderTypeFilterChanged(), CanRefresh(), if(), ApplyFilter()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, Perpetuum.Groups.Corporations, ToDictionary(), ToString(), VolunteerCEO

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, InterzoneRoamingPresence(), InterzonePresence(), if(), OnFlockRemoved(), OnPresenceExpired()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, With(), FlockConfigurationBuilder(), SetID(), Build(), WithDefinition()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), RequestInfiniteBox

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, HandleRequest(), ChannelTalk(), Perpetuum.RequestHandlers.Channels

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, ToDictionary(), if(), GetCapacityInfo(), IsEnoughCapacity()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, Perpetuum.RequestHandlers.Channels, ChannelRemoveBan(), HandleRequest()

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorDamageProperty()

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, Perpetuum, GetDictionary(), ICustomDictionary, catch()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelSetPassword()

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, IConvertible, ConvertTo()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, Perpetuum.RequestHandlers, HandleRequest(), DecorCategoryList

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelListAll()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, Perpetuum.Data, OnCommited(), if(), catch()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Quit, Perpetuum.RequestHandlers, HandleRequest()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, OnAction(), AddProperty(), AcceptVisitor(), Perpetuum.Modules

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, MineralDistance(), MineralExtractor(), if(), for()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, ProximityProbeList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, ToXml(), GetExternalIPAddressRequestMessage

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AllianceRoleHistory

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, Perpetuum.RequestHandlers, GetCommands, HandleRequest()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, HandleRequest(), GetDistances

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, Clear(), Perpetuum.EntityFramework, if(), OnPropertyChanging()

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, VolunteerCEOService(), SendVolunteerStatusToMembers(), if(), GetExpiredVolunteers()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, Perpetuum.RequestHandlers.Characters, CharacterDeselect(), HandleRequest()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterForceDeselect()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Save(), ICombatLogSaver, Perpetuum.Zones.CombatLogs

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, HandleRequest(), CreateMessageToClient(), Perpetuum.RequestHandlers.Socials

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, Perpetuum.Bootstrapper.Modules, AutoActivatedTypesModule, Load()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, SetPrimaryDwellTime(), Perpetuum.Zones.NpcSystem.AI, Update(), InitSelector()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Perpetuum.Bootstrapper.Modules, IntrusionsModule, Load()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, _characterFactory(), Perpetuum.RequestHandlers.Characters, CreateNewCharacter(), HandleRequest()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, Perpetuum, if(), GetCallStack()

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, LockingTimeProperty(), Perpetuum.Zones.Locking.UnitProperties, CalculateValue()

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, SAPInfo(), Perpetuum.Zones.Intrusion, ToString()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, PerpetuumException(), Perpetuum.RequestHandlers.Gangs, using(), HandleRequest()

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetMyItems()

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, for(), Perpetuum, return()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.40
Nodes (5): Trade.cs, foreach(), if(), Trade(), TransferCredit()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, InfoProperty(), CalculateValue(), Perpetuum.Items

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, HandleRequest(), ProductionGetInsurance, Perpetuum.RequestHandlers.Production

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ToDictionary(), ItemResearchLevel, Perpetuum.Services.ProductionEngine

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, IProductionDataAccess, GetDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionLearntList

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, Execute(), ILayerAction

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionLog()

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneDisplayMissionSpots(), HandleRequest()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NotImplementedException(), for(), GetNextPresence(), NpcReinforcements()

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.40
Nodes (5): Turret.cs, if(), IsHostile(), LockHostile(), Turret()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Perpetuum.Network, Post(), using()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetAvailablePoints()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, Perpetuum.RequestHandlers.Channels, ChannelSetTopic(), HandleRequest()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, HandleRequest(), ServerInfoSet(), Perpetuum.RequestHandlers.AdminTools

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinStart()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationInfo

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, ChannelJoin(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, HandleRequest(), ProductionSetInsurance, Perpetuum.RequestHandlers.Production

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, InitSelector(), Perpetuum.Zones.NpcSystem.AI, SentryTurretCombatAI()

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), Enter()

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, SparkList(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.40
Nodes (5): Effect.cs, OnRemoved(), Effect(), if(), foreach()

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSwitchDegrade

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, AmmoProperty(), CalculateValue(), Perpetuum.Items.Ammos

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, ZoneDebugLOS, Perpetuum.RequestHandlers, HandleRequest()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), ProximityProbeGetRegistrationInfo()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, LoadAccount(), Perpetuum.RequestHandlers, HandleRequest(), SignInRequestHandler()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionReprocessQuery()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, HandleRequest(), MarketTaxLogList, Perpetuum.RequestHandlers.Markets

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, Perpetuum.Groups.Alliances, ToDictionary(), AllianceDescription

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Perpetuum.Host.Requests, ZoneRequest(), Request

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, Perpetuum.Groups.Corporations, CorporationAlias(), ToDictionary()

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, PBSEventArgs(), NodeAttackedEventArgs(), Perpetuum.Zones.PBS

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, IZoneRequest, Perpetuum.Host.Requests, IRequest

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, using(), HandleRequest_old(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, CorporationVoteList, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, Perpetuum.RequestHandlers.Missions, MissionListAgents(), HandleRequest()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, GetEnumerator(), foreach(), NotOfTypeHolder(), if()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesGet()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, ServerShutDownCancel(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), SparkTeleportList()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, Perpetuum.RequestHandlers, SignIn(), LoadAccount()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, HandleRequest(), CorporationDocumentRegisterList, Perpetuum.RequestHandlers.Corporations

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, CorporationAcceptApplication, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, Perpetuum, if(), return()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, DeleteMineralNode(), Execute()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Load(), Perpetuum.Bootstrapper.Modules, RequestHandlersModule

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, ToDictionary(), EntityEnvironmentDescription, Perpetuum.Zones.Environments

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Build(), foreach(), Perpetuum.Zones.Scanning.Results, Create()

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, GetHighScores(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, IRobotTemplateRepository, DeleteByID(), Perpetuum.Items.Templates

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, Create(), OnBuild(), Perpetuum.Items.Templates, OnValidate()

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, foreach(), GiveExtensionPointsToAccounts(), if(), InformAffectedCharacters()

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, ItemTemplate(), OnValidate(), if(), OnBuild()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, Perpetuum.Items.Templates, if(), foreach(), OnBuild()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinNewEntries(), HandleRequest()

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinList()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinDetails()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), NullArtifactGenerator

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, SetStartCore(), if(), PBSEgg(), DoSummon()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentRegisterSet

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, UnitOptionalProperty(), Perpetuum.Units, PropertyOnPropertyChanged()

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorRemoteRepairAmountProperty()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, CorporationLogHistory, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, BlobEmitterUnit, OnUpdate(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, Build(), Perpetuum.AdminTool.NewRobot, RawSqlChange(), StripPartRefKeys()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, CorporationListApplications, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationListMyApplications

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, SetMaxUserCount(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, GenerateHeat(), OnGathererMaterial(), foreach(), using()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, Perpetuum.Zones.PBS, PBSDeployer(), CreateDeployableItem()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, GetAlliedTurretsByPlayers(), foreach(), Perpetuum.Zones, GetGangMembersByGangId()

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, DeleteById(), GetAll(), Get(), CreateRobotFittingPresetFromRecord()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, ToXml(), GetSpecificPortMappingEntryRequestMessage(), Open.Nat.Upnp.Messages.Requests

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, NewItemRepository(), while(), if(), using()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, foreach(), GenerateArtifacts(), GetNonPersistentArtifactIds(), Perpetuum.Zones.Artifacts.Generators

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, ConvertTilesToList(), Perpetuum.Zones.Environments, LoadEnvironmentSql(), EntityEnvironmentDescription()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, SetupEffect(), if(), EffectModule(), OnApplyingEffect()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot(), IArtifactLootGenerator

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, Perpetuum.RequestHandlers.Characters, CharacterGetZoneInfo, HandleRequest()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, The_recalculation_runs_inside_a_transaction(), Both_statements_run_and_in_order(), The_cache_reload_runs_outside_any_transaction(), Perpetuum.Tests.Regression

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, CorporationHangarListOnBase, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, ZoneSetPlantsMode, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetReputation()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), foreach()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.40
Nodes (5): Behavior.cs, Behavior(), PassiveBehavior(), RemoteControlledDroneBehavior(), NeutralBehavior()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, HandleRequest(), Perpetuum.RequestHandlers, RelayOpen()

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, IsPresenceInSpawningState(), GetSpawnPosition(), Update(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, AddIndustrialValue(), return(), CompareTo()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, HandleRequest(), CharacterClearHomeBase, Perpetuum.RequestHandlers.Characters

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, foreach(), if(), for(), DrawRamp()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, CharacterCorrectNick(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, IFittingPresetRepository, DeleteById(), Perpetuum.Robots.Fitting

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, ToXml(), GetGenericPortMappingEntry(), Open.Nat.Upnp.Messages.Requests

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, Perpetuum.Reactive, AnonymousObservable(), _onSubscribe()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, GetModifiers(), Perpetuum.Modules, Init(), if()

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers(), GetPropertyModifiers(), Perpetuum.Items

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Build(), GetOrThrow(), Perpetuum.Robots, Robot

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, HandleRequest(), TeleportToZoneObject, Perpetuum.RequestHandlers.Zone

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, ToDictionary(), Perpetuum.Services.HighScores, HighScore()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, Perpetuum.Services.MissionEngine.MissionTargets, IsDefinitionMatching(), MissionEventInfo()

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, if(), NotifyClient(), SetPauseInFacility(), foreach()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, Perpetuum.Services.Insurance, InsurancePrice, ToDictionary()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, VolunteerCEORepository(), PerpetuumException(), if(), GetAll()

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, HandleRequest(), MassMailList, Perpetuum.RequestHandlers.Mails

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, MassMailNewCount, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, MailSend, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, SystemInfo, HandleRequest(), Perpetuum.RequestHandlers

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), using(), foreach()

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, FieldReactorStabilizerEffectGeneratorDeployer(), CreateDeployableItem()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, HandleRequest(), Perpetuum.RequestHandlers, GoodiePackList()

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, DistortionMultiplier(), ProductionDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, PinToString(), Perpetuum.Services.Looting, Roll()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, GetDecalibration(), if(), ProductionDataAccess(), foreach()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), AutoMarketRawMaterialsView()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, if(), while(), Perpetuum

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, AlarmStart, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, if(), SendHighScoreToPlayer(), HighScore(), CreateHighScoreFromRecord()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, HandleRequest(), ItemCount(), Perpetuum.RequestHandlers

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, ConvertTo(), ToDictionary(), CorporationApplication(), GetAllByCorporation()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, IDynamicProperty, Clear(), Perpetuum.EntityFramework

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, ZoneCreateIsland, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, Perpetuum.RequestHandlers.Zone, ZoneDecorAdd(), HandleRequest()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, ToDictionary(), MarketTaxChangeLogEvent(), Perpetuum.Services.MarketEngine

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCreateGarder

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, CharacterProfile, ToDictionary(), Perpetuum.Accounting.Characters

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, Perpetuum.Log.Loggers, Log(), ConsoleLogger()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, SetStatus(), if(), catch(), foreach()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ToString(), ProductionRefreshInfo, Perpetuum.Services.ProductionEngine

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.40
Nodes (5): IState.cs, Enter(), Update(), AnonymousState(), Exit()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, ResponseMessageBase(), Open.Nat.Upnp, GetNode()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, Perpetuum.AdminTool.NewRobot, LoadChassisBonusesAsync(), if(), RobotTemplateRelationData()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, SparkTeleport, ToDictionary(), Perpetuum.Services.Sparks.Teleports

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, GetSuppliedItem(), if(), ItemSupply(), foreach()

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, Perpetuum.RequestHandlers.Production, ProductionRepairQuery(), HandleRequest()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.TechTree, foreach()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, GetStandingForDefaultAlliances()

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, UseItem(), Perpetuum.Zones, IUsableItem

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, GetMessage(), EventMessageSimple(), Perpetuum.Services.EventServices.EventMessages

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, MaxTargetingRangeProperty(), CalculateValue()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, RechargeCore(), ICoreRecharger, Perpetuum.Units

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, GetLineOfSight(), IUnitVisibility, Perpetuum.Units

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.40
Nodes (5): Mill.cs, foreach(), return(), EndMassProduction(), if()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, WriteLog(), if(), AttackCombatDroneAI(), ReturnToHomePosition()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, ZoneNpcFlockKill, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, ZonePBSTest, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockNew()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Activate(), Perpetuum.Items, Paint()

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, WriteHarvestLogToSql(), HarvestLogHandler(), if(), foreach()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationTransactionHistory

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Position(), ToArea(), Diagonal(), Contains()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterRemoveFromCache

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, CreateAndConfigureRcu(), if(), Perpetuum.Modules, SetupEffect()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, ReloadStandingForCharacter(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader(), GetArtifacts()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, Perpetuum.RequestHandlers.Markets, MarketSetState(), HandleRequest()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, Perpetuum.Deployers, ItemDeployerHelper(), GetDeployerItemDefinition()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarRentPrice, HandleRequest()

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinDelete()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, foreach(), ArtifactLootItems(), GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, if(), MiningCycleTimeModifierProperty(), MiningAmmo(), MiningAmmoModifier()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, IArtifactGenerator

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, Perpetuum.Zones.Locking, VisitUnitLock(), VisitLock(), BuildPacket()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, ToString(), Perpetuum.Services.EventServices.EventMessages, SpawnPortalMessage()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, OnRepair(), OnAction(), if(), switch()

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneGetBuildings

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, ExtensionPoints, Perpetuum.Services.ExtensionService, GetNominalExtensionPoints()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DrawResultOnBitmap(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DisplaySpots()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, IGameTimeService, GetCurrentDayTime(), Perpetuum.Services.Daytime

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, LoadFromClone(), Perpetuum.AdminTool.NewRobot, RobotTemplateRelationData()

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, CreateSparkFromRecord(), Perpetuum.Services.Sparks, Get(), foreach()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, CharacterCorporationHistory

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneListPresences

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, LoadSeasonUsageAsync(), Perpetuum.AdminTool.Packages, LoadAllPackagesAsync(), LoadPackageItemsAsync()

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationInfoFlushCache

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, CharacterListNpcDeath, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, ToDictionary(), PunchBag, Perpetuum.Zones.PunchBags

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.ProximityProbes, ProximityProbeDeployer()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, ToDictionary(), Perpetuum.Zones.Effects, EffectInfo()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, CanRefresh(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), EconomyMoneySupplyViewModel()

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, IPlantHarvester, HarvestPlant()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, GetNext(), Perpetuum.Selectors, ISelector

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, foreach(), CountPlants()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, if(), CheckParentRobotAndThrowIfFailed(), SendUpdateToOwner(), CheckParentRobot()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Load(), EffectsModule, Perpetuum.Bootstrapper.Modules

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, TryAdd(), OnPropertyChanged(), if(), catch()

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, ToInsertString(), Remove(), Perpetuum, return()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, ChannelTypesModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, ICorePumpHandler, Perpetuum.Zones.PBS, TransferToConnections(), AddToDictionary()

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, Perpetuum.Zones.Terrains.Materials, ToMaterialType(), GetName()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, HandleRequest(), ExtensionGetAll(), Perpetuum.RequestHandlers.Extensions

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Terrain, Perpetuum.Zones.Terrains, GetMaterialLayer(), GetLayerByType()

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, Open.Nat.Upnp.Messages.Responses, if(), GetExternalIPAddressResponseMessage()

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, Perpetuum.Modules, CreateAndConfigureRcu(), SetupEffect(), if()

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionGetPauseTime

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, _onCompleted(), AnonymousEnlistmentNotification(), Create(), _onRollback()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionStabilityLog(), HandleRequest()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, UpdatePoints(), Perpetuum.Services.TechTree, AddAvailablePointsToDictionary(), GetAvailablePoints()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentList

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), TimeoutException(), catch(), ArgumentOutOfRangeException()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationMemberRoleHistory()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationNameHistory

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder(), Build(), Perpetuum.Units

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, ServerShutDown(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, LiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, SocialGetMyList

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException(), using()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, Perpetuum.RequestHandlers.Characters, CharacterSetMoodMessage, HandleRequest()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Perpetuum, Commands(), GetCommandByText()

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, CorporationGetMyInfo, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.40
Nodes (5): Chat.cs, catch(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSettingsSet

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, FleeAI(), StartRetreatPath(), foreach(), if()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnCompleted(), Create(), OnNext(), OnDispose()

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, Perpetuum.RequestHandlers.Channels, ChannelBan(), HandleRequest()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Perpetuum.Builders, Build(), ProxyBuilder()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, DataRecordStepper(), IDataRecordStepper, Perpetuum.Data

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, BuildCommand(), AccountTransactionLogger, Perpetuum.Accounting

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, ToDictionary(), AccountTransactionLogEvent(), Perpetuum.Accounting

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, SendRobotTemplateListWhenTransactionCompleted(), using(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, if(), Perpetuum.AdminTool.Entities, BuildRoots(), while()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentList

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SpecimenProcessingSAP(), SiegeItem(), SendProgressToPlayer(), if()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.40
Nodes (5): Hostile.cs, AddThreat(), return(), CompareTo(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, ProductionInsuranceQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, ExtensionGetPointParameters(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, GetAllRewards(), ITrainingRewardRepository, Perpetuum.Zones.Training.Reward

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Perpetuum.Log.Formatters, switch(), DefaultLogEventFormatter, Format()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, HandleRequest(), CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentLog

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, Perpetuum.RequestHandlers.Trades, TradeCancel(), HandleRequest()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterGetNote

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, ZoneServerMessage, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, AllianceGetDefaults(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, SparkExtension, Perpetuum.Services.Sparks, ToDictionary()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, GetCharacterSocial(), ISocialService, Perpetuum.Services.Social

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, ILoggerCache, LoggerCache(), Perpetuum

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, SeasonModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, MissionGetSupply, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, MtProductsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, IMineralNodeGenerator, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, Generate()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsCommandBotPrimaryLock(), CombatDrone(), if(), IsHostile()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, OnTargetScanned(), GetProbability(), OnAction(), if()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, Perpetuum, return(), if()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, Perpetuum.Modules, OnAction(), SiegeHackModule()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, HandleRequest(), MarketItemList(), Perpetuum.RequestHandlers.Markets

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, HandleRequest(), MarketGlobalAveragePrices(), Perpetuum.RequestHandlers.Markets

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, GetUnitInfo(), Perpetuum.Zones.CombatLogs, CombatLogHelper()

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Perpetuum.EntityFramework, IEntityVisitor, Visit()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, EPBoost, Perpetuum.Items, Activate()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Stop(), Perpetuum.Host, Update(), if()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, HandleRequest(), CorporationRoleHistory(), Perpetuum.RequestHandlers.Corporations

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, Perpetuum.RequestHandlers.Channels, ChannelSetMemberRole(), HandleRequest()

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.40
Nodes (5): IntRange.cs, Perpetuum, return(), if(), GetHashCode()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, Perpetuum.IDGenerators, LongIDGenerator, GetNextID()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, Perpetuum.RequestHandlers, ZoneSelfDestruct(), HandleRequest()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, ToBytes(), IMessage

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, using(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentListContent

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, IFinder, Perpetuum, Find()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, SocialFriendRequest, Perpetuum.RequestHandlers.Socials, HandleRequest(), switch()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, Perpetuum.Services.Relay, if(), ConfigOnlyAllowAdmins(), SendStateToClient()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, PbsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, EpForActivityLogger, BuildCommand(), Perpetuum.Accounting

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Cell(), Perpetuum.Collections.Spatial, ToString()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, if(), Node(), return(), NormalRoamingPathFinder()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, ToDictionary(), StandingLogEntry, Perpetuum.Services.Standing

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, AccountCreditHandler(), ProcessCreditPayments(), ProcessCreditQueue(), if()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketListFacilities()

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, MailList, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterForceDisconnect()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, Perpetuum.RequestHandlers.Production, ProductionComponentsList(), HandleRequest()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, Perpetuum.RequestHandlers.Production, ProductionFacilityInfo(), HandleRequest()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, IfNotExistsInsert(), Perpetuum.AdminTool.Export, DeclareIdVar()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionReloadCache()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, NewsCategory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionListRunning()

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, Perpetuum.AdminTool.Data, return(), catch()

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, AddChassisBonusAsync(), AddRobotTemplateMergeAsync(), if(), foreach()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, using(), return(), EconomyRepository(), if()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, ContainsOrEquals(), ParentOf(), CategoryFlagsNode, Perpetuum.AdminTool.Entities

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, Perpetuum.RequestHandlers.Production, ProductionRefineQuery(), HandleRequest()

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, Perpetuum.AdminTool.Editing, ExecuteAsync(), ChangeApplier()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorArmorMaxProperty(), CalculateValue()

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarLogList

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, HandleRequest(), ProductionLineList(), Perpetuum.RequestHandlers.Production

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo(), if(), Open.Nat.Upnp

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Upsert(), Perpetuum.Services.EventServices, IDiscordPinStateRepository

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Perpetuum.Robots.EquipmentSets, Init(), GetThresholds(), GetSetIdsForDefinition()

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, ILogger, Log(), Perpetuum.Log

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Perpetuum.Log.Loggers, BufferedLogger(), Log(), Dispose()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Reset(), Perpetuum.Timers, if(), Update()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Perpetuum.Services.ProductionEngine, Factory(), if(), Collect()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll()

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, if(), GetPlayerByCharacterId(), TryGetPlayer(), GetPrimaryLockedTileOrThrow()

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, ToString(), IndustrialValue()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, ISessionManager, Perpetuum.Services.Sessions, Get(), Contains()

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, MarketGetAveragePrices, Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, SendPackets(), Perpetuum.Zones, foreach()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, ComputeChanges(), Perpetuum.AdminTool.Editing, StringEqualsNullSafe(), ComputeDeleteChanges()

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AccountGetTransactionHistory()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountEpForActivityHistory()

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, TotalOut(), OnPropertyChanged(), foreach(), OnIsLoadingChanged()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentMonitor

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage(), ToXml(), Open.Nat.Upnp.Messages.Requests

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, HandleRequest(), SendInfoToCorporation(), Perpetuum.RequestHandlers.TechTree

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, GetRandom(), WeightedCollection, Perpetuum.Collections, Add()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter, WriteRobotPrices(), Perpetuum.Services.MarketEngine

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, Perpetuum.RequestHandlers, FreshNewsCount, HandleRequest()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, MarketGetState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), IZoneUnitReader

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, AcceptVisitor(), if()

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, OnProcessOutputPacketData(), OnProcessReceivedRawData(), Perpetuum.Network, for()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, Set(), if(), return(), SetWithAbsoluteExpiration()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, PBSMiningTower, Perpetuum.Zones.PBS.EffectNodes, FeedWithItems()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, GetByLevel(), return(), BuildConstructionAmmoLoot(), if()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, Perpetuum.RequestHandlers.Zone, UseItem, HandleRequest()

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, ProductionPrototypeQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, ISmartCreatureGroup, AddDebugInfoToDictionary(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCancelEnterQueue

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCleanObstacleBlocking

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, CharacterGetMyProfile, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, SendOnlineStateToFriends(), FilterWhoBlockedMe(), Perpetuum.Services.Social

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, ToDictionary(), Perpetuum.Services.TechTree, Points()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, HandleRequest(), ChannelKick(), Perpetuum.RequestHandlers.Channels

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, ChannelList(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGlobalMute

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, HandleRequest(), ZoneEntityChangeState, Perpetuum.RequestHandlers.Zone

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, QuadTreeItem(), Remove(), Perpetuum.Collections.Spatial

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Perpetuum.Log.Loggers, Log(), NullLogger

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, OnIsLoadingChanged(), catch(), if(), foreach()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, HandleRequest(), MtProductPriceList(), Perpetuum.RequestHandlers

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetQueueLength

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, Perpetuum.Tests.Integration.Infrastructure, if(), RequiresGameRootFactAttribute()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, Perpetuum.AdminTool.Editing, IPendingChange, ToSql()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, foreach(), WriteMiningLogToSql(), if(), MiningLogHandler()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, FieldEccmEffectGeneratorDeployer(), CreateDeployableItem()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, RawSqlChange(), ToSql(), Perpetuum.AdminTool.Editing

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Perpetuum.Zones.Artifacts.Scanners, Scan(), IArtifactScanner

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRent, HandleRequest()

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelGetMutedCharacters

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, Perpetuum.RequestHandlers.Channels, ChannelGetBannedMembers(), HandleRequest()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, Perpetuum.Zones.Effects, NoxEffect, GetTargets()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect, Perpetuum.Zones.Effects, OnRemoved()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, Perpetuum.RequestHandlers.Production, ProductionResearchQuery(), HandleRequest()

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, ToDictionary(), Perpetuum.Services.TechTree, TechTreeGroupInfo

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, ToDictionary(), GetTradeInfo(), ItemTradeInfoBuilder, Perpetuum.Services.Trading

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, getWeatherState(), Perpetuum.Services.Weather, Update(), CreateUpdatePacket()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, GetAccountsWithCharacters(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, GetEffects(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, ChangeSessionPassword()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionFacilityOnOff()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, HandleRequest(), ProductionInsuranceList, Perpetuum.RequestHandlers.Production

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets, using()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, EnqueueAccount(), ILoginQueueService, Perpetuum.Services.Relay

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage(), ToXml(), Open.Nat.Upnp.Messages.Requests

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Add(), GetEnumerator(), LazyDictionary(), Remove()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, HandleRequest(), ZoneGetPlantsMode, Perpetuum.RequestHandlers.Zone

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneGetQueueInfo

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, ISparkExtensionsReader, Perpetuum.Services.Sparks, GetAllBySparkID()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, OnNext(), Perpetuum.Services.Daytime, GameTimeObserver()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEnums

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, GetIntrusionPublicLog, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, Perpetuum.RequestHandlers, GetMyHighScores(), HandleRequest()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, Perpetuum, CombineHashCodes(), return()

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, DoSelectNpcsFromPool(), DoStrictDefinitionFlocks(), if(), CreateAndAddFlock()

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Perpetuum.Zones.Movements, Start(), foreach(), Update()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, if(), Perpetuum.Zones.NpcSystem, GetEpForNpc()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, Perpetuum.RequestHandlers.Corporations, CorporationCharacterInvite(), HandleRequest()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, Perpetuum.Units.UnitProperties, CalculateArmorByPercentage(), OnPropertyChanging(), CalculateValue()

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, OnAfterPropertyChanging(), ArmorMaxProperty(), Perpetuum.Units.UnitProperties

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, ToDictionary(), Perpetuum.Groups.Corporations, CorporationMember

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), foreach(), switch()

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Perpetuum.Zones.Beams, Build(), BeamPacketBuilder()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, HasFreeSlot(), DeselectCharacter(), Perpetuum.Services.Sessions

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, OnSelectedPickItemChanged(), Perpetuum.AdminTool.Packages, if()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, CharacterSetCredit, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, HandleRequest(), CharacterSetBlockTrades, Perpetuum.RequestHandlers.Characters

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, foreach(), Perpetuum, if()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetHomeBase

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, IsMember(), if(), Perpetuum.Groups.Gangs

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionCPRGInfo()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, PBSGetLog, Perpetuum.RequestHandlers, HandleRequest()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, GeoScannerAmmo(), CalculateValue(), AddProperty(), Perpetuum.Zones.Scanning.Ammos

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, CorporationApply(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Create(), IMineralNodeGeneratorFactory, Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, if(), LookUpContainerForMissionDeliverItems(), DeliverMissionByTargetList(), foreach()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, StandingHistory()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, HandleRequest(), ChannelMyList(), Perpetuum.RequestHandlers.Channels

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, MissionsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, FieldStealthEffectGeneratorDeployer(), CreateDeployableItem()

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, if(), Perpetuum.Zones.PBS, OnAction(), ConsumeAmmo()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, AddProperty(), MissileWeaponModule(), ExplosionRadiusProperty(), if()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetContainer(), SetCorporation(), SetInvolvedCorporation(), SetItem()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, lock(), CleanExpiredThreats(), foreach(), PseudoThreatManager()

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionMergeResearchKitsMultiQuery()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals, OreLayer()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, Dispose(), PerpetuumStaticsFixture(), Perpetuum.Tests.Infrastructure

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneMoveUnit()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), GetResearchLevels()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, ServerShutDownState(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, SafeSpawnPoint, ToDictionary(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, Perpetuum.Zones.NpcSystem.SapAttackers, CreateSapAttackersSpawn(), ISapAttackersRepository

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, if(), CheckAccess(), Visit(), ContainerAccessChecker()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.40
Nodes (5): Creature.cs, UpdateVisibility(), OnUnitTileChanged(), if(), SelectOptimalLockIndustrialTargetFor()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, SelectRandomFlockByPresence(), IRandomFlockSelector, Perpetuum.Zones.NpcSystem.Presences

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, IRandomFlockReader, GetByPresence()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, Node(), catch(), FreeRoamingPathFinder(), if()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, HandleRequest(), TriggerMissionStructure, Perpetuum.RequestHandlers.Zone

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawAllTargetsOnZone(), foreach(), DrawEntriesOnBitmap(), if()

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, TestOne(), for(), catch(), Perpetuum.Services.MissionEngine

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, CorporationDocumentConfig(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, EntityAttributeFlags(), RobotTemplateEditorEntity, Perpetuum.AdminTool.Templates

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, CollectEnvironmentFromPosition(), ZoneEnvironmentHandler(), if(), for()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, GetZoneEffects(), IZoneEffectRepository, Perpetuum.Zones.Effects.ZoneEffects

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), Extension()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, DetectionStrengthProperty(), Perpetuum.Units.UnitProperties, CalculateValue()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCancelLeave()

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, if(), Perpetuum.Units, TagHelper

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, ToString(), FlockConfiguration()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, HandleRequest(), Perpetuum.RequestHandlers, RelayClose()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, ZoneUpdateStructure, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentRunning, HandleRequest()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, AnonymousDisposable(), _dispose(), Perpetuum.Threading

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, GetAllByPresence(), IFlockConfigurationRepository, Perpetuum.Zones.NpcSystem.Flocks

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, if(), foreach(), GetResearchLevel(), GetCalibrationDefault()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Perpetuum.Log, Format(), ILogEventFormatter

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, if(), Perpetuum.Data, foreach()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, IEquipmentSetBonusCalculator, Compute()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, Perpetuum.Services.ProductionEngine, ToDictionary(), ProductionItemInfo()

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder(), Build(), Perpetuum.Zones.Locking.Locks

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), foreach()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, ZoneRemoveObject(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), BaseGetOwnershipInfo

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, WriteLog(), Exit(), AttackHostile(), ToInactiveAI()

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, HandleRequest(), MissionData(), Perpetuum.RequestHandlers.Missions

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Stop(), Perpetuum.Zones.Terrains, Factory(), Update()

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, IRiftManager, Update(), Perpetuum.Services.RiftSystem

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, SaveMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, ModuloBasedSelector(), GetNext(), Perpetuum.Selectors

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Update(), CleanUpPayingCustomersService, Perpetuum.Services.ExtensionService

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Perpetuum.Items.Extensions, Combine(), PropertyModifierCollection()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, BindingProxy, CreateInstanceCore(), Perpetuum.AdminTool.Common

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorHarvestingAmountProperty()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, HandleRequest(), CharacterTransactionHistory, Perpetuum.RequestHandlers.Characters

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, HandleRequest(), AccountList(), Perpetuum.RequestHandlers

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, Perpetuum.Zones.Terrains, for(), if(), OnUpdating()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetCharacter(), SetInvolvedCharacter(), Perpetuum.Accounting.Characters

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, HandleRequest(), ProductionFacilityDescription(), Perpetuum.RequestHandlers.Production

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorRetreatProperty()

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionServerInfo()

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Convert(), Perpetuum.Converters, IConverter

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSpawnComponents()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), AllianceGetMyInfo

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, Perpetuum.RequestHandlers.AdminTools, CharactersOnline(), HandleRequest()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Characters, GetJoinChannelData()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, Perpetuum.RequestHandlers.AdminTools, ServerInfoGet(), HandleRequest()

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, GetWithItems(), if(), GetFromStructure(), ContainerHelper()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, HandleRequest(), IntrusionSetPauseTime, Perpetuum.RequestHandlers.Intrusion

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, MailEventReport(), SendWelcomeMail(), if(), SendMail()

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, HandleRequest(), MineralScanResultList, Perpetuum.RequestHandlers

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, CloneExtendedData, Perpetuum.AdminTool.NewItem, public()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, HandleRequest(), ServerMessage, Perpetuum.RequestHandlers

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, TechTreeInfo()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, Perpetuum.RequestHandlers, EPBonusEvent(), HandleRequest()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, HandleRequest(), YellowPagesDelete(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, Perpetuum.IDGenerators, IntIDGenerator(), GetNextID()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionForceEnd()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Check(), IArgument, Perpetuum

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, Perpetuum.IDGenerators, GetNextID(), IIDGenerator

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, HandleRequest(), ExtensionPrerequireList(), Perpetuum.RequestHandlers.Extensions

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, if(), GetZone(), ContainsZone(), foreach()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetStabilityBonusThresholds

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarClose()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, PerpetuumException(), using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Build(), Perpetuum.Builders, IBuilder

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, TeleportList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, MailNewCount, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, Perpetuum.Zones.PBS, HandlePBSEvent(), IPBSEventHandler

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, OnAddItemClick(), AutoMarketTradeListView(), Perpetuum.AdminTool.Views

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, Perpetuum.Accounting.Characters, ICharacterProfileRepository, GetAllByAccount()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, HandleRequest(), CorporationDocumentUnmonitor, Perpetuum.RequestHandlers.Corporations

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, Perpetuum.Accounting, ToDictionary(), EpForActivityLogEvent()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.40
Nodes (5): MappingException.cs, Open.Nat.Exceptions, if(), ArgumentNullException(), GetObjectData()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, Perpetuum.Services.ProductionEngine, NextRoundProduction(), DoNextRound()

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, CorporationBulletinEntry(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, foreach(), Build(), Perpetuum.AdminTool.Editing

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, GetItemSummary, Perpetuum.RequestHandlers, HandleRequest()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, ReprocessSessionMember(), if(), foreach()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, SparkTeleportDevice, Perpetuum.Items

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, ToDictionary(), if(), DynamicCalibrationProgram()

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.50
Nodes (4): Hostile.cs, Hostile(), if(), OnThreatUpdated()

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, StrongholdRiftManager(), SpawnRift(), SpawnAll()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, Perpetuum.Services.Channels, SendNewPlayerTutorialMessage(), SendWelcomeMessageExitTutorial()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, TrySetPrimaryLock(), TargetMostHated(), if()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, ZoneMissionInProgress(), if(), switch()

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, PBSSetOnline, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, CheckForBrokenLinks(), RandomMission(), if()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, GetMostHatedHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks, GetHomePosition()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, Perpetuum.AdminTool.Economy, EconomySinkRow

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, RepathToTarget(), HunterApproachAI(), if()

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, Perpetuum.Groups.Corporations, ToDictionary(), CorporationDescription

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, while(), Find()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, HomingAI(), WriteLog(), if()

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, IsOnline(), GetByAccount(), GetByCharacter()

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, ICharacterTransactionLogger, Perpetuum.Accounting.Characters

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, ICharacterWallet, Perpetuum.Accounting.Characters

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, foreach(), if(), return()

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, StationaryIdleAI(), if(), ToAggressorAI()

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, IOptionalProperty, Perpetuum.Units

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.50
Nodes (4): SessionID.cs, SessionID(), New(), Equals()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, Perpetuum.Accounting, IAccountWallet

### Community 2439 - "Entity (Community 2439)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, RandomSpawningExpiringPresence(), ResetDynamicDespawnTimer(), InitStateMachine()

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, Perpetuum.Accounting, IMtProductRepository

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, SupportModuleActivator(), Update(), Perpetuum.Zones.NpcSystem.AI

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, if(), foreach(), RobotComponentTemplate()

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, OnValidate(), RobotInventoryTemplate(), Create()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, Perpetuum.Tests.Infrastructure, PerpetuumStaticsCollection

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, Perpetuum.Wallets, IWallet

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, if(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, Open.Nat.Upnp.Messages.Responses, GetPortMappingEntryResponseMessage()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, if(), Perpetuum

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, if(), RebuildAvailableFields(), foreach()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, UpdateStatus(), if(), catch()

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, RefreshDerivedAsync(), if(), foreach()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveToDb(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveLog()

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, if(), OnPropertyChanged(), QueueSave()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, RiftsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), ExcavatorModule()

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, AcceptVisitor(), if(), Perpetuum.Zones.RemoteControl

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitter()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, SetupEffect(), if(), ApplyEffectToTargets()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, ZoneCreateTeleportColumn, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, WeightedEntry(), Perpetuum.Collections

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, GetHashCode(), Perpetuum.Comparers, Equals()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceFactory()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, GetPresenceOrThrow(), Perpetuum.Zones.NpcSystem.Presences

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Update(), Perpetuum.Players, while()

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, return(), HybridRobotBuilder(), if()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, IPresenceConfiguration, Perpetuum.Zones.NpcSystem.Presences

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Perpetuum.Groups.Gangs, Build(), foreach()

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, PassiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, MarketInfoService(), Perpetuum.Services.MarketEngine

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, EnlistVolatile(), action(), OnCompleted()

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, if(), GetOrAdd(), OnUpdated()

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogEvent

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, Select(), CorporationData(), if()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, GetTargetsByPosition(), OnEffectRemoved(), if()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, PBSReactor(), if(), AddReactorInfo()

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, if(), ItemPropertyModifier(), InterlockedAddWithOverflowCheck()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, IMaterialLayer, Perpetuum.Zones.Terrains.Materials

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers()

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.50
Nodes (4): Lock.cs, Equals(), if(), OnChanged()

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, AppendTo(), VisitTerrainLock(), LockPacketBuilder()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView(), Perpetuum.AdminTool.Views

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, Visit(), CollectProductionComponents(), ProductionComponentCollector()

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, CreateStateMessageBuilder(), RelayStateService(), SendStateToAll()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, MineralScanResultBuilder(), if(), for()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, DynamicCalibrationTemplate()

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, PresencePickItem, Perpetuum.AdminTool.Common

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, Equals(), if(), ItemInfo()

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, IRobotTemplateReader, Perpetuum.Items.Templates

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow, Perpetuum.AdminTool.AutoMarket

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, if(), Equals(), CellCoord()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, AutoMarketGatherRow, Perpetuum.AdminTool.AutoMarket

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.50
Nodes (4): Transactional.cs, Enlist(), if(), InDoubt()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, GetStandingServerEntityToPlayerHierarchy(), if(), SendStandingToDefaultCorps()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerModule(), if(), SensorJammerEventArgs()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, DoConstruct(), CreateBeam(), ConstructionModule()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, while(), NewRobotRepository(), ChassisBonusRow()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, Perpetuum.Services.Channels, CreateAndJoinChannel(), GetChannelMemberRoleByCorporationRole()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, AddDynamicPresenceToPosition(), Perpetuum.Zones

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, AcceptVisitor(), Perpetuum.Modules, OnAction()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, Perpetuum.Zones.PunchBags, PunchBagDeployer()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ModuleProperty(), if(), ApplyEffectModifiers()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, NewItemLookups, Perpetuum.AdminTool.NewItem

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, WallBuilderModule(), ForceGrowWall(), if()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, IBlobEmitter

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, PveZone(), Perpetuum.Zones

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, if(), ArgumentOutOfRangeException(), CorporationHandler()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, Perpetuum.Zones.PBS.ControlTower, PBSControlTower

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, Perpetuum.Services.ExtensionService, foreach(), if()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, WriteToStream(), TryGetOptionalPropertiesForLooting(), Perpetuum.Units

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, Equals(), if(), TimeRange()

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, if(), ToHumanTimeString(), Multiply()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, if(), RetreatIndustrialDroneAI(), WriteLog()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, EntityPickItem, Perpetuum.AdminTool.Common

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, ActiveAI(), if(), foreach()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, ItemShopEntry(), if(), PerpetuumException()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, SteamListAccounts(), CreateNewSteamAccount(), if()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, ExtensionResetCharacter(), PerpetuumException(), if()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, if(), OnIndustrialValueUpdated(), IndustrialTarget()

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, IMarketInfoService, Perpetuum.Services.MarketEngine

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, LootGeneratorItemInfo(), Perpetuum.Services.Looting

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, foreach(), AppendPartStats(), if()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, Perpetuum.Accounting, MtProduct

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, AccountWalletFactory(), Perpetuum.Accounting

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, Perpetuum, GlobalConfiguration

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, AddError(), Dispose(), Perpetuum.Items

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, ExtensionPickItem(), Perpetuum.AdminTool.NewItem

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, return(), CreateItem(), ItemHelper()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationDefault()

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, Perpetuum.Robots, RobotHead()

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, AggregateFieldPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, Perpetuum.Zones.Blobs, IBlobableUnit

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, foreach(), Build(), Perpetuum.Robots

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, Perpetuum.Robots, RobotChassis()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, SetMemberPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, WriteLog(), if(), EscortIndustrialDroneAI()

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CreateDeployableItem(), CanDeploy(), Perpetuum.Zones.LandMines

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, if(), SensorDampenerModule(), AddProperty()

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, PvpZone(), Perpetuum.Zones

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, if(), RetreatCombatDroneAI(), WriteLog()

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, WebberModule(), OnError(), if()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, OnApplyingEffect(), SensorBoosterModule(), AddProperty()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, IEventMessage, Perpetuum.Services.EventServices.EventMessages

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, RebuildAmmoPicks(), if(), foreach()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, Perpetuum.AdminTool.Economy, InsurancePriceRow

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, TrainingZone(), Perpetuum.Zones

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): ContentInvariantTests.cs, COUNT(), EXISTS(), new()

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.50
Nodes (4): Wallet.cs, OnBalanceUpdating(), if(), SetBalance()

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, if(), FindHostiles(), StationaryCombatAI()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, catch(), Perpetuum.Tests.Integration.Infrastructure, TryLoad()

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Perpetuum.Threading, Dispose()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, Perpetuum.Units, INotifyOptionalPropertyChanged

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, TradeItem(), AddItemTradeInfo(), Visit()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, Perpetuum.Accounting.Characters, CharacterWalletFactory()

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, IFlockConfiguration, Perpetuum.Zones.NpcSystem.Flocks

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, RefreshCurrentDayTime(), GameTimeService(), SendDayTimeNotification()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, if(), WeatherInfo(), ToString()

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, if(), SetGroundTypeWithCircle(), for()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, Perpetuum.Zones.NpcSystem.Presences, INotifyPresenceExpired

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, catch(), OnPropertyChanged(), if()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, if(), SeasonRepository(), SendMessageToAll()

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.Economy

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, AddScannedItem(), Visit(), UnitScanner()

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, DiscordPinnableMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.50
Nodes (4): Logger.cs, Log(), Info(), Warning()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.50
Nodes (4): IntRange.cs, ToString(), Equals(), IntRange()

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitUnitLock(), Perpetuum.Zones.Locking, VisitTerrainLock()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, if(), GetHashCode(), Perpetuum.Zones.Effects.ZoneEffects

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, Perpetuum.RequestHandlers.Markets, using(), HandleRequest()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, OnDebugLOS(), IsInLineOfSight(), if()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, ShiftedConsumerTimer(), action(), IsPassed()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, TemplatePickItem, Perpetuum.AdminTool.Common

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, ProductionDescription(), foreach(), if()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, ZoneEnterInfo(), Perpetuum.Zones

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, PassableMapBuilder(), foreach(), if()

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, ReloadAsync(), catch(), if()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, StrongHoldZone(), Perpetuum.Zones

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, RandomWalkableAroundPositionFinder(), if(), for()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, if(), ToGatheringIndustrialDroneAI(), GuardIndustrialDroneAI()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, MissionFilter(), if(), foreach()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, RemoteChannelEventHandler(), Perpetuum.Zones.RemoteControl, Equals()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), ApplyEffectModifiers()

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, Perpetuum.AdminTool.Economy, EconomyVelocityRow

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, Visit(), if(), ContainerFinder()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, CalculateBarrier(), BarrierInfo(), TerraformableAltitude()

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, OnUnitVisibilityUpdated(), UpdateUnitVisibility(), if()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, ExpiringLosHolder(), Perpetuum.Units

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitMineralLayer(), VisitLayer(), VisitOreLayer()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, if(), SendPacketToGang(), GetGangMembers()

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, Open.Nat.Exceptions, NatDeviceNotFoundException()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, Open.Nat.Upnp, ToXml()

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, YellowPagesSearch, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, if(), OnPickAttributeClick(), OnRemoveStatClick()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, GetAffectedTargetsRecursively(), ScorcherModule(), if()

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, if(), EnvironmentalEffectHandler(), OnStateChange()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, foreach(), if(), ExtensionRemoveLevel()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, GetRobotInfo(), if(), PerpetuumException()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView(), Perpetuum.AdminTool.Views

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, foreach(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, WeatherEventMessage()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, AggregateFieldInfo, Perpetuum.AdminTool.Entities

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, Perpetuum.AdminTool.Entities, EntitiesSnapshot

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow(), Perpetuum.AdminTool.Seasons

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), using()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged(), OnSelectedPackageChanged()

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Perpetuum.EntityFramework, Fix(), RandomIDGenerator

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, Perpetuum.Bootstrapper, EntityAggregateServices

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, Perpetuum.RequestHandlers.Standings, using(), HandleRequest()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, AddEffectModifier(), if(), HarvestingAmountModifierProperty()

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, ConfirmRetreat(), if(), AddProperty()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, ReownDefaultStructure(), BaseReown(), if()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, PerpetuumException(), CharacterCreate(), if()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, Perpetuum.AdminTool.Economy, EconomySnapshotRow

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, ModuleTemplate(), if(), Create()

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, Perpetuum.Items.Templates, IRobotTemplateRelation

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, RobotTemplate(), if(), foreach()

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Encode(), Open.Nat.Upnp.Messages

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, Open.Nat.Upnp, DiscoveryResponseMessage()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, IRobotTemplateServices, Perpetuum.Items.Templates

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyWealthRow

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, foreach(), if(), for()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, Perpetuum.Zones.Teleporting, CreateDeployableItem(), if()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateICSCoin(), CreateUniversalCoin(), Coin()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, QuadTree(), Add(), if()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, CheckDeploymentAndThrow(), if(), MobileWorldTeleport()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketOrdersView()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow, Perpetuum.AdminTool.AutoMarket

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetByAccountTransactionType(), GetProductInfos(), Perpetuum.Accounting

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, DeviceEventArgs(), Open.Nat.EventArgs

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageUsageRow(), while(), PackageRepository()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, using(), PerpetuumException(), CreateMessageToClient()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, AutoMarketOrderRow, Perpetuum.AdminTool.AutoMarket

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, if(), catch(), foreach()

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, if(), PerpetuumException(), RobotTemplateUpdate()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationSetInfo, HandleRequest()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, while(), FlockRepository(), LoadPresencePicksAsync()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, MissionStructureNameGenerator, Generate(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, Perpetuum.AdminTool.ViewModels, ConfirmSqlViewModel()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, OnIsLoadingChanged(), catch(), foreach()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow, Perpetuum.AdminTool.Economy

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, NpcStateAnnouncer(), if(), WriteNPCStateAnnouncerLog()

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, ConvertFromString(), if(), WriteEnvironmentToSql()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, if(), CorePumpHandler(), foreach()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, LogTransaction(), ItemDeployer(), Deploy()

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, LabelMeta(), Perpetuum.AdminTool.AutoMarket

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, Equals(), DateTimeRange(), if()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, IntervalLayerSaver(), SaveLayer(), if()

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, CorporationConfiguration, Perpetuum

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, NullGenerator

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, if(), foreach(), CustomDictionary()

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, AppSettings, Perpetuum.AdminTool.Settings

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, Perpetuum.AdminTool.Templates, LoadAllAsync(), while()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.50
Nodes (4): Chat.cs, GetChatLogger(), _chatLoggerFactory(), Chat()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, foreach(), if(), TranslationStore()

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, Equals(), GenxyString(), if()

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, RefreshAvailableMaterials(), if(), OnPropertyChanged()

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddTemplateRelationRowViewModel()

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, if(), foreach(), while()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, Perpetuum.Units, ReadOnlyOptionalProperty()

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, IsPresenceInSpawningState()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, if(), RoamingState(), foreach()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, IsInRange(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, OnSpawned()

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Perpetuum.Zones.Movements, Update(), Start()

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, Perpetuum.RequestHandlers.Zone, NPCCheckCondition, HandleRequest()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, RandomFlockInfo, Perpetuum.Zones.NpcSystem.Presences

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, IRandomStaticPresence, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, Perpetuum.Zones.Artifacts.Scanners, ArtifactScanResult

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, foreach(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, if(), EscortCombatDroneAI(), WriteLog()

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, PBSGetNetwork, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, Perpetuum.Groups.Corporations, IVolunteerCEORepository

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, ToString(), OnPropertyChanged(), DynamicProperty()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, HarvestingIndustrialTurretAI()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, GuardCombatDroneAI(), if(), ToAttackCombatDroneAI()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, CreateAccountFromRecord(), Get(), if()

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, MobileStrongholdTeleport(), if(), CheckDeploymentAndThrow()

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, Perpetuum.Services.EventServices.EventMessages, GameTimeMessage()

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView(), Perpetuum.AdminTool.Views

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, PerpetuumException(), if(), CharacterSelect()

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, SapStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, ISparkRepository, Perpetuum.Services.Sparks

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.AutoMarket

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem, Perpetuum.AdminTool.AutoMarket

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, Perpetuum.Tests.Integration.Infrastructure, DatabaseCollection

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, Perpetuum.Zones.Artifacts.Scanners, if(), CreateArtifactScanner()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, Perpetuum.AdminTool.Economy, EconomySinkData

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexRow

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, if(), GetAll(), SparkRepository()

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, RawSqlChange(), if(), BuildInsert()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Kernel, Perpetuum.Services.TechTree

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, Perpetuum.AdminTool.NewRobot, OnNameChanged()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, Perpetuum.AdminTool.NewItem, TechTreeGroupPickItem()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, HandleRequest(), ZoneFixPBS, Perpetuum.RequestHandlers.Zone

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, Perpetuum.EntityFramework, IEntityServices, IEntityFactory

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, PackageItemPickItem(), foreach(), if()

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, if(), PerpetuumException(), TechTreeUnlock()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets, Perpetuum.AdminTool.Economy

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, Perpetuum.AdminTool.Seasons, MaterialPickItem()

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddNpcLootRowViewModel()

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, CoreRecharger, NullCoreRecharger, Perpetuum.Units

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, Equals(), TechTreeNode(), if()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, MiningIndustrialTurretAI()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, catch(), Perpetuum.RequestHandlers, if()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, LoadFromDb(), CharacterSocial(), if()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, AbortMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.50
Nodes (4): GZip.cs, Decompress(), Perpetuum, fixed()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, GetLastOnline(), Perpetuum.Host

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, GetPropertyModifier(), TryGetPropertyModifier(), Perpetuum.Items

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo(), Perpetuum.AdminTool.NewItem

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetMemberRow

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, StatRow(), Perpetuum.AdminTool.Entities

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, OnFlushing(), Flush(), if()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, if(), SetAmmo(), SendAmmoUpdatePacketToPlayer()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, Perpetuum.Log, ILogEvent

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, if(), PersistentArtifactGenerator(), ArtifactSpawnRate()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), using()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, TimedProcess(), Update(), ProcessDecorator()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, if(), for(), while()

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, if()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, RobotTemplateServices, Perpetuum.Bootstrapper

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, PBSCheckDeployment, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, while(), if(), Clear()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, DirectMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketRawMaterialRow

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, Perpetuum.AdminTool.Economy, EconomyMoneySupplyData

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, EconomyNicFlowRow, Perpetuum.AdminTool.Economy

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, Perpetuum.EntityFramework, IEntity

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, Perpetuum.AdminTool.Economy, EconomyMarketData

### Community 2711 - "Entity (Community 2711)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs, CorporationBulletinEvent.cs

### Community 2694 - "Entity (Community 2694)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs, ReadWriteRole.cs

### Community 2700 - "Entity (Community 2700)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, AllianceRole.cs, Perpetuum.Groups.Alliances

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs, PresenceType.cs

### Community 2707 - "Entity (Community 2707)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, Perpetuum.AdminTool.Settings, ApplyMode.cs

### Community 2710 - "Entity (Community 2710)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, ArtifactType.cs, Perpetuum.ExportedTypes

### Community 2693 - "Entity (Community 2693)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, PBSLogType.cs, Perpetuum.Zones.PBS

### Community 2691 - "Entity (Community 2691)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs

### Community 2702 - "Entity (Community 2702)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, BasicPanelMode.cs, Perpetuum.AdminTool.NewItem

### Community 2703 - "Entity (Community 2703)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem

### Community 2704 - "Entity (Community 2704)"
Cohesion: 1.00
Nodes (3): EnablerExtensionRow.cs, EnablerExtensionRow.cs, Perpetuum.AdminTool.NewItem

### Community 2695 - "Entity (Community 2695)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, Perpetuum.Zones.Terrains, BlockingFlags.cs

### Community 2699 - "Entity (Community 2699)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, if(), StaticSpawnState()

### Community 2697 - "Entity (Community 2697)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, SelfDestructModule(), if()

### Community 2696 - "Entity (Community 2696)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, GetAltitudeAsDouble(), AltitudeLayer()

### Community 2698 - "Entity (Community 2698)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, Get(), if()

### Community 2701 - "Entity (Community 2701)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, SortChildren(), foreach()

### Community 2705 - "Entity (Community 2705)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, Perpetuum.AdminTool.NewItem, NewStatRow.cs

### Community 2706 - "Entity (Community 2706)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs, PropertyModifierRow.cs

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs, PBSConnectionType.cs

### Community 2708 - "Entity (Community 2708)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, Perpetuum.AdminTool.Translations, NameOf()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2709 - "Entity (Community 2709)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, AggregateFormula.cs, Perpetuum.ExportedTypes

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, Create(), CreateWithRandomEID()

### Community 2451 - "Entity (Community 2451)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, if(), CorporationRemoveMember()

### Community 2454 - "Entity (Community 2454)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AssaultRemoteControllerModule(), AddProperty()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, if(), AccountUpdate()

### Community 2457 - "Entity (Community 2457)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, CorporationLeave(), if()

### Community 2456 - "Entity (Community 2456)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, GenxyToken.cs, Perpetuum.GenXY

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, ExtensionBuyForPoints(), if()

### Community 2452 - "Entity (Community 2452)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationDocumentType.cs, CorporationDocumentType.cs

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, MarketCancelItem(), if()

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, if(), MarketCreateSellOrder()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, ConverterExtensions.cs, Perpetuum.Converters

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, using(), if()

### Community 2455 - "Entity (Community 2455)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, if(), MarketPriceCollector()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine.TransportAssignments, TransportAssignmentEvent.cs, TransportAssignmentEvent.cs

### Community 2501 - "Entity (Community 2501)"
Cohesion: 1.00
Nodes (3): Open.Nat.Pmp, PmpConstants.cs, PmpConstants.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, UnitStateFlags.cs, Perpetuum.Units

### Community 2488 - "Entity (Community 2488)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, ContainerAccess.cs, Perpetuum.Containers

### Community 2499 - "Entity (Community 2499)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2495 - "Entity (Community 2495)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs, ITerraformHandler.cs

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, RechargeCore(), if()

### Community 2497 - "Entity (Community 2497)"
Cohesion: 1.00
Nodes (3): BeamState.cs, Perpetuum.Zones.Beams, BeamState.cs

### Community 2491 - "Entity (Community 2491)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, Perpetuum.Services.Mail, PreMadeMailNames.cs

### Community 2490 - "Entity (Community 2490)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailType.cs, MailType.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, Perpetuum.Zones, ZoneCommand.cs

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailFolder.cs, MailFolder.cs

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, Perpetuum.Accounting.Characters, CharacterConstants.cs

### Community 2493 - "Entity (Community 2493)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, if(), PathMovement()

### Community 2496 - "Entity (Community 2496)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, AggressorAI(), if()

### Community 2648 - "Entity (Community 2648)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, if(), ExtensionGive()

### Community 2649 - "Entity (Community 2649)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, TerrainControlFlags.cs, Perpetuum.Zones.Terrains

### Community 2660 - "Entity (Community 2660)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, foreach(), if()

### Community 2647 - "Entity (Community 2647)"
Cohesion: 1.00
Nodes (3): TerrainCondition.cs, TerrainCondition.cs, Perpetuum.Zones.Terrains

### Community 2643 - "Entity (Community 2643)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, Position(), if()

### Community 2655 - "Entity (Community 2655)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, BuildDeleteLeaderboardReward(), RawSqlChange()

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper

### Community 2644 - "Entity (Community 2644)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, Equals(), ZoneEffect()

### Community 2661 - "Entity (Community 2661)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, foreach(), if()

### Community 2659 - "Entity (Community 2659)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, foreach(), if()

### Community 2658 - "Entity (Community 2658)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddPresenceRowViewModel.cs

### Community 2657 - "Entity (Community 2657)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2654 - "Entity (Community 2654)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, Perpetuum.AdminTool.NewRobot, NewBonusRow.cs

### Community 2663 - "Entity (Community 2663)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2650 - "Entity (Community 2650)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs, EquipmentSetRow.cs

### Community 2646 - "Entity (Community 2646)"
Cohesion: 1.00
Nodes (3): PlantType.cs, PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants

### Community 2664 - "Entity (Community 2664)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, foreach(), if()

### Community 2645 - "Entity (Community 2645)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals

### Community 2651 - "Entity (Community 2651)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs

### Community 2656 - "Entity (Community 2656)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, if(), OnPropertyChanged()

### Community 2653 - "Entity (Community 2653)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewComponentRow.cs, NewComponentRow.cs

### Community 2475 - "Entity (Community 2475)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, GetFacilityType(), PBSResearchKitForgeEnablerNode

### Community 2479 - "Entity (Community 2479)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.CombatLogs, CombatEventHandler.cs, CombatEventHandler.cs

### Community 2478 - "Entity (Community 2478)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs, TeleportDescriptionType.cs

### Community 2484 - "Entity (Community 2484)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): ZoneExitType.cs, ZoneExitType.cs, Perpetuum.Zones

### Community 2473 - "Entity (Community 2473)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, if(), return()

### Community 2480 - "Entity (Community 2480)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, Perpetuum.Zones.Terrains.Materials, MaterialType.cs

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, PBSProductionFacilityNodeHelper(), if()

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, RemoteChannel(), if()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2485 - "Entity (Community 2485)"
Cohesion: 0.67
Nodes (3): Program.cs, Perpetuum.ServerService2, Program

### Community 2482 - "Entity (Community 2482)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, if(), SparkRemove()

### Community 2486 - "File (Community 2486)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2483 - "Entity (Community 2483)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, if(), SparkUnlock()

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, if(), HunterRetreatAI()

### Community 2629 - "Entity (Community 2629)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2628 - "Entity (Community 2628)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, LayerType.cs, LayerType.cs

### Community 2639 - "Entity (Community 2639)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Perpetuum, Stubs.cs

### Community 2623 - "Entity (Community 2623)"
Cohesion: 1.00
Nodes (3): Open.Nat, Finalizer.cs, Finalizer.cs

### Community 2624 - "Entity (Community 2624)"
Cohesion: 0.67
Nodes (3): Mapping.cs, Mapping(), if()

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, UpdatePacketControl.cs, Perpetuum.Units

### Community 2625 - "Entity (Community 2625)"
Cohesion: 1.00
Nodes (3): UpnpConstants.cs, Open.Nat.Upnp, UpnpConstants.cs

### Community 2641 - "Entity (Community 2641)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2627 - "Entity (Community 2627)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, ResearchCostRow.cs, ResearchCostRow.cs

### Community 2640 - "Entity (Community 2640)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, foreach(), if()

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (3): TradeState.cs, TradeState.cs, Perpetuum.Services.Trading

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, ServerMessageType.cs, Perpetuum.Services.Relay

### Community 2634 - "Entity (Community 2634)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, foreach(), if()

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TierType.cs, TierType.cs

### Community 2622 - "Entity (Community 2622)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, Create(), MineralNodeGeneratorFactory()

### Community 2626 - "Entity (Community 2626)"
Cohesion: 1.00
Nodes (3): EconomyPriceIndexBasketItem.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, RelayState.cs, RelayState.cs

### Community 2633 - "Entity (Community 2633)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, Perpetuum.ExportedTypes, TechTreeGroup.cs

### Community 2637 - "Entity (Community 2637)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, SeasonScoringMode.cs, Perpetuum.Services.Seasons

### Community 2630 - "Entity (Community 2630)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, Perpetuum.ExportedTypes, ExtensionNames.cs

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, TechTreePointType.cs, Perpetuum.ExportedTypes

### Community 2602 - "Entity (Community 2602)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2588 - "Entity (Community 2588)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, PresetCorporationRoles.cs, PresetCorporationRoles.cs

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, Perpetuum.Groups.Corporations, CorporationRole.cs

### Community 2590 - "Entity (Community 2590)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, if(), PropertyModifierCollection()

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): GroundType.cs, GroundType.cs, Perpetuum.Zones.Terrains

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs, PlantScannerMode.cs

### Community 2591 - "Entity (Community 2591)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Looting, LootContainerType.cs, LootContainerType.cs

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, if(), ItemErrorNotifier()

### Community 2595 - "Entity (Community 2595)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, OneLocationTest(), if()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers

### Community 2601 - "Entity (Community 2601)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, if(), BaseSetDockingRights()

### Community 2584 - "Entity (Community 2584)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, if(), return()

### Community 2592 - "Entity (Community 2592)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, EnergyVampireModule(), if()

### Community 2597 - "Entity (Community 2597)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, Perpetuum, ErrorCodes.cs

### Community 2599 - "Entity (Community 2599)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2593 - "Entity (Community 2593)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, AddProperty(), TacticalRemoteControllerModule()

### Community 2548 - "Entity (Community 2548)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, MiningAmountModifierProperty(), AddEffectModifier()

### Community 2543 - "Entity (Community 2543)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Log

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2542 - "Entity (Community 2542)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, CreateExceptionString(), if()

### Community 2536 - "Entity (Community 2536)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2533 - "Entity (Community 2533)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, ArtifactScannerFactory(), foreach()

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, if(), GangUpdatePacketBuilder()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 1.00
Nodes (3): GangRole.cs, GangRole.cs, Perpetuum.Groups.Gangs

### Community 2540 - "Entity (Community 2540)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, PackItem(), Visit()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 0.67
Nodes (3): GZip.cs, using(), Compress()

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, Issue039InsuranceTransactionTests(), InvokeRefresh()

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): Perpetuum, MessageConstants.cs, MessageConstants.cs

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, NonPersistentArtifactGenerator(), if()

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2519 - "Entity (Community 2519)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, CycleTimeProperty(), if()

### Community 2532 - "Entity (Community 2532)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2522 - "Entity (Community 2522)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, foreach(), Perpetuum

### Community 2518 - "Entity (Community 2518)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, if(), EnergyTransfererModule()

### Community 2520 - "Entity (Community 2520)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, FalloffProperty(), if()

### Community 2528 - "Entity (Community 2528)"
Cohesion: 1.00
Nodes (3): SapState.cs, SapState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, NpcState.cs, NpcState.cs

### Community 2524 - "Entity (Community 2524)"
Cohesion: 1.00
Nodes (3): PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs, Perpetuum.Services.Channels

### Community 2525 - "Entity (Community 2525)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PresetChannelRoles.cs, PresetChannelRoles.cs

### Community 2530 - "Entity (Community 2530)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): PinSlot.cs, PinSlot.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, ChannelCommand.cs, Perpetuum.Services.Channels

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, SlotFlags.cs, Perpetuum.Modules

### Community 2531 - "Entity (Community 2531)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs, BehaviorType.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountExtensionPenaltyType.cs, AccountExtensionPenaltyType.cs

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, OnPropertyChanged(), if()

### Community 2516 - "Entity (Community 2516)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, RequestHandlerFactory.cs, Perpetuum.Host.Requests

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, BuildFileName(), if()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, foreach(), if()

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): NewEntityViewModel.cs, NewEntityViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2502 - "Entity (Community 2502)"
Cohesion: 1.00
Nodes (3): Open.Nat.Utils, WellKnownConstants.cs, WellKnownConstants.cs

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Perpetuum, Keywords.cs

### Community 2510 - "Entity (Community 2510)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, BeamType.cs, BeamType.cs

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): HostState.cs, HostState.cs, Perpetuum.Host

### Community 2511 - "Entity (Community 2511)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, EffectCategory.cs, EffectCategory.cs

### Community 2512 - "Entity (Community 2512)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, Perpetuum.ExportedTypes, DefinitionNames.cs

### Community 2508 - "Entity (Community 2508)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, if(), OnRemoveClick()

### Community 2514 - "Entity (Community 2514)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, TeleportConnectColumns(), ConnectColumns()

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2509 - "Entity (Community 2509)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, Perpetuum.ExportedTypes, AggregateField.cs

### Community 2507 - "Entity (Community 2507)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2621 - "Entity (Community 2621)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, Perpetuum.Zones.Finders, ZonePositionFinder()

### Community 2612 - "Entity (Community 2612)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, if(), CheckRoamingConditions()

### Community 2609 - "Entity (Community 2609)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2611 - "Entity (Community 2611)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, foreach(), if()

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, ObservableExtensions.cs, Perpetuum.Reactive

### Community 2613 - "Entity (Community 2613)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, using(), if()

### Community 2604 - "Entity (Community 2604)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2618 - "Entity (Community 2618)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, foreach(), if()

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, if(), MarketRemoveItems()

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2617 - "Entity (Community 2617)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, RobotComponentType.cs, Perpetuum.Robots

### Community 2605 - "Entity (Community 2605)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2608 - "Entity (Community 2608)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2614 - "Entity (Community 2614)"
Cohesion: 1.00
Nodes (3): Perpetuum.Collections.Spatial, GridDistricts.cs, GridDistricts.cs

### Community 2610 - "Entity (Community 2610)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2620 - "Entity (Community 2620)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, CopyToPointer(), Perpetuum

### Community 2603 - "Entity (Community 2603)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2607 - "Entity (Community 2607)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs

### Community 2720 - "Entity (Community 2720)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, AccountTransactionType.cs, Perpetuum.Accounting

### Community 2724 - "Entity (Community 2724)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2721 - "Entity (Community 2721)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2718 - "Entity (Community 2718)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, if(), MarketItemsInRange()

### Community 2722 - "Entity (Community 2722)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2717 - "Entity (Community 2717)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, GenxyVersion.cs, Perpetuum.Common

### Community 2719 - "Entity (Community 2719)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2723 - "Entity (Community 2723)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, ZoneSaveLayer(), SaveZoneLayers()

### Community 2716 - "Entity (Community 2716)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2715 - "Entity (Community 2715)"
Cohesion: 1.00
Nodes (3): ProtocolType.cs, Open.Nat.Enums, ProtocolType.cs

### Community 2714 - "Entity (Community 2714)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AttributeFlags.cs, AttributeFlags.cs

### Community 2713 - "Entity (Community 2713)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, if(), GangInviteReply()

### Community 2712 - "Entity (Community 2712)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, CategoryFlags.cs, CategoryFlags.cs

### Community 2669 - "Entity (Community 2669)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common.Loggers.Transaction, TransactionType.cs, TransactionType.cs

### Community 2673 - "Entity (Community 2673)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, Perpetuum.Services.Channels, ChannelNotify.cs

### Community 2679 - "Entity (Community 2679)"
Cohesion: 1.00
Nodes (3): CharacterSocialExtensions.cs, CharacterSocialExtensions.cs, Perpetuum.Services.Social

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, if(), ClosestWalkablePositionFinder()

### Community 2674 - "Entity (Community 2674)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, Perpetuum.Services.Channels, ChannelType.cs

### Community 2666 - "Entity (Community 2666)"
Cohesion: 1.00
Nodes (3): TechTreePlacementRow.cs, Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2678 - "Entity (Community 2678)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, SeasonServiceLocator.cs, Perpetuum.Services.Seasons

### Community 2684 - "Entity (Community 2684)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 1.00
Nodes (3): Faction.cs, Faction.cs, Perpetuum.Zones.NpcSystem

### Community 2665 - "Entity (Community 2665)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, Perpetuum, AccessRoles.cs

### Community 2668 - "Entity (Community 2668)"
Cohesion: 1.00
Nodes (3): DamageType.cs, Perpetuum.Modules.Weapons, DamageType.cs

### Community 2672 - "Entity (Community 2672)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, SendMessage(), using()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 2676 - "Entity (Community 2676)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relics.Relics, Relic.cs, Relic.cs

### Community 2670 - "Entity (Community 2670)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, SetMemberRole(), JoinChannel()

### Community 2671 - "Entity (Community 2671)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, ChannelMemberRole.cs, Perpetuum.Services.Channels

### Community 2687 - "Entity (Community 2687)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, NpcTemplateType.cs, Perpetuum.Zones.NpcSystem

### Community 2686 - "Entity (Community 2686)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, Perpetuum.Zones.NpcSystem, NpcSpecialType.cs

### Community 2667 - "Entity (Community 2667)"
Cohesion: 1.00
Nodes (3): PortMapper.cs, Open.Nat, PortMapper.cs

### Community 2675 - "Entity (Community 2675)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageRecipient.cs, ServerMessageRecipient.cs

### Community 2683 - "Entity (Community 2683)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2680 - "Entity (Community 2680)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Artifacts.Repositories, ArtifactReadMode.cs, ArtifactReadMode.cs

### Community 2583 - "Entity (Community 2583)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, if(), SetStanding()

### Community 2572 - "Entity (Community 2572)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2574 - "Entity (Community 2574)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, MaterialProbeType.cs, Perpetuum.Zones.Scanning

### Community 2575 - "Entity (Community 2575)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneEnterType.cs, ZoneEnterType.cs

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, EpForActivityType.cs, Perpetuum

### Community 2577 - "Entity (Community 2577)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountState.cs, AccountState.cs

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.RemoteControl, TurretType.cs, TurretType.cs

### Community 2578 - "Entity (Community 2578)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, MtProductHelper(), GetAllProducts()

### Community 2581 - "Entity (Community 2581)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitUpdateTypes.cs, UnitUpdateTypes.cs

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): EntityDbState.cs, EntityDbState.cs, Perpetuum.EntityFramework

### Community 2569 - "Entity (Community 2569)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, CoreAcceptHandler.cs, CoreAcceptHandler.cs

### Community 2576 - "Entity (Community 2576)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, if(), TeleportGetChannelList()

### Community 2580 - "Entity (Community 2580)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2571 - "Entity (Community 2571)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, PBSEventType.cs, Perpetuum.Zones.PBS

### Community 2567 - "Entity (Community 2567)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, if(), TrySetPrimaryLock()

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, Perpetuum.Units, UnitDataType.cs

### Community 2570 - "Entity (Community 2570)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEnergyState.cs, PBSEnergyState.cs

### Community 2568 - "Entity (Community 2568)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2565 - "Entity (Community 2565)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Insurance, InsuranceType.cs, InsuranceType.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, TechTreePointsHandler(), if()

### Community 2556 - "Entity (Community 2556)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonActivityType.cs, SeasonActivityType.cs

### Community 2554 - "Entity (Community 2554)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, CharacterDefaultExtensionHelper(), IsStartingExtension()

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, CombatLogType.cs, Perpetuum.Units

### Community 2553 - "Entity (Community 2553)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, PortalSpawner(), if()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, RobotInfoPacketBuilder(), AppendRobotProperties()

### Community 2560 - "Entity (Community 2560)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2564 - "Entity (Community 2564)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 2563 - "Entity (Community 2563)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, ModulePropertyModifiersReader(), foreach()

### Community 2551 - "Entity (Community 2551)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum, Perpetuum.cs

### Community 2549 - "Entity (Community 2549)"
Cohesion: 1.00
Nodes (3): Perpetuum.PathFinders, PathFinderNodeType.cs, PathFinderNodeType.cs

### Community 2559 - "Entity (Community 2559)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS

### Community 2562 - "Entity (Community 2562)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, if(), foreach()

### Community 2561 - "Entity (Community 2561)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, MiningProbeRangeProperty(), if()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, Perpetuum, AccessLevel.cs

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): EventType.cs, Perpetuum.Services.EventServices, EventType.cs

### Community 2468 - "Entity (Community 2468)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking.Locks, TerraformDirection.cs, TerraformDirection.cs

### Community 2470 - "Entity (Community 2470)"
Cohesion: 1.00
Nodes (3): LockType.cs, LockType.cs, Perpetuum.Zones.Locking

### Community 2463 - "Entity (Community 2463)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, Perpetuum.Zones, ZoneType.cs

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, foreach(), if()

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): LockState.cs, LockState.cs, Perpetuum.Zones.Locking

### Community 2464 - "Entity (Community 2464)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine, ProductionEnums.cs, ProductionEnums.cs

### Community 2459 - "Entity (Community 2459)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, Perpetuum.Services.MissionEngine, MissionEnums.cs

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, Perpetuum.Zones.Intrusion, IntrusionEvents.cs

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, StabilityBonusType.cs, StabilityBonusType.cs

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2734 - "Entity (Community 2734)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2737 - "Entity (Community 2737)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

### Community 2727 - "Entity (Community 2727)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2731 - "Entity (Community 2731)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2726 - "Entity (Community 2726)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2729 - "Entity (Community 2729)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2733 - "Entity (Community 2733)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2735 - "Entity (Community 2735)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2738 - "File (Community 2738)"
Cohesion: 1.00
Nodes (2): LogType.cs, Perpetuum.Services.TechTree

### Community 2739 - "Entity (Community 2739)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2730 - "Entity (Community 2730)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2736 - "Entity (Community 2736)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2740 - "Entity (Community 2740)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2741 - "Entity (Community 2741)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2732 - "Entity (Community 2732)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2725 - "Entity (Community 2725)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2728 - "Entity (Community 2728)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

