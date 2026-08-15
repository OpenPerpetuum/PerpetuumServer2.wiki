# Graph Report - src  (2026-08-15)

## Summary
- 20766 nodes · 35058 edges · 2738 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `IWeatherService` - 3 edges
2. `ListContainer` - 3 edges
3. `UnstackAmount` - 3 edges
4. `LootItemRepository` - 3 edges
5. `SetItemName` - 3 edges
6. `RelocateItems` - 3 edges
7. `PackItems` - 3 edges
8. `ILootItemRepository` - 3 edges
9. `Perpetuum.Zones.Intrusion` - 2 edges
10. `LimitedCapacityContainer` - 2 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, ZoneEnableDegrade(), ZoneDrawStatMap(), SetMaxSessions(), Secure(), ZoneSetTilesTerraformProtectCombo(), ZoneSetTilesSyndicate(), ZoneSetTilesTerraformProtect() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, OnRemovedFromZone(), OnPropertyChanged(), OnPropertyChanging(), IsWalkable(), IsInRangeOf3D(), foreach() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, TryAdvanceTargetGroup(), ToDictionary(), ToString(), PrepareInfoDictionary(), Perpetuum.Services.MissionEngine.Missions, IsTargetLinked(), LoadParticipantsFromDb() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, Exists(), CorporationWallet(), CreateCacheKey(), ResetAllExtensions(), RemoveFromCache(), ReloadContainerOnZoneAsync(), IsRobotSelectedForOtherCharacter() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, FullArmorRepair(), EnlistTransaction(), HandlePlayerDeadAsync(), HandlePlayerDead(), OnDead(), OnCellChanged(), ReloadContainer() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, Log(), LockUnitRandomTarget(), CheckPrimaryQuantityAndThrow(), CheckMineralAsPrimaryDefinition(), ToDictionary(), SubmitItemRandomTarget() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, WriteMemberHistory(), ToDictionary(), RemoveMember(), Perpetuum.Groups.Corporations, OnMemberRemoved(), OnDeleteFromDb() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, OnRemovedFromZone(), OnCanApplyDespawnEffect(), AddLoot(), Add(), SendLootListToPlayer() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, OnTargetComplete(), LootZoneTarget(), OnHandleMissionEvent(), GetRange(), GetPosition(), HarvestPlantEventInfo() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, ReadDoubleBytes(), ReadDictionary(), ReadDecimalLong(), Area(), ReadLong(), ReadKey() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, AddExtensionPointWithBoosting(), AddExtensionPointsSpent(), walletFactory(), UnlockEpAndReset(), return(), GetSumExtensionPointsSpentByCharacter() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, for(), Factory(), EnqueueLayerUpdates(), HandleGetModuleInfo(), HandleGetLootList(), HandleTakeLoot(), HandleSetTerrainLockParameters() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, ResearchRandomTarget(), ResearchMissionTarget(), HarvestPlantMissionTarget(), GenerateMissionTargetFromConfigRecord(), DrillMineralRandomTarget(), DrillMineralMissionTarget() (+37 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): Outpost.cs, Perpetuum.Zones.Intrusion, OnUpdate(), OnSAPTimeOut(), GetOwnerRefundMultiplier(), GetIntrusionStabilityPublicLog(), GetMessageChangeLog(), ClearSiteMessage() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, ValidatePBSDockingBasePlacement(), ValidateExpiringPBSDockingBasePlacement(), IsExpiringBaseOrEgg(), IsAnyBlockingInRangeWithBeams(), IsBaseOrEgg(), IsPBSInRange(), IsOfflineOnReinforce() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, TryGetInvite(), Stop(), ScheduleIntrusionIncome(), Start(), IsInLeavePeriod(), InviteCycle() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, using(), while(), Update(), QueryCPRGForge(), Refine(), PrototypeStart(), InformProductionEvent() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, LookUpPrimaryDefinitionOrSelectRandomCalibrationProgram(), LookupPrimaryDefinitionOrSetFromPools(), LookUpSecondaryDefinitionOrSelectItem(), GetRandomNpcAmountByLevel(), GetPossibleStructureTargets(), GetPossibleMissionSpots(), foreach() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, GetAdditiveComponentForPoints(), GetAdditiveComponent(), foreach(), EndCalibrationProgramForge(), EndProduction(), ReturnReservedItems() (+36 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, OnSave(), OnUnitDamageTaken(), OnUnitPropertyChanged(), ToNormal(), SetReinforceCounter(), SetReinforceOffset() (+35 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, Factory(), ForceComplete(), GetRewardFee(), AdvanceTarget_MassProduce(), AdvanceTarget_LockUnit(), AdvanceTarget_LootItem(), ToString() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, return(), LookUpGrindAmount(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, ListMissionTypes(), CreateSlimMissionInfo(), CreateLocationInfo(), CreateLocationsDictionary() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_summon_npc_egg(), Visit_MissionTarget_scan_unit(), Visit_MissionTarget_spawn_item(), Visit_MissionTarget_submit_item(), Visit_MissionTarget_RND_use_switch(), Visit_MissionTarget_scan_mineral(), Visit_MissionTarget_scan_container() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, InsertStatsForPeriod(), IsOnGammaZone(), InsertVendorBuyOrder(), ToDictionary(), Visit(), GetVendorEid(), GetRealMarketFee() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, OnRemovedFromZone(), OnLoadFromDb(), OnInsertToDb(), Perpetuum.Zones.PBS.DockingBases, OnUpdateToDb(), PBSDockingBase() (+30 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.05
Nodes (37): Position.cs, GetHashCode(), GetAngle(), GetEightNeighbours(), CompareTo(), IsValid(), IsTileChange(), IsNeighbouring2DInt() (+29 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, IModuleState, HandleException(), IdleState(), if(), ActiveModule, Update() (+29 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): Robot.cs, InitProperties(), InitLockHander(), Initialize(), IncreaseHeatLevelByValue(), UseItem(), UpdateVisibilityOf(), VisitModules() (+28 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, DeleteParticipants(), CollectIncompleteTargetsByType(), ComputeParticipantBonusMultiplier(), CreateTargetsInProgress(), InitStaticInfos(), InitSearchOrigin(), if() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, OnRsaKeyReceived(), OnProcessOutputRawData(), OnReceived(), HandleLocalRequest(), Disconnect(), ForceQuit() (+26 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, Visit(), WriteLog(), RemoveConnectedObject(), ReadConnectionsFromSql(), Perpetuum.Zones.PBS.Connections, RemoveAllConnections() (+25 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, GetDouble(), GetFieldType(), GetDecimal(), GetDataTypeName(), GetChar(), GetData() (+25 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, ProcessSeasonEnd(), OnSessionAdded(), Perpetuum.Services.Seasons, NotifyOnlinePlayersSeasonStarted(), foreach(), if() (+24 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreateBlockingMap(), CreateControlFlagMap(), CreateControlMap(), CreateMineralsToNormalizedBitmap(), CreateMissionTargetsMap(), CreateNewFlagsMap(), CreateStructuresMap() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, CountTypeOnZone(), CopyMySecondaryDefinitionToTarget(), CopyMyPrimaryDefinitionToTarget(), AddParametersToArchive(), MissionTarget(), MakeName(), IsTargetNameTaken() (+24 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, AddCentralBank(), AcceptVisitor(), DockingBase(), DockIn(), CreateStarterRobotForCharacter(), GetItemShop() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, RiftActivator, RemoveFromZone(), Rift(), IConfigurablePortal, Deploy(), DespawningTargettedPortal() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, OnDamageTaken(), LookingForMiningTargets(), LookingForHarvestingTargets(), IsInAggroRange(), OnRemovedFromZone(), OnEnterZone(), OnPropertyChanged() (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (31): Mill.cs, PerpetuumException(), OnDeleteFromDb(), Perpetuum.Services.ProductionEngine.Facilities, OnRemoveFromGame(), TryNextRound(), QueryMaterialAndTime(), RealMaxSlotsPerCharacter() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, MarkLeaderboardDelivered(), InsertRedeemableItems(), InvalidOperationException(), InsertTierClaim(), TryMarkIntroMailSent(), GetClaimedTierIds(), GetActivityRates() (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, CountLinesForCharacter(), CheckOwner(), DeleteAllByFacilityEid(), DeleteById(), DecreaseRounds(), PostMassProduction(), PerpetuumException() (+23 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, ReadUtf8String(), ReadUShort(), ReadToEnd(), ReadString(), AppendDouble(), AppendBool(), AppendArea() (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): Outpost.cs, InsertIntrusionLog(), InsertIntrusionEffectLog(), InsertDockingRightsLog(), InitStabilityListener(), ReactStabilityChanges(), ProductionStabilityLoss(), PublishMessage() (+22 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, GetFacilityType(), GetDebugInfo(), GetFacilityLevelBase(), WarmupEnergyState(), TryCollectCoreConsumption(), CreateWarmUpEnergyState() (+21 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, ReturnReservedItems(), SendFacilityInfo(), RemoveStorage(), AddChild(), EndProduction(), CancelProduction(), MoveItemsToStorage() (+21 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, FetchItemMissionTarget(), DrillMineralMissionTarget(), AcceptVisitor(), DockInMissionTarget(), ReachPositionMissionTarget(), PrototypeMissionTarget() (+20 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, GetByCharacter(), GetAll(), GetAllByDefinition(), GetLowestSellOrder(), GetHighestBuyOrder(), GetOrdersOnCorporationLeave() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, GetOrCreateTransportStorage(), GetRunningTransportAssignmentsByBaseEid(), GetRunningTransportAssignments(), TryDeliverPossibleTransportAssignments(), WHERE(), DockingBaseKilled(), GetAdvertisedTransportAssignments() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, foreach(), AddLock(), CancelLock(), GetLockByPositionString(), GetLockByEid(), GetLockByPosition() (+20 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, catch(), BeamsMonitor(), CancelLogout(), WriteFQLog(), using(), UpdateLogout(), while() (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, AddRecruitedMember(), Get(), DeleteVote(), Create(), foreach(), IsMember(), GetVoteEntries() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, WasProgress(), StartAsync(), switch(), SendRunningMissionListAsync(), dictionaryBuilder(), AdvanceBonusInGang() (+19 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, TryCollectCoreConsumption(), TakeOver(), SetOnlineStatus(), SetReinforceOffset(), SendNodeDeployed(), return() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, IsRegistered(), OnDeviceCreated(), OnDead(), Init(), HasAccess(), ICharactersRegistered, OnUpdateToDb() (+19 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): Zone.cs, OnUnitUpdated(), OnUnitDead(), OnSessionStopped(), GetPlayer(), Enter(), AddUnit(), OnGangMemberRemoved() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, GetFacilityInfo(), foreach(), GetAdditiveComponentForTime(), GetAdditiveComponentForMaterial(), return(), RealMaxSlotsPerCharacter() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, DeleteBulletin(), CountEntries(), CreateBulletinDescriptionFromRecord(), BulletinHandler, GetBulletinList(), GetNewBulletinEntries() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, DiscordPayload, CreateChannel(), DeleteChannel(), PinnedAnnouncement(), LeaveAllChannels(), Perpetuum.Services.Channels, OnSessionAdded() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): Container.cs, for(), AddChild(), CheckAccess(), CheckAccessAndThrowIfFailed(), RemoveItemByDefinition(), RemoveChild(), RebuildTree() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): Character.cs, GetExtensionsBonusSummary(), GetExtensionBonus(), GetExtensionBonusWithPrerequiredExtensions(), GetExtensions(), CharacterFactory(), Character(), GetCurrentZone() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, CorporationDocumentViewer, CheckRegisteredAccess(), CheckOwnerAccess(), OnCorporationLeave(), GetSingleDocumentFromSql(), if() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertByteArray(), ConvertArea(), GenxyConverter(), CreateDoubleConverter(), Deserialize(), ConvertIntList(), ConvertExpandoObject() (+18 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, ScaleNpcAmount(), ProcessMyQuantity(), ScaleMineralAmount(), PerpetuumException(), TryCopyQuantityFromPrimaryLink(), SetTargetPosition_RandomTarget(), TryCopyDefinitionFromPrimaryLinkedTarget() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, TryParseHHmm(), SeasonWizardViewModel(), BuildSeasonScript(), AddTierRow(), ApplyTimeText(), Back(), OnStartTimeTextChanged() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): Entity.cs, Save(), SetMaxHealth(), ToDictionary(), switch(), AcceptVisitor(), AddChild(), TryAcceptVisitor() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, TryWithdrawCredit(), WriteLog(), SendProductionEventToCorporationMembersOnCommitted(), SendProductionEventToCorporationMembers(), return(), SetPause(), cast() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, if(), GetHashCode(), HandleBossOutpostAggro(), HandleBossOutpostDeath(), GetNextSpawnTime(), SendMessage() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): SAP.cs, GetCorporationTopScores(), AppendPlayerTopScoresToPacket(), BuildSAPInfoPacket(), GetCorporationScores(), GetWinnerCorporation(), GetPlayerScore(), GetPlayersWithScore() (+17 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, Perpetuum.Zones.PBS, OnRemovedFromZone(), OnUpdate(), OnUpdateToDb(), OnDead(), OnInsertToDb() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, ThrowIfNotType_returns_the_cast_value_and_rejects_the_wrong_type(), ThrowIfNull_throws_on_null_and_returns_the_value_otherwise(), ThrowIfNotNull_invokes_the_exception_action_before_throwing(), ThrowIfNotNull_throws_when_the_value_is_present(), GuardTests, ThrowIfZero_int_passes_on_non_zero() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, FindMissionInProgressByMissionGuid(), DecreaseBonus(), CollectRunningGangMissions(), Factory(), MissionInProgressCollector(), Initialize(), GetRunningMissionsInfo() (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, Perpetuum.Zones.Terrains.Materials.Plants, if(), GetNextArea(), IPlantHandler, FullMapScan(), GetInfoDictionary() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, GetValidLocks(), FindNewAttackPosition(), FindNewAttackPositionAsync(), foreach(), Enter(), BuildPath() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, ExportAsync(), AddTier(), CanExport(), Deactivate(), QueueSaveTier(), QueueActivityRateSave(), QueueSaveLeaderboardReward() (+16 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, VoteEntry, Vote(), VoteCount(), values(), UpdateTopic(), Perpetuum.Groups.Corporations (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, IsAnySpotWithin(), if(), GenerateMissionSpots(), InitPoints(), foreach(), FillEllipseOnPoint() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, UnBan(), SetTopic(), SetPassword(), Talk(), SetMemberRole(), Perpetuum.Services.Channels (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, IsDeadAndExiting(), GetAllMembers(), foreach(), if(), Exit(), DoSpawning() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, UpdateAllProperties(), Update(), UpdateRelatedProperties(), CanChangeModule(), AddChild(), AcceptVisitor(), RobotComponent() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, SelectPrimaryTarget(), Perpetuum.Zones.NpcSystem.AI, return(), ReturnToHomePosition(), IsLockValidTarget(), GetValidLocks(), InitSelector() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, DealDamageToPosition(), DoDamageToPosition(), DoAction(), CheckAccuracy(), using(), UpdateProperty() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, while(), Update(), TryGetLinkedTargetOrder(), SignalParticipationByLocking(), SubmitItemToKiosk(), ResetMissionHandler(), MissionUpdateOnTileChange() (+15 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, GetFacility(), EndProductions(), ForceEndProduction(), foreach(), EndProduction(), CheckProductions(), CancelProduction() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals, OnDecrease(), OnExpired(), OnUpdated(), MineralNode(), if() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, CalculateNominalResearchTimeSeconds(), GetMaterialExtensionBonus(), GetCharacterNominalResearchTimeSecondsWithLevelDifference(), GetAdditiveComponentForTimeWithLevelDifference(), GetFacilityInfo(), Perpetuum.Services.ProductionEngine.Facilities, MoveItemsToStorage() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, TileUpdateInfo(), UnsubscribeLayerUpdatedEvents(), TerrainUpdateInfo(), SubscribeLayerUpdatedEvents(), Perpetuum.Zones.Terrains, OnTileUpdated() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.09
Nodes (22): Player.cs, ApplyHighwayEffect(), AddInCombatWith(), ApplyEffect(), Reload(), if(), foreach(), OnCombatEvent() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, TryGetDockingBaseEidForMarketEid(), select(), Init(), Perpetuum.Services.MarketEngine, MarketHandler(), InsertAveragePrice() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, switch(), SetHangarAccess(), ReloadItems(), SetLogging(), ToDictionary(), using(), TryFindContainerRoot() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, PBSEffectNode(), PostCoreSubtract(), return(), Perpetuum.Zones.PBS.EffectNodes, GetTargetUnits(), foreach(), CreateWarmUpEnergyState() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, ForceUpdate(), AcceptVisitor(), GetBeamType(), GenerateHeat(), LockChangedHandler(), Initialize(), InitAmmo() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, AddInsurance(), foreach(), CleanUpOnCorporationLeave(), CleanUpInsurances(), CountInsurances(), RemoveAll(), SendEmptyCorporationInsuranceList() (+14 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, for(), CollectConfigMissionByLocation(), foreach(), CollectRandomMissionsByLocation(), SetTriggeredMissions(), switch(), PerpetuumException() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.19
Nodes (21): NewRobotDialog.xaml.cs, NewRobotDialog.xaml.cs, PickAttributeHead_Click(), Perpetuum.AdminTool.Views, NewRobotDialog(), PickAttributeChassis_Click(), PickPrototypeCategory_Click(), InitializeComponent() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, Perpetuum.Units, IsPlayer(), IsPlaceableOutsideOfDockingbaseRange(), KillAll(), AddThreat(), AddDirectThreat(), AddEffectsDebugInfo() (+13 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (21): Item.cs, BuildPropertiesDictionary(), AcceptVisitor(), AddProperty(), while(), UpdateRelatedProperties(), StackToOrThrow(), return() (+13 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, using(), GetOrCreateMissionInProgressCollector(), CheckBonusExpire(), foreach(), GetOrAddBonusCollector(), catch(), UpdateExpiredMissions() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, GetLockedEpByAccount(), GetActiveCharactersCount(), GetEPData(), GetEpForActivityHistory(), InsertPenaltyPoint(), GetWallet() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, GetMaterialTypeAtPosition(), ForEachAreaInclusive(), GetAvailableMineralTypes(), GetAvailablePlantTypes(), Perpetuum.Zones.Terrains, GetPlantPositionsInArea(), GetRandomIslandPosition() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, VisitActiveState(), Perpetuum.Zones.PBS, Update(), return(), IEnergyStateFactory, GetCycleTimeMs(), IEnergyState (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, PackageRepository(), SeasonRepository(), Perpetuum.AdminTool.ViewModels, OnCurrentModeChanged(), InitializeLookupsAsync(), MainViewModel(), Logout() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_RandomMissionTarget(), Visit_MissionTarget_RND_use_itemsupply(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_submit_item(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_kill_definition() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, _pbsUnit_Dead(), Perpetuum.Zones.PBS, RemoveFromZone(), TakeOver(), OnUpdate(), ModifyConstructionLevel(), OnUnitDamageTaken() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, while(), Perpetuum.AdminTool.Export, var(), return(), AddPackagesMergeAsync(), AddObjectivesAsync() (+13 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, GetLockByPosition(), CancelLock(), GetFinishedPrimaryLock(), GetLock(), UnsubscribeLockEvents(), SubscribeLockEvents() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, TryCollectCoreConsumption(), ToDictionary(), AcceptVisitor(), SendNodeUpdate(), TakeOver(), SetOnlineStatus(), Perpetuum.Zones.PBS.Turrets (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, WriteLog(), FillModuleActivators(), Enter(), IsAttackable(), foreach(), GetPrimaryUnitLock(), FindNewAttackPositionAsync() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.10
Nodes (20): Channel.cs, SetTopic(), SetPassword(), SetMember(), SetId(), Equals(), foreach(), IsOnline() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, ToString(), UpdateToDb(), ToDictionary(), SendDeliveryMessage(), SendCommandWithTransportAssignmentsAndContainer(), TakeCollateral(), RetrieveToBasePublicContainer() (+12 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, ArgumentOutOfRangeException(), ForEachTargetDoSomethingByType(), FindIndustrialMissionGuidWithConditions(), Exception(), FindMissionOwnerByGuid(), using(), RenumberDisplayOrders() (+12 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, using(), Perpetuum.Modules, switch(), UpdateProperty(), AddProperty(), AcceptVisitor() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, CreatePlasmaBuyOrdersOnExistingGammaBases(), foreach(), CheckBuyOrderCounts(), CheckSellOrderCounts(), MarketHelper(), Perpetuum.Services.MarketEngine (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, SteamEncryptedAppTicket_BDecryptTicket(), ISteamManager, Perpetuum.Services.Steam, if(), UnixTimeStampToDateTime(), SteamManager() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.11
Nodes (19): Mission.cs, CollectMyTargets(), Filter(), foreach(), CheckRequiredStandingsToOtherAlliances(), ToDictionary(), Perpetuum.Services.MissionEngine.Missions, MatchStandingToLevel() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, SendToOnlineCharacters(), SendToCharacter(), SendToCharacters(), SendToClient(), SendToAll(), SendByCorporationRole() (+11 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, OnConnectionCreated(), GetOutgoingLiveSegments(), GetDebugInfo(), IsGoodHighwayTarget(), OnDead(), OnOnlineStatusChanged(), OnUpdate() (+11 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, Update(), Perpetuum.Zones.RemoteControl, ReleaseRemoteChannel(), ProcessNewChannels(), ProcessReleasedChannels(), UseRemoteChannel() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, HasAccess(), foreach(), lock(), if(), PutLoots() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, GetPlantInfo(), GetPlantTypeCountFromRange(), IsCloserThan(), GrowPlantOnTile(), return(), ProcessAll(), CorrectOnly() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, CheckContainerType(), CheckContainer(), CheckCombatState(), CheckActiveModules(), HandleRequest(), OnCompleted() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, InsertPBSLog(), LogDockingBaseLoot(), PushPlayersFromPosition(), return(), WaitForLootGenerator(), while(), WritePBSLog() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, CompareGang(), CanKick(), CanSetRole(), CanInvite(), RemoveMember(), IsMember() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, UnpackMany(), SendErrorMessageToOwner(), Unpack(), StackMany(), PackMany(), Initialize() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, Open.Nat.Upnp, if(), GetSpecificMappingAsync(), Mapping(), UpnpNatDevice(), ToString() (+11 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, Update(), UnitDespawnerCanApplyEffect(), UnitDespawnHelper(), UnitDespawnStrategy(), DespawnStrategy(), CancellableDespawnHelper() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, OnCloneSourceChanged(), OnCloneChassisChanged(), OnCloneHeadChanged(), OnCloneInventoryChanged(), OnCloneLegChanged(), SaveAsync(), SeedTranslations() (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, if(), GetHealthRatio(), HealPlant(), Equals(), UnHealPlant(), return() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, IsSystemGenerated(), Perpetuum.Services.EventServices.EventMessages, StabilityAffectBuilder(), StabilityAffectingEvent, GetWinnerCorporation(), Builder() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, GetAll(), GetByDefinition(), Get(), Update(), IsEmpty() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, ToString(), ReadAllBytes(), ReadAllText(), ReadAllLines(), WriteAllBytes(), WriteAllLines() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, CanHandleMissionEvent(), GetAttachedDisplayOrderForContainer(), GetAttachedDisplayOrderForNpc(), DropLootFromSecondaryDefinition(), AddToDictionary(), AddDirectPresenceToPosition(), Log() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, Init(), MissionBonus(), Perpetuum.Services.MissionEngine.MissionBonusObjects, return(), ToDictionary(), SaveToDb() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, unchecked(), while(), ToInt(), ToBool(), ToByte(), ToFixedFloat(), SplitIntoChunks() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, IsUpdatable(), GetOutpostName(), GetStateMessage(), if(), HandleMessage(), foreach() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, SetExtraInfo(), Send(), Perpetuum, FromRequest(), ToOnlineCharacters(), ToAll(), ToClient() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, UpdatePresence(), SpawnRandom(), Update(), ToString(), if(), GetId() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.11
Nodes (18): Npc.cs, foreach(), AcceptVisitor(), for(), IsHostileFor(), HandleNpcDead(), GetDebugInfo(), GetTagger() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, GetNode(), for(), CreateNode(), GetNearestNode(), Update(), Perpetuum.Zones.Terrains.Materials.Minerals, OnNodeExpired() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, Update(), WriteLog(), Perpetuum.Zones.NpcSystem.AI, GetPrimaryTerrainLock(), foreach(), if() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, transaction(), SendMessage(), SendEntryMessage(), StrongholdPlayerStateManager(), SendRemovalMessage(), using() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, AddItemResearchLevelsAsync(), AddEntityDefaultsMergeAsync(), AddTechTreeAsync(), AddPrototypesAsync(), AddEnablerExtensionsAsync(), AddBeamAssignmentAsync() (+10 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, FindNewSupportPositionAsync(), Enter(), Exit(), Perpetuum.Zones.NpcSystem.AI, for(), HasScreeningFriendly(), IsValidSupportPosition() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, InitBandwidthHandler(), Perpetuum.Modules, OnAction(), RemoteControllerModule(), UseRemoteChannel(), SyncRemoteChannels() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, Perpetuum, PublicAPIAttribute(), StringFormatMethodAttribute(), PathReferenceAttribute(), ContractAnnotationAttribute(), AspMvcAreaAttribute() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, Perpetuum.RequestHandlers, using(), UseLotteryItem(), HandleRequest(), HandleEPBoost(), HandleLottery() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, OnUpdate(), OnActiveCycle(), GetKickStartCoreRatio(), if(), WriteLog(), ToActiveState(), WarmUpCycleWork() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.12
Nodes (17): Market.cs, BuyOrderFulfilledToCharacter(), AddCentralBank(), if(), ForceInsertAveragePrice(), GetDockingBase(), GetTaxChangeLogger(), return() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, Update(), IEntityRepository, GetFirstLevelChildrenByCategoryflags(), GetFirstLevelChildrenByOwner(), GetName(), Perpetuum.EntityFramework (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, foreach(), FindPath(), for(), CompareTo(), AStarLimited(), AStarFinder() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, Add(), Update(), GetByDefinition(), DeleteAll(), GetAll() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, CalculateBufferOffset(), while(), VisitLevelTerraformingOperation(), VisitBlurTerraformingOperation(), VisitSingleTileTerraformingOperation(), ITerraformingOperation, for() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, RemoveRow(), OpenNewRobotDialogAsync(), OpenNewItemDialogAsync(), Perpetuum.AdminTool.ViewModels, ExportEntityAsync(), CanExport(), ApplySelectedCategoryToCurrentRow() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, GetRepairRatio(), GetFacilityInfo(), GetMaterialExtensionBonus(), GetRepairPrice(), GetDockingBase(), catch() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, MissionRewardItemSelector(), foreach(), if(), MissionRewardCalculator(), Init(), SelectRewards() (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (17): Container.cs, AddLogEntry(), AddItem(), RelocateItems(), if(), ReloadItems(), RelocateItem(), GetItems() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, CheckReprocessCondition(), SearchForAvailableComponents(), ReserveComponents_noSQL(), ProcessComponentRequirement(), ProductionLogInsert(), ProductionLogList(), DeleteComponentFromSql() (+9 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, OnFlockAllMembersDead(), OnFlockAdded(), if(), foreach(), ResetDynamicDespawnTimer(), OnUpdate() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, IsFriendly(), if(), AcceptVisitor(), OnAggression(), OnUnitLockStateChanged(), IsHostilePlayer() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, if(), GetNpcLootInfos(), GetIntrusionLootInfos(), GetFlockLootInfos(), foreach(), CreateNpcLootInfoFromRecord() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, GetNextRelicType(), for(), FindRelicPosition(), foreach(), RefreshBeam(), if() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, SetRepackaged(), SetHealth(), SetQuantity(), if(), Build() (+8 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, GetTargetUnits(), Enter(), Exit(), EmitState(), CleanUpState(), Perpetuum.Zones.PBS.EffectNodes (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, NextBytes(), NextByte(), if(), for(), FastRandom(), NextString() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, GetStaticObjectsFromZone(), Init(), GetTerminalSpotsFromZone(), GetMissionSpotsFromUnitsOnZone(), switch(), LoadByZoneId(), Perpetuum.Services.MissionEngine (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, foreach(), ComputeFieldPercentConsumed(), ExpireWave(), FindSpawnPosition(), GetNextWave(), OreNpcSpawner() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, RenewMaterial(), NatureCube(), KillOnDistance(), if(), SpawnPlants(), ValidateTile(), ValidatePlants() (+8 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, OnDeleteFromDb(), GetAssignmentInfo(), IsDeleteAllowed(), GetItems(), VolumeWrapperContainer, ClearAssignmentId(), AcceptVisitor() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, AbortMissionByRequest(), MissionStartFromFieldTerminal(), if(), FindMissionInProgress(), MissionProcessor(), SendRunningMissionListAsync() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_kill_definition(), Visit_MissionTarget_RND_fetch_item() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, IsAffectsAverage(), GetValidModifyInfo(), if(), GetMarket(), ReturnMarketItem(), MarketOrder() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, if(), for(), GenerateHeat(), foreach(), while(), OnGathererMaterial() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, Extract(), CreateBeam(), catch(), DrillMineralEventInfo(), ConsumeAmmo(), CalculateEp(), AcceptVisitor() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, DrawPassableInGreen(), DrawNpcPresencesOnGraphic(), CreatePlantMap(), DrawNpcFlocksOnGraphic(), CreateTeleportDecorMaps(), CreateMissionMapByLevels(), CreateAltitudeBitmap() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, OnCreateTerraformProject(), GetRegisteredMembers(), OnCreate(), IsRegistered(), SetRegistration(), SetBody(), ReadBody() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, IndustrialDrone(), foreach(), EjectCargo(), if(), using(), SetTurretType() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, HasFlag(), ContainsIgnoreCase(), GetXmlElementText(), Delay(), ReadAsMany(), LogInfo(), Open.Nat.Utils (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, Equals(), DoUpdate(), CleanValidSessions(), SessionlessPlayerTimeout(), ReferenceEquals(), RemoveFromZone() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, AppendAllLines(), ReadAllLines(), MoveFile(), ReadAllBytes(), Perpetuum.IO, WriteAllBytes() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.12
Nodes (16): Flock.cs, FlockFactory(), GetSpawnPosition(), foreach(), GetHomePosition(), GetBehavior(), SpawnOriginSelector(), Perpetuum.Zones.NpcSystem.Flocks (+8 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, IsValidPos(), IsSpawnTooClose(), GetNextRelicType(), GetRelicListDictionary(), GetRelicCount(), ForceSpawnRelicAt(), catch() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, FindSpawnPosition(), ExpireWave(), CheckReinforcements(), CheckState(), CleanupAllAttackers(), if() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, ResolvePresenceName(), RemoveSelected(), ResolveEntityName(), ReloadAsync(), catch(), OnSelectedRowChanged(), OnFilterTextChanged() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, WeatherInfo(), WeatherService(), if(), GetNextWeather(), GetCurrentWeather(), GetRandomWeather() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, CanApplyEffect(), AddEffect(), Apply(), RemoveEffectsByCategory(), ProcessExpiredEffects(), ProcessNewEffects(), RemoveEffectByToken() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, ZoneTerraformTest, GetSlopeFromBuffer(), for(), CheckOneTileBySlope(), foreach(), TryDoOperationAndCheckAffectedBySlope(), lock() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, GetTargetsByPosition(), CheckDeploymentAndThrow(), foreach(), FieldStealthEffectGenerator(), AddProperty(), Perpetuum.Zones.FieldEffectGenerators (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.13
Nodes (15): Gate.cs, Save(), Rename(), OnRemovedFromZone(), Perpetuum.Zones.Gates, PerpetuumException(), ToDictionary(), UseItem() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, CreateSparkTeleport(), Get(), DeleteAndInform(), DeleteAllSparkTeleports(), foreach(), GetMaxSparkTeleportCount() (+7 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, OnError(), OnAction(), if(), BlobEmissionRadiusProperty(), ConsumeAmmo(), CalculateValue() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, SetCooldownInterval(), Perpetuum.Zones.Teleporting, OnUpdate(), OnEnterZone(), MobileTeleport(), ToDictionary() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildUpsertActivityRate(), Perpetuum.AdminTool.Seasons, BuildUpdateObjective(), BuildInsertTier(), BuildUpdate(), BuildUpdateLeaderboardReward(), BuildActivate() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, RemoveFromZone(), OnRemovedFromZone(), OnUpdate(), Perpetuum.Services.Relics, isLifeSpanExpired(), GetPosition(), Init() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, ToString(), while(), LayerTypeFlags(), if(), HasFlag(), GetLayerTypes() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), Perpetuum, exceptionFactory(), Equals(), Guard(), ThrowIfNotNull() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, Send(), PutInt(), Reset(), Packet(), if(), Perpetuum.Zones (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, PerpetuumException(), ResetSparks(), Perpetuum.Services.Sparks, IsSparkUnlocked(), switch(), UnlockedSpark(), GetUnlockedSpark() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, Stop(), RemovePBSBase(), RefreshPBSFacility(), return(), Start(), while() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, EntityDefaultReader(), CountNonEnabledDefinitions(), TryGet(), GetAll(), Exists(), foreach() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteULong(), Perpetuum.GenXY, Dispose(), WritePosition(), WriteInteger(), WriteFloatBytes(), WriteLong() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, RemoveComment(), IsIPv4(), return(), IsAttributeName(), Clamp(), if() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, WithCorePerTick(), SetOwnerToSource(), SetSource(), SetType(), WithRadiusModifier(), WithPropertyModifiers(), WithDurationModifier() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, RemoveUserUnit(), Perpetuum.Zones.ZoneEntityRepositories, RemoveDefaultUnit(), RemoveUnit(), if(), AddUserUnit() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, OnFilterTextChanged(), MatchesFilter(), ExportTemplateAsync(), OnIsLoadingChanged(), RobotTemplatesViewModel(), Perpetuum.AdminTool.ViewModels, RemoveRow() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadObjectiveCompletionAsync(), LoadAvgPointsPerDayAsync(), LoadEquipmentSetsAsync(), LoadLeaderboardRewardsAsync(), LoadAllSeasonsAsync(), LoadActiveLast7DaysAsync(), LoadTop10LeaderboardAsync() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, if(), EntityRepository(), foreach(), GetFirstLevelChildren_(), while(), Perpetuum.AdminTool.Entities (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, OnDiscardClick(), InitializeComponent(), if(), OnDeleteClick(), OnValidateClick(), OnSaveClick() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, GetNpcDef(), BuildTopicFromState(), foreach(), for(), Perpetuum.Services.EventServices.EventProcessors, GetStateMessage(), IsUpdatable() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, RandomPresence(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences, RandomFlockSpawner(), SpawnRandomFlock(), Update() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, foreach(), EnqueSuccesLogInfo(), FlushLogInfos(), FlushInsertList(), MissionResolveTester(), Init() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, OnIsLoadingChanged(), foreach(), LoadAsync(), if(), RecalculateNowAsync(), OnIsRecalculatingChanged() (+7 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, if(), IsCorporationMember(), GetByCorporation(), GetOrThrow(), GetCharacterMembers(), return() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, IsInRangeOfBaseOrTeleports(), CreateMineralNode(), FindStartPosition(), GenerateNoise(), Generate(), switch(), KeepOutDist() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, SetRedeemed(), ToDictionary(), RedeemPackBySelection(), ListGoodiePacks(), GetMyRedeemableItems(), GetNonRedeemedCampaignIds(), LoadRedeemableItemById() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, Perpetuum.Services.Channels.ChatCommands, var(), SeasonInfo(), SeasonRedeliverLeaderboard(), SeasonStatus(), SeasonForceEnd(), SeasonCreate() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, CreateSet(), AddMember(), AddThreshold(), Perpetuum.AdminTool.ViewModels, EquipmentSetsViewModel(), DeleteSet(), LoadSetDetailAsync() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, SeasonRepository(), if(), using(), VALUES(), WITH(), while(), TierDistributionRow() (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, if(), IEscalatingFlocksReader, GetMaxLevelForPresence(), IEscalatingPresenceFlockSelector, GetFlocksForPresenceLevel() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SelectTypeByZones(), Factory(), if(), Build(), Perpetuum.Zones.Teleporting, UseTimeout(), SetTargetRange() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, SaveAll(), RemoveSelected(), RobotTemplateRelationsViewModel(), ResolveTemplateName(), ResolveEntityName(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, Perpetuum.Groups.Corporations, switch(), return(), if(), DefaultCorporation(), GetDockingBaseEid() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, Finish(), DisbandGang(), CreateGang(), GangManager(), if(), Perpetuum.Groups.Gangs (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, GetPublicContainer(), Perpetuum.Units.FieldTerminals, if(), OnRemovedFromZone(), GetFieldTerminalInfo(), FieldTerminal() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, OnAddLanguageClick(), InitializeComponent(), OnAddKeyClick(), foreach(), Perpetuum.AdminTool.Views, while(), TranslationsView() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, Timeout_is_propagated_to_the_command(), Parameters_are_passed_through_by_name(), The_default_timeout_is_thirty_seconds(), The_command_type_is_inferred_from_whether_the_text_contains_a_space(), Perpetuum.Tests.Unit, ExecuteScalar_returns_the_first_column_of_the_first_row() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, GetStandingLogs(), InsertStandingLog(), GetAll(), GetStandingForCharacter(), InsertOrUpdate(), DeleteNeutralStandings() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, GetByIDFromDB(), CreateRelicInfoFromRecord(), SetPosition(), ToDictionary(), GetPosition(), GetFaction() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, TerraformMultiModule(), BlurTerraformingOperation(), GetTerraformingOperation(), ConsumeAmmo(), CreateBeam(), SimpleTileTerraformingOperation() (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, ModifyOptimalRange(), if(), GetPropertyModifier(), GetExplosionRadius(), Initialize(), WeaponAmmo (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, Point(), IsValidCoverPosition(), FindScreenPath(), FindNewCoverPositionAsync(), Perpetuum.Zones.NpcSystem.AI, IsAtScreenTarget(), FindCoverPosition() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, IDecorHandler, DecorObjectsToDictionary(), DrawDecorEnvironment(), DeleteDecorSql(), DeleteDecor(), SpreadDecorChanges() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, OnWaveSpawn(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, OnPresenceExpired(), LoadFlocks(), if(), InitStateMachine() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, OnPathFinderDebug(), FindPath(), FindPathAsync(), GetHashCode(), ToString(), return() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, Perpetuum.Zones.NpcSystem.Presences, Init(), if(), OnUpdate(), GetSummonerPlayer(), for() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.14
Nodes (14): Egg.cs, RemoveFromZone(), EndProgressBar(), Egg(), Perpetuum.Zones.Eggs, OnUpdate(), UseItem(), Validate() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, GetAll(), CreateRelicSpawnInfoFromRecord(), RelicSpawnInfoReader(), RelicSpawnInfoRepository(), RelicSpawnInfo(), Position() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, OnZoneEffectAdded(), GetEffects(), if(), OnEnterZone(), InitCollection(), ZoneEffectHandler() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, GetStandingsList(), Init(), ReloadStandingForCharacter(), GetStandingLogs(), Perpetuum.Services.Standing, WriteStandingLog(), ToDictionary() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, ChannelMemberRepository, ChannelMember(), HasMembers(), GetAllByCharacter(), Delete(), GetAllChannelNamesByCharacter() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.14
Nodes (14): Area.cs, ForEachXY(), ContainsInInnerCircle(), AddBorder(), GetRandomPosition(), FromRectangle(), GetPositions(), GetOffset() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, GetTrainingDockingBase(), GetProductionFacilities(), GetPublicCorporationHangarStorage(), GetStationService(), GetPublicContainer(), LoadUnitOrThrow(), Perpetuum.Units.DockingBases (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, values(), MoveToFolderById(), GetAll(), InsertOrThrow(), if(), MineralScanResultRepository() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, NpcLootViewModel(), MatchesFilter(), catch(), ResolveName(), Perpetuum.AdminTool.ViewModels, RemoveSelected(), ReloadAsync() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, WarmUpEnergyState(), OnEffectRemoved(), OnEffectChanged(), SaveToDb(), RemoveCurrentEffect(), Init(), Enter() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, while(), OnHeadDefinitionChanged(), CategoryFlagsMask(), OnChassisDefinitionChanged(), ModuleData, for(), TrySerialize() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, Perpetuum.EntityFramework, TryGet(), ToString(), ToDictionary(), GetOrThrow(), Get() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, GravelLayer(), Insert(), if(), GravelRepository(), GetAll() (+6 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, LookUpTargetFromConfig(), if(), CheckTargetForForgeAndThrowIfFailed(), CalibrationProgram(), IsBetterThanOther(), AcceptVisitor() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule(), OnAction(), OnApplyingEffect(), Perpetuum.Modules.RemoteControl, OnStateChanged(), ItemPropertyModifier() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, IsConnected(), CreatePacket(), fixed(), Dispose(), ReceiveCallback(), OnProcessOutputRawData(), OnDisconnected() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, UpdateUsedComponents(), SearchForAvailableComponents(), SpawnRequiredComponentsAdmin(), ToString(), ScaleComponents(), ToDictionary(), Perpetuum.Services.ProductionEngine (+5 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, Perpetuum.AdminTool.ViewModels, NewItemDialogViewModel(), OnCloneSourceChanged(), nameof(), LoadCloneAsync(), SeedTranslations(), SaveAsync() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, IsValidPosition(), ILayerFileIO, FindPassablePointInRadius(), FindWalkableArea(), IsTerrainConditionsMatchInRange(), DoAoeDamageAsync(), DoAoeDamage() (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, CompressNodeValues(), MineralNodeRepository(), Delete(), foreach(), GetAll(), Insert() (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, SaveNewPackage(), RemoveItem(), LoadAsync(), AddItem(), BuildEnglishNameMap(), DeletePackage(), Perpetuum.AdminTool.ViewModels (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, DiscoverDeviceAsync(), DiscoverAsync(), if(), NatDeviceNotFoundException(), foreach(), Open.Nat (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.15
Nodes (13): Area.cs, Union(), Equals(), Area(), Contains(), Distance(), Clamp(), Slice() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, UpdateOrDeleteItem(), SubmitItem(), Perpetuum.Zones.Intrusion, PlayerItemProgress, IsInRangeOf3D(), IncrementPlayerScore(), while() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, Perpetuum, IsCategory(), IsUniqueCategoryFlags(), IsAny(), IsCategoryExists(), return() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, DeleteDecor(), DecorObjectsToDictionary(), InsertDecorSql(), DrawDecorEnvironment(), foreach(), Initialize(), DeleteDecorSql() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Subscribe(), Perpetuum.Reactive, OnSubscribe(), Unsubscribe(), Create(), OnNext() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, LoadAll(), GetPureCorporationFromAllianceByPostFix(), GetPureCorpsByAlliance(), IsAllianceDefault(), GetCorporationName(), GetMegaCorporationEids(), GetAllianceName() (+5 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, Perpetuum.Zones, GetZ(), if(), IsWalkableForNpc(), IsWalkable(), CreateArea() (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.15
Nodes (13): PerpetuumBootstrapper.cs, Start(), GetContainer(), PerpetuumBootstrapper, Init(), Perpetuum.Bootstrapper, WaitForStop(), switch() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, Perpetuum.Robots, OverheatHandler(), Increase(), ItemPropertyModifier(), lock(), switch() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, catch(), OnRowPropertyChanged(), OnFilterTextChanged(), MatchesFilter(), SaveAll(), PresencesViewModel(), ResolveSpawnName() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, switch(), if(), HardcodedLookUp(), Perpetuum.Zones.Teleporting.Strategies, GetCharacterWizardInfo(), CreateRewardItems() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.15
Nodes (13): SessionManager.cs, OnSessionRsaKeyReceived(), OnConnectionAccepted(), IsOnline(), OnSessionDisconnected(), Get(), Contains(), switch() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, Update(), Perpetuum.EntityFramework, GetFirstLevelChildrenByCategoryflags(), CreateEntityFromRecord(), GetChildrenCount(), GetChildByDefinition(), LoadTree() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): NewItemDialog.xaml.cs, NewItemDialog.xaml.cs, PickCalibrationCategory_Click(), PickAttributeMain_Click(), Perpetuum.AdminTool.Views, PickCalibrationAttribute_Click(), NewItemDialog(), PickPrototypeCategory_Click() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, Update(), Start(), Perpetuum.Services.MissionEngine, switch(), if(), foreach() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, HandleLocalRequest(), ChatCommand(), CheckRequiredArgLength(), CheckZoneId(), foreach(), catch(), SendMessageToAll() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, Perpetuum.Tests.Fakes.Data, FakeDbCommand(), ExecuteNonQuery(), Dispose(), ExecuteReader(), IndexOf() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, switch(), OnAction(), UpdateProperty(), Perpetuum.Zones.Scanning.Modules, MiningProbeAccuracy(), CalculateValue() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, GetAllRoles(), foreach(), GetAllianceEidByFractionString(), GetAllianceInfo(), AllianceRoleHistory(), return() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, SetLoots(), ToDebugDictionary(), SetAlive(), GetRelicInfo(), GetPosition(), RemoveFromZone() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, UpdateGrid(), if(), Update(), Perpetuum.Zones.Terrains, TerrainUpdateNotifier(), GetVisibleArea() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, LoadVelocityAsync(), LoadBasketAsync(), LoadPriceIndexAsync(), LoadMarketDataAsync(), LoadAgeBucketsAsync(), return() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, Perpetuum.Services.MissionEngine.AdministratorObjects, Reset(), RemoveMissionInProgress(), NofRunningMissions(), MissionInProgressCollector, AnyMissionOfCategotryAndLevelRunning() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, UpdatePseudoThreats(), RemovePseudoThreat(), SmartCreature(), return(), RecalculateOptimalCombatRange(), LookingForHostiles(), AddBodyPullThreat() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, StopShutDown(), StartShutdown(), Perpetuum.Host, Shutdown(), SendToAll(), SendStateToAll() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, CheckPvpState(), CheckCombatState(), CheckFieldTerminalRange(), CheckContainerType(), CheckActiveModules(), while() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, RefreshAsync(), RemoveBasketItem(), CanRefresh(), AddBasketItem(), Perpetuum.AdminTool.ViewModels, EconomyMarketHealthViewModel() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, RaiseDeviceFound(), Discover(), Open.Nat.Discovery, if(), foreach(), Search() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, catch(), CheckMessage(), GetNextWave(), CleanupAllAttackers(), GetHomePos(), foreach(), FindSpawnPosition() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, SendBeamsToPlayer(), if(), foreach(), Perpetuum.Zones, for(), CreateSingleBeamToPositions() (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, WriteToOutbox(), Perpetuum.Services.Mail, return(), WriteMailToTargets(), OpenMail(), NewMassMailCount() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, LoadCoveredMaterialsAsync(), LoadConfigAsync(), foreach(), LoadDerivedMaterialsAsync(), LoadGatherBreakdownAsync(), switch(), LoadPricingTraceAsync() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, lock(), ActiveLayer(), catch(), if(), Start(), ProcessLayerActions() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.15
Nodes (13): Position.cs, Position(), IsWithinRangeOf2D(), if(), Point(), IsInRangeOf2D(), GetUlongHashCode(), Equals() (+5 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithVisibility(), WithType(), WithState(), WithTarget(), WithSource(), WithSlot(), WithBulletTime() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, CancelLogout(), Stop(), Perpetuum.Zones, SendBeamIfVisible(), SendBeam(), ResetLogoutTimer() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, SendWelcomeMailBeginTutorial(), MoveToFolder(), Perpetuum.Services.Mail, NewMailCount(), OpenMail(), using(), SendWelcomeMailExitTutorial() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, using(), HandleRequest(), if(), ChangeAmmo(), Perpetuum.RequestHandlers (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, GetRelatedTemplateOrDefault(), GetRandomIndustrialNpc(), GetRandomByMissionLevelAndRaceID(), GetRandomDummyDecoyOthers(), GetRelatedTemplate(), Perpetuum.Items.Templates (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, if(), foreach(), catch(), Stop(), TypedParameter(), return(), InitGame() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, OnShowFlocksClick(), OnRemoveClick(), OnReloadClick(), OnSaveClick(), OnAddClick(), if() (+4 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, ChangeLeader(), RemoveMember(), SetRole(), JoinMember(), DisbandGang(), GetGangByMember() (+4 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, UnitStates(), Unit, if(), return(), OnArmorChanged(), SetFlag() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, HandleRequest(), if(), UnstackAmount, using(), Perpetuum.RequestHandlers (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, Start(), InsurancePriceRefreshService, Perpetuum.Services.Insurance, RefreshAsync(), Refresh(), using() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, Deserialize(), SaveServerInfoToDb(), IServerInfoManager, if(), PostCurrentServerInfoToWebService(), Perpetuum.Services.Relay (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, while(), Update(), Clear(), DirectClear(), OnStateChanged(), Push() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.17
Nodes (12): Damage.cs, WithAllDamageTypes(), foreach(), IDamageBuilder, Perpetuum.Modules.Weapons, DamageBuilder, DamageInfo(), CalculatePlantDamages() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, Perpetuum.RequestHandlers.Zone.Containers, HandleRequest(), CheckContainerType(), if(), CheckFieldTerminalRange(), CheckPvpState() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, Distance(), DirectionTo(), while(), Perpetuum, GetNonDiagonalNeighbours(), GetNearestPoint(), IsInRange() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, ToString(), return(), foreach(), IMineralConfigurationReader, Perpetuum.Zones.Terrains.Materials.Minerals, MineralConfigurationReader (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, RecordToDictionary(), IsDBNull(), GetValue(), RecordsToDictionary(), Perpetuum.Data, GetStepper(), default() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, Perpetuum.Groups.Corporations, GetMaximumProbeAmount(), GetProximityProbeEids(), GetLandMineEids(), GetOrThrow(), values() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, ReloadItems(), if(), OnLoadFromDb(), Perpetuum.Groups.Corporations, CreateCorporateHangarFolder(), SetLogging() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, catch(), AcceptVisitor(), CanUseAndCheckError(), Perpetuum.Services.MissionEngine.MissionStructures, IsInAlarmSwitchRange(), GetUseResult(), OnUpdate() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, ToString(), ToDictionary(), MissionStandingRequirement(), MissionIssuer(), MissionProgressUpdate, MissionReward() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, GetWallHealerCycleTime(), CreateDeployableItem(), OnEnterZone(), HealWallsInRadius(), Initialize(), Kill(), IsMedicineLeft() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, TrySpawnRift(), GetDestinations(), foreach(), GetDestination(), Perpetuum.Services.RiftSystem, IN(), ICustomRiftConfigReader (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, SendBitmapFinished(), MissionTargetSuccessLogEntry, SendDrawFunctionFinished(), FromRecord(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawMissionTargetLog(), ArgumentOutOfRangeException() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, Factory(), FeedbackTypeSelector, VisitSingleTileTerraformingOperation(), VisitTerraformingOperation(), VisitLevelTerraformingOperation(), switch(), using() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, GetByName(), GetDefinitionsByCategoryFlag(), GetByCategoryFlags(), IEntityDefaultReader, GetByEid(), Get() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, Ammo, AcceptVisitor(), ModifyFalloff(), GetParentModule(), GetParentRobot(), if() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, ReleaseAll(), Open.Nat, RegisterMapping(), if(), GetSpecificMappingAsync(), UnregisterMapping(), Touch() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, CreateValidator(), ValidateSelectedPoints(), TwoPointIslandValidator(), TargetSelectionValidator(), if(), ITargetSelectionValidator (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, UpdateVisibility(), AcceptVisitor(), HasCommandBotPrimaryLock(), IsDetected(), Perpetuum.Zones.RemoteControl, OnAggression(), IsHostilePlayer() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, BuildDeleteSet(), BuildDeleteMember(), Perpetuum.AdminTool.EquipmentSets, BuildInsertSet(), BuildRenameSet(), BuildUpsertThreshold() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, return(), Refinery, GetFacilityInfo(), GetAdditiveComponent(), GetMaterialExtensionBonus(), Perpetuum.Services.ProductionEngine.Facilities (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, SendHandshakeAsync(), SendAsync(), OnReceived(), Perpetuum.Network, if(), Send() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, for(), Perpetuum.Zones.NpcSystem.SapAttackers, GetAllActivePresences(), HasActivePresence(), if(), NotImplementedException() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, Remove(), ToDebugString(), AddOrUpdateIndustrialTargetWithValue(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, GetMostValuableTarget(), foreach() (+4 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, Perpetuum.Units, IsDetected(), GetVisibleUnits(), IsInRangeOf3D(), IsVisible(), UpdateVisibility(), UpdateVisibilityOf() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, HandleRequest(), if(), using(), RelocateItems, Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, GetAll(), foreach(), Delete(), ToDictionary(), PauseProduction(), ProductionInProgress(), GetAllByFacility() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, EnqueueLayerUpdates(), CancelLogout(), Stop(), SendTerrainData(), SendBeamIfVisible(), Perpetuum.Zones (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, FloodFill(), GetCell(), Grid(), GetCellCoordIndex(), foreach(), GetCells() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, if(), GetEntityDefaults(), catch(), HandleRequest(), Build(), Visit() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, CompareTo(), CalculateCost(), while(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, for(), FindSpawnPosition(), GetHashCode() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, Update(), SpawnNextWave(), RunTask(), NextWaveReady(), IsValidSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, IsLocalRadiusClearForBase() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, MissionAgent(), GetConfigMissionsByCategoryAndLevel(), FromRecord(), Init(), if(), foreach() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.17
Nodes (12): Presence.cs, RemoveFlock(), LoadFlocks(), OnFlockNpcCreated(), Perpetuum.Zones.NpcSystem.Presences, FlockFactory(), Update(), ToString() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, AcceptVisitor(), Perpetuum.Containers, GetCorporationHangarRentInfo(), GetParentDockingBase(), if(), CorporationHangarRentInfo (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToOnlineCharacters(), SendToClient(), ICorporationMessageSender, SendToCharacter(), SendByCorporationRole(), SendToAccount() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, RemoveEffect(), CanApplyEffect(), if(), Perpetuum.Modules.EffectModules, OnApplyingEffect(), SetupEffect() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, LoadAllBalancesAsync(), EconomyMoneySupplyRepository(), Perpetuum.AdminTool.Economy, LoadSnapshotsAsync(), LoadTop10Async(), LoadTop10CorpAsync() (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetExtensionByID(), GetExtensionByName(), Extension(), Perpetuum.Services.ExtensionService, GetPrerequiredExtensionsOf(), GetExtensionName(), GetExtensionIDsByName() (+4 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, Equals(), DebugDictionary(), DeleteFromDb(), return(), GetAsUnit(), Perpetuum.Zones.PBS.Connections, GetDisplayType() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, EnqueuePlayer(), catch(), Update(), RemovePlayer(), GetQueueInfoDictionary(), ProcessQueue(), foreach() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, SetDockingBaseVisibleOnMap(), SetNetworkVisibleOnTerritoryMap(), PBSTerritorialVisibilityHelper(), Init(), if(), NetworkMapVisibility() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, ItemProperty(), ToDictionary(), Perpetuum.Items, IsRelated(), ToDebugString(), UpdateIfRelated(), ToString() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, GetProbeInfo(), GetMaxRegisteredCount(), SetDespawnTime(), SendDeviceDead(), SendDeviceCreated(), IsAllProbesVisible(), OnUnitsFound() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, CheckDefinitionRelatedConditionsOrThrow(), catch(), using(), Perpetuum.Zones.PBS, OnDead(), OnRemovedFromZone(), Initialize() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, CreateWarmUpEnergyState(), AcceptVisitor(), CreateActiveEnergyState(), OnUpdate(), GetDebugInfo(), IsContributing(), GetLevelIncrease() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, GetTeleportColumns(), GetStaticUnits(), GetBuildingsDictionaryForCharacter(), IsOverlappingWithCategory(), GetUnits(), GetUnitsWithinRange2D(), GetUnitOrThrow() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, if(), EconomySnapshotService, catch(), TakeSnapshot(), Perpetuum.Services.Economy, Init() (+4 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, Perpetuum.Tests.Integration.Schema, DocumentedNames(), for(), Every_documented_stored_procedure_exists(), Every_documented_function_exists(), while() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.18
Nodes (11): SAP.cs, foreach(), AppendTopScoresToPacket(), BroadcastSAPInfoPacket(), ExtendTimerOnce(), using(), OnRemove(), OnTakeOver() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, PerpetuumException(), GetMemberRole(), if(), CanTransfer(), LogTransaction(), CancelAllCorporationOrders(), AddMember() (+3 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, Perpetuum.AdminTool.Views, PwdBox_PasswordChanged(), OnSaveClick(), OnTestClick(), OnCancelClick(), catch() (+3 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, StartServer(), ExecuteAsync(), Perpetuum.ServerService2, if(), PerpetuumServerService2(), ServerStart() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, CompareTo(), GetHashCode(), Equals(), TierInfo(), ToString(), ToDictionary() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, foreach(), for(), LootGenerator(), GetGenerators(), Generate(), GetInfos() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, RawSqlChange(), BuildUpdatePackage(), BuildInsertPackage(), BuildInsertPackageItem(), BuildInsertPackageWithItems(), BuildDeletePackageItem() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, GetZoneConfig(), GetMax(), GetTimeSpan(), CreateRelicZoneConfigFromRecord(), Perpetuum.Services.Relics, RelicZoneConfig() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, TimedProcess(), CompositeProcess(), if(), AsyncProcess(), Perpetuum.Threading.Process, while() (+3 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, IChannelMemberRepository, Get(), Delete(), HasMembers(), GetAllByCharacter(), Perpetuum.Services.Channels (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, OnEffectChanged(), EffectHandler(), ContainsEffect(), ContainsToken(), if(), foreach(), RemoveEffects() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, Update(), ToAggressorAI(), ToHomeAI(), WriteLog(), Perpetuum.Zones.NpcSystem.AI, ComputeRetreatDistance(), Enter() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, OnRemovedFromZone(), OnEnterZone(), Perpetuum.Zones.Teleporting, TeleportColumn(), ToDictionary(), GetTeleportDescriptions() (+3 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, Perpetuum.Zones.Environments, ToDictionary(), ListEnvironmentDescriptions(), Position(), SampleEnvironment(), Tile, FromDictionary() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, Contains(), Clear(), ThreatManager, foreach(), GetOrAddHostile(), if() (+3 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.18
Nodes (11): Presence.cs, Presence(), Log(), OnFlockRemoved(), OnUpdate(), OnFlockAdded(), if(), CreateAndAddFlocks() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, LoadNicOutLast30Async(), LoadInsuranceCoverageAsync(), while(), Perpetuum.AdminTool.Economy, LoadRawmatLast30Async(), LoadActivePlayerCountAsync() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, IsQualifyingTarget(), if(), IsInRangeOf3D(), HunterDrone(), IsDetected(), Perpetuum.Zones.RemoteControl (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, Discover(), catch(), CreateSocketsAndAddGateways(), PmpSearcher(), IsSearchAddress(), Open.Nat.Pmp (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, Perpetuum.Data, if(), Update(), while(), Insert(), InsertAndGetIdentity() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, AddToDictionary(), Add(), ToString(), NormalizeExtensionBonus(), Perpetuum.Items, Multiply(), ResetToDefaultValue() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.18
Nodes (11): Module.cs, UpdateProperty(), Unequip(), AcceptVisitor(), SimulateRobotPropertyModifiers(), GetPropertyModifiers(), GetPropertyModifier(), Perpetuum.Modules (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, FindSpawnPosition(), CompareTo(), FindNextRoamingPosition(), TryGetMinSlope(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, ToString(), TryGetMaxHomeRange() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, GetMaxLevel(), GetForZone(), CreateZoneRiftConfigFromRecord(), ZoneRiftConfigRepository(), Perpetuum.Services.RiftSystem, ZoneRiftConfig() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, AddProcess(), RemoveProcess(), IProcessManager, if(), RemoveFirstProcess(), Perpetuum.Threading.Process (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, Start(), foreach(), CompositeProcess(), Perpetuum.Threading.Process, AnonymousProcess(), _updater() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, Perpetuum.Groups.Gangs, GetGangIDByMember(), GetAll(), Insert(), Get(), Delete(), UpdateMemberRole() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, SubmitMore(), IsPointWithinRange(), Perpetuum.Zones.PBS, Start(), HighwaySegmentInfo, using(), Factory() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, Area(), GetNeighbours(), FromXY(), IsNeighbouring(), Perpetuum.Collections.Spatial, GetHashCode(), while() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, MemberLeft(), Perpetuum.Services.Channels, TopicChanged(), IChannelLogger, Log(), if() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, Perpetuum.AdminTool.Views, while(), OnRemoveClick(), InitializeComponent(), OnReloadClick(), OnAddClick() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, Perpetuum.AdminTool.Editing, BuildStatChanges(), ComputeChanges(), foreach(), if(), ComputeDeleteChanges() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, BeamService(), Clear(), Add(), Perpetuum.Zones.Beams, Remove(), OnSubscribe() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, switch(), SerializeObject(), ConvertIntArray(), foreach(), if(), ConvertLong(), ConvertFloat() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetRandom(), TargetWithinOptimal(), TryInvokeStrategy(), TargetPropagatedPrimary(), TargetClosest(), GetStrategy(), CombatTargetSelectionStrategy() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, CreateBeam(), ActiveModule(), AddProperty(), SendModuleStateToPlayer(), ModifyValueByOptimalRange(), IsInRange(), if() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, while(), CountNonDiagonalPlants(), catch(), using(), Perpetuum.Zones.PlantTools, return(), PerpetuumException() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, OnHandleMissionEvent(), if(), HandleMissionEvent(), foreach(), DropLootFromSecondaryDefinitionToZone(), ZoneMissionTarget(), ToString() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, Update(), BlobHandler(), Perpetuum.Zones.Blobs, if(), CalculateValue(), UpdateBlobLevel() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, ReadXmlResponse(), Open.Nat.Upnp, UpnpNatDeviceInfo(), switch(), IsValidControllerService(), for(), BuildUpnpNatDeviceInfo() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, InsertOrUpdate(), GetAll(), GetStandingLogs(), Delete(), GetStandingForCharacter(), DeleteNeutralStandings() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Log(), CombatLogger(), Factory(), if(), Expired(), Save() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, UpdateCategory(), Initialize(), Perpetuum.AdminTool.NewItem, RemoveComponent(), LoadFromClone(), HasDuplicateIngredients() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, switch(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, GetColorBySpotType(), if(), foreach(), DrawEllipseOnPoint() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, Perpetuum.Services.Standing, SetStanding(), ReloadStandingForCharacter(), IStandingHandler, GetStandingsList(), WriteStandingLog() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, OnRemoveFromGame(), return(), InitConnected(), if(), GetPricePerSecond(), CheckFacilitySlots(), CreateSystemStorage() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, Scoop(), SetCommandRobot(), RemoveFromZone(), SetBandwidthUsage(), RemoteChannelDeactivated(), IsHostilePlayer(), OnUpdate() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI(), if(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, WriteLog(), ToAggressorAI(), UpdateIndustrialTarget() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, Add(), Perpetuum.Units, OnPropertyChanged(), GetEnumerator(), GetUpdatedProperties(), if() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, ToDictionary(), ToString(), Perpetuum, FromDbDataRecord(), Extension(), if() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, RefreshBeam(), RollNextSpawnTime(), Perpetuum.Services.Relics, GetNextRelicType(), if(), MakeRelic() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, HasRole(), SetRole(), HasAllRoles(), Perpetuum.Groups.Corporations, IsAnyRole(), GetHighestContainerAccess(), CleanUpHangarAccess() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, GetHarvestedAmountPerCycle(), Factory(), switch(), PlantHarvester(), if(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, foreach(), DoSiegeCorporationSharePayOutAsync(), Perpetuum.Zones.Intrusion, GetMySitesLog(), IntrusionHelper, catch() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, AcceptVisitor(), Perpetuum.Modules, SetupEffect(), OnAction(), AddProperty(), ConsumePlasma() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, WhenNonQuery(), When(), RowsAffectedFor(), Perpetuum.Tests.Fakes.Data, if(), Install() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, ToDictionary(), OnUpdate(), OnEnterZone(), Perpetuum.Zones.PBS.ArmorRepairers, PostCoreSubtract(), GetDebugInfo(), CreateActiveEnergyState() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), CharacterTechTreeLogger(), Perpetuum.Services.TechTree, GetLogEventRecords(), Perpetuum.Log (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, Update(), return(), GetBySteamId(), Insert(), PerpetuumException(), Perpetuum.Accounting, Delete() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, GetEnumerator(), CharacterExtensionCollection(), GetAll(), foreach(), if(), SelectById() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, foreach(), BuildScanResultPacket(), ContainerScanner(), ContainerScannerModule, OnTargetScanned(), Perpetuum.Zones.Scanning.Modules (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, ContainerLocator, DeleteFromDb(), FromRecord(), GetIssuerCorporationByCategory(), Init(), ToString(), switch() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.18
Nodes (11): Egg.cs, Summoner(), foreach(), OnSummonSuccess(), if(), Exit(), WaitForSummonersState(), BeginSummonState() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, while(), Perpetuum.AdminTool.Views, OnSaveClick(), OnDiscardClick(), OnAddStatClick(), FindParentEntitiesVm(), InitializeComponent() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, RobotTemplateFactory(), Perpetuum.Items.Templates, ToDictionary(), OnValidate(), ModulesFromDictionary(), BuildComponents(), CreateFromDictionary() (+3 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, CreateTeleportDescriptionFromRecord(), if(), in(), Insert(), UpdateActive(), TeleportDescriptionRepository() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.20
Nodes (10): Layer.cs, SetArea(), SetValue(), Perpetuum.Zones.Terrains, CopyAreaToByteArray(), GetValue(), GetArea(), CopyFromStreamToArea() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, RemoveBonus(), foreach(), MissionBonusCollector, AddBonus(), Perpetuum.Services.MissionEngine.MissionBonusObjects, GetBonusWithConditions() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, GetArtifactLoots(), InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), DeleteArtifactsByMissionGuid(), ArtifactRepository() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, return(), Perpetuum, for(), ExecutionTimeOf(), if(), action() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, Load(), RemoveRow(), Perpetuum.AdminTool.Translations, InvalidOperationException(), UnusedLanguages(), TryAddLanguage(), while() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit, SetRadiusOnTeleports(), for(), Perpetuum.RequestHandlers.Zone, foreach(), Clear() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, foreach(), GetAll(), GetStorage(), IZoneConfigurationReader, ToDictionary(), ToString() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetFeeExtensionBonus(), catch(), GetFacilityInfo(), GetTimeExtensionBonus(), InsuranceQuery(), Perpetuum.Services.ProductionEngine.Facilities, RealMaxSlotsPerCharacter() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, using(), Update(), catch(), if(), CleanUp(), MarketCleanUpService() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Delete(), IReadOnlyRepository, Get(), Insert(), IRepository, GetAll() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, return(), Perpetuum, switch(), GetFormula(), GetDefaultValue(), AggregateFieldExtensions() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, LoadAllAsync(), if(), ToIntArray(), while(), ToInt(), RobotTemplateEditorRepository() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, Perpetuum.Log.Loggers, while(), foreach(), catch(), FileLogger(), Flush() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), CheckTradersAndThrowIfFailed(), catch(), lock(), if() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonTier, SeasonLeaderboardReward, SeasonCharacterPoints, SeasonPackageItem, SeasonObjective, Season (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, OnBeforeRemovedFromZone(), catch(), IsHostileFor(), foreach(), Perpetuum.Zones.RemoteControl, SetTurretType(), Save() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, SetRounds(), return(), CreateFromRecord(), LoadByProductionId(), if(), GetDecalibratedEfficiencies(), ProductionLine() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, ObjectiveFilterOption(), ScoringModeOption(), IsCategoryMatch(), OnPropertyChanged(), foreach(), ActivityTypeOption(), BuildMaterialLists() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, AppendByteArray(), AppendByte(), ReadBytes(), AppendLong(), for(), if(), BinaryStream() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, Perpetuum.Robots, LoadRobot(), LoadRobotOrThrow(), RobotHelper(), if(), GetRobot() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, Create(), Stop(), StopAndDispose(), IsUpdateValid(), Perpetuum.Players, Start(), ProcessQueue() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.20
Nodes (10): Item.cs, if(), UpdateAllProperties(), StackTo(), Unstack(), foreach(), GetBasePropertyModifier(), AddPropertiesToDictionary() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, Query(), CreateTransaction(), action(), CreateTransactionAsync(), DbQueryFactory(), Perpetuum.Data (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, SetParameters(), Perpetuum.Data, using(), Timeout(), return(), DbConnectionFactory(), ExecuteNonQuery() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, Initialize(), foreach(), HasDuplicateConfigColumns(), if(), AddConfigRow(), Perpetuum.AdminTool.NewItem (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, MissionTargetSuccessInfoGenerator(), GenerateFakeInfoByChoosenPosition(), GenerateFakeInfoWithSearchOriginAndRandom(), GenerateFakeInfoForArtifact(), if(), GenerateFakeInfoForFetch(), PickClosestTerminalForProduction() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Set(), IsSet(), AttributeFlagsCatalog(), foreach(), Describe(), Bit() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, ToString(), RegisterMapping(), GetSpecificMappingAsync(), UnregisterMapping(), PmpNatDevice(), Open.Nat.Pmp, GetAllMappingsAsync() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, RemoveRow(), LoadFromClone(), ExtensionPickItem(), AddRow(), Initialize(), HasDuplicates() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, CheckState(), CheckMessage(), CheckReinforcements(), GetNextWave(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, FindSpawnPosition(), GetActiveReinforcments() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetSuccessfullyFinishedMissions(), GetFinishedAndLastMissions(), if(), FinishedMissionsClearCache(), GetFinishedPeriodicMissions() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, JoinChannel(), AuthorizedCorpOfficers(), IsDeconstructAllowed(), foreach(), OnUpdate(), OnEnterZone(), Perpetuum.Zones.PBS.DockingBases (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, UpdateRelatedProperties(), Perpetuum.Robots, GetPropertyModifier(), CamouflageBonus(), CamouflageUpdate(), CheckPowerGridForModule(), BuildPropertiesDictionary() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), DeleteByID(), Get(), Perpetuum.Items.Templates, GetAll(), Insert() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, Perpetuum.Services.Relay, if(), Build(), Factory(), ConfigOnlyAllowAdmins(), RelayInfo (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, using(), Perpetuum.RequestHandlers.Socials, PerpetuumException(), if(), switch(), SocialConfirmPendingFriendRequest (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, LoadZoneTargets(), Perpetuum.Services.MissionEngine.Missions, SetCurrentTargetOrder(), ToString(), GetRunningMissionsSql(), foreach(), CreateFromProgressUpdate() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, AffectedTile(), TerraformHandler(), foreach(), if(), SendAffectedPositions(), ProcessAffectedPositions(), EnqueueTerraformingOperation() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Update(), OnMessageReceived(), Perpetuum.Services.EventServices, Stop(), Log(), Start(), AttachListener() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, DrawEnvironmentByDefinitionAndPosition(), DrawBlockingByDefinition(), CleanBlockingByDefinition(), CleanEnvironmentByUnit(), BlockingInfo(), ZoneExtensions, Perpetuum.Zones (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, Perpetuum.AdminTool.NewItem, AddModPropertyRow(), Initialize(), AddAggModRow(), LoadFromClone(), foreach() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Crypt(), Decrypt(), Encrypt(), for(), Rc4InitializeByte(), Rc4() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, SetLockForHostile(), BuildPath(), CombatAI(), ProcessHostiles(), if(), UpdatePrimaryTarget(), while() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.20
Nodes (10): Flock.cs, if(), Flock(), AddMember(), CreateMemberInZone(), LootGenerator(), OnAllMembersDead(), RemoveMember() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, GetNeighbours(), for(), foreach(), SqrDistance(), Position(), Vector2(), Point() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, while(), OnCategoryTreeSelectedItemChanged(), OnReloadClick(), OnShowAllCategoriesClick(), OnNewEntityClick(), OnApplyCategoryClick(), InitializeComponent() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, Perpetuum.Modules, InitAmmo(), VisitAmmo(), GetAmmo(), UnequipAmmoToContainer(), ClearChildren(), CheckLoadableAmmo() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, Perpetuum.Services.ProductionEngine, IsPrototypeDefinition(), IsItemResearchable(), GetPrototypePair(), GetItemReserchLevelByCalibrationProgram(), GetOriginalDefinitionFromPrototype(), GetProductionDuration() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Delete(), Update(), GetAll(), if(), Insert(), foreach() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, walletFactory(), Perpetuum.Accounting.Characters, TransferCredit(), GetWallet(), SubtractFromWallet(), if() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, BuildIntrusionPacket(), Visit(), CalculateTime(), GetRandomModifier(), Perpetuum.Zones.Scanning.Scanners, if() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, PaybackHalfCollateral(), GetLocalPublicContainer(), DeleteFromDb(), PaybackCollateral(), if(), TransportAssignment(), WriteLog() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, RefreshOriginalFromCurrent(), OnPropertyChanged(), ApplySnapshot(), CreateNew(), EntityDefaultSnapshot, OnIsQueuedChanged() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, Extension(), CreateFromDataRecord(), GetEnablerExtension(), ToDictionary(), ToString(), while(), Traverse() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, AddProperty(), AcceptVisitor(), OnAction(), OnError(), Perpetuum.Modules, UnitVisibility(), ModifyValueByReactorRadiation() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, CorporationFittingPresetRepository(), if(), HandleRequest(), GetFittingPresetRepository(), CharacterFittingPresetRepository(), Sender() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, OnSummonSuccess(), Perpetuum.Zones.Eggs, IsHostileFor(), AreaBomb, if(), foreach() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, while(), OnReceived(), OnProcessReceivedRawData(), TcpConnection(), OnHandleSocketException(), Receive(), Disconnect() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, DoGetRelicListDictionary(), AddRelicToZone(), while(), RefreshBeam(), SpawnRelic(), using(), if() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, BeamExpiredCallback(), Dispose(), Beam(), BeamBuilder(), Start(), NewBuilder() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, CorporationEffect, OnTick(), Perpetuum.Zones.Effects, GetTargets(), OnRemoved(), if() (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, ForceDeconstruct(), SetOnlineStatus(), OnOrphanedStateChanged(), SendAttackAlert(), OnOnlineStatusChanged(), OnConstructionLevelChanged(), SendNodeUpdate() (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, RemoveUnit(), IZone, Perpetuum.Zones, SetGang(), GetPlayer(), Enter() (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, ExtractWithinRange(), Perpetuum.Zones.PBS.EnergyWell, OnInsertToDb(), OnLoadFromDb(), PBSActiveObjectAction(), GetDebugInfo(), OnUpdateToDb() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Update(), Insert(), Perpetuum.Services.Sparks.Teleports, GetCommon(), GetAllByDockingBase(), Get(), Delete() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, WarmUpCoreState(), OnUpdate(), EnergyStateFactory(), IsHostileCorporation(), IsHostile(), Enter(), if() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, HandleRequest(), PackItems, using(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, SparkActivator(), PerpetuumException(), Ice(), Activate(), CreditActivator(), ExtensionPointActivator() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, BeginTransaction(), Perpetuum.Tests.Fakes.Data, CreateCommand(), Open(), Dispose(), FakeDbConnection() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, OnLogoutClick(), Perpetuum.AdminTool.Views, OnCommitClick(), OnOpenSettingsClick(), InitializeComponent(), Close() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, foreach(), Perpetuum.RequestHandlers.Markets, HandleRequest(), using(), MarketModifyOrder(), if() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, Perpetuum.Collections.Spatial, if(), GetNodes(), GetItems(), Remove(), QuadTreeNode() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, StrongholdPlayerStateManager(), if(), Perpetuum.Bootstrapper.Modules, foreach(), Load(), WeatherService() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, AddProperty(), OnApplyingEffect(), OnError(), if() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, OnReloadClick(), OnFirstLoaded(), Perpetuum.AdminTool.Views, OnAddThresholdClick(), OnAddMemberClick(), if() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, Dispose(), Perpetuum.Threading, Read(), WriteLock(), Write(), ReadLock() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, ZoneSector, Perpetuum.RequestHandlers, ToDictionary(), ZoneSectorList(), if(), foreach() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, OnBalanceUpdating(), GetBalance(), if(), OnCommited(), Perpetuum.Accounting, AccountWallet() (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, Perpetuum.Zones, CreateAndEncryptFor(), GetCharacterFromEncryptedTicket(), if(), Encrypt(), ZoneTicket() (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, AcceptVisitor(), UpdateProperty(), if(), Perpetuum.Modules.EffectModules, SetupEffect(), switch() (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, PlaceConcreteOrThrow(), PutPlantOrThrow(), PlantSeedDeployer(), IsWallConditionsMatch(), IsPositionValidForPlantingOrThrow(), if(), IsWallAmountMatch() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, SendVolunteerStatusToMembers(), GetExpiredVolunteers(), ClearVolunteer(), Perpetuum.Groups.Corporations, IVolunteerCEOService, GetVolunteer() (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.20
Nodes (10): Entity.cs, foreach(), Entity(), BaseInfoToDictionary(), OnCompletedTransaction(), OnRollbackTransaction(), OnEnlistTransaction(), OnPropertyChanged() (+2 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RefreshOriginalFromCurrent(), OnIsQueuedChanged(), CreateNew(), Perpetuum.AdminTool.Templates, ApplySnapshot(), OnPropertyChanged() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, HandleRequest(), UnpackItems(), using(), CheckFieldTerminalRange(), CheckContainerType() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, ToString(), OnFlockAllMembersDead(), OnSpawned(), OnUpdate(), OnFlockAdded(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, RemoveFlock() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, GetPlantRule(), GetPlantInfoForClient(), foreach(), for(), Perpetuum.Zones.Terrains.Materials.Plants, GetWinnerPlantTypeBasedOnFertility() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, SetItemName, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers, Perpetuum.RequestHandlers (+2 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, foreach(), ApplyEffect(), CheckDeploymentAndThrow(), OnUpdate(), OnEnterZone(), SetDespawnTime(), GetTargetUnits() (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.22
Nodes (9): Creature.cs, switch(), UpdatePlayerVisibility(), UpdateUnitVisibility(), Perpetuum.Zones.NpcSystem, OnUnitVisibilityUpdated(), OnUnitEffectChanged(), OnUnitLockStateChanged() (+1 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), using(), CreateItem(), GetTargetContainer() (+1 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, Build(), RawSqlChange(), if(), Perpetuum.AdminTool.NewItem, FormatConfigValue(), foreach() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, IdleAI(), if(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), Update() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, if(), Load(), ArgumentOutOfRangeException(), foreach(), switch(), TerrainsModule (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, Perpetuum.Players, GetHistory(), if(), NpcDeathLogEvent, WriteLogEventToDb(), Write() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, if(), BuildPacket(), foreach(), Visit(), RandomizeDirection(), OnMineralScanned() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, Update(), OnPropertyChanging(), OnAfterPropertyChanging(), NullProperty(), OnPropertyChanged(), CalculateValue(), if() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, UnBan(), IChannelBanRepository, IsBanned(), Perpetuum.Services.Channels, Ban(), GetBannedCharacters() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSCalibrationProgramForgeEnablerNode, Perpetuum.Zones.PBS.ProductionNodes, PBSRefineryEnablerNode, PBSPrototyperEnablerNode, PBSRepairEnablerNode, PBSReprocessEnablerNode, PBSResearchLabEnablerNode (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, SetBalance(), switch(), Perpetuum.Accounting.Characters, OnCommited(), OnBalanceUpdating(), GetBalance() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, catch(), Perpetuum.RequestHandlers.Zone, ZonePBSFixOrphaned, using(), HandleRequest(), if() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Editing, if(), foreach(), BuildDelete(), ComputeBulkChanges() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, ConsolidateStatisticsAsync(), ConsolidateStatistics(), Perpetuum.Services.MarketEngine, RecalculatePricesAndRenewOrdersAsync(), Start(), Stop(), Update() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, ToDictionary(), switch(), ProductionLiveComponent, IsSkipped(), Perpetuum.Services.ProductionEngine, EffectiveAmount() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, Perpetuum.AdminTool.Editing, BuildInsert(), ComputeBulkChanges(), if(), foreach(), BuildDelete() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, if(), action(), Update(), Reset(), Perpetuum.Timers, IntervalTimer() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, QueueSave(), Perpetuum.AdminTool.ViewModels, catch(), LoadAsync(), if(), AutoMarketConfigViewModel() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, EntityDetailViewModel(), AddStat(), EnqueueDelete(), Discard(), RemoveSelectedStat(), Save(), OnRowChanged() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, Perpetuum.Modules, RemoteArmorRepairModule(), OnRepair(), AcceptVisitor(), OnError(), OnAction() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, Perpetuum.Common.Loggers.Transaction, Build(), SetInvolvedCharacter(), TransactionLogEventBuilder, SetCreditChange(), SetTransactionType(), SetCharacter() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, SimulateFitting(), if(), PowerGridProperty(), foreach(), AddProperty(), DecayChanceProperty(), CpuProperty() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, CombatSummary(), if(), ToDictionary(), switch(), HandleCombatEvent(), Perpetuum.Zones.CombatLogs (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, Perpetuum.Zones.NpcSystem.Flocks, GetFlock(), MembersCount(), GetMembers(), GetFlockOrThrow(), foreach() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, RemoveRow(), HasDuplicateFields(), Perpetuum.AdminTool.NewItem, LoadFromClone(), Initialize(), foreach() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, Set(), ToGenxyString(), return(), Perpetuum.EntityFramework, EntityDynamicProperties, Contains(), Clear() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, PBSStandingController(), AddStandingInfoToDictonary(), IStandingController, IHaveStandingLimit, if(), Perpetuum.Zones.PBS (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, foreach(), EffectTargetSelector(), AuraEffect, Perpetuum.Zones.Effects, OnTick(), ToString(), OnRemoved() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, SaveBitmapHelper(), CreatePassableBitmap(), CreateBitmap(), SaveBitmap(), if(), Perpetuum.Zones (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, for(), foreach(), RedeemableItemInfo(), Redeem(), if(), GoodiePackHandler(), CreateFromRecord() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, OnCompleted(), OnError(), Perpetuum.Services.EventServices.EventProcessors, OnNext(), NotImplementedException(), IEventProcessor (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, SetEvent(), Perpetuum.Services.EventServices, GetTimeRemained(), EndEvent(), GetBonus(), Stop(), Update() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, while(), InternalCreatePortMapAsync(), CreatePortMapAsync(), DeletePortMapAsync(), CreatePortMapListen(), if(), NotSupportedException() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, Perpetuum.Services.ProductionEngine.ResearchKits, GetCalibrationDefaults(), if(), IsMatchingWithItem(), GetResearchLevelByDefinition(), GetResearchLevel() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, UpdateMovement(), EnsureLock(), SupportAI(), foreach(), if(), RunSupportModules(), while() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, ComputeBulkChanges(), RawSqlChange(), foreach(), if(), Perpetuum.AdminTool.Editing, BuildInsert() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.22
Nodes (9): LandMine.cs, IsInRangeOf3D(), GetNoticedUnits(), AcceptVisitor(), OnUnitsFound(), LandMine, Perpetuum.Zones.LandMines, UpdateUnitVisibility() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, Perpetuum.Containers, return(), PublicContainer, AcceptVisitor(), GetOrThrow(), CreateWithRandomEID() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, GetTeleport(), CreateTeleportStrategy(), using(), HandleRequest(), VisitMobileWorldTeleport(), Perpetuum.RequestHandlers.Zone, VisitMobileStrongholdTeleport() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, Update(), if(), ToHunterApproachAI(), ToHunterRetreatAI(), HunterPatrolAI() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, Perpetuum.AdminTool.ViewModels, AutoMarketViewModel(), CanRefreshNow(), catch(), OnIsRefreshingChanged(), LoadAsync() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, HasValidLoots(), CreateRelicLootFromRecord(), foreach(), GenerateLoot(), GetRelicLoots(), Perpetuum.Services.Relics, RelicLootReader (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, SeasonsViewModel(), foreach(), Perpetuum.AdminTool.ViewModels, if(), OnIsInDetailChanged(), OnShowPackagesChanged(), BackToList() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, GetAllianceEidByPostFix(), GetAllDefaultCorporationEid(), IsCorporationDefault(), if(), GetIndustrialCorpByAlliance(), SelectOpposingAlliance(), LoadAllianceInfo() (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, TradeService, lock(), Perpetuum.Services.Trading, if(), GetTrade(), ClearTrade() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, SetOwner(), if(), SaveToDb(), IntrusionSiteInfo(), Perpetuum.Zones.Intrusion, Get() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.22
Nodes (9): Gate.cs, if(), DeleteAndCleanUp(), for(), Gate(), HasAccess(), using(), UseGateWithCharacter() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, Perpetuum.Services.MissionEngine.Missions, ToString(), IsExistingIndex(), LoadIssuer(), foreach(), CoinQuantity(), CheckConsistency() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, AuthenticateAsync(), catch(), ToSha1(), Perpetuum.AdminTool.Data, if(), Authenticator() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, return(), ProcessAreaHelper(), AcceptVisitor(), Prepare(), if(), FillBufferWithCurrentAltitude(), DoTerraform() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectDefaultModifiers(), foreach(), EffectHelper(), GetEffectInfo(), Perpetuum.Zones.Effects, GetEffectInfosDictionary() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, TerrainControlInfo, return(), SetFlags(), Perpetuum.Zones.Terrains, HasFlags(), ClearAllConcrete() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, StandingsHolder(), if(), SendStandingDataChangedToHosts(), OnStandingUpdated(), StandingHandler(), SetStanding(), foreach() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, UpdateAllProperties(), if(), EccmModule(), Perpetuum.Modules.EffectModules, OnAction(), GetProperties() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsMissionRunningWithThisCategory(), Perpetuum.Services.MissionEngine, IsMissionRunningWithThisCategoryAndLevel(), IsRandomMissionAvailable(), GetConfigMissionsByCategoryAndLevel(), CheckTutorialMissions(), IsConfigMissionAvailable() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, TryGetNode(), RunAction(), WriteLog(), GetNodesByArea(), foreach(), GenerateNewNode(), AddNode() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, FromDictionary(), ToString(), GetHashCode(), string(), Perpetuum.GenXY, ToDictionary(), IsEmpty() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, Perpetuum.Zones.Scanning.Scanners, Visit(), OnMineralScanned(), using(), foreach(), BuildScanOneTileResultPacket() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.22
Nodes (9): Mission.cs, switch(), Mission(), GetSlimInfo(), LoadIssuer(), if(), GenerateMissionFromRecord(), InitIssuer() (+1 more)

### Community 616 - "Entity (Community 616)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, IPAddressesProvider, UnicastAddresses(), IPAddresses(), GatewayAddresses(), DnsAddresses(), Open.Nat.Utils (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets, using(), switch(), if() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, if(), catch(), HandleRequest(), foreach(), using(), PBSMakeConnection (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, return(), foreach(), CalculateBufferOffset(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, Perpetuum.AdminTool.Views, OnLoaded(), SeasonsView(), RequestBack(), OnReloadClick(), if() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, Perpetuum.Services.ExtensionService, GetRobotComponentExtensionBonus(), GetAllSparkExtensions(), GetAllMajorExtensions(), GetAllSchoolExtensions(), foreach(), GetAllCorporationExtensions() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, ToDictionary(), PBSActiveObjectAction(), if(), Perpetuum.Zones.PBS.CoreTransmitters, GetDebugInfo(), PBSCoreTransmitter() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneMiningAmount(), ModifyDroneRemoteRepairAmount(), Perpetuum.Items.Ammos, ModifyDroneHarvestingAmount(), ModifyDroneArmorMax(), Initialize(), AcceptVisitor() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.22
Nodes (9): Lock.cs, switch(), LockEventHandler(), Cancel(), Start(), Perpetuum.Zones.Locking.Locks, Lock(), AcceptVisitor() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, PBSRegGetEidsByRegisteredCharacter(), GetRegisteredMembers(), WriteRegistersToDb(), Perpetuum.Zones.ProximityProbes, foreach(), ClearMembersFromSql() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, RefreshOriginalFromCurrent(), if(), Perpetuum.AdminTool.Seasons, ApplySnapshot(), CreateNew(), SeasonSnapshot (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, Perpetuum.Zones.Scanning.Results, Create(), if(), MineralScanResultItem(), ToDictionary(), ToScanResult() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, RareMaterialInfo(), foreach(), Perpetuum.Zones.Terrains.Materials, if(), GenerateRareMaterials(), RareMaterialHandler() (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, ChannelBanRepository, UnBanAll(), Perpetuum.Services.Channels, IsBanned(), UnBan(), GetBannedCharacters() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, OnOkClick(), Perpetuum.AdminTool.Views, CategoryFlagsPickerWindow(), if(), InitializeComponent(), OnDoubleClick() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, while(), RefreshAllAsync(), foreach(), LookupCache, Perpetuum.AdminTool.Common, RefreshTemplatesAsync() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel(), catch(), foreach(), CanRefresh(), RefreshAsync(), Perpetuum.AdminTool.ViewModels (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, NewToken(), if(), GetHashCode(), ToString(), Perpetuum.Zones.Effects, EffectToken() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, UpdateLeader(), InsertMember(), UpdateMemberRole(), Perpetuum.Groups.Gangs, GetGangIDByMember(), DeleteMember() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, CreateReportData(), CombatLogSaver(), foreach(), Perpetuum.Zones.CombatLogs, if(), SaveParticipantsToDb() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, foreach(), CreateRobotTemplateRelationFromRecord(), Init(), Perpetuum.Items.Templates, GetAll(), RobotTemplateRelations() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, SetCommand(), if(), MessageBuilder(), ToCharacters(), ToCorporation(), WithError(), SetupMessageSender() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Update(), Stop(), EnqueueAccount(), Perpetuum.Services.Relay, Start(), foreach(), RefreshQueue() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, UpdateMovement(), PruneInactiveHostiles(), while(), WriteLog(), foreach(), BuildPath(), CoveringAI() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, using(), SendCommandWithTransportAssignmentsAndContainer(), catch(), PrepareDeliverOneAssignment(), if(), foreach(), AdministerDelivery() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, Stop(), Update(), Perpetuum.Services.Relics, IRelicManager, GetRelicListDictionary(), ForceSpawnRelicAt() (+1 more)

### Community 617 - "Entity (Community 617)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, ReferenceEquals(), DeactivatePresence(), Perpetuum.Zones.NpcSystem.SapAttackers, IsActivePresence(), SetActivePresence(), ToString() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, Perpetuum.Threading.Process, Stop(), while(), Update(), if(), catch() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, IsBeamPublic(), MissionStructure(), Perpetuum.Services.MissionEngine.MissionStructures, CreateSuccessBeam(), AcceptVisitor(), CreateInteractionBeam() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, Perpetuum.Groups.Corporations.Applications, foreach(), GetCorporationApplications(), GetApplicationsByCharacter(), GetApplications(), DeleteAll() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Editing, if(), foreach(), BuildInsert(), BuildDelete() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, using(), HandleRequest(), foreach(), Perpetuum.RequestHandlers, ContainerMover, if() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, GetAll(), CreateLogEventFromRecord(), if(), values(), WriteLog(), Perpetuum.Services.TechTree (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, GetAllByAccount(), NotImplementedException(), Remove(), GetAll(), Perpetuum.Accounting.Characters, Get() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, Perpetuum.Zones.Artifacts.Scanners, if(), CreateLoots(), foreach(), ArtifactScanner(), SpawnNpcs() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, IsActivePresence(), DeactivatePresence(), NpcReinforcementWave(), Perpetuum.Zones.NpcSystem.Reinforcements, SetActivePresence(), ToString() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetTerrafomProtectionCircle(), ClearPlantsCircle(), CreateGarden(), ClearConcreteCircle(), foreach(), Perpetuum.Zones.Terrains, SetConcreteCircle() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, TensionedEaseInEaseOut(), DirectionToVector(), ReverseTensionedEaseInEaseOut(), DistanceFalloff(), Perpetuum, DistanceFromLineSegment(), DirectionTo() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, GetTargetUnits(), ApplyEffect(), foreach(), CheckDeploymentAndThrow(), OnUpdate(), Perpetuum.Zones.FieldEffectGenerators, SetDespawnTime() (+1 more)

### Community 618 - "Entity (Community 618)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, ReprocessSession(), GetQueryDictionary(), WriteSessionToSql(), Perpetuum.Services.ProductionEngine, Factory(), AddMember() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, foreach(), Buy(), EntriesToDictionary(), CreateItemShopEntryFromRecord(), Perpetuum.Services.ItemShop, IsInOperationRange(), ItemShopEntry() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, if(), Check(), CheckExtensions(), CheckItemEnablerExtensions(), Visit(), Perpetuum.Items (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, Perpetuum.Zones.Artifacts, GenerateArtifactInfo(), DynamicArtifactInfo(), NonPersistentArtifactInfo(), ArtifactInfo(), if() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Insert(), Update(), Perpetuum.Services.Channels, GetAll(), Delete(), ChannelRepository() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, using(), if(), PerpetuumException(), SparkTeleportUse(), HandleRequest(), Perpetuum.RequestHandlers.Sparks (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, Perpetuum.Services.Social, ToDictionary(), SetFriendSocialState(), RemoveFriend(), ICharacterSocial, GetFriends() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, RefreshAll(), PBSHighwayNode(), WarmUpEnergyState(), foreach(), Enter(), ActiveEnergyState(), EnergyStateFactory() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, ToString(), PerpetuumException(), Perpetuum, if(), Create(), foreach() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, ToGenxyString(), ToDictionary(), ModuleInfo(), if(), FittingPreset(), CreateFrom() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, if(), using(), NpcChatEcho(), Perpetuum.Services.EventServices, DirectMessenger(), ChatEcho() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, Perpetuum.Bootstrapper.Modules, LoggerCache(), ChannelLogger(), if(), LoggersModule, Load() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnActivityTypeChanged(), if(), GetEffectiveRateLabel(), Perpetuum.AdminTool.Seasons, OnUnitScaleChanged(), OnPointsPerUnitChanged() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, RemovePlayer(), GetQueueInfoDictionary(), IZoneEnterQueueService, Perpetuum.Zones, EnqueuePlayer(), LoadPlayerAndSendReply() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, switch(), CalculateValue(), CheckAccuracy(), GetDamageBuilder(), ApplyEffectModifiers(), Perpetuum.Modules.Weapons, AcceptVisitor() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, SimpleSwitch, AcceptVisitor(), CreateSuccessBeam(), Perpetuum.Services.MissionEngine.MissionStructures, if(), CanUseAndCheckError() (+1 more)

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, AcceptVisitor(), return(), SystemContainer(), Perpetuum.Containers.SystemContainers, GetByName(), if()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, GetMaximalQuantity(), LimitedCapacityContainer, PerpetuumException(), Perpetuum.Containers, CheckCapacityAndThrowIfFailed(), AddItem(), AcceptVisitor()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, Perpetuum, default(), for(), action(), IsNullOrEmpty(), while(), return()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, using(), MarketBuyItem(), Perpetuum.RequestHandlers.Markets, HandleRequest(), ActivityEvent(), if()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, foreach(), AddAutoMarketItemViewModel(), MatchesFilter(), OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, if()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, QueueSave(), Perpetuum.AdminTool.ViewModels, Remove(), catch(), AutoMarketTradeListViewModel(), AddItem(), LoadAsync()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, RefreshAsync(), TotalIn(), var(), Perpetuum.AdminTool.ViewModels, catch(), CanRefresh(), EconomyNicFlowViewModel()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, HandleRequest(), CreateCorporationHangarStorage(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Corporations, if()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Update(), GetAll(), ISafeSpawnPointsRepository, Add(), Delete()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, if(), HandleRequest(), using(), TechTreeDonate(), Perpetuum.RequestHandlers.TechTree, foreach()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator(), Compute(), foreach(), if(), Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, InitializeComponent(), AddAutoMarketItemWindow(), if(), Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, if(), Perpetuum.Tests.Fakes.Data, FromRows(), foreach(), Empty(), ArgumentException()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, UpdatePositionById(), PerpetuumException(), Visit(), GetSolvableRandomMissionsAtLocation(), GetRaceSpecificCoinDefinition(), MissionLocation(), if()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, CharacterCleaner(), CleanUp(), if(), ProductionAbort(), MissionForceAbort(), Perpetuum.Accounting.Characters

### Community 768 - "Entity (Community 768)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, catch(), DeletePortMapAsync(), CreatePortMapAsync(), RenewMapping(), ReleaseMapping(), foreach(), RenewMappings()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, return(), Trashcan, Perpetuum.Containers.SystemContainers, IsItemTrashed(), Get(), MoveToTrash()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, BuildAndAddToZone(), SetOutpost(), SAPRelic, Perpetuum.Services.Relics, PopRelic(), if()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, NpcReinforcementsRepository, NpcReinforcements(), Perpetuum.Zones.NpcSystem.Reinforcements, CreateOreNPCSpawn(), CreateFromRecord(), CreateNpcBossAddSpawn()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, if(), DequeueAccountInfo(), SendQueueInfoToWaitingClients(), while(), SignInInfo(), LoginQueueService(), lock()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, LoadItemAndResearchKit(), return(), PerpetuumException(), if(), CalculateMaterialAndTimeEfficiency(), CalculateFinalResearchTimeSeconds(), EndResearch()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, Log(), if(), PayReward(), PayAsMineral(), PayQuantityAndReward(), PayAsArtifact(), MissionTargetRewardCalculator()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, if(), GetAll(), ZoneUnitReader(), catch(), CreateUnit()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, GetPresences(), Factory(), OnPresenceExpired(), Update(), Perpetuum.Zones.NpcSystem.Presences, _presenceFactory(), LoadAll()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, RepathToTarget(), if(), Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), HunterSelfDestructAI()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithAttacker(), if(), WithOptimalRange(), WithExplosionRadius(), WithSourcePosition(), WithFalloff(), WithDamage()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, Update(), WriteRobotPrices(), MarketRobotPriceWriter(), Perpetuum.Services.MarketEngine, foreach(), if()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, ToDictionary(), RemoveFromCache(), Perpetuum.Groups.Corporations, FlushCache(), Get(), GetAnyInfoDictionary(), LoadCorporateInfo()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, Generate(), GetInfos(), ISplittableLootGenerator, Perpetuum.Services.Looting, ILootGenerator, GetGenerators()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, return(), public(), Upsert(), Perpetuum.Services.EventServices, if(), DiscordPinStateRepository

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, if(), HandleRequest(), PerpetuumException(), KioskSubmitItem, using(), Perpetuum.RequestHandlers.Zone

### Community 783 - "Entity (Community 783)"
Cohesion: 0.25
Nodes (8): Coin.cs, RemoveFromContainer(), Perpetuum.Services.ItemShop, PerpetuumException(), if(), CreateTMCoin(), CreateASICoin(), AddInfoToDictionary()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, HandleRequest(), using(), RobotTemplateAdd(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, if()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, Perpetuum.Services.TechTree, GetUnlockedNodes(), NodeUnlocked(), TechTreeService(), AddInfoToDictionary(), GetInfo()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, foreach(), if(), MineralScanResultMove, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Update(), Start(), SetStart(), TimeKeeper(), Perpetuum.Timers, Reset()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, IsInRange(), if(), Perpetuum, LineTo(), for(), GetAngle()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Insert(), Update(), IChannelRepository, Delete(), Perpetuum.Services.Channels, GetAll()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetEnablerExtensions(), GetCharacterDefaultExtensions(), Perpetuum.Services.ExtensionService, GetExtensions(), IExtensionReader, GetRobotComponentExtensionBonus()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, Perpetuum.Zones.Terrains, SetFlags(), return(), BlockingInfo(), Equals(), HasFlags()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Clear(), CharacterExtensions(), if(), Remove(), Perpetuum.Services.ExtensionService, Get()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, ListenerHelper(), if(), Start(), Perpetuum.Network, AcceptSocketCallback(), catch()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, foreach(), Perpetuum.Zones.Terrains.Materials.Plants, LoadRuleByName(), LoadPlantRulesWithOverrides(), PlantRuleLoader(), if()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, PerpetuumException(), Perpetuum.RequestHandlers, ItemShopBuy, using(), if(), HandleRequest()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, foreach(), SendPacket(), ToCharacters(), SendStartProgressBar(), SendEndProgressBar(), Perpetuum.Players.ExtensionMethods

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, Perpetuum.Accounting, MtProductRepository, if(), GetAll(), Get(), CreateMtProductFromRecord()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, using(), Perpetuum.RequestHandlers.Zone, if(), ZonePlaceWall, HandleRequest(), for()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), MixValues(), using(), RampSample, ZoneDrawRamp, PerpetuumException()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, Perpetuum.Zones.Terrains, SetValue(), SetArea(), GetValue(), GetArea(), ILayer

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, if(), Perpetuum.Zones.Teleporting.Strategies, TeleportWithinZone(), Factory(), DoTeleportAsync(), catch()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, IsAny(), IsAdminOrGm(), Perpetuum, return(), switch(), IsAnyPrivilegeSet()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Rollback(), SetValue(), Transactional, Prepare(), Perpetuum.Data, Commit(), GetValue()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, Perpetuum.Units.ItemProperties, SpeedMaxProperty(), IsRelated(), switch(), CalculateValue(), if()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, if(), CheckTargetConsistency(), ResetMyDictionary(), switch(), SetTargetPosition_ConfigTarget(), PerpetuumException(), Log()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Perpetuum.Timers, Extend(), Update(), ToString(), TimeTracker(), Reset()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.FittingPreset, using(), FittingPresetApply(), foreach()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, if(), HandleRequest(), ZonePutPlant, using(), Perpetuum.RequestHandlers.Zone, PerpetuumException()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, IRoamingPresence, Perpetuum.Zones.NpcSystem.Presences, OnSpawned(), OnUpdate(), RoamingPresence(), Log()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, SetCurrentWeather(), IWeatherService, GetCurrentWeather(), Perpetuum.Services.Weather, Perpetuum.Zones

### Community 840 - "Entity (Community 840)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, foreach(), Perpetuum.AdminTool.Views, InitializeComponent(), OnCancelClick(), OnAddClick(), AddPresenceRowWindow()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, OnAddClick(), if(), AddSetMemberWindow(), OnCancelClick()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, catch(), AutoMarketRawMaterialsViewModel(), CanRefresh(), RefreshAsync(), OnIsLoadingChanged(), Perpetuum.AdminTool.ViewModels, foreach()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, TestAsync(), Save(), var(), Perpetuum.AdminTool.ViewModels, ConnectionSettingsViewModel(), BuildSnapshot()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, ListContainer, HandleRequest(), CheckFieldTerminalRange(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers, using()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, using(), Perpetuum.RequestHandlers, catch(), DockAll(), foreach(), HandleRequest()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, EquipModule(), ChangeModule(), IsRobotAllowed(), return(), InitModules(), foreach(), if()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, Start(), Stop(), UpdateLoop(), while(), Perpetuum.Threading.Process, AddProcess(), RemoveProcess()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, GetTargets(), GangEffect, OnTick(), Perpetuum.Zones.Effects, if(), OnRemoved()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, PresenceRow(), RefreshOriginalFromCurrent(), PresenceSnapshot, ApplySnapshot(), Perpetuum.AdminTool.Npc, CreateNew()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, CreateInteractionBeam(), CanUseAndCheckError(), CheckErrorAndOmitSwitchActive(), MissionSwitch(), GetUseResult(), Use(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 664 - "Entity (Community 664)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, ZoneEnterQueueService(), while(), SendReplyCommand(), LoadPlayerAndSendReply(), if(), OnQueueChanged(), lock()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, AcceptVisitor(), SetupEffect(), TargetPainterModule(), if(), Perpetuum.Modules.EffectModules, AddProperty()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, Perpetuum.AdminTool.Npc, FlockRow(), FlockSnapshot, RefreshOriginalFromCurrent(), ApplySnapshot(), CreateNew()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, switch(), if(), VisitTeleport(), ValidatePlayer(), VisitMobileTeleport(), TeleportPlayerValidator(), TeleportUse()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, foreach(), CommandsModule, Perpetuum.Bootstrapper.Modules, typeof(), GetCommands(), Load()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, Perpetuum.AdminTool.Views, OnFinishOrNextClick(), SeasonWizardWindow(), InitializeComponent(), Close(), if()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, AddResearchCost(), AddEnablerExtension(), Perpetuum.AdminTool.NewItem, Initialize(), var(), LoadFromClone(), AddTechTreeRow()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, GangSetLeader(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, HandleRequest(), if()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterPatrolAI(), ToHunterRetreatAI(), ToHunterApproachAI(), ToHunterSelfDestructAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, HunterDroneAI()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Add(), Update(), NpcSafeSpawnPointsRepository(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, GetAll(), Delete()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, Update(), PerpetuumException(), LoadAllConfig(), Perpetuum.Zones.NpcSystem.Flocks, Get(), foreach(), Insert()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, AddLanguageWindow(), InitializeComponent(), if(), OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, GetAllActivePresences(), GetActivePresence(), HasActivePresence(), INpcPresences, GetNextPresence(), Perpetuum.Zones.NpcSystem

### Community 635 - "Entity (Community 635)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, OnPropertyChanged(), PBSEffectEmitter, Perpetuum.Zones.PBS.EffectNodes, OnApplyEffect(), foreach(), CollectCoreConsumption(), GetTargetUnits()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, if(), CalculateSlope(), Perpetuum.Zones.Terrains, return(), SetValue(), OnAltitudeUpdated(), OnAltitudeAreaUpdated()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, while(), RobotTemplateRelationsView(), Perpetuum.AdminTool.Views, OnSaveClick(), OnAddClick(), InitializeComponent(), OnReloadClick()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, CreateInteractionBeam(), AcceptVisitor(), catch(), Perpetuum.Services.MissionEngine.MissionStructures, OnPeriodOver(), using(), CreateSuccessBeam()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, MissionHandler(), if(), foreach(), SignalParticipationAsync(), EnqueueMissionEventInfo(), CollectTargetsFromAllGangMembers(), EnqueueMissionEventInfoLocally()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, HandleRequest(), GangSetRole(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, if()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.25
Nodes (8): Effect.cs, OnTick(), Update(), Perpetuum.Zones.Effects, EffectFactory(), EffectEventHandler(), ApplyTo(), AppendToStream()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, BuildHttpWebRequest(), MappingException(), Open.Nat.Upnp, GetXmlDocument(), catch(), foreach(), BuildMessageBody()

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, if(), CorporationRentHangar(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), PerpetuumException()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, RecalculateAsync(), while(), Perpetuum.AdminTool.Economy, LoadConfigAsync(), EconomyInsuranceRepository(), LoadPricesAsync()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, IncrementPlayerScore(), RemovePlayerInfo(), Perpetuum.Zones.Intrusion, OnUpdate(), GetPlayersInSAPRange(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, if(), Clamp(), return(), Mix(), IsZero(), IsApproximatelyEqual(), IsInRange()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, InsuranceHelper(), IsInsured(), SendInsuranceListToCharacter(), return(), DeleteInsurance(), DeleteAndInform(), if()

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, DemobilizerEventArgs, CombatEventArgs, DamageTakenEventArgs, KillingBlowEventArgs, SensorDampenerEventArgs, Perpetuum.Zones.DamageProcessors

### Community 658 - "Entity (Community 658)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, ToDictionary(), Perpetuum.Zones.Decors, FindQuaternionRotationAndMirror(), DecorDescription, FindQuaternionRotation(), GetServerPosition(), GetHomogeneousPosition()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, foreach(), CalculateValue(), IsRelated(), Perpetuum.Units, if(), UnitProperty()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, OpenSettings(), switch(), LoginViewModel(), Perpetuum.AdminTool.ViewModels, Cancel(), LoginAsync()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, NpcLootView(), InitializeComponent(), Perpetuum.AdminTool.Views, OnSaveClick(), OnReloadClick(), while(), OnAddClick()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, foreach(), using(), MarketInsertAverageForCF(), Perpetuum.RequestHandlers.Markets, HandleRequest(), if()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, using(), if(), Perpetuum.RequestHandlers, MineralScanResultDelete, foreach(), HandleRequest()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, SetRenewRequired(), Perpetuum.Modules.AdaptiveAlloy, RegisterDamage(), while(), switch(), Unequip(), SetupEffect()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.25
Nodes (8): Mapping.cs, ShoundRenew(), switch(), ToString(), Open.Nat, IsExpired(), GetHashCode(), Equals()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, GangKick(), Perpetuum.RequestHandlers.Gangs, using(), PerpetuumException(), HandleRequest(), if()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, PerpetuumException(), if(), using(), Perpetuum.RequestHandlers.Gangs, GangDelete(), HandleRequest()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, if(), VisitGravelLayer(), VisitMineralLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute(), GenerateMineralNode()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, DoTeleport(), Factory(), Perpetuum.Zones.Teleporting.Strategies, if(), TeleportToAnotherZone(), DoTeleportAsync()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), NamedParameter(), foreach(), EntitiesModule, InitItems()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Delete(), Update(), Insert(), Perpetuum.Zones.Terrains.Materials.Minerals, IMineralNodeRepository, GetAll()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, IProductionCostReader, Perpetuum.Services.ProductionEngine, ProductionCostReader(), ProductionCost, GetProductionCostByED(), GetProductionCostModByED()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, Perpetuum.Units, if(), UnitVisibility(), ResetLineOfSight(), GetLineOfSight(), ExpiringLosHolder()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, GetDayState(), if(), Perpetuum.Services.Daytime, GameTimeInfo(), FromTime(), FromCurrentTime()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, DeleteTreeButNotRoot(), DeleteTree(), Perpetuum.EntityFramework, LoadOrThrow(), ForceUpdate(), foreach()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick(), InitializeComponent(), foreach(), AddFlockRowWindow()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, Perpetuum.RequestHandlers, ReturnCorporationOwnderItems(), using(), HandleRequest(), foreach(), if()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, CreateCharacterProfileFromRecord(), CharacterProfileRepository, GetAllByAccount(), Perpetuum.Accounting.Characters, GetAll(), Get()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, LootItem(), ToString(), AppendToPacket(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, ToDictionary(), Perpetuum.Services.ExtensionService, GetHashCode(), ExtensionBonus(), Equals(), if()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, GenerateNoise(), foreach(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, while(), RandomWalkMineralNodeGenerator(), if()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, if(), switch(), Perpetuum.Bootstrapper.Modules, return(), Load(), NpcsModule

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, HandleRequest(), ZoneDecorDelete, using(), Perpetuum.RequestHandlers.Zone, PerpetuumException(), if()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, Visit(), Perpetuum.Zones.Scanning.Scanners, foreach(), using(), BuildScanArtifactResultPacket(), CreateArtifactScanner()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, CheckTradersAndThrowIfFailed(), catch(), HandleRequest(), lock(), Perpetuum.RequestHandlers.Trades, TradeSetOffer()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, if(), AcceptVisitor(), PickRandomItem(), WeightInfo(), Perpetuum.Items, LotteryItem()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, SetComponentsFromRunningTargets(), SetTargetDefinition(), ToString(), ToDictionary(), OnInsertToDb(), CollectComponentsFromIndustrialMissions(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 718 - "Entity (Community 718)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, using(), Perpetuum.Groups.Corporations, TakeOverCeoRole(), catch(), AddVolunteer(), GetVolunteer(), ClearVolunteer()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, CreateVolunteerCEOFromRecord(), Delete(), Get(), Update(), Perpetuum.Groups.Corporations, NotImplementedException(), Insert()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Format(), LogEventFormatter(), Log(), Perpetuum.Services.MarketEngine, MarketTaxChangeLogger(), GetHistory()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, TeleportDescription, IsValid(), ToDictionary(), Perpetuum.Zones.Teleporting, GetRandomTargetPosition(), if()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.25
Nodes (8): Robot.cs, foreach(), CheckEnergySystemAndThrowIfFailed(), StopAllModules(), ResetTimer(), if(), InitComponents(), GetRobotComponent()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, Describe(), CategoryFlagsCatalog(), if(), Perpetuum.AdminTool.Entities, Entry(), foreach()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, RefreshOriginalFromCurrent(), NpcLootSnapshot, NpcLootRow(), Perpetuum.AdminTool.Loot, ApplySnapshot(), CreateNew()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, ChatLogFormatter, ChatLogEvent(), LogMessage(), Perpetuum.Common.Loggers, ChatLoggerFactory(), Format()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, foreach(), Stop(), Update(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, Start(), InterzonePresenceManager()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, return(), var(), Perpetuum.AdminTool.Export, while(), ParsePartIds(), ExportAsync(), PartRef()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, AcceptVisitor(), return(), if(), TrainingDockingBase(), Perpetuum.Zones.Training, GetTrainingCorporation()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, AcceptVisitor(), SimpleTileTerraformingOperation(), ProduceDirection(), return(), if(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 764 - "Entity (Community 764)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, SaveToDb(), Perpetuum.Containers, LogsToDictionary(), in(), ContainerLogEntry, and(), ClearLog()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Perpetuum.Accounting, foreach(), catch(), using(), Stop(), Update(), Start()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, if(), Sender(), SendSafeSpawnPoints(), AddSafeSpawnPoint(), HandleRequest()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, Perpetuum.AdminTool.Packages, while(), return(), CategoryFlagsMask(), BuildFilteredList(), MatchesAnyRoot(), GetTierLabel()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, AddProperty(), AcceptVisitor(), SetupEffect(), MineDetectorModule(), Perpetuum.Modules.EffectModules, if()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, CentralBank, AddAmount(), Update(), SubAmount(), ICentralBank, Perpetuum.Common

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, MissionLogList, Perpetuum.RequestHandlers.Missions, RecordToMissionHistory(), if(), GetMissionLog(), HandleRequest()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, AcceptVisitor(), return(), InfiniteBoxContainer, Perpetuum.Containers, if(), Create()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, Receive(), Send(), Perpetuum.Network, TcpConnectionEventHandler(), Disconnect(), ITcpConnection

### Community 763 - "Entity (Community 763)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestName(), SuggestDescriptionToken(), BasicPanelViewModel(), OnCategoryFlagsChanged(), LoadFromClone(), Perpetuum.AdminTool.NewItem, OnDefinitionNameChanged()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), PresenceWithNoFlocks(), TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception(), Invoke(), Perpetuum.Tests.Regression, Issue033EmptyFlockTests()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, OnIsLoadingChanged(), AutoMarketOrdersViewModel(), catch(), OnCategoryFilterChanged(), Translate(), Perpetuum.AdminTool.ViewModels, RefreshAsync()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, Perpetuum.Items.Templates, if(), RobotTemplateReader, Get(), CreateRobotTemplateFromRecord(), GetAll()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, TryDequeue(), PriorityQueue(), while(), if(), Enqueue(), Perpetuum.Collections

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, Perpetuum.Robots.EquipmentSets, if(), SetBonusEffectApplicator, Update(), foreach(), ApplySetEffect()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, MissionStartForRequest(), AdminMissionStartByRequest(), StartAsync(), using(), StartMission(), while(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, PerpetuumException(), Perpetuum.RequestHandlers, Undock, if(), CheckUndockConditionsAndThrowIfFailed(), HandleRequest()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, Spark, Perpetuum.Services.Sparks, SetRelatedExtensions(), ToDictionary(), DeleteRelatedExtensions(), foreach()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, Perpetuum.Services.Sessions, WriteSessionCountToDb(), Update(), Stop(), Start(), SessionCountWriter()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToPacket(), ToItem(), ToString(), ToDictionary(), MineralScanResult(), Perpetuum.Zones.Scanning.Results

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, AddProperty(), SetupEffect(), SupportRemoteControllerModule(), Perpetuum.Modules, if(), CreateAndConfigureRcu()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Remove(), NotImplementedException(), Perpetuum, CachedReadOnlyRepository(), Get(), GetAll()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, BlurTerraformingOperation(), AcceptVisitor(), if(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection(), foreach()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, foreach(), CheckArguments(), Command(), Perpetuum, ToString(), if()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, OnOkClick(), Perpetuum.AdminTool.Views, RobotTemplateEditorWindow(), if(), OnCancelClick(), InitializeComponent()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, Clamp_int_bounds_the_value(), Perpetuum.Tests.Unit, ToBool_is_true_only_above_zero(), ValueTypeExtensionsTests, Min_returns_the_lower_of_the_two(), Max_returns_the_higher_of_the_two()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, GetArtifactLoots(), GetArtifactInfo(), CreateArtifactFromRecord(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), if()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, Perpetuum.Modules, OnAction(), RemoteControlledDrillerModule(), AcceptVisitor(), if(), DoExtractMinerals()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, Update(), Perpetuum.Zones.NpcSystem.Flocks, ToString(), ToDictionary(), GetRespawnTime(), GetNextSpawnTime(), OnMemberDead()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.25
Nodes (8): Npc.cs, if(), EnqueueKill(), SearchForMissionOwnerAndSubmitKill(), Npc(), IsWalkable(), SetEP(), IsHostile()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, IMobileTeleportToZoneMap, GetDestinationZones(), Perpetuum.Zones.Teleporting, MobileTeleportZoneMapCache(), foreach(), GetAll()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, AnonymousProcess(), Stop(), Perpetuum.Threading.Process, Update(), Start(), Create()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, WriteLogEventToDb(), SetMemberRole(), Perpetuum.Groups.Corporations.Loggers, GetHistory(), CorporationLogger(), Factory()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), ActiveHackingSAP(), Perpetuum.Zones.Intrusion, OnModuleUse(), IncrementPlayerScore()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, OutpostDecay(), ResetDecayTimer(), Perpetuum.Zones.Intrusion, if(), DoDecay(), OnUpdate()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, foreach(), EffectBuilder(), Build(), WithDuration(), WithPropertyModifier(), WithOwner(), if()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, ToString(), if(), UnitLock(), Perpetuum.Zones.Locking.Locks, AcceptVisitor(), Equals()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, CreateAndConfigureRcu(), AddProperty(), Perpetuum.Modules, SetupEffect(), if(), IndustrialRemoteControllerModule()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationRow(), RefreshOriginalFromCurrent(), RobotTemplateRelationSnapshot, ApplySnapshot(), Perpetuum.AdminTool.Templates, CreateNew()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, if(), Start(), SelectRandomDirection(), Update(), RandomMovement(), Perpetuum.Zones.Movements

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, _action(), TimerAction(), Update(), if(), Perpetuum.Timers, CreateWithRandom()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TranslationsViewModel(), Save(), TryAddLanguage(), TryAddKey(), RemoveSelected(), Perpetuum.AdminTool.ViewModels, Load()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Perpetuum.Services.MissionEngine.MissionTargets, Factory(), if(), DeliveryHelper(), AddKeys(), EnqueueProgressInfo()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, LoadZoneSpawnPicksAsync(), LoadAllAsync(), PresenceLoad, PresenceRepository(), while(), Perpetuum.AdminTool.Npc

### Community 631 - "Entity (Community 631)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, Perpetuum.Zones.Scanning.Modules, UnitScannerModule, ScanItems(), BuildScanResultPacket(), foreach(), OnTargetScanned(), if()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, NPCBaseGrowthState(), if(), OnSpawned(), NPCBaseSpawnState(), GrowSpawnState(), for(), GrowthState()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, GetBalance(), CorporationWallet(), Perpetuum.Groups.Corporations, OnCommited(), SetBalance(), OnBalanceUpdating()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, GenerateMissionSpotsFromPositions(), foreach(), if(), MissionSpotStat(), GetTerminalPositionsFromZone(), MissionSpot(), GetRandomPointSpotsFromTargets()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, TryActiveModule(), Update(), Visit(), Perpetuum.Zones.NpcSystem.AI, if(), ModuleActivator()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, PerpetuumException(), Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationVolunteerForCeo(), if()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, if(), AddSetThresholdWindow(), OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent(), OnAddClick()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, while(), ProcessFirstDamage(), TakeDamage(), Perpetuum.Zones.DamageProcessors, CalculateKersValue(), CalculateAbsorbedDamage(), foreach()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, IndustrialTargetSelectionStrategy(), GetStrategy(), TargetRandomTile(), TargetRichestTile(), TargetPoorestTile(), TryInvokeStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, HasRole(), ChannelMember(), WithRole(), ToString(), ToDictionary(), Perpetuum.Services.Channels

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, RandomPassablePositionFinder(), Perpetuum.Zones.Finders.PositionFinders, while(), Find(), if(), FindPositionWithinIsland()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, ExtensionRevert, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, using(), if()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, EnergyDispersionModule(), AddProperty(), EnergyDispersionEventArgs(), ModifyValueByReactorRadiation(), if(), Perpetuum.Modules

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), foreach(), AddSetThresholdViewModel(), MatchesFilter(), if()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll(), InterzonePresenceConfigReader, CreateIZGroupFromRecord(), CreatePresenceConfigurationFromRecord(), foreach()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, PresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences, if(), Get(), CreatePresenceConfigurationFromRecord(), GetAll()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, ConvertBack(), if(), Perpetuum.AdminTool.Common, AttributeFlagsDescriptionConverter, Convert(), CategoryFlagsDescriptionConverter

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, PerpetuumException(), SparkTeleportSet(), using(), Perpetuum.RequestHandlers.Sparks, if(), HandleRequest()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, RedeemableItemRedeem(), if(), using(), Perpetuum.RequestHandlers, HandleRequest(), foreach()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, if(), Perpetuum.AdminTool.ViewModels, BitItem(), AttributeFlagsPickerViewModel(), foreach(), ComposeValue()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, PerpetuumException(), Perpetuum.RequestHandlers.Gangs, using(), GangLeave(), if(), HandleRequest()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations, if(), CorporationVoteCast, HandleRequest()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, Enter(), ToActiveAI(), Perpetuum.Zones.NpcSystem.AI, AttackHostile(), SelectPrimaryTarget(), Update(), Exit()

### Community 833 - "Entity (Community 833)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, return(), GetMaterialMultiplier(), Perpetuum.Services.ProductionEngine.Facilities, GetAdditiveComponent(), foreach(), GetMaterialExtensionBonus(), GetFacilityInfo()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, Update(), Remove(), AddOrRefreshExisting(), IPseudoThreatManager, AwardPseudoThreats()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, CheckFieldTerminalRange(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers, HandleRequest(), using(), StackItems

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, if(), ToString(), PayOut(), Perpetuum.Services.Insurance, InsuranceDescription, InsurancePayOut()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUpdate(), OnUnitTileChanged(), OnUnitEffectChanged(), Perpetuum.Zones.NpcSystem, AddLock(), AcceptVisitor(), OnEnterZone()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, HandleRequest(), Perpetuum.RequestHandlers.Trades, if(), TradeBegin(), CheckTradersAndThrowIfFailed(), catch()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, foreach(), FindArtifactPosition(), HasArtifacts(), Perpetuum.Zones.Artifacts.Generators, GetNextArtifactType(), while(), GenerateArtifacts()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, SetLock(), SetPrimaryUpdateDelay(), UpdatePrimaryTarget(), while(), CombatDroneAI(), BuildPath(), if()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, HandleRequest(), foreach(), SparkSetDefault(), using(), if(), Perpetuum.RequestHandlers.Sparks

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, AcceptVisitor(), SetupEffect(), TargetBlinderModule(), Perpetuum.Modules.EffectModules, AddProperty(), if()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, DoHarvesting(), AcceptVisitor(), OnAction(), if(), RemoteControlledHarvesterModule(), Perpetuum.Modules

### Community 736 - "Entity (Community 736)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, while(), PlantPhase, Perpetuum.Zones.Terrains.Materials.Plants, ToDictionary(), GetNextState(), if(), IsBlocking()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, Perpetuum.Robots, AddItem(), AcceptVisitor(), ReloadItems(), SendUpdateToOwnerAsync(), RelocateItem(), RobotInventory

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, ApplyEffectModifiers(), AddEffectModifier(), CalculateValue(), if(), OptimalRangeProperty(), Perpetuum.Modules.ModuleProperties

### Community 720 - "Entity (Community 720)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, GetByCharacter(), GetByAccount(), Add(), OnSessionAdded(), if(), Stop(), SessionManager()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, GetFriendSocialState(), GetFriends(), foreach(), ToDictionary(), RemoveFriend(), SetFriendSocialState(), Perpetuum.Services.Social

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, ILockVisitor, VisitUnitLock(), Perpetuum.Zones.Locking, VisitLock(), VisitTerrainLock(), LockVisitor

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, GateSetName, PerpetuumException(), if(), using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, foreach(), for(), PBSHighwayHandler(), ProcessStuff(), ProcessEnquedAreas(), Init(), if()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), if(), catch(), foreach(), DisplayException(), Perpetuum.Server

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostRepair, OutpostPrototyper, OutpostRefinery, OutpostMill, Perpetuum.Services.ProductionEngine, OutpostResearchLab

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, GangInviteInfo(), Update(), ForceRemove(), Perpetuum.Groups.Gangs, if()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, if(), Perpetuum.AdminTool.ViewModels, OnFilterChanged(), MatchesFilter(), CategoryFlagsPickerViewModel()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, AnonymousObserver(), _onNext(), _onError(), Perpetuum.Reactive, _onCompleted()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition(), if(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, UnicastAddresses(), GatewayAddresses(), IIPAddressesProvider, Open.Nat.Utils, DnsAddresses()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, Perpetuum.Zones, ToPlayerOrGetOwnerPlayer(), GetCharacters(), SendMessageToPlayers(), GetPlayer(), GetPlayerOrThrow()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, Perpetuum.Services.Channels.ChatCommands, commandMethod(), CommandDelegate(), IsAdminCommand(), IsAdmin(), TryParseAdminCommand()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, CreateSparksListMessage(), CreateUnlockedSparkFromRecord(), SparkHelper(), UnlockSpark(), SetSparkState(), if()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.29
Nodes (7): LandMine.cs, UpdateVisibility(), if(), CheckDeploymentAndThrow(), GetThis(), IsDetected(), OnDead()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, GetInfos(), Generate(), Perpetuum.Services.Looting, foreach(), CompositeLootGenerator()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Convert(), Perpetuum.Groups.Corporations.Applications, Converter, GetAllByCharacter(), DeleteFromDb(), InsertToDb()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, Perpetuum.RequestHandlers.Missions, using(), if(), HandleRequest(), MissionDeliver()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Perpetuum.Data, Prepare(), Rollback(), _onCommit(), Commit(), InDoubt()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, HasFlag(), EntityAttributeFlags(), SetFlag(), return(), Perpetuum.ExportedTypes

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, OnError(), OnAction(), AddProperty(), AcceptVisitor(), ModifyValueByReactorRadiation(), Perpetuum.Modules

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, GetAll(), FlockConfigurationRepository(), if(), GetAllByPresence(), Delete(), cast()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, ShowPackagesPanel(), NewSeason(), NavigateToSeason(), catch(), LoadAsync(), OnPropertyChanged()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, Perpetuum.Common.Loggers, BuildCommand(), if(), Log(), PerpetuumException()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, Perpetuum.RequestHandlers.Production, ProductionInsuranceBuy(), using(), if(), HandleRequest()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, HandleRequest(), MarketGetInfo, foreach(), catch(), Perpetuum.RequestHandlers.Markets

### Community 908 - "Entity (Community 908)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, OnApplyingEffect(), AcceptVisitor(), CanApplyEffect(), AddProperty(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, using(), Perpetuum.RequestHandlers.Production, ProductionRemoveFacility(), HandleRequest(), if()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, GetInvites(), AddInvite(), RemoveInvite(), Perpetuum.Groups.Gangs, IGangInviteService

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, CollectEnvironmentFromPosition(), IEnvironmentHandler, SampleEnvironment(), Perpetuum.Zones.Environments, ListEnvironmentDescriptions()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, OnCloseClick(), InitializeComponent(), Perpetuum.AdminTool.Views, OnReloadClick(), PresenceFlocksWindow()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, HandleRequest(), if(), GangInvite(), Perpetuum.RequestHandlers.Gangs, PerpetuumException()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, Perpetuum.Zones.Effects, OnTick(), if(), InvulnerableEffect, OnRemoved()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, Perpetuum.Services.Trading, GetTrade(), ClearTrade(), AddTrade(), ITradeService

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, InsuraceFacility(), if(), return(), InsuranceBuy(), GetInsurancePrice(), foreach()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, RemoveInvite(), foreach(), Perpetuum.Groups.Gangs, GetInvites(), OnGangDisbanded(), Stop()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, while(), Update(), Perpetuum.Zones, Factory(), EnqueueMiningLog(), MiningLogEntry

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, ToHunterPatrolAI(), ToHunterRetreatAI(), ToHunterSelfDestructAI(), Update(), Enter(), Perpetuum.Zones.NpcSystem.AI.HunterDrones

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, RobotTemplateDelete(), Perpetuum.RequestHandlers.RobotTemplates, using(), SendRobotTemplateListWhenTransactionCompleted(), HandleRequest()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, using(), Perpetuum.RequestHandlers.Standings, ForceFactionStandings(), foreach(), HandleRequest()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, ShieldHardenerModule(), CreateEffect(), GetProperties(), Perpetuum.Modules.EffectModules, UpdateAllProperties()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, TimerList, Update(), foreach(), Add(), Perpetuum.Timers

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, GetAll(), ItemShop(), if(), CheckStanding(), PerpetuumException(), UpdateGlobalPurchaseCount()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, AddInfoToDictionary(), Perpetuum.Services.TechTree, NodeUnlocked(), ITechTreeService, GetUnlockedNodes()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, Perpetuum.Common, LoadSettingsFromFile(), SettingsLoader(), foreach(), if()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler(), SendRobotTemplateList(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), NpcSetSafeSpawnPoint, SendSafeSpawnPoints()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, Parse(), Message(), ToString(), ToBytes(), Perpetuum

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, values(), Perpetuum.Zones.Artifacts.Repositories, ZoneArtifactRepository(), InsertArtifact(), DeleteArtifact()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, CharacterDelete(), HandleRequest(), if(), Perpetuum.RequestHandlers.Characters, using()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, if(), HandleRequest(), AccountGet()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, InsertAveragePrice(), GetAveragePriceByMarket(), IsVisible(), GetBaseEid(), Perpetuum.Services.MarketEngine, CreateCollector()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, using(), ZoneSetReinforceCounter, Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, InitializeMaterialLists(), OnActivityTypeChanged(), Perpetuum.AdminTool.Seasons, OnTargetDefinitionIdChanged(), OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, FeedWithItems(), GetDebugInfo(), PBSActiveObjectAction(), ToDictionary(), Perpetuum.Zones.PBS.Reactors, CoreFromEnergyWell()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, OfNullableLong(), Of(), Perpetuum.AdminTool.Editing, Identifier(), OfNullableInt()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, UpnpSearcher(), foreach(), catch(), Discover(), Exception(), if()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, HandleRequest(), ZoneCleanBlockingByDefinition(), if(), Perpetuum.RequestHandlers.Zone, foreach()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, AppSettingsStore, if(), Perpetuum.AdminTool.Settings, Save(), Load()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, HandleRequest(), PBSSetReimburseInfo, using(), if(), Perpetuum.RequestHandlers

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, IntrusionScannerAmmo(), if(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, ModifyCycleTime()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, Prepare(), TerrainDegradeOperation(), Perpetuum.Zones.Terrains.Terraforming, DoTerraform(), AcceptVisitor()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, Perpetuum.Zones.Intrusion, OnDamageTaken(), OnTakeOver(), IncrementNpcScore(), foreach(), IncrementPlayerScore()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, OnError(), Perpetuum.Modules.EffectModules, SetupEffect(), AcceptVisitor(), OnApplyingEffect(), CanApplyEffect()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, HandleRequest(), PBSRenameNode, if(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, OnUnitsFound(), ProximityProbe, UpdatePlayerVisibility(), Perpetuum.Zones.ProximityProbes, GetNoticedUnits(), AcceptVisitor()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, CorporationHangarSetAccess, HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Corporations

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, if(), using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDropRoles

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, CompositeArtifactGenerator(), AddGenerator(), GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, foreach()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, NeuralyzerModule(), if(), foreach(), Perpetuum.Modules, OnAction()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, if(), HandleRequest(), PerpetuumException(), IntrusionSAPGetItemInfo, Perpetuum.RequestHandlers.Intrusion

### Community 891 - "Entity (Community 891)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, Perpetuum, IsBetween(), FromDelta(), GetHashCode(), return(), ToString()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Add(), Perpetuum.AdminTool.Editing, AddNewEntityName(), Clear(), ChangeQueue

### Community 854 - "Entity (Community 854)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, OnError(), AcceptVisitor(), AddProperty(), ModifyValueByReactorRadiation(), OnAction(), Perpetuum.Modules

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Clear(), Contains(), IIndustrialValueManager, Remove()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, Perpetuum.Zones.PBS, ReloadRegistration(), CharactersRegisterHelper(), GetMaxRegisteredCount(), GetRegisteredCharacters()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, using(), HandleRequest(), RemoveAmmo(), if(), Perpetuum.RequestHandlers

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, The_connection_string_comes_from_perpetuum_ini(), Writes_are_disabled_unless_explicitly_allowed(), The_database_accepts_a_connection(), Perpetuum.Tests.Integration.Infrastructure, EnvironmentDiscoveryTests

### Community 851 - "Entity (Community 851)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcDeleteSafeSpawnPoint, using(), SendSafeSpawnPoints()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, foreach(), MissionFlush(), HandleRequest(), Perpetuum.RequestHandlers.Missions, using()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveTechTreeRow(), RemoveEnablerExtension(), if(), HasDuplicatePointTypes(), RemoveResearchCost(), foreach()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, PerpetuumException(), HandleRequest(), if(), CharacterRename(), Perpetuum.RequestHandlers.Characters

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, using(), SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, FittingPresetSave(), HandleRequest()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, UpdateHostile(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Update(), Exit(), ToAggressorAI(), ToRetreatCombatDroneAI()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, GathererModule(), Perpetuum.Modules, OnGathererMaterial(), if(), CalculateEp()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, EntityDefaultOptions(), Position(), ToGenxyString(), return(), Perpetuum.EntityFramework

### Community 998 - "Entity (Community 998)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, Perpetuum.Services.RiftSystem, OnRiftRemovedFromZone(), while(), Update(), RiftSpawnPositionFinder(), if()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, action(), Factory(), SetHomeRange(), WithIDGenerator(), Perpetuum.Zones.NpcSystem.Flocks, FromDictionary()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, Perpetuum.Zones.NpcSystem.AI, Visit(), BodyPullThreatHelper(), ProcessNpcThreats(), if()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, CreatePresence(), Perpetuum.Zones.NpcSystem.Presences, GetPresences(), IPresenceManager, AddPresence()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, HandleRequest(), catch(), foreach(), ZoneDrawDecorEnvByDef, Perpetuum.RequestHandlers.Zone

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, RandomResearchKit(), if(), Perpetuum.Services.ProductionEngine.ResearchKits, IsMatchingWithItem(), GetCalibrationDefaults()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, LoadPrices(), GetAverageWorldPriceByComponents(), Perpetuum.Items, GetDefaultPrice(), GetAveragePrice(), Factory()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, CreatePath(), MoveLayerFile(), CreateLayerPath(), Perpetuum.IO, ReadLayerAsByteArray()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, Perpetuum.Services.HighScores, where(), UpdateHighScore(), HighScoreService, GetHighScores(), GetCharacterHighScores()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, OnAddClick(), InitializeComponent(), AddKeyWindow(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, Perpetuum.RequestHandlers.Corporations, PerpetuumException(), HandleRequest(), if(), CorporationSearch

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, foreach(), CorporationSetMembersNeutral(), HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 944 - "Entity (Community 944)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, The_insurance_prices_query_runs_and_returns_the_expected_columns(), The_insurance_prices_columns_have_the_types_the_code_reads_them_as(), Perpetuum.Tests.Integration.Data, The_insurance_price_recalculation_procedure_exists(), InsuranceQueryTests

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, Perpetuum.RequestHandlers.Zone, ZoneForceDeconstruct, using(), HandleRequest(), if()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockSet(), PerpetuumException()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest(), PBSSetStandingLimit, if()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, OnCreateClick(), InitializeComponent(), NewTemplateWindow(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, Perpetuum.RequestHandlers.Characters, CharacterWizardData(), CreateCharacterWizardData(), HandleRequest(), LoadCwData()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, Perpetuum.RequestHandlers.Corporations, if(), foreach(), HandleRequest(), CorporationDocumentOpen

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, Perpetuum.Zones.Teleporting, VisitMobileWorldTeleport(), VisitTeleport(), VisitMobileTeleport(), VisitMobileStrongholdTeleport()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, ILootService, GetIntrusionLootInfos(), Perpetuum.Services.Looting, GetFlockLootInfos(), GetNpcLootInfos()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, WarmUpEnergyState(), PBSArmorRepairerNode(), if(), foreach(), ActiveEnergyState(), EnergyStateFactory()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, SaveAs(), ExportScriptViewModel(), CopyToClipboard(), Perpetuum.AdminTool.Export, if()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, ConsumeAmmo(), CoreBoosterModule(), OnAction(), if(), Perpetuum.Modules

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, AddProperty(), StealthModule(), SetupEffect(), CalculateCorePerTick(), Perpetuum.Modules.EffectModules

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, SetupEffect(), ArmorHardenerModule, if(), AcceptVisitor(), Perpetuum.Modules.EffectModules

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, Perpetuum.Zones, if(), foreach(), DistanceConstants, GetEnumDictionary()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, HandleRequest(), if(), CharacterCheckNick(), catch(), Perpetuum.RequestHandlers.Characters

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, Perpetuum.Groups.Corporations, CorporationTransactionLogger, values(), if(), BuildCommand()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, CachedTechTreeService(), NodeUnlocked(), Perpetuum.Services.TechTree, AddInfoToDictionary(), GetUnlockedNodes()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, using(), if(), for(), action(), Perpetuum

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, Receive(), Open.Nat.Discovery, Search(), ISearcher, AnalyseReceivedResponse()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, if(), Perpetuum.RequestHandlers.Zone, PerpetuumException(), HandleRequest(), ZoneDrawBlockingByEid()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, OnBackClick(), SeasonDetailView(), InitializeComponent(), while(), Perpetuum.AdminTool.Views

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnSeasonCountChanged(), OnPropertyChanged(), Perpetuum.AdminTool.Packages, OnItemCountChanged(), OnNameChanged()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneSetRuntimeZoneEntityName, using()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, if(), foreach(), CleanupAllAttackers(), NpcReinforcementSpawner(), UpdateAggro(), SpreadAggro()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, OnLoaded(), if(), EconomyInsuranceView()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, HasValue(), OnPropertyChanged(), Perpetuum.AdminTool.Translations, TranslationRow, if()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, TeleportDescriptionBuilder(), SetTargetZone(), SetTargetTeleport(), SetSourceTeleport(), SetType(), SetSourceZone()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, if(), SendMailStatusAsync(), OnFirst(), ExpiringPBSDockingBase(), using(), BuildStatusMessage()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, GetByTargetDefinition(), ComputeAmountOnDeconstruct(), GetConstructionAmmoLootOnDead(), ComputeAmountOnDead(), Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, InitializeComponent(), OnReloadClick(), Perpetuum.AdminTool.Views, PackagesView(), if()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.29
Nodes (7): Logger.cs, Exception(), DebugInfo(), Error(), Perpetuum.Log, Logger(), DebugWarning()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, InitializeComponent(), AddTemplateRelationRowWindow(), Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, OnCancelClick(), OnOkClick(), Perpetuum.AdminTool.Views, InitializeComponent(), AttributeFlagsPickerWindow()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, Perpetuum.RequestHandlers.Production, ProductionLineStart(), HandleRequest(), using(), if()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, MissionTargetInProgress(), AdvanceTarget_WithQuantity(), WriteSuccessLog(), Advance_SimpleTarget(), if(), PerpetuumException()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, DiscordIntegrationMessage(), ChannelManager(), LeaveChannel(), if(), UpdateChannel(), foreach()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, GetAllByDockingBase(), ISparkTeleportRepository, GetAllByCharacter(), GetCommon(), Perpetuum.Services.Sparks.Teleports

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, HandleRequest(), AccountBan(), PerpetuumException(), if(), Perpetuum.RequestHandlers.AdminTools

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, IAccountRepository, Perpetuum.Accounting, Get(), GetAccessLevel(), GetBySteamId()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), FieldTerminalInfo, PerpetuumException()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, SelectMany(), Perpetuum.Zones.Teleporting, ToDictionary(), if(), foreach()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, HandleRequest(), foreach(), ProductionInProgressCorporation(), Perpetuum.RequestHandlers.Production, if()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, ReadMissionInProgressByRecord(), foreach(), if(), switch(), for(), FindMyStructure()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, IZoneEffectHandler, AddEffect(), RemoveEffect(), Perpetuum.Zones.Effects.ZoneEffects, OnEnterZone()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithPosition(), if(), WithSourcePosition(), WithTargetPosition(), WithDuration(), BeamBuilder()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo(), PerpetuumException(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Insert(), IZoneUnitRepository, Perpetuum.Zones.ZoneEntityRepositories, Delete(), Update()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository(), Perpetuum.Robots.Fitting, Insert(), GetAll(), Get()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, CreateUnit(), UnitHelper(), GetAllPublicDockingBases(), if(), return(), DockingBaseHelper()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifactInfo(), GetArtifactLoots(), GetArtifacts(), IArtifactReader

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountUnban(), if(), PerpetuumException()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, TryGetRobotFromZone(), using(), switch(), foreach(), Perpetuum.RequestHandlers, HandleRequest()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), BaseGetMyItems(), PerpetuumException()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, Perpetuum.RequestHandlers, switch(), HandleRequest(), BaseListFacilities(), if()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, if(), Perpetuum.Tests.Integration.Infrastructure, DatabaseFixture(), OpenConnection(), InvalidOperationException()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, Perpetuum.PathFinders, Heuristic(), _calculator(), HeuristicCalculator(), Calculate()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, Arm(), Detonate(), Perpetuum.Zones.Effects, IsArmed(), if()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, Update(), if(), GetCurrentDayTime(), OnSubscribe(), Subscribe(), Perpetuum.Services.Daytime

### Community 972 - "Entity (Community 972)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, TriggeredMissionStart(), GetFinishedAndLastMissions(), PerpetuumException(), if(), SelectAndStartRandomMission(), SelectAndStartConfigMission()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, Perpetuum.RequestHandlers.Characters, if(), foreach(), CharacterGetProfiles(), HandleRequest()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Update(), AwardPseudoThreats(), if(), Perpetuum.Zones.NpcSystem.ThreatManaging, AddOrRefreshExisting(), Remove()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), using(), PollAnswer

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, SignInSteam(), Perpetuum.RequestHandlers, LoadAccount(), if(), PerpetuumException()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, ToCharacter(), if(), foreach(), GetCharacterIDs(), Perpetuum.Accounting.Characters

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, Perpetuum.Services.ProductionEngine, Init(), ToDictionary(), WriteToSql(), for(), Factory()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, ClearPlantBlocking(), DamageToPlantOnArea(), for(), IsBlocked(), IsPassable(), if()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, while(), VisitOreLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, CompareTo(), VisitGravelLayer(), VisitLiquidLayer()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, FillModuleActivators(), Perpetuum.Zones.NpcSystem.AI, Enter(), ToAggressorAI(), Update(), ToHomeAI()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), Create(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategyBuilder(), CombatPrimaryLockSelectionStrategySelector()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, UpdateProperty(), Perpetuum.Modules, ArmorRepairerBaseModule(), ArmorRepairModule(), AcceptVisitor(), AddProperty()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, CreateIntIDGenerator(), IntIDGenerator(), CreateLongIDGenerator(), LongIDGenerator(), Perpetuum.IDGenerators

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Clear(), Contains(), Perpetuum.Zones.NpcSystem.ThreatManaging, Remove(), IThreatManager

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, OnFirstLoaded(), AutoMarketView(), InitializeComponent(), if(), Perpetuum.AdminTool.Views

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, OnAddClick(), OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent(), AddNpcLootRowWindow()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, DoBeams(), if(), OnSpawning(), CheckReinforcements(), DoSpawning(), ExpireWave()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, PerpetuumException(), MarketGetDefinitionAveragePrice(), Perpetuum.RequestHandlers.Markets, if(), HandleRequest()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, Pack(), PerpetuumException(), Perpetuum.Items, foreach(), if(), ItemPacker

### Community 968 - "Entity (Community 968)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, for(), if(), foreach(), CreateTerrainDataFilename(), LayerFileIO(), while()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, AddProperty(), CheckAccuracy(), GetDamageBuilder(), Perpetuum.Modules.Weapons, FirearmWeaponModule()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, Perpetuum.AdminTool.Views, if(), InitializeComponent(), LoginWindow(), PwdBox_PasswordChanged()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, using(), if(), Perpetuum.RequestHandlers.Corporations, CorporationHangarPayRent, HandleRequest()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, if(), UpdatePlayerScores(), PassiveHackingSAP(), foreach(), CheckPlayersInRange(), CheckInactivePlayers()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, if(), using(), SparkTeleportDelete()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, UpdateActive(), Insert(), GetAll(), Perpetuum.Zones.Teleporting, ITeleportDescriptionRepository

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, GetSetIdsForDefinition(), Perpetuum.Robots.EquipmentSets, GetThresholds(), IEquipmentSetRepository, Init()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, Perpetuum.RequestHandlers, ForceDock, HandleRequest(), ForceDockAdmin(), using()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, TakeTransportAssignment(), HandleRequest(), using(), TransportAssignmentTake, Perpetuum.RequestHandlers.TransportAssignments

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, HandleRequest(), AddSafeSpawnPoint(), using(), NpcPlaceSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 916 - "Entity (Community 916)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, ExecuteHelper(), DbQuery(), Execute(), SetParameter(), if(), foreach()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, ToRetreatCombatDroneAI(), ToAttackCombatDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToGuardCombatDroneAI(), Update()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, Perpetuum.RequestHandlers.Zone, catch(), foreach(), HandleRequest(), ZoneDrawAllDecors

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, PerpetuumException(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), KioskInfo

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, using(), MarketFlush(), foreach()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, SetCorePerTick(), OnTick(), Perpetuum.Zones.Effects, CoTEffect, if()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, if(), foreach(), OnUpdate(), OnSpawned(), OnPresenceExpired(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetGroupInfos(), GetNodes(), GetPrices(), TechTreeInfoService, Perpetuum.Services.TechTree

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, Visit(), Perpetuum.Services.MarketEngine, if(), GetProfitingOwner(), ProfitingOwnerSelector

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, if(), using(), Perpetuum.RequestHandlers.Missions, MissionReset(), HandleRequest()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, CategoryFlagsMask(), while(), RobotTemplateSlotViewModel(), Perpetuum.AdminTool.ViewModels, PopulateModulePicks(), OnModuleDefinitionChanged()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, GetAll(), foreach(), DefaultZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories, if()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, Build(), CombatPrimaryLockSelectionStrategyBuilder(), CombatPrimaryLockSelectionStrategySelector(), WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Delete(), DefaultZoneUnitRepository(), Update(), Perpetuum.Zones.ZoneEntityRepositories, Insert()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, Perpetuum.Zones.NpcSystem, NpcBossInfoBuilder(), CreateBossInfoFromDB(), GetBossInfoByFlockID(), if()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Dispose(), Create(), AnonymousDisposable(), if(), Perpetuum.Threading

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, Perpetuum.AdminTool.ViewModels, foreach(), catch(), ReloadAsync(), PresenceFlocksViewModel()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, ZoneStorage, GetNameByZoneId(), Perpetuum.Zones, return(), Get()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneItemShopList, PerpetuumException(), if()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, for(), ZoneRestoreOriginalGamma, if(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), ZoneSetLayerWithBitMap()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, ModifyRespawnMultiplier(), CreateMemberInZone(), Log(), if(), NormalFlock(), RespawnAllDeadNpcs()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, SetActivePresence(), Perpetuum.Zones.NpcSystem, IsActivePresence(), INpcPresence, DeactivatePresence()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, HandleRequest(), GetDefinitionConfigDict(), return(), Perpetuum.RequestHandlers, GetDefinitionConfigUnits()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, DirectPresence(), _flockConfigurationBuilderFactory(), LoadFlocks(), CreateFlockConfigurationBuilder(), for(), Perpetuum.Zones.NpcSystem.Presences

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, TryCreate(), Factory, if(), RegisterCreator(), Perpetuum

### Community 927 - "Entity (Community 927)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnCreateClick(), OnCancelClick(), NewEntityWindow()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, NotImplementedException(), InsertMember(), if(), foreach(), PerpetuumException(), GangRepository()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, OnStateChanged(), Perpetuum.Host, HostStateService, catch(), if()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, Refresh(), foreach(), LoadAsync(), Perpetuum.AdminTool.ViewModels, SeasonStatisticsViewModel()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper(), if(), foreach(), Perpetuum.Zones.Teleporting, GetWorldTargets()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, EconomyNicFlowView(), await(), OnFirstLoaded(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategySelector(), Create(), IndustrialPrimaryLockSelectionStrategyBuilder()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, CopyTo(), Perpetuum.Collections, ContainsKey(), Contains(), Clear(), TryGetValue()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, GetAltitude(), for(), CylinderIntersection(), LineOfSight(), LOSResult, Perpetuum.Zones

### Community 919 - "Entity (Community 919)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, HandleRequest(), if(), SocialBlockFriend, Perpetuum.RequestHandlers.Socials, using()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, GetTeleportDescriptions(), if(), Perpetuum.Zones.Teleporting, AcceptVisitor(), ToDictionary()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, Perpetuum.Zones.NpcSystem.SapAttackers, CreateSapAttackersSpawn(), CreateFromRecord(), SapAttackersRepository, SapAttackers()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, using(), HandleRequest(), SocialDeleteFriend, Perpetuum.RequestHandlers.Socials, if()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.29
Nodes (7): IState.cs, _onEnter(), Create(), IState, Perpetuum.StateMachines, _onExit(), _onUpdate()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Start(), IProcess, Perpetuum.Threading.Process, Update(), Stop()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, Check(), if(), Argument(), PerpetuumException(), Perpetuum

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, RespecToken, Perpetuum.Items, if(), Activate(), PerpetuumException()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Activate(), AddProperty(), Initialize(), ServerWideEpBooster, Perpetuum.Items

### Community 863 - "Entity (Community 863)"
Cohesion: 0.29
Nodes (7): Trade.cs, SendFinishCommand(), Perpetuum.Services.Trading, Factory(), GetItems(), TransferItems(), SetOffer()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, FittingPresetDelete, SendAllPresetsToCharacter(), using(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, CreateDeployableItem(), FieldContainerCapsule(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, foreach(), TechTreeResearch, using(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, Perpetuum.RequestHandlers, GetMyKillReports, switch(), HandleRequest(), return()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockSelector(), foreach(), if(), SelectRandomFlockByPresence()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, UpdateHighScore(), Perpetuum.Services.HighScores, IHighScoreService, GetHighScores(), GetCharacterHighScores()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, SetAlive(), ArenaRelic, if(), Perpetuum.Services.Relics.Relics, PopRelic()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, Perpetuum.RequestHandlers.Channels, if(), ChannelCreateForTerminals(), HandleRequest(), foreach()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, using(), ExtensionBuyEpBoost(), if(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), using(), ProximityProbeRemove

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneDecorSet, PerpetuumException()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, AcceptVisitor(), Perpetuum.Zones.Locking.Locks, TerrainLock(), if(), Equals()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, Perpetuum.Services.Looting, foreach(), AddWithStack(), AddMany(), if()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, AccountConfirmEmail(), if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 876 - "Entity (Community 876)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, foreach(), DeleteAllRegistered(), CorporationDocumentConfig(), CorporationDocument(), ToDictionary(), if()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcAddSafeSpawnPoint, HandleRequest(), AddSafeSpawnPoint()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, foreach(), OnPropertyChanged(), if(), RefreshFilter(), RebuildPickItems(), catch()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, GetInvite(), Perpetuum.Groups.Gangs, RemoveInvitesByGang(), foreach(), if()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, ItemShopList(), if(), HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator(), Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot(), if(), ArtifactLootItems()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Average(), Divide(), Max(), Perpetuum, Min(), DivideTicks()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, Perpetuum.AdminTool.Views, ConfirmSqlWindow(), OnCancelClick(), InitializeComponent(), OnConfirmClick()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, Update(), EnqueueHarvestLog(), HarvestLogEntry, Perpetuum.Zones, Factory(), while()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, PublishMessage(), if(), NotifyListeners(), EventListenerService(), lock(), catch()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ScoringModeOption(), ValidateStep1(), if(), foreach(), ActivityTypeOption(), OnPropertyChanged()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, PerpetuumException(), HandleRequest(), AccountDelete(), if(), Perpetuum.RequestHandlers.AdminTools

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly(), SendDrawFunctionFinished(), foreach(), PlaceOneType(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, ProduceDirection(), LevelTerraformingOperation(), Perpetuum.Zones.Terrains.Terraforming.Operations, if(), AcceptVisitor()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, PerpetuumException(), HandleRequest(), AccountOpenCreate(), if(), Perpetuum.RequestHandlers.AdminTools

### Community 883 - "Entity (Community 883)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, if(), Perpetuum.Modules, catch(), LargeHarvesterModule(), CreateBeam(), DoHarvesting()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, HasActivePresence(), GetAllActivePresences(), GetActivePresence(), Perpetuum.Zones.NpcSystem.Reinforcements, if(), ToString()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, SetLoots(), incrementLifeSpan(), SetAlive(), if(), PopRelic(), using()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, EnumIntConverter, Convert(), Perpetuum.AdminTool.Common, ConvertBack(), if()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, while(), Perpetuum.Threading, if(), Update(), fixed()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, Perpetuum.Services.Relay, GoodiePack, if(), ToDictionary(), for()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, Build(), IndustrialPrimaryLockSelectionStrategyBuilder(), WithStrategy(), IndustrialPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckActiveModules(), CheckCombatState(), CheckPvpState(), CheckFieldTerminalRange(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, MissionStart(), HandleRequest(), if(), Perpetuum.RequestHandlers.Missions, using()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, if(), ProductionLineSetRounds(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, using(), CorporationInviteReply(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): HunterRemoteControllerModule.cs, HunterRemoteControllerModule.cs, SetupEffect(), AddProperty(), CreateAndConfigureRcu(), Perpetuum.Modules, HunterRemoteControllerModule()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.29
Nodes (7): Module.cs, AddProperty(), OnUpdateProperty(), Module(), if(), ApplyRobotPropertyModifiers(), foreach()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, ProximityProbeRegisterSet(), if()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, return(), FillBufferWithCurrentAltitude(), if(), DisplaySlopesFromBuffer(), CalculateBufferOffset(), ExecuteTerraforming()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, using(), if(), CleanEnvironmentWithMirrorAndTurns(), DrawEnvironmentWithMirrorAndTurns(), foreach(), CleanEnvironmentFromLayers()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Visit(), Repair(), foreach(), Perpetuum.Items, ItemRepairer

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, if(), FromRecord(), InsertToDb(), Perpetuum.Services.MissionEngine.Missions, MissionResolveInfo

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, Kiosk(), AcceptVisitor(), GetKioskInfo(), if(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, MineralScanResultCreateItem

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, TransportAssignmentCancel, using(), HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, AcceptVisitor(), Perpetuum.Containers, if(), LimitedBoxContainer

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Perpetuum.Robots.Fitting, Get(), GetAll(), CorporationFittingPresetRepository()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, Perpetuum.Modules, SetupEffect(), AddProperty(), GangModule()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, RobotTemplatesModule, CachedRobotTemplateReader(), Load(), Perpetuum.Bootstrapper.Modules

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, Perpetuum.Zones.NpcSystem.Reinforcements, CreateNpcBossAddSpawn(), CreateOreNPCSpawn(), INpcReinforcementsRepository

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, CharacterSearch, Perpetuum.RequestHandlers.Characters, HandleRequest(), if()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, switch(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers(), GetValueByPlantType(), CalculateValue()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, Perpetuum.Data, return(), ToEnumerable(), while()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, return(), if(), for(), GetNames(), ToEnumerable()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, PerpetuumException(), LoadItem(), if(), Perpetuum.Items.Helpers, LoadItemOrThrow()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, if(), HandleRequest(), CorporationBulletinEntryDelete(), Perpetuum.RequestHandlers.Corporations

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, Create(), Perpetuum.Containers, IContainerAccessChecker, switch(), CheckDockedState()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, if(), ApplyFieldEffect(), FieldReactorStabilizerEffectGenerator(), AddProperty(), GetTargetsByPosition()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationPayOut, using()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Multiply(), Perpetuum.Zones.NpcSystem.ThreatManaging, ToString(), Threat()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationRename()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, CachedRobotTemplateReader(), Init(), Perpetuum.Items.Templates, GetAll()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, ZoneSampleEnvironment, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, foreach(), Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionEnabler()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, Perpetuum.RequestHandlers.Mails, MailDelete, HandleRequest(), using()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, RiftManager(), PvpRiftSpawnPositionFinder(), SpawnRift(), PveRiftSpawnPositionFinder(), FindSpawnPosition()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, var(), Perpetuum.AdminTool.Economy, LoadCategoryRowsAsync(), while(), LoadAutoMarketRowsAsync()

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, if(), CollectComponentsFromMission(), foreach(), RandomCalibrationProgram(), SetComponents()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, GetTeleportDescriptions(), Perpetuum.Zones.Teleporting, ToDictionary(), AcceptVisitor(), Activate()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, Perpetuum.Zones.Scanning.Scanners, Visit(), OnMineralScanned(), if()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, MissionArtifactGenerator(), if()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, HandleRequest(), using(), RobotEmpty, Perpetuum.RequestHandlers

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, DoTeleport(), ITeleportStrategyFactories, ITeleportStrategy, Perpetuum.Zones.Teleporting.Strategies

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlopeByArea(), UpdateSlope(), SlopeLayer(), CheckSlope(), for()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, using(), ProductionResearch()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, ZoneMakeGotoXY(), Perpetuum.RequestHandlers.Zone, foreach(), HandleRequest()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, ZoneKillNPlants, Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Ping, HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, PlayerMoveChecker(), PlayerMoveCheckQueue(), catch(), if(), Dispose()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, MissionAdminTake(), HandleRequest(), using(), Perpetuum.RequestHandlers.Missions

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Perpetuum.Items.Templates, ToDictionary(), Validate(), Create(), Build()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, Perpetuum.Modules, AcceptVisitor(), OnError(), AddProperty(), OnAction()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, Perpetuum.Modules.EffectModules, OnAction(), AcceptVisitor(), CanApplyEffect(), OnStateChanged()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), using(), RemoveMissionStructure

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, CreateFromDictionary(), OnBuild(), ToDictionary(), Perpetuum.Items.Templates, OnValidate()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, MarketTaxChange, HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, using(), Perpetuum.RequestHandlers.Production, ProductionPrototypeStart(), HandleRequest()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, if(), IsValidPosition(), Perpetuum.Zones.Terrains, for()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, CalculateGridSize(), Grid, Size(), Perpetuum.Collections.Spatial

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, foreach(), PriceCalculator(), ItemPriceHelper(), Visit(), if()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions, ExtensionFreeAllLockedEpByCommand()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, Dispose(), using(), if(), EPBonusEventService(), Init()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, Perpetuum.Zones.Effects.ZoneEffects, CreateZoneEffectFromRecord(), catch(), GetStaticZoneEffects()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, IsRelated(), Perpetuum.Modules.ModuleProperties, AddEffectModifier(), foreach(), CalculateValue()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.33
Nodes (6): Layer.cs, Layer(), for(), OnUpdated(), OnUpdating(), OnAreaUpdated()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, foreach(), HandleRemovedCacheItem(), Perpetuum, DateTimeOffset(), Clear()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationVoteSetTopic

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, if(), SentryTurretIdleAI()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, LoadAsync(), LoadCloneExtendedAsync(), Perpetuum.AdminTool.NewItem, for(), IN()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest(), PBSBreakConnection

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, CharacterSetNote, HandleRequest(), if(), Perpetuum.RequestHandlers.Characters

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader, GetByDefinition(), Perpetuum.Items, Init()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, if(), OnStartup(), Perpetuum.AdminTool, Shutdown()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, using(), ProductionScaleComponentsAmount(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, _formater(), DelegateLogEventFormatter(), Format(), Perpetuum.Log.Formatters

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, Perpetuum.Zones.Training.Reward, if(), TrainingRewardBuilder(), Build()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, Perpetuum.Zones.Locking.UnitProperties, MaxLockedTargetsProperty(), if(), CalculateValue()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, catch(), using(), OnPBSStopFacility(), Perpetuum.Services.ProductionEngine.Facilities, OnPBSStartFacility()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), using()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), NpcListSafeSpawnPoint

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, PBSActiveObjectAction(), PBSActiveObject(), Perpetuum.Zones.PBS, OnUpdate(), LazyInitCycleTime()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, LogExceptions(), if(), Perpetuum, catch()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, Perpetuum.Zones.Terrains.Materials.Minerals, VisitLiquidLayer(), VisitGravelLayer(), MineralLayerVisitor, LayerVisitor

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesSubmit()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, Perpetuum.Groups.Corporations, VolunteerCEO, ToDictionary(), ToString()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, return(), ToString(), GetBlockingHeight(), CheckConsistency(), PlantRule()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), ZoneNpcFlockSetParameter

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, Enter(), ToRetreatIndustrialDroneAI(), Update(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToEscortIndustrialDroneAI()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, using(), TransportAssignmentRetrieve, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, GiveExtensionPointsService, Perpetuum.Services.ExtensionService, DoGiveExtensionPointsToAccounts(), Update(), WasExtensionPointsCheckToday()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentDeliver

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, if(), foreach(), Perpetuum.Robots, RobotSetup()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, ReturnToHomePosition(), Exit(), Perpetuum.Zones.NpcSystem.AI, Update(), ToAggressorAI()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, LoadMaterials(), GetMaterialInfo(), Perpetuum.Zones.Terrains.Materials, MaterialHelper()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, ConsumeAmmo(), OnAction(), Perpetuum.Modules.Terraforming, using(), CreateBeam()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Perpetuum.EntityFramework, if(), EntityFactory(), Create()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, if(), catch(), Stop(), Perpetuum.Threading.Process, Start()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.33
Nodes (6): Wallet.cs, GetBalance(), ToString(), Wallet(), Perpetuum.Wallets, OnCommited()

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Scanner(), Perpetuum.Zones.Scanning.Scanners, Factory(), OnMineralScanned()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, GetLootItemBuilder(), IArtifactLoot, Perpetuum.Zones.Artifacts, ArtifactLoot()

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, ZoneClearLayer, HandleRequest(), switch(), Perpetuum.RequestHandlers.Zone

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, Perpetuum.RequestHandlers.Mails, using(), HandleRequest(), MailMoveToFolder

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, Perpetuum.RequestHandlers.Production, using(), ProductionLineDelete(), HandleRequest()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, HandleRequest(), EquipAmmo(), using(), Perpetuum.RequestHandlers

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, Perpetuum.RequestHandlers.Zone, ZoneHealAllWalls, if(), HandleRequest()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, using(), TrashItems(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), using(), IntrusionUpgradeFacility

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers, EpForActivityDailyLog

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, if(), DoExtractMinerals(), CheckEnablerEffect(), DrillerModule(), foreach()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, DirectPresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences, ToString(), PresenceConfiguration()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, AppendTopScoresToPacket(), OnDead(), DestructionSAP(), if(), GetWinnerCorporationEid()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, if(), Perpetuum.Services.Sparks, ToDictionary(), UnlockedSpark()

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, IsPassable(), Perpetuum.Zones.Terrains, while(), Build(), Generate()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, HandleRequest(), ZoneItemShopBuy, Perpetuum.RequestHandlers.Zone, using()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, PBSNodeInfo, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), if()

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, Perpetuum.RequestHandlers.Zone.PBS, foreach(), HandleRequest(), GenerateTerritoryDictionary(), PBSGetTerritories

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, RequestStarterRobot, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, MissionAbort(), HandleRequest(), using(), Perpetuum.RequestHandlers.Missions

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), ProximityProbeSetName()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionAdminListAll()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, foreach(), CompositeLogger(), Perpetuum.Log.Loggers, Log()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, foreach(), HandleRequest(), ZoneDisplayMissionRandomPoints(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToDictionary(), Perpetuum.Services.ExtensionService, ExtensionInfo(), ToString()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, HandleOffensivePVPCheck(), BuildScanResultPacket(), Perpetuum.Zones.Scanning.Modules, ScanItems(), ItemScannerModule()

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, MissionResolveTest(), Perpetuum.RequestHandlers.Missions, HandleRequest(), if()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), MineralScanResultUploadFromItem

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder(), Perpetuum.Units, Build(), foreach()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, MissionStartFromZone()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationSetColor

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, using(), Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionGetCPRGFromLine()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, HandleRequest(), AccountCreate(), Perpetuum.RequestHandlers.AdminTools, if()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, HandleRequest(), MailUsedFolders, Perpetuum.RequestHandlers.Mails, if()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, ItemCountOnZone(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Enter(), ToInactiveAI(), Perpetuum.Zones.NpcSystem.AI, InactiveAI()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, DecorHandler(), SetDecor(), if(), return(), catch()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, Perpetuum.AdminTool.Common, LongToForegroundConverter, ConvertBack(), Convert()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, AddProperty(), Perpetuum.Modules.EffectModules, DetectionModule(), SetupEffect()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.33
Nodes (6): Guard.cs, IsNotNull(), ArgumentNullException(), IsInRange(), Open.Nat.Utils, IsTrue()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, AddNews

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, OnInsertToDb(), CheckTargetForForgeAndThrowIfFailed(), IsDefinitionDynamic(), GetDynamicTemplateDefinition(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, HandleRequest(), if(), CorporationDocumentCreate, Perpetuum.RequestHandlers.Corporations

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.33
Nodes (6): Channel.cs, if(), GetMember(), Channel(), SendToAll(), SendToOne()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentSubmit, using()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, using(), HandleRequest(), ExtensionTest(), Perpetuum.RequestHandlers.Extensions

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository, InsertArtifact(), DeleteArtifact(), Perpetuum.Zones.Artifacts.Repositories

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, lock(), Perpetuum.Tests.Fakes, Clear(), Log()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, LoadAveragePrice(), if(), MarketAveragePriceEntry(), Perpetuum.Services.MarketEngine

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, HandleRequest(), TradeRetractOffer(), lock(), Perpetuum.RequestHandlers.Trades

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, using(), HandleRequest(), SignOut, Perpetuum.RequestHandlers

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, HandleRequest(), ForceStanding(), using(), Perpetuum.RequestHandlers.Standings

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, foreach(), ValidateMissionObjectLocations(), if(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), ExtensionReset

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, SetKeepAlive(), catch(), Perpetuum.Network, fixed()

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, foreach(), StrongholdTeleportTargetHelper(), Perpetuum.Zones.Teleporting, GetStrongholdTargets()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, switch(), Log(), ColoredConsoleLogger(), Perpetuum.Log.Loggers

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, using(), HandleRequest(), MissionSpotPlace, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), if(), RelicsModule

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, GetStanding(), GetStandingForDefaultCorporations(), Perpetuum.Services.Standing, SendStandingToDefaultAlliances(), GetStandingForDefaultAlliances()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, Perpetuum.AdminTool.Common, InverseBoolConverter, Convert(), ConvertBack()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), Update(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter(), ToEscortIndustrialDroneAI()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Initialize(), OnSummonSuccess(), NpcEgg, Perpetuum.Zones.NpcSystem

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, ChangeModule(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, GetPropertyModifier(), TryGetPropertyModifier(), Perpetuum.Items, IPropertyModifierCollection

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, using(), RobotTemplateBuild(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), ZoneSOS()

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, foreach(), if(), IsNullOrEmpty(), Perpetuum

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, ToString(), ToDictionary(), FriendInfo(), Perpetuum.Services.Social

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, HandleRequest(), using(), ProductionUnrepairItem, Perpetuum.RequestHandlers.Production

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, if(), DiscordIntegrationHandler(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, HandleMessage(), TryGetWeatherMessage(), TryGetGameTimeMessage(), Perpetuum.Services.EventServices.EventProcessors, GetEffect()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, Perpetuum, return(), FromLength(), ToString(), GetHashCode()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, SocialService, if(), GetCharacterSocial(), Perpetuum.Services.Social

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, ProductionCPRGForge(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences, Get(), IPresenceConfigurationReader, GetAll()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Visit(), Unpack(), ItemUnpacker, Perpetuum.Items

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, FindNextRoamingPosition(), RunTask(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, Update(), IsAllNotIdle()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, InitializeComponent(), ExportScriptWindow(), OnCloseClick(), Perpetuum.AdminTool.Views

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, if(), InterzonePresence(), OnPresenceExpired(), InterzoneRoamingPresence(), OnFlockRemoved()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, _onNext(), Perpetuum.Services.Weather, WeatherMonitor(), WeatherEventListener()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, PerpetuumException(), DeliverSingleMission(), DeliverMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateDeliveryHelpers()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationCreate(), foreach()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, CompareTo(), GetHashCode(), Perpetuum.Zones.NpcSystem.AI, Node()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, SelectActiveRobot(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, TransferData(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, WriteLogToDb(), if(), AdminCommandRouter(), ParseAdminCommand(), TryInvokeCommand()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), SendReimburseInfo()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetEffect

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ProductionComponent(), Perpetuum.Services.ProductionEngine, ItemResearchLevelFilter(), Init(), ProductionDecalibration()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, Perpetuum.Accounting.Characters, CharacterCreditService, GetCredit(), SetCredit()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetAllRaceExtensions(), ExtensionReader(), if(), GetCharacterDefaultExtensions(), GetEnablerExtensions()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, UseItem(), TrainingKillSwitch, if(), Perpetuum.Zones.Training

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.33
Nodes (6): Behavior.cs, AggressiveBehavior(), RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors, switch(), Create()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentUpdateBody, using()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, CorporationVoteDelete, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, IsInAssignment(), PrintDebug(), if(), foreach(), GetLootItems()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Perpetuum.Converters, _converter(), Convert(), DelegateConverter()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, HandleRequest(), ProductionRepair(), using(), Perpetuum.RequestHandlers.Production

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, Perpetuum.RequestHandlers.Standings, if(), HandleRequest(), StandingList()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Perpetuum.Units, GetTagger(), ITaggable, Tag()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, foreach(), AlarmSwitch(), RegisteredPlayer(), if(), OnPeriodOver()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, FindClosestWalkable(), CheckResult(), GetRandomPos(), Find(), Perpetuum.Zones.Finders.PositionFinders

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, SparkExtensionsReader, Perpetuum.Services.Sparks, GetAllBySparkID(), foreach()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, CorporationHangarLogClear, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindNextRoamingPosition(), FindSpawnPosition(), IRoamingPathFinder

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarListAll(), foreach(), HandleRequest()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, ArtifactScannerAmmo(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, if()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, GetRifts

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment, Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, foreach(), ContainerLogger(), AddLogEntry(), WriteLog(), if()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, PBSGetReimburseInfo, SendReimburseInfo()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp, HandleRequest(), using(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, ReprocessQuery(), Reprocessor(), if(), CollectReprocessSession(), RealMaxSlotsPerCharacter()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, Perpetuum.Services.TechTree, ITechTreeInfoService, GetNodes(), GetGroupInfos()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, GrowingNPCBasePresence(), WithinRangeOfNPCBase(), InitStateMachine()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, WriteHexInteger(), if(), GenxyWriter(), WriteChar(), for()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Gangs, GangInfo(), if()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, using(), Perpetuum.RequestHandlers, GiftOpen(), HandleRequest()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), BaseSelect

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, HandleRequest(), if(), ProductionHistory, Perpetuum.RequestHandlers.Production

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, MassMailSend, using(), Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, HandleRequest(), CharacterSettingsGet, Perpetuum.RequestHandlers.Characters, if()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach(), CharacterNickHistory

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, Perpetuum.Zones.Terrains, ITerrain, GetLayerByType(), GetMaterialLayer()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, ToItem(), ItemInfo(), MaterialInfo, Perpetuum.Zones.Terrains.Materials

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Update(), ToRetreatCombatDroneAI(), ToEscortCombatDroneAI()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, ConnectionSettings, BuildConnectionString(), if(), Perpetuum.AdminTool.Settings

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, ToRetreatCombatDroneAI(), Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), ToEscortCombatDroneAI()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadAllSetsAsync(), Perpetuum.AdminTool.EquipmentSets, LoadMembersAsync(), LoadThresholdsAsync(), LoadAggregateFieldsAsync()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, UpdateBlob(), Perpetuum.Zones.Blobs, ApplyBlobPenalty(), IBlobHandler

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, AffectOutpostStability(), if(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Clear(), Add(), Perpetuum.Zones.Beams, IBeamService

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Perpetuum, Ground(), GetRandomPosition(), GetCenter(), Point()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, if(), foreach(), ProcessManager(), StopProcess(), catch()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, DefinitionConfig(), if(), Perpetuum.EntityFramework, ToDictionary()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneConfigDictionary(), GetZoneInfo(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, Perpetuum.RequestHandlers.Intrusion, using(), IntrusionSAPSubmitItem, HandleRequest()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, return(), if(), Perpetuum.Services.RiftSystem.StrongholdRifts, Update(), foreach()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionCategoryList(), LoadExtensionCategories()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, if(), Install(), lock(), Perpetuum.Tests.Infrastructure

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, ISeasonService, OnCharacterLogin(), Perpetuum.Services.Seasons, RecordActivity()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, RequestInfiniteBox, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, if(), PollGet, Perpetuum.RequestHandlers, HandleRequest()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, INotifyLayerUpdated, LayerUpdated(), Perpetuum.Zones.Terrains, LayerAreaUpdated()

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.33
Nodes (6): Zone.cs, if(), foreach(), UpdateUnits(), MeasureUpdate(), UpdateSessions()

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, if(), Start(), AddInvite(), GangInviteService(), Update()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, return(), if(), InitMedicine(), WallHealerDeployer(), DecreaseMedicineAmount()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, Perpetuum.Zones.Beams, if(), GetBeamDelay(), GetBeamByDefinition()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, Perpetuum.RequestHandlers, UpdateNews, HandleRequest(), using()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, if(), UseItemVisitor(), Perpetuum.RequestHandlers.Zone, Visit()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, GetValue(), GetAltitude(), Perpetuum.Zones.Terrains, return(), IAltitudeLayer

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, HandleRequest(), StackSelection, using(), Perpetuum.RequestHandlers

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, GetTargetsByPosition(), if(), FieldEccmEffectGenerator(), ApplyFieldEffect(), AddProperty()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, GoodiePackRedeem(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, if(), switch(), GenxyException(), CanUse(), PerpetuumException()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, DefaultSystemContainer, Create(), return(), Perpetuum.Containers.SystemContainers

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, HandleRequest(), ProductionInProgressHandler(), if(), Perpetuum.RequestHandlers.Production

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, ChangeState(), Update(), FiniteStateMachine, Perpetuum.StateMachines

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, CreateInfoDictionaryForProximityProbe(), GetVisibleUnits(), UpdateVisibility(), GetThis(), if()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Init(), RandomFlockReader, Perpetuum.Zones.NpcSystem.Presences, GetByPresence()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, foreach(), FindContainer(), FindContainerOrThrow(), ZoneExtensions, Perpetuum.Zones

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, foreach(), HandleRequest(), while(), Perpetuum.RequestHandlers, using()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, Perpetuum.RequestHandlers, if(), BaseGetInfo(), HandleRequest()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, PBSObjectSaver(), Perpetuum.Zones.PBS, Update(), if()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, MatchesFilter(), foreach(), AddSetMemberViewModel(), OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, if(), return(), HasAccess(), CheckAllowedTypesForAddAndThrowIfFailed(), foreach()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, Update(), Perpetuum.Groups.Corporations, VolunteerCEOProcessor(), foreach()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetBaseDeconstruct

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketInsertStats

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, if(), ChannelLeave(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetDelegates, if()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarFolderSectionDelete()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, IRelayStateService, Perpetuum.Services.Relay, ConfigOnlyAllowAdmins(), SendStateToClient()

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, if(), ItemPropertyModifier(), Create(), Modify(), switch()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, FlockSummary, FlockLoad, LoadByPresenceAsync(), Perpetuum.AdminTool.Npc, LoadAllAsync()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, Perpetuum.Builders, builder(), Build(), AnonymousBuilder()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, SparkTeleportRepository(), CreateFromRecord(), NotImplementedException(), if(), PerpetuumException()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, using(), RedeemableItemList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, if(), HandleRequest(), CorporationCeoTakeOverStatus(), Perpetuum.RequestHandlers.Corporations

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, Perpetuum.RequestHandlers.Corporations, CorporationVoteStart, HandleRequest(), using()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, ToActiveAI(), TurretAI(), Enter(), Update(), Perpetuum.Zones.NpcSystem.AI

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Perpetuum.Services.Relay, if(), ServerInfoService(), Update()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, if(), GlobalTimer(), Perpetuum.Timers, IsPassed()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, GateDeployer(), CheckBlockingAndThrow(), Perpetuum.Zones.Gates, Deploy()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, Perpetuum.Log.Loggers, DelegateLogger(), Log(), _logger()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, HandleRequest(), foreach(), CharacterList(), Perpetuum.RequestHandlers.Characters

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, ProductionRefine(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, RefreshAsync(), Perpetuum.AdminTool.ViewModels, Translate(), AutoMarketStatisticsViewModel(), CanRefresh()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_RandomMissionTarget(), Visit_MissionTargetProduction(), Visit_MissionStructureTarget(), Visit_MissionTargetRunsOnZone(), Visit_MissionTarget()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, CorporationDocumentTransfer, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToDetailedDictionary(), ToSimpleDictionary(), MassMail, Perpetuum.Services.Mail

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLootGenerator(), if(), RelicLoot(), GetLootItemBuilder(), RelicLootItems()

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, TechTreeGetLogs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, if()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Perpetuum.Services.ExtensionService, ICharacterExtensions, Remove(), Get()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), JumpAnywhere(), using()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update(), ToGatheringIndustrialDroneAI(), Enter()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, GetInfos(), Generate(), Perpetuum.Services.Looting, NullLootGenerator

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Delete(), if(), Perpetuum.Robots.Fitting, Insert(), Update()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, ZoneUploadScanResult(), using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, CharacterTransferCredit, Perpetuum.RequestHandlers.Characters, HandleRequest(), if()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GetOptionsByRequest(), GenerateConfigMissionOptions(), GenerateRandomMissionOptions(), GetFinishedAndLastMissions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, HandleRequest(), PBSFeedableInfo, if(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.33
Nodes (6): SessionID.cs, ToString(), GetHashCode(), if(), int(), Perpetuum.Services.Sessions

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, Perpetuum.Common.Loggers.Transaction, Builder(), TransactionLogEvent, TransactionLogEventBuilder()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, LoadAllAsync(), RobotTemplateRelationRepository(), while(), Perpetuum.AdminTool.Templates

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinModerate()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, while(), AutoMarketRepository(), new(), using(), if()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, LoadAggregateInfos(), HandleRequest(), GetAggregateFields(), Perpetuum.RequestHandlers

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarFolderSectionCreate(), using()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, if(), Perpetuum.RequestHandlers, EnableSelfTeleport(), HandleRequest()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition, Perpetuum.RequestHandlers.Zone, foreach(), HandleRequest()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, Perpetuum.RequestHandlers.Zone, IsGroundTypeFilled(), HandleRequest(), ZoneFillGroundTypeRandom, PickRandom()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, using(), HandleRequest(), PBSSetConnectionWeight, Perpetuum.RequestHandlers.Zone.PBS

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, MarketCleanUp(), HandleRequest(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, ToDictionary(), randomQuantity(), ToString(), GetHashCode(), Perpetuum.Items

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Perpetuum.Items, Open(), LootInfo(), Gift()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ToDictionary(), ForceConfirmEmail(), Perpetuum.Accounting, Account

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader, Perpetuum.Zones.Artifacts.Repositories, Artifact(), GetArtifacts()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, Perpetuum.Services.ItemShop, CreateTargetItem(), CheckGlobalLimit(), ToDictionary(), RemoveFromContainer()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, using(), CorporationTransfer, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, MissionGetOptions(), Perpetuum.RequestHandlers.Missions, HandleRequest(), if()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, MassMailOpen, using(), Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, RedeemableItemActivate(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp(), using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, for(), if(), using(), ProcessCircleHardEdge(), UpdateControlInfoWithinRange()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, TryGetValidPosition(), Perpetuum.Services.EventServices.EventProcessors, return(), HandleMessage(), ValidateMessage()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, PBSEnergyWell(), return(), SaveToDb(), if(), foreach()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, catch(), if(), RecalculatePricesAndRenewOrders(), using(), Init()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, Perpetuum.Groups.Corporations, HandleCorporationCommand(), Factory(), GetOrAddCorporation(), switch()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, GetPlayer(), IZoneManager, ZoneManager, TryGetPlayer(), Perpetuum.Zones

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, foreach(), RebuildSlots(), PopulatePicks(), LoadFromGenxy(), if()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, if(), CorporationDocumentDelete, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, ToDictionary(), Activate(), GetTeleportDescriptions(), AcceptVisitor(), Perpetuum.Zones.Teleporting

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, MailDeleteFolder, Perpetuum.RequestHandlers.Mails, using(), HandleRequest()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, GetPlayerKiller(), GetMessage(), NpcMessage()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Packet(), Perpetuum.Players, ErrorPacketBuilder(), Build()

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, Perpetuum.RequestHandlers, GetNews, if(), HandleRequest()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, using(), GangCreate(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, ZoneDrawBeam, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, GetWreckBeamType(), WreckBeamBuilder(), Perpetuum.Units, Build()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, foreach(), CanRefresh(), ApplyFilter(), OnOrderTypeFilterChanged(), if()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSFeedItemsHander

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, Perpetuum.Deployers, if(), CanDeploy(), AreaBombDeployer()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, CanDeploy(), PerpetuumException(), if(), Perpetuum.Deployers, CreateDeployableItem()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, Create(), Perpetuum.Services.Channels.ChatCommands, AdminCommandData, CommandArgs()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, if(), AddWeight(), GetHashCode(), WriteLog(), PBSConnection()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, FlockConfigurationBuilder(), WithDefinition(), SetID(), With(), Build()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, PresenceManager(), if(), foreach(), AddPresence(), CreatePresence()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, CustomRiftConfigReader(), Destination(), CustomRiftConfig(), if(), GetById()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, ZoneClearWalls, Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, Perpetuum.RequestHandlers.Characters, CharacterIsOnline(), if(), HandleRequest()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckContainerType(), CheckCombatState(), CheckFieldTerminalRange(), CheckPvpState(), Perpetuum.RequestHandlers.Zone.Containers

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailDelete, using()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, EffectPacketBuilder(), Perpetuum.Zones.Effects, Build(), if()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationDeleteApplication

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, Query(), foreach(), while(), Perpetuum.Collections.Spatial, for()

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDecorLock

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Perpetuum.Zones.Movements, Update(), NullMovement, Start()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, if(), HandleRequest(), CharacterSetAvatar, Perpetuum.RequestHandlers.Characters

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, Update(), Perpetuum.Services, DoRefresh(), ArtifactRefresher

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, CharacterTransactionLogger, if(), BuildCommand()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionMySitesLog, if(), HandleRequest()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, Perpetuum.RequestHandlers.Production, ProductionReprocess(), using(), HandleRequest()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionSiteInfo, if()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, PBSSetReinforceOffset, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, Activate(), Perpetuum.Items, CalibrationProgramCapsule(), CalibrationCapsuleRecord()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, Perpetuum.Services.Mail, toDictionary(), if(), TrackedMail

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, Perpetuum.Zones.Training.Reward, TrainingReward(), TrainingRewardRepository(), GetAllRewards()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.33
Nodes (6): Observer.cs, OnError(), Subscribe(), Dispose(), Observer, Perpetuum.Reactive

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, MissionSpotUpdate, using(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, GetMarketState(), Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketStateRequestHandler()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, HandleRequest(), Perpetuum.Host.Requests, IRequestHandler, RequestHandlerProfiler()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, using(), ChannelCreate(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, return(), GetContainersWithItems(), GetOrThrow(), Perpetuum.Containers, Container

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), SetRobotTint

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, AddReader(), CompositeArtifactReader(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationHangarSetName, HandleRequest()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, DeleteArtifact(), Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), IArtifactRepository

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, DirectionalScannerAmmo, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, if()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, OnSave(), Perpetuum.Zones.PBS.ProductionNodes, Init(), AddToDictionary(), OnConnectionCreated()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, Initialize(), RemoteControlledUnit, Perpetuum.Zones.RemoteControl, AddProperty()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, IUpdateableLayer, Perpetuum.Zones.Terrains, CopyAreaToByteArray(), CopyFromStreamToArea()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, WarmUpenergyState(), ActiveEnergyState(), PBSFacilityUpgradeNode(), EnergyStateFactory(), if()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, OneTileScannerAmmo, if()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, Info_is_recorded(), Perpetuum.Tests.Unit, RecordingLoggerTests(), Exception_is_recorded_as_an_exception_event()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, HandleRequest(), ZoneCopyGroundType(), Perpetuum.RequestHandlers, for()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, HandleRequest(), using(), MailOpen, Perpetuum.RequestHandlers.Mails

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, HandleRequest(), ProductionLineCalibrate(), using(), Perpetuum.RequestHandlers.Production

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, EjectCargo(), Kill(), IndustrialTurret(), if(), IsHostile()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), SendRobotTemplateList(), RobotTemplateList()

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, CorporationForceInfo, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, ICharacterCreditService, Perpetuum.Accounting.Characters, SetCredit(), GetCredit()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, GetExtensionHistory(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionHistory()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.33
Nodes (6): StackTo.cs, Perpetuum.RequestHandlers, foreach(), catch(), HandleRequest(), StackTo

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, ProcessDamage(), if(), OnRequipUnit(), lock(), DamageProcessor()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceDelete(), if()

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, if(), Perpetuum.Zones.Scanning.Ammos, AcceptVisitor(), TileScannerAmmo()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, LazyLookup(), Contains(), GetEnumerator(), Perpetuum.Collections

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, PseudoThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, Update(), RefreshThreat()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, ProductionCancel(), Perpetuum.RequestHandlers.Production, using(), HandleRequest()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarLogSet, HandleRequest(), using()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), SendAllPresetsToCharacter(), FittingPresetList

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnCreateBuybackOrdersChanged(), OnAmountChanged(), Perpetuum.AdminTool.AutoMarket, OnCreateSellOrdersChanged()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, Perpetuum.Zones.Finders.PositionFinders, RandomWalkableOnCircle(), GetRandomPos(), CheckResult()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, HandleRequest(), ZoneDrawDecorEnvironment, Perpetuum.RequestHandlers.Zone, using()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, ApplyMiningAmountModifier(), AddProperty(), Perpetuum.Modules, TryGetMiningAmmoModifier(), CalculateValue()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, LoadAllAsync(), Perpetuum.AdminTool.Loot, while(), NpcLootRepository()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, ToDictionary(), StabilityBonusThreshold(), Perpetuum.Zones.Intrusion, ToString()

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, ToHunterPatrolAI(), ToHunterRetreatAI(), Enter(), Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, Perpetuum.Units.DockingBases, Visit(), SelectSpawnPosition(), UndockSpawnPositionSelector

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionSpawnCPRG

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, if(), catch(), foreach(), OnPropertyChanged(), TryAdd()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, CachedTechTreeInfoService(), GetNodes(), GetGroupInfos(), Perpetuum.Services.TechTree

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, Perpetuum.Zones.Artifacts, ToDictionary(), Artifact(), ToString()

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, GetWebResponse(), SoapClient(), InvokeAsync(), if(), using()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationMyStandings()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, Dock, using()

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, if(), MissileWeaponModule(), ExplosionRadiusProperty(), AddProperty()

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, IArtifactGenerator, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, ToInsertString(), return(), Perpetuum, Remove()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, Perpetuum.Modules, AddProperty(), AcceptVisitor(), OnAction()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, Perpetuum.Services.Sparks, ISparkExtensionsReader, GetAllBySparkID()

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, StandingLogEntry, Perpetuum.Services.Standing, ToDictionary()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, Perpetuum.Services.Weather, CreateUpdatePacket(), Update(), getWeatherState()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, Perpetuum.Zones.NpcSystem, if(), GetEpForNpc()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, DeleteById(), IFittingPresetRepository, Perpetuum.Robots.Fitting

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionLearntList

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, GetUnitInfo(), CombatLogHelper(), Perpetuum.Zones.CombatLogs

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, Perpetuum.Zones.Training.Reward, ITrainingRewardRepository, GetAllRewards()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, DetectionStrengthProperty(), Perpetuum.Units.UnitProperties, CalculateValue()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, Perpetuum.RequestHandlers.Production, ProductionForceEnd(), HandleRequest()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, EffectInfo(), Perpetuum.Zones.Effects, ToDictionary()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, TradeCancel(), Perpetuum.RequestHandlers.Trades, HandleRequest()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, GetEnums, HandleRequest(), Perpetuum.RequestHandlers

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), NullArtifactGenerator

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, if(), TagHelper, Perpetuum.Units

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, Perpetuum.RequestHandlers, HandleRequest(), GetMyHighScores()

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSetPlantSpeed

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentList, HandleRequest()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Remove(), QuadTreeItem(), Perpetuum.Collections.Spatial

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest(), PerpetuumException()

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, foreach(), SendPackets(), Perpetuum.Zones

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, SetupEffect(), EffectModule(), if(), OnApplyingEffect()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, AddIndustrialValue(), return(), CompareTo(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, IndustrialValue(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, ToString()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, SetupEffect(), if(), AcceptVisitor(), Perpetuum.Modules.EffectModules

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, ServerShutDown(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, Perpetuum.RequestHandlers, HandleRequest(), ServerShutDownCancel()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, SignInRequestHandler(), Perpetuum.RequestHandlers, LoadAccount(), HandleRequest()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, RelayOpen(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerMessage

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesDelete(), HandleRequest()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteList

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, HandleRequest(), DecorCategoryList, Perpetuum.RequestHandlers

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, ParentOf(), CategoryFlagsNode, ContainsOrEquals(), Perpetuum.AdminTool.Entities

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, Perpetuum, GetCallStack(), if()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, CreateRobotFittingPresetFromRecord(), Get(), GetAll(), DeleteById()

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, HandleRequest(), ProductionInsuranceQuery(), Perpetuum.RequestHandlers.Production

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, GetSpecificPortMappingEntryRequestMessage()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Perpetuum.Items, Activate(), EPBoost

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Perpetuum.Items.Extensions, Combine(), PropertyModifierCollection()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, using(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.TechTree

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, SendStateToClient(), if(), Perpetuum.Services.Relay, ConfigOnlyAllowAdmins()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, return(), Perpetuum, for()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, Perpetuum.RequestHandlers, GetCommands, HandleRequest()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, ComputeDeleteChanges(), ComputeChanges(), Perpetuum.AdminTool.Editing, StringEqualsNullSafe()

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty(), CalculateValue(), Perpetuum.Zones.Locking.UnitProperties

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, Perpetuum, LoggerCache(), ILoggerCache

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, HandleRequest(), ZoneListPresences, Perpetuum.RequestHandlers.Zone

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.40
Nodes (5): Turret.cs, if(), IsHostile(), Turret(), LockHostile()

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, ZoneGetQueueInfo, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, OnBuild(), Create(), OnValidate(), Perpetuum.Items.Templates

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, Perpetuum.RequestHandlers.Markets, MarketTaxLogList, HandleRequest()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, foreach(), OnBuild(), Perpetuum.Items.Templates, if()

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, CheckAccess(), Visit(), ContainerAccessChecker(), if()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, Perpetuum.Units.UnitProperties, OnAfterPropertyChanging(), ArmorMaxProperty()

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Paint(), Perpetuum.Items, Activate()

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSettingsSet

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, Perpetuum.RequestHandlers, PBSGetLog, HandleRequest()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, IntrusionSetPauseTime, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Create(), Build(), foreach(), Perpetuum.Zones.Scanning.Results

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionStabilityLog()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, ProductionComponentsList(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, Perpetuum.Services.Daytime, OnNext(), GameTimeObserver()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, IGameTimeService, GetCurrentDayTime(), Perpetuum.Services.Daytime

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, HandleRequest(), ProductionGetInsurance, Perpetuum.RequestHandlers.Production

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, HandleRequest(), ProductionCPRGInfo(), Perpetuum.RequestHandlers.Production

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, Execute(), ILayerAction

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, AddProperty(), Perpetuum.Zones.Scanning.Ammos, GeoScannerAmmo(), CalculateValue()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLineQuery(), HandleRequest()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, Perpetuum.RequestHandlers.Production, ProductionReprocessQuery(), HandleRequest()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, EventMessageSimple(), Perpetuum.Services.EventServices.EventMessages, GetMessage()

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, Perpetuum.Services.HighScores, HighScore(), ToDictionary()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, if(), HighScore(), CreateHighScoreFromRecord(), SendHighScoreToPlayer()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, foreach(), if(), InformAffectedCharacters(), GiveExtensionPointsToAccounts()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, Perpetuum.Services.Relay, ILoginQueueService, EnqueueAccount()

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, Build(), Perpetuum.Zones.Locking.Locks, TerrainLockParametersPacketBuilder()

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, HarvestLogHandler(), foreach(), WriteHarvestLogToSql(), if()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, GetResearchLevels()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, HandleRequest(), ProductionServerInfo(), Perpetuum.RequestHandlers.Production

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, ProductionInsuranceList, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, EPBonusEvent(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinDelete()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentListContent

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, ZoneGetBuildings, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), CheckTradersAndThrowIfFailed()

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, NoxEffect, Perpetuum.Zones.Effects, GetTargets()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentList

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, GetNext(), ISelector, Perpetuum.Selectors

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, GetName(), ToMaterialType(), Perpetuum.Zones.Terrains.Materials

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnCompleted(), OnDispose(), OnNext(), Create()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, OnCommited(), catch(), if(), Perpetuum.Data

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, CreateAndConfigureRcu(), SetupEffect(), Perpetuum.Modules, if()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, CharacterProfile, Perpetuum.Accounting.Characters, ToDictionary()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, WriteLog(), ToInactiveAI(), AttackHostile(), Exit()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, GetExternalIPAddressRequestMessage, ToXml()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.PBS, PBSDeployer()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, ToXml(), GetGenericPortMappingEntry(), Open.Nat.Upnp.Messages.Requests

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, for(), MineralDistance(), MineralExtractor(), if()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorMiningAmountProperty()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneRemoveObject()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, IConverter, Convert(), Perpetuum.Converters

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), foreach()

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, HandleRequest(), CharacterTransactionHistory, Perpetuum.RequestHandlers.Characters

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, Perpetuum.RequestHandlers.Characters, GetJoinChannelData(), foreach(), HandleRequest()

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, OnIsLoadingChanged(), catch(), if(), foreach()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, Perpetuum.Services.Sparks, ToDictionary(), SparkExtension

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Perpetuum.Services.ExtensionService, Update(), CleanUpPayingCustomersService

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, if(), DoSummon(), SetStartCore(), PBSEgg()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, SaveMineralNode(), Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, ProductionRepairQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, GetModifiers(), Perpetuum.Modules, if(), Init()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ToDictionary(), Perpetuum.Services.ProductionEngine, ProductionItemInfo()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, if(), UpnpNatDeviceInfo(), Open.Nat.Upnp

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, CalculateValue(), RemoteCommandTranslatorHarvestingAmountProperty(), Perpetuum.Modules.ModuleProperties

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, RelayClose(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetCharacter(), Perpetuum.Accounting.Characters, SetInvolvedCharacter()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, DataRecordStepper(), IDataRecordStepper, Perpetuum.Data

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, Perpetuum.Accounting, BuildCommand(), EpForActivityLogger

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, if(), FreeRoamingPathFinder(), catch(), Node()

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, HandleRequest(), ServerShutDownState(), Perpetuum.RequestHandlers

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, switch(), HandleRequest(), Perpetuum.RequestHandlers.Socials, SocialFriendRequest

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.40
Nodes (5): Mill.cs, EndMassProduction(), foreach(), return(), if()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, using(), Perpetuum.RequestHandlers.Sparks, foreach(), HandleRequest()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, CorporationListMyApplications, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, HandleRequest(), CharacterGetNote, Perpetuum.RequestHandlers.Characters

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterGetMyProfile

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, MailSend, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionCPRGForgeQuery()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionListAgents()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Perpetuum.Services.RiftSystem, Update(), IRiftManager

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, ServerInfoGet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.40
Nodes (5): IntRange.cs, Perpetuum, return(), GetHashCode(), if()

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, IPendingChange, Perpetuum.AdminTool.Editing, ToSql()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, CharacterSetMoodMessage, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.40
Nodes (5): Creature.cs, SelectOptimalLockIndustrialTargetFor(), UpdateVisibility(), if(), OnUnitTileChanged()

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, GetAllByAccount(), Perpetuum.Accounting.Characters, ICharacterProfileRepository

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, Perpetuum.RequestHandlers.Characters, CharacterForceDeselect(), HandleRequest()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, Perpetuum.RequestHandlers, AccountList(), HandleRequest()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, Perpetuum.RequestHandlers.Characters, CharacterForceDisconnect(), HandleRequest()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, DoNextRound(), Perpetuum.Services.ProductionEngine, NextRoundProduction()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, Perpetuum.EntityFramework, IDynamicProperty, Clear()

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ToDictionary(), ItemResearchLevel, Perpetuum.Services.ProductionEngine

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, SelectRandomFlockByPresence(), Perpetuum.Zones.NpcSystem.Presences, IRandomFlockSelector

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, while(), using(), NewItemRepository(), if()

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, LoadFromClone(), Perpetuum.AdminTool.NewRobot, RobotTemplateRelationData()

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, OnSelectedPickItemChanged(), Perpetuum.AdminTool.Packages, if()

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetCredit

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Find(), IFinder, Perpetuum

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, Perpetuum.IDGenerators, IntIDGenerator(), GetNextID()

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, EconomyRepository(), return(), using(), if()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), CharacterCorporationHistory

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, ToDictionary(), EpForActivityLogEvent(), Perpetuum.Accounting

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, IBuilder, Perpetuum.Builders, Build()

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, if(), return(), Perpetuum

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, NotifyClient(), if(), SetPauseInFacility(), foreach()

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, MissionReloadCache(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), ArgumentOutOfRangeException(), catch(), TimeoutException()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, ExtensionGetAll(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, Perpetuum.RequestHandlers.Extensions, ExtensionGetAvailablePoints(), HandleRequest()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Start(), Perpetuum.Zones.Movements, Update(), foreach()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, HandleRequest(), MissionData(), Perpetuum.RequestHandlers.Missions

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, MassMailList, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, HandleRequest(), ChannelRemoveBan(), Perpetuum.RequestHandlers.Channels

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, FlockConfiguration(), Perpetuum.Zones.NpcSystem.Flocks, ToString()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, CheckParentRobot(), CheckParentRobotAndThrowIfFailed(), if(), SendUpdateToOwner()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, RechargeCore(), Perpetuum.Units, ICoreRecharger

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, PerpetuumException(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, foreach(), if(), GetEnumerator(), NotOfTypeHolder()

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneSelfDestruct()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, Perpetuum.Services.Social, SendOnlineStateToFriends(), FilterWhoBlockedMe()

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, ISocialService, Perpetuum.Services.Social, GetCharacterSocial()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), switch(), foreach()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, AllianceDescription, Perpetuum.Groups.Alliances, ToDictionary()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, if(), IsMember(), Perpetuum.Groups.Gangs

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, Perpetuum.AdminTool.Export, IfNotExistsInsert(), DeclareIdVar()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSwitchDegrade

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, Perpetuum.RequestHandlers.Channels, ChannelMyList(), HandleRequest()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, SendVolunteerStatusToMembers(), GetExpiredVolunteers(), if(), VolunteerCEOService()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, Perpetuum.RequestHandlers.Zone, TeleportToZoneObject, HandleRequest()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, if(), SetStatus(), foreach(), catch()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentLog

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetCorporation(), SetContainer(), SetItem(), SetInvolvedCorporation()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, CalculateValue(), CalculateArmorByPercentage(), Perpetuum.Units.UnitProperties, OnPropertyChanging()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, IsEnoughCapacity(), if(), ToDictionary(), GetCapacityInfo()

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, ToXml(), CreatePortMappingRequestMessage()

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll(), IInterzonePresenceConfigurationReader

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, CountPlants(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, foreach()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, if(), LookUpContainerForMissionDeliverItems(), DeliverMissionByTargetList(), foreach()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, MissionEventInfo(), IsDefinitionMatching(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Perpetuum.Services.EventServices, Upsert(), IDiscordPinStateRepository

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor(), OreLayer()

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, CreateDeployableItem(), ProximityProbeDeployer(), Perpetuum.Zones.ProximityProbes

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Save(), Perpetuum.Zones.CombatLogs, ICombatLogSaver

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, HandleRequest(), ZoneDisplayMissionSpots(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, MarketGetMyItems(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneUpdateStructure

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawAllTargetsOnZone(), foreach(), if(), DrawEntriesOnBitmap()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, MarketItemList(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, Perpetuum.RequestHandlers.Markets, MarketGlobalAveragePrices(), HandleRequest()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SpecimenProcessingSAP(), SiegeItem(), if(), SendProgressToPlayer()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, ZoneDecorAdd(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, IArtifactScanner, Perpetuum.Zones.Artifacts.Scanners, Scan()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, SparkTeleport, ToDictionary(), Perpetuum.Services.Sparks.Teleports

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, CreateAndAddFlock(), DoSelectNpcsFromPool(), DoStrictDefinitionFlocks(), if()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, foreach(), if(), ItemSupply(), GetSuppliedItem()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, RefreshAsync(), Perpetuum.AdminTool.ViewModels, CanRefresh(), EconomyMoneySupplyViewModel()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, Perpetuum.RequestHandlers, SystemInfo, HandleRequest()

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, SparkTeleportList(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, GetSetIdsForDefinition(), Perpetuum.Robots.EquipmentSets, Init(), GetThresholds()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, LoadEnvironmentSql(), ConvertTilesToList(), EntityEnvironmentDescription(), Perpetuum.Zones.Environments

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.40
Nodes (5): Effect.cs, Effect(), foreach(), OnRemoved(), if()

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, Generate(), IMineralNodeGenerator

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, Create(), IMineralNodeGeneratorFactory

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, Perpetuum.RequestHandlers.Channels, ChannelSetPassword(), HandleRequest()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarClose(), HandleRequest()

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, HandleRequest(), MailList, Perpetuum.RequestHandlers.Mails

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, ZoneEntityChangeState, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, MineralScanResultList, Perpetuum.RequestHandlers, HandleRequest()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, foreach(), if(), WriteMiningLogToSql(), MiningLogHandler()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, Perpetuum.RequestHandlers.Zone, ZoneEnvironmentDescriptionList, HandleRequest()

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, IArgument, Check(), Perpetuum

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetZoneInfo

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, Perpetuum.RequestHandlers, SignIn(), LoadAccount()

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, IMessage, ToBytes()

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, foreach(), if(), GetZone(), ContainsZone()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.40
Nodes (5): MappingException.cs, if(), ArgumentNullException(), GetObjectData(), Open.Nat.Exceptions

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, SendWelcomeMail(), MailEventReport(), if(), SendMail()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, AccountTransactionLogEvent(), ToDictionary(), Perpetuum.Accounting

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, HandleRequest(), ProductionQueryLineNextRound(), Perpetuum.RequestHandlers.Production

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, HandleRequest(), ProductionFacilityOnOff(), Perpetuum.RequestHandlers.Production

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, Perpetuum.Reactive, AnonymousObservable(), _onSubscribe()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, Perpetuum.RequestHandlers, HandleRequest(), ItemCount()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, HandleRequest(), AllianceRoleHistory, Perpetuum.RequestHandlers

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, Perpetuum.AdminTool.Views, OnAddItemClick(), AutoMarketTradeListView()

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, Perpetuum.RequestHandlers.Markets, MarketGetState(), HandleRequest()

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, catch(), TryAdd(), OnPropertyChanged(), if()

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, Perpetuum.Tests.Infrastructure, PerpetuumStaticsFixture(), Dispose()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelSetTopic()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, StandingHistory(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, YellowPagesGet(), HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, CharacterCorrectNick(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, Perpetuum.RequestHandlers, HandleRequest(), TeleportList()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, ChannelListAll(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, ZoneSetPlantsMode, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, public(), Perpetuum.AdminTool.NewItem, CloneExtendedData

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, ProductionDataAccess(), foreach(), GetDecalibration(), if()

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, Perpetuum.Modules, OnAction(), SiegeHackModule()

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, CombineHashCodes(), Perpetuum, return()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, IEquipmentSetBonusCalculator, Compute()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, GetByPresence(), IRandomFlockReader

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, HandleRequest(), IntrusionGetPauseTime, Perpetuum.RequestHandlers.Intrusion

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Contains(), Get(), ISessionManager, Perpetuum.Services.Sessions

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, Perpetuum.AdminTool.Editing, ChangeApplier(), ExecuteAsync()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Perpetuum.Log.Loggers, BufferedLogger(), Dispose(), Log()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Collect(), if(), Perpetuum.Services.ProductionEngine, Factory()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, DistortionMultiplier(), ProductionDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, OnPropertyChanging(), Perpetuum.EntityFramework, Clear(), if()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), TriggerMissionStructure

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, IFlockConfigurationRepository, GetAllByPresence(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, catch(), return(), Perpetuum.AdminTool.Data

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, ZoneMoveUnit(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, using(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, GetCommandByText(), Perpetuum, Commands()

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, TechTreeGroupInfo, Perpetuum.Services.TechTree, ToDictionary()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, if(), AccountCreditHandler(), ProcessCreditPayments(), ProcessCreditQueue()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, AccountTransactionLogger, Perpetuum.Accounting, BuildCommand()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Perpetuum.Host, if(), Update(), Stop()

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, GetNextPresence(), for(), NpcReinforcements(), NotImplementedException()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, LongIDGenerator, Perpetuum.IDGenerators, GetNextID()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Position(), ToArea(), Contains(), Diagonal()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, Perpetuum.RequestHandlers.AdminTools, ChangeSessionPassword(), HandleRequest()

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, GetAccountsWithCharacters()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, CorporationInfo, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, HandleRequest(), CorporationDocumentRent, Perpetuum.RequestHandlers.Corporations

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, GetPlayerByCharacterId(), TryGetPlayer(), GetPrimaryLockedTileOrThrow(), if()

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCancelLeave()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, GetWithItems(), GetFromStructure(), if(), ContainerHelper()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, GetRandom(), Add(), Perpetuum.Collections, WeightedCollection

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionLog(), HandleRequest()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetPointParameters()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, GetIntrusionPublicLog, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Load(), EffectsModule, Perpetuum.Bootstrapper.Modules

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), AutoActivatedTypesModule

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionResearchQuery()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ChannelTypesModule

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldReactorStabilizerEffectGeneratorDeployer()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, if(), foreach(), GetResearchLevel(), GetCalibrationDefault()

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, Perpetuum.Zones.Effects.ZoneEffects, GetZoneEffects(), IZoneEffectRepository

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldStealthEffectGeneratorDeployer()

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, InsurancePrice, Perpetuum.Services.Insurance, ToDictionary()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, if(), OnAction(), GetProbability(), OnTargetScanned()

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, PinToString(), Perpetuum.Services.Looting, Roll()

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, CombatDrone(), IsCommandBotPrimaryLock(), if(), IsHostile()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, Perpetuum.Services.TechTree, AddAvailablePointsToDictionary(), GetAvailablePoints(), UpdatePoints()

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, HandleRequest(), GetHighScores(), Perpetuum.RequestHandlers

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionLineList()

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, ToDictionary(), Perpetuum.Zones.PunchBags, PunchBag

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitterUnit, OnUpdate()

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, Perpetuum.RequestHandlers.Sparks, SparkList(), HandleRequest()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, Perpetuum.RequestHandlers.Socials, HandleRequest(), CreateMessageToClient()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.40
Nodes (5): Hostile.cs, AddThreat(), return(), Perpetuum.Zones.NpcSystem.ThreatManaging, CompareTo()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, if(), Perpetuum.Zones.PBS, ConsumeAmmo(), OnAction()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, GetByLevel(), return(), BuildConstructionAmmoLoot(), if()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, Perpetuum.Services.ProductionEngine, ProductionRefreshInfo, ToString()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGetMutedCharacters

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, Perpetuum.Zones.NpcSystem.AI, SentryTurretCombatAI(), InitSelector()

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, CharactersOnline(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketRawMaterialsView(), InitializeComponent()

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, Perpetuum.RequestHandlers, HandleRequest(), FreshNewsCount

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Perpetuum.Timers, Reset(), Update(), if()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, DeleteMineralNode(), Execute()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, HandleRequest(), GoodiePackList(), Perpetuum.RequestHandlers

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Perpetuum.Bootstrapper.Modules, IntrusionsModule, Load()

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, Perpetuum.RequestHandlers, AccountEpForActivityHistory(), HandleRequest()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, LoadAllPackagesAsync(), LoadSeasonUsageAsync(), LoadPackageItemsAsync(), Perpetuum.AdminTool.Packages

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Load(), Perpetuum.Bootstrapper.Modules, RequestHandlersModule

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, Perpetuum.AdminTool.Templates, RobotTemplateEditorEntity, EntityAttributeFlags()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, HandleRequest(), ChannelBan(), Perpetuum.RequestHandlers.Channels

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, ServerInfoSet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, CorporationGetMyInfo, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, IArtifactLootGenerator, GenerateLoot()

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionPrototypeQuery()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, HandleRequest_old(), HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, ToDictionary(), Perpetuum.Zones.Environments, EntityEnvironmentDescription

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, LiquidLayer(), AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Perpetuum.Bootstrapper.Modules, MissionsModule, Load()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, Perpetuum.Items, CalculateValue(), InfoProperty()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionMergeResearchKitsMultiQuery()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, MtProductsModule

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketCreateGammaPlasmaOrders()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, ToDictionary(), Points(), Perpetuum.Services.TechTree

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, Perpetuum.RequestHandlers, HandleRequest(), AllianceGetDefaults()

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, using(), Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogList

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, HandleRequest(), CorporationHangarListOnBase, Perpetuum.RequestHandlers.Corporations

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterDeselect()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, CreateInstanceCore(), Perpetuum.AdminTool.Common, BindingProxy

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, UnitOptionalProperty(), PropertyOnPropertyChanged(), Perpetuum.Units

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, Perpetuum.RequestHandlers.Corporations, CorporationGetReputation(), HandleRequest()

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, Perpetuum.RequestHandlers.Channels, ChannelJoin(), HandleRequest()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, HandleRequest(), CorporationDocumentUnmonitor, Perpetuum.RequestHandlers.Corporations

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Perpetuum.Bootstrapper.Modules, PbsModule, Load()

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Build(), ProxyBuilder(), Perpetuum.Builders

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, SAPInfo(), Perpetuum.Zones.Intrusion, ToString()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, HandleRequest(), ZoneCleanObstacleBlocking, Perpetuum.RequestHandlers.Zone

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DisplaySpots(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawResultOnBitmap()

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitUnitLock(), BuildPacket(), VisitLock(), Perpetuum.Zones.Locking

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, RobotTemplateRelationData(), LoadChassisBonusesAsync(), if(), Perpetuum.AdminTool.NewRobot

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, HandleRequest(), ChannelKick(), Perpetuum.RequestHandlers.Channels

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelList()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, SpawnPortalMessage(), ToString(), Perpetuum.Services.EventServices.EventMessages

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, AddToDictionary(), ICorePumpHandler, TransferToConnections(), Perpetuum.Zones.PBS

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinEntry()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, Perpetuum.Zones.PBS, PBSEventArgs(), NodeAttackedEventArgs()

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, _onRollback(), _onCompleted(), AnonymousEnlistmentNotification(), Create()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, ICustomDictionary, Perpetuum, GetDictionary(), catch()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, Perpetuum.Data, if(), foreach()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, Perpetuum.Host.Requests, IRequest, IZoneRequest

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, StripPartRefKeys(), Perpetuum.AdminTool.NewRobot, Build(), RawSqlChange()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGlobalMute

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, ChannelGetBannedMembers(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, Perpetuum.Deployers, ItemDeployerHelper(), GetDeployerItemDefinition()

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, HandleRequest(), CorporationTransactionHistory, Perpetuum.RequestHandlers.Corporations

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, HandleRequest(), ZoneNpcFlockKill, Perpetuum.RequestHandlers.Zone

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockNew()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Update(), Perpetuum.Zones.NpcSystem.Flocks, IsPresenceInSpawningState(), GetSpawnPosition()

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, IPBSEventHandler, HandlePBSEvent(), Perpetuum.Zones.PBS

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, ProximityProbeList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, DeletePortMappingRequestMessage()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute(), if(), Perpetuum.Tests.Integration.Infrastructure

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, Perpetuum.Tests.Regression, Both_statements_run_and_in_order(), The_recalculation_runs_inside_a_transaction(), The_cache_reload_runs_outside_any_transaction()

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, Perpetuum.Items.Ammos, AmmoProperty(), CalculateValue()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, LockingTimeProperty(), CalculateValue(), Perpetuum.Zones.Locking.UnitProperties

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, CorporationDocumentConfig(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationCharacterInvite()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinStart()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinNewEntries()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, MarketSetState(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, Perpetuum.RequestHandlers, NewsCategory(), HandleRequest()

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Load(), Perpetuum.Bootstrapper.Modules, SeasonModule

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, OnProcessOutputPacketData(), for(), Perpetuum.Network, OnProcessReceivedRawData()

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, GetGangMembersByGangId(), Perpetuum.Zones, foreach(), GetAlliedTurretsByPlayers()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException(), using()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, MissionListRunning(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, ZoneSetQueueLength, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, Perpetuum.RequestHandlers.Production, ProductionFacilityInfo(), HandleRequest()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, MtProductPriceList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, if(), ZoneEnvironmentHandler(), CollectEnvironmentFromPosition(), for()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionFacilityDescription()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, ModuloBasedSelector(), Perpetuum.Selectors, GetNext()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, HarvestPlant(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, IPlantHarvester

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, MissionGetSupply, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, CorporationNameHistory, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Terrain, Perpetuum.Zones.Terrains, GetLayerByType(), GetMaterialLayer()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationRoleHistory()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, Perpetuum.Groups.Corporations, CorporationAlias(), ToDictionary()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, TotalOut(), foreach(), OnIsLoadingChanged(), OnPropertyChanged()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningAmmoModifier(), MiningAmmo(), MiningCycleTimeModifierProperty(), if()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, Perpetuum.Items, GetPropertyModifiers(), DefaultItemPropertyModifiers()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, ProductionRefineQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, Perpetuum.RequestHandlers.Markets, MarketListFacilities(), HandleRequest()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, Perpetuum.Services.Sparks, foreach(), CreateSparkFromRecord(), Get()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Perpetuum.Host.Requests, ZoneRequest(), Request

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCreateIsland

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCreateGarder

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, DrawRamp(), for(), foreach(), if()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, AlarmStart

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, return(), SetWithAbsoluteExpiration(), Set(), if()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, HandleRequest(), Perpetuum.RequestHandlers, SetMaxUserCount()

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, HandleRequest(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, using()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Perpetuum.Network, Post(), using()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, IZoneUnitReader, GetAll(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, ZonePBSTest, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.40
Nodes (5): Behavior.cs, NeutralBehavior(), Behavior(), RemoteControlledDroneBehavior(), PassiveBehavior()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.40
Nodes (5): IState.cs, AnonymousState(), Update(), Exit(), Enter()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Factory(), Stop(), Update(), Perpetuum.Zones.Terrains

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinDetails(), HandleRequest()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, AddChassisBonusAsync(), AddRobotTemplateMergeAsync(), if(), foreach()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, HandleRequest(), CorporationAcceptApplication, Perpetuum.RequestHandlers.Corporations

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, switch(), Format(), DefaultLogEventFormatter, Perpetuum.Log.Formatters

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, if(), Perpetuum, return()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, Perpetuum, if(), while()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, ToDictionary(), SafeSpawnPoint, Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CreateNewCharacter(), _characterFactory()

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, HandleRequest(), ChannelTalk(), Perpetuum.RequestHandlers.Channels

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, CharacterClearHomeBase, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelSetMemberRole()

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, HandleRequest(), CharacterListNpcDeath, Perpetuum.RequestHandlers.Characters

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, Perpetuum, foreach(), if()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, HandleRequest(), MailNewCount, Perpetuum.RequestHandlers.Mails

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, foreach(), lock(), CleanExpiredThreats(), PseudoThreatManager()

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, SetupEffect(), if(), CreateAndConfigureRcu(), Perpetuum.Modules

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, ZoneDebugLOS, HandleRequest(), Perpetuum.RequestHandlers

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, AllianceGetMyInfo, Perpetuum.RequestHandlers, HandleRequest()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, WriteRobotPrices(), Perpetuum.Services.MarketEngine, IMarketRobotPriceWriter

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, IEntityVisitor, Visit(), Perpetuum.EntityFramework

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationListApplications

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, GetAllByCorporation(), ToDictionary(), ConvertTo(), CorporationApplication()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnBuild(), if(), ItemTemplate(), OnValidate()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, catch(), TestOne(), Perpetuum.Services.MissionEngine, for()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, ReloadStandingForCharacter(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, HandleRequest(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, HandleRequest(), MarketGetAveragePrices, Perpetuum.RequestHandlers.Markets

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, GetNode(), ResponseMessageBase(), Open.Nat.Upnp

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, ISmartCreatureGroup, Perpetuum.Zones.NpcSystem.Flocks, AddDebugInfoToDictionary()

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, if(), GetExternalIPAddressResponseMessage(), Open.Nat.Upnp.Messages.Responses

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, HandleRequest(), TransportAssignmentContainerInfo, Perpetuum.RequestHandlers.TransportAssignments

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, switch(), if(), OnAction(), OnRepair()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, if(), Perpetuum.AdminTool.Entities, BuildRoots(), while()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, Perpetuum.Services.ProductionEngine, GetDecalibration(), IProductionDataAccess

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, Perpetuum.RequestHandlers.TechTree, SendInfoToCorporation(), HandleRequest()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentRunning

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, Perpetuum.RequestHandlers.TechTree, TechTreeInfo(), HandleRequest()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, Perpetuum.Services.ExtensionService, GetNominalExtensionPoints(), ExtensionPoints

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, OnRemoved(), SelfDestructCountdownEffect, Perpetuum.Zones.Effects

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GetNonPersistentArtifactIds(), GenerateArtifacts(), foreach()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterRemoveFromCache

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.40
Nodes (5): Chat.cs, Perpetuum.RequestHandlers, if(), catch(), HandleRequest()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, CharacterSetBlockTrades, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, CharacterSetHomeBase, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationLogHistory, HandleRequest()

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, RawSqlChange(), ToSql(), Perpetuum.AdminTool.Editing

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, ProductionSetInsurance, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, CorporationBulletinList(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, HandleRequest(), CorporationApply(), Perpetuum.RequestHandlers.Corporations

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, InitSelector(), Update(), SetPrimaryDwellTime(), Perpetuum.Zones.NpcSystem.AI

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, foreach(), GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Perpetuum.Robots, Robot, GetOrThrow(), Build()

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, Perpetuum.Units, GetLineOfSight(), IUnitVisibility

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AccountGetTransactionHistory()

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Perpetuum.RequestHandlers, Quit, HandleRequest()

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, CorporationHangarRentPrice, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, SocialGetMyList

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, if(), for(), OnUpdating(), Perpetuum.Zones.Terrains

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, FeedWithItems(), PBSMiningTower, Perpetuum.Zones.PBS.EffectNodes

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, Node(), return(), NormalRoamingPathFinder(), if()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, CorporationInfoFlushCache, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Add(), LazyDictionary(), Remove(), GetEnumerator()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, ToString(), Perpetuum.Collections.Spatial, Cell()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, ItemTradeInfoBuilder, Perpetuum.Services.Trading, ToDictionary(), GetTradeInfo()

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, using(), Extension()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), Update()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Perpetuum.Log.Loggers, Log(), NullLogger

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, GetAll(), if(), VolunteerCEORepository(), PerpetuumException()

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, DeselectCharacter(), Perpetuum.Services.Sessions, HasFreeSlot()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, ConsoleLogger(), Log(), Perpetuum.Log.Loggers

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, Perpetuum.RequestHandlers, GetEffects(), HandleRequest()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, GetStandingForDefaultAlliances()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, HandleRequest(), GetDistances

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Perpetuum.Zones.Beams, BeamPacketBuilder(), Build()

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, ReturnToHomePosition(), WriteLog(), if(), AttackCombatDroneAI()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, StartRetreatPath(), if(), foreach(), FleeAI()

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, IConvertible, ConvertTo()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, using()

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, IIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorArmorMaxProperty()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, GenerateHeat(), foreach(), OnGathererMaterial(), using()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, CreateSapAttackersSpawn(), Perpetuum.Zones.NpcSystem.SapAttackers, ISapAttackersRepository

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, Perpetuum.Groups.Corporations, ToDictionary(), CorporationMember

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), UseItem

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, Perpetuum.Threading, _dispose(), AnonymousDisposable()

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, Perpetuum.Units, Build(), UnitUpdatePacketBuilder()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Log(), ILogger, Perpetuum.Log

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSpawnComponents()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Perpetuum.Log, Format(), ILogEventFormatter

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, Perpetuum.Services.MarketEngine, MarketTaxChangeLogEvent(), ToDictionary()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, HandleRequest(), ZoneServerMessage, Perpetuum.RequestHandlers.Zone

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailNewCount

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, Perpetuum.Items.Templates, DeleteByID(), IRobotTemplateRepository

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneGetPlantsMode

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, IUsableItem, UseItem(), Perpetuum.Zones

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.40
Nodes (5): Trade.cs, TransferCredit(), foreach(), Trade(), if()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, ExtensionPrerequireList(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentMonitor

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, IEventMessage, Perpetuum.Services.EventServices.EventMessages

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, SendDayTimeNotification(), RefreshCurrentDayTime(), GameTimeService()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, NpcReinforcementsMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, Perpetuum.Services.EventServices.EventMessages, GameTimeMessage()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, OreNpcSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, CreateExtensionPointsIncreasedMessage(), Perpetuum.Services.ExtensionService

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, if(), ZoneMissionInProgress(), switch()

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, RandomWalkableAroundPositionFinder(), if(), for()

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, ArtifactSpawnRate(), if(), PersistentArtifactGenerator()

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, CheckForBrokenLinks(), if(), RandomMission()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, AbortMissionByRequest()

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, IndustrialTarget(), OnIndustrialValueUpdated(), if()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, Perpetuum, GlobalConfiguration

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, Perpetuum.Zones, ZoneEnterInfo()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, Perpetuum.Zones.Artifacts.Scanners, if(), CreateArtifactScanner()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationSetInfo

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfiguration

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, OnPropertyChanged(), catch(), if()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, if(), OnUpdated(), GetOrAdd()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, WriteLog(), HomingAI(), if()

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, HunterApproachAI(), if(), RepathToTarget()

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, LoadFromDb(), if(), CharacterSocial()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, Perpetuum.Zones.Locking, VisitUnitLock(), VisitTerrainLock()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, if(), foreach(), PassableMapBuilder()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, Perpetuum.Units, NullCoreRecharger, CoreRecharger

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Perpetuum.EntityFramework, RandomIDGenerator, Fix()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, Perpetuum.Items.Templates, IRobotTemplateRelation

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetHomePosition(), GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, NPCCheckCondition, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, OnPropertyChanged(), if(), QueueSave()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, if(), catch(), ReloadAsync()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, Perpetuum.EntityFramework, IEntityServices, IEntityFactory

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, if(), foreach(), AppendPartStats()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, CustomDictionary(), foreach(), if()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, CorporationConfiguration, Perpetuum

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, DateTimeRange(), Equals(), if()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, Perpetuum.RequestHandlers, catch(), if()

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.50
Nodes (4): SessionID.cs, SessionID(), New(), Equals()

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketNicFlowRow

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketCoveredMaterialRow

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, EconomySinkData, Perpetuum.AdminTool.Economy

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, AutoMarketGatherRow, Perpetuum.AdminTool.AutoMarket

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, IBlobEmitter

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendNewPlayerTutorialMessage(), Perpetuum.Services.Channels, SendWelcomeMessageExitTutorial()

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, HandleRequest(), GetItemSummary, Perpetuum.RequestHandlers

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, Perpetuum.Tests.Infrastructure, PerpetuumStaticsCollection

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, AcceptVisitor(), Perpetuum.Modules, OnAction()

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, IMtProductRepository, Perpetuum.Accounting

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, ICharacterWallet, Perpetuum.Accounting.Characters

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, CharacterSelect(), PerpetuumException(), if()

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, GetMostHatedHostile()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, foreach(), if(), RobotComponentTemplate()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, Perpetuum.Services.Sparks, ISparkRepository

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, IntervalLayerSaver(), SaveLayer(), if()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, for(), if(), while()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, Perpetuum.Zones.Terrains.Materials, IMaterialLayer

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, Perpetuum.AdminTool.Economy, InsurancePriceRow

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, if(), for(), SetGroundTypeWithCircle()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, NewItemLookups, Perpetuum.AdminTool.NewItem

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, Perpetuum.AdminTool.Seasons, MaterialPickItem()

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceConfiguration

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), using()

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, OnCompleted(), EnlistVolatile(), action()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, Perpetuum.AdminTool.ViewModels, ConfirmSqlViewModel()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, SeasonRepository(), if(), SendMessageToAll()

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.50
Nodes (4): Transactional.cs, if(), InDoubt(), Enlist()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, Perpetuum.Zones, AddDynamicPresenceToPosition()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): Lock.cs, if(), OnChanged(), Equals()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogEvent

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IRandomStaticPresence

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, InitStateMachine(), RandomSpawningExpiringPresence(), ResetDynamicDespawnTimer()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, OnSpawned(), IsInRange()

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, GetSpawnPosition(), IsPresenceInSpawningState(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, Perpetuum.Units, INotifyOptionalPropertyChanged

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, Perpetuum.Groups.Corporations, IVolunteerCEORepository

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, Perpetuum.AdminTool.Templates, LoadAllAsync(), while()

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, AppSettings, Perpetuum.AdminTool.Settings

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, Perpetuum.RequestHandlers.Sparks, using(), HandleRequest()

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, if(), ForceGrowWall(), WallBuilderModule()

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Equals(), Perpetuum.Comparers, GetHashCode()

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, if(), foreach(), while()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, WeightedEntry(), Perpetuum.Collections

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, RefreshAvailableMaterials(), if(), OnPropertyChanged()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, AddProperty(), if(), ConfirmRetreat()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, WriteLog(), if(), EscortIndustrialDroneAI()

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, for(), if(), foreach()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, PresencePickItem, Perpetuum.AdminTool.Common

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, Perpetuum.Host, GetLastOnline()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), if(), GuardIndustrialDroneAI()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.50
Nodes (4): Hostile.cs, OnThreatUpdated(), if(), Hostile()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, Perpetuum.AdminTool.Economy, EconomyNicFlowRow

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, if(), HybridRobotBuilder(), return()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, RobotHead(), Perpetuum.Robots

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, IsInLineOfSight(), if(), OnDebugLOS()

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, Visit(), UnitScanner(), AddScannedItem()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, PerpetuumException(), if(), ExtensionResetCharacter()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, EscortCombatDroneAI(), WriteLog(), if()

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, if(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, RawSqlChange(), if(), BuildInsert()

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, RetreatIndustrialDroneAI(), WriteLog(), if()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, Equals(), if(), GenxyString()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, Perpetuum.AdminTool.Common, TemplatePickItem

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, ExpiringLosHolder(), Perpetuum.Units

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, if(), ArgumentOutOfRangeException(), CorporationHandler()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, Perpetuum.Zones.Teleporting, CreateDeployableItem(), if()

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.50
Nodes (4): Wallet.cs, SetBalance(), OnBalanceUpdating(), if()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, EquipmentSetBonusResult(), Perpetuum.Robots.EquipmentSets

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, Perpetuum.AdminTool.Common, EntityPickItem

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, Perpetuum.Wallets, IWallet

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, if(), TechTreeNode(), Equals()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, LootGeneratorItemInfo(), Perpetuum.Services.Looting

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): Logger.cs, Log(), Warning(), Info()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, Perpetuum.Log, ILogEvent

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, NullGenerator

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, ShiftedConsumerTimer(), IsPassed(), action()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, if(), EnvironmentalEffectHandler(), OnStateChange()

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage(), Open.Nat.Upnp.Messages.Responses

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, PBSControlTower, Perpetuum.Zones.PBS.ControlTower

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Open.Nat.Upnp.Messages, Encode()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, Open.Nat.Upnp, DiscoveryResponseMessage()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, ConstructionModule(), CreateBeam(), DoConstruct()

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, AddProperty(), SensorBoosterModule(), OnApplyingEffect()

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), ExcavatorModule()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, foreach(), if(), CorePumpHandler()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, WeatherEventMessage()

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, if(), Visit(), ContainerFinder()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, if(), SendPacketToGang(), GetGangMembers()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, if(), SensorDampenerModule(), AddProperty()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, MobileStrongholdTeleport(), if(), CheckDeploymentAndThrow()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, PresenceFactory(), Perpetuum.Zones.NpcSystem.Presences

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, Perpetuum.AdminTool.Entities, StatRow()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, Perpetuum.AdminTool.Entities, AggregateFieldInfo

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, AggregateFieldPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, EntitiesSnapshot, Perpetuum.AdminTool.Entities

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, SparkRepository(), GetAll(), if()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetMemberRow

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, if(), foreach(), RoamingState()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, ExtensionRemoveLevel(), if(), foreach()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexRow

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, IMarketInfoService, Perpetuum.Services.MarketEngine

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow, Perpetuum.AdminTool.Economy

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, CreateItem(), ItemHelper(), return()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, LabelMeta(), Perpetuum.AdminTool.AutoMarket

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, if(), GetAffectedTargetsRecursively(), ScorcherModule()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, EconomyWealthRow, Perpetuum.AdminTool.Economy

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, if(), Multiply(), ToHumanTimeString()

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, SteamListAccounts(), CreateNewSteamAccount(), if()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Markets

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, for(), MineralScanResultBuilder(), if()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, foreach(), ProductionDescription(), if()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, WriteEnvironmentToSql(), if(), ConvertFromString()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, Perpetuum.RequestHandlers.Sparks, using(), HandleRequest()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, if(), foreach(), return()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), using()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, RandomFlockInfo, Perpetuum.Zones.NpcSystem.Presences

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, Perpetuum.AdminTool.Economy, EconomySnapshotRow

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, EconomyVelocityRow, Perpetuum.AdminTool.Economy

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow(), Perpetuum.AdminTool.Seasons

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, EconomyMoneySupplyData, Perpetuum.AdminTool.Economy

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, ToString(), if(), WeatherInfo()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, if(), GuardCombatDroneAI(), ToAttackCombatDroneAI()

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketOrdersView()

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, catch(), foreach(), if()

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, Perpetuum.Zones.Effects.ZoneEffects, if(), GetHashCode()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, WriteLog(), RetreatCombatDroneAI(), if()

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, TechTreeUnlock(), PerpetuumException(), if()

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, ProcessDecorator(), TimedProcess(), Update()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, catch(), if(), UpdateStatus()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, StandingInfo(), Perpetuum.Services.Standing

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, Perpetuum.Common, AppendProperty()

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, Clear(), if(), while()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, RefreshDerivedAsync(), if(), foreach()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesSearch, HandleRequest()

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, PerpetuumException(), using(), CreateMessageToClient()

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): GZip.cs, Perpetuum, Decompress(), fixed()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.50
Nodes (4): Chat.cs, _chatLoggerFactory(), GetChatLogger(), Chat()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, if(), QuadTree(), Add()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, PackageItemPickItem(), foreach(), if()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, GetByName(), Perpetuum.Items.Templates

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, Perpetuum.Accounting, GetProductInfos(), GetByAccountTransactionType()

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, if(), foreach(), RebuildAmmoPicks()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, ICharacterTransactionLogger

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, MtProduct, Perpetuum.Accounting

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, RiftsModule

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, CellCoord(), Equals(), if()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, Perpetuum.Accounting, IAccountWallet

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, ToXml(), Open.Nat.Upnp

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, ActiveAI(), foreach(), if()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, Perpetuum, if()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, if(), PerpetuumException(), ItemShopEntry()

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, if(), AcceptVisitor(), Perpetuum.Zones.RemoteControl

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SetAmmo(), SendAmmoUpdatePacketToPlayer(), if()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledDroneBehavior()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, CorporationData(), Select(), if()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Update(), Start(), Perpetuum.Zones.Movements

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, ToDictionary(), CorporationDescription, Perpetuum.Groups.Corporations

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, PassiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, OnError(), WebberModule(), if()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, EconomyView(), Perpetuum.AdminTool.Views

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, if(), TimeRange(), Equals()

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, Perpetuum.AdminTool.Views, EconomySinkEffectivenessView()

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView(), Perpetuum.AdminTool.Views

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnPickAttributeClick(), if(), OnRemoveStatClick()

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, Perpetuum.Bootstrapper, EntityAggregateServices

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMoneySupplyView()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMarketHealthView()

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, IRobotTemplateServices, Perpetuum.Items.Templates

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CanDeploy(), CreateDeployableItem(), Perpetuum.Zones.LandMines

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, foreach(), Build(), Perpetuum.Robots

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, SetupEffect(), if(), ApplyEffectToTargets()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Equals(), RemoteChannelEventHandler(), Perpetuum.Zones.RemoteControl

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, Perpetuum.AdminTool.Economy, LabelMeta()

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, if(), AddEffectModifier(), HarvestingAmountModifierProperty()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, MiningIndustrialTurretAI()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, Perpetuum.AdminTool.NewItem, ExtensionPickItem()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, Flush(), OnFlushing(), if()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, Create(), RobotInventoryTemplate(), OnValidate()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, AddReactorInfo(), PBSReactor(), if()

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets, Perpetuum.AdminTool.Economy

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.Economy

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, if(), WriteNPCStateAnnouncerLog(), NpcStateAnnouncer()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, foreach(), if(), ReprocessSessionMember()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, NewRobotRepository(), ChassisBonusRow(), while()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordPinnableMessage()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, Perpetuum.Zones, StrongHoldZone()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, PunchBagDeployer(), Perpetuum.Zones.PunchBags

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateUniversalCoin(), Coin(), CreateICSCoin()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapAttackersSpawnMessage()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, BarrierInfo(), TerraformableAltitude(), CalculateBarrier()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, if(), MobileWorldTeleport(), CheckDeploymentAndThrow()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, ModuleTemplate(), if(), Create()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), ApplyEffectModifiers()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty(), Perpetuum.Units

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, if()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, UpdateUnitVisibility(), OnUnitVisibilityUpdated(), if()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, while(), Perpetuum.Zones.Finders.PositionFinders, Find()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), ApplyEffectModifiers()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, Perpetuum.Services.MissionEngine.TransportAssignments, ToDictionary()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, CalibrationDefault(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetOnline

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, Perpetuum.Bootstrapper, RobotTemplateServices

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Perpetuum.Services.MissionEngine.MissionStructures, MissionStructureNameGenerator, Generate()

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Build(), foreach(), Perpetuum.Groups.Gangs

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, ToString(), OnPropertyChanged(), DynamicProperty()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateTeleportColumn, HandleRequest()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageRepository(), while(), PackageUsageRow()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, Perpetuum.Zones.NpcSystem.AI, NullAI()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, OnNameChanged(), Perpetuum.AdminTool.NewRobot

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, Perpetuum.AdminTool.AutoMarket, OnParamValueChanged()

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, Perpetuum.AdminTool, AppSession

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, Perpetuum.AdminTool.AutoMarket, AddAutoMarketItemPickItem

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSGetNetwork, HandleRequest()

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, RelayStateService(), CreateStateMessageBuilder(), SendStateToAll()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, Perpetuum.AdminTool.Economy, EconomySinkRow

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ApplyEffectModifiers(), ModuleProperty(), if()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, VisitTerrainLock(), AppendTo(), LockPacketBuilder()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, Perpetuum.Units, TryGetOptionalPropertiesForLooting(), WriteToStream()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, RobotChassis(), Perpetuum.Robots

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, Perpetuum.Zones.Finders, IAreaFinder

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, Equals(), if(), ItemInfo()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, GetPresenceOrThrow(), Perpetuum.Zones.NpcSystem.Presences

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, Open.Nat.Exceptions, NatDeviceNotFoundException()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, if(), foreach(), MissionFilter()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, Perpetuum.AdminTool.ViewModels, AddLanguageViewModel()

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, GetStandingServerEntityToPlayerHierarchy(), if(), SendStandingToDefaultCorps()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, SparkTeleportDevice, Perpetuum.Items

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, DynamicCalibrationProgram(), ToDictionary(), if()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, SetMemberPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, PerpetuumException(), RobotTemplateUpdate(), if()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, INotifyPresenceExpired, Perpetuum.Zones.NpcSystem.Presences

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, if(), FindHostiles(), StationaryCombatAI()

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Kernel, Perpetuum.Services.TechTree

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveLog(), SaveToDb(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, OnEffectRemoved(), if(), GetTargetsByPosition()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, MarketInfoService(), Perpetuum.Services.MarketEngine

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitOreLayer(), VisitMineralLayer(), VisitLayer()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, Perpetuum.Robots.EquipmentSets, SetBonusThreshold()

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, PvpZone(), Perpetuum.Zones

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, Perpetuum.Services.ExtensionService, foreach(), if()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, LogTransaction(), ItemDeployer(), Deploy()

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneFixPBS

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, PerpetuumException(), if(), GetRobotInfo()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, StationaryIdleAI(), ToAggressorAI(), if()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, foreach(), if(), TranslationStore()

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, InterlockedAddWithOverflowCheck(), if(), ItemPropertyModifier()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Perpetuum.Players, Update(), while()

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, ProductionComponentCollector(), Visit(), CollectProductionComponents()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, TargetMostHated(), TrySetPrimaryLock(), if()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, foreach(), if(), RobotTemplate()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, catch(), Perpetuum.Tests.Integration.Infrastructure, TryLoad()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, LoadPresencePicksAsync(), FlockRepository(), while()

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Update(), SupportModuleActivator(), Perpetuum.Zones.NpcSystem.AI

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, Perpetuum.Tests.Integration.Infrastructure, DatabaseCollection

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, AutoMarketOrderRow, Perpetuum.AdminTool.AutoMarket

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, BaseReown(), ReownDefaultStructure(), if()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, OnIsLoadingChanged(), foreach(), catch()

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Build(), Perpetuum.AdminTool.Editing, foreach()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, CreateAndJoinChannel(), GetChannelMemberRoleByCorporationRole(), Perpetuum.Services.Channels

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerModule(), if(), SensorJammerEventArgs()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, HandleRequest(), PBSCheckDeployment, Perpetuum.RequestHandlers.Zone.PBS

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, CharacterCreate(), PerpetuumException(), if()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, if(), RebuildAvailableFields(), foreach()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.50
Nodes (4): IntRange.cs, Equals(), IntRange(), ToString()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, TechTreeGroupPickItem(), Perpetuum.AdminTool.NewItem

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, Open.Nat.EventArgs, DeviceEventArgs()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), using()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, if(), Get(), CreateAccountFromRecord()

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, IsOnline(), GetByAccount(), GetByCharacter()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, TradeItem(), Visit(), AddItemTradeInfo()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, StrongholdRiftManager(), SpawnRift(), SpawnAll()

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, PointTypePickItem(), Perpetuum.AdminTool.NewItem

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, IBlobableUnit, Perpetuum.Zones.Blobs

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Dispose(), AddError(), Perpetuum.Items

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, Perpetuum.Items, TryGetPropertyModifier(), GetPropertyModifier()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, ArtifactScanResult, Perpetuum.Zones.Artifacts.Scanners

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, if(), TrySetPrimaryLock()

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, foreach(), if()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, if(), Position()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, JoinChannel(), SetMemberRole()

### Community 2439 - "Entity (Community 2439)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonScoringMode.cs, SeasonScoringMode.cs

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): Mapping.cs, Mapping(), if()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, ArtifactLootGenerator(), if()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 1.00
Nodes (3): Finalizer.cs, Finalizer.cs, Open.Nat

### Community 2445 - "Entity (Community 2445)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers

### Community 2447 - "Entity (Community 2447)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, Perpetuum.Services.Seasons, SeasonServiceLocator.cs

### Community 2451 - "Entity (Community 2451)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, if(), NormalizeDirection()

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, ModulePropertyModifiersReader(), foreach()

### Community 2617 - "Entity (Community 2617)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, if(), OnRemoveClick()

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, Perpetuum.Services.Looting, LootContainerType.cs

### Community 2605 - "Entity (Community 2605)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, Perpetuum.Services.Channels, ChannelCommand.cs

### Community 2607 - "Entity (Community 2607)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, if(), SetIntrusionSiteMessage()

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, Perpetuum.Containers, ContainerAccess.cs

### Community 2609 - "Entity (Community 2609)"
Cohesion: 1.00
Nodes (3): PreMadeChatMessageNames.cs, Perpetuum.Services.Channels, PreMadeChatMessageNames.cs

### Community 2598 - "Entity (Community 2598)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, SelfDestructModule(), if()

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailFolder.cs, MailFolder.cs

### Community 2614 - "Entity (Community 2614)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, if(), OnRemoveClick()

### Community 2602 - "Entity (Community 2602)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, SaveZoneLayers(), ZoneSaveLayer()

### Community 2611 - "Entity (Community 2611)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, IntrusionEvents.cs, IntrusionEvents.cs

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, if(), foreach()

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, Perpetuum, EpForActivityType.cs

### Community 2601 - "Entity (Community 2601)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, if(), ZoneSetBaseDetails()

### Community 2604 - "Entity (Community 2604)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, MovePlayer(), if()

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common.Loggers.Transaction, TransactionType.cs, TransactionType.cs

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, SetStanding(), if()

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2599 - "Entity (Community 2599)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, using(), if()

### Community 2603 - "Entity (Community 2603)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2497 - "Entity (Community 2497)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, if(), CorporationRemoveMember()

### Community 2490 - "Entity (Community 2490)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, BlockingFlags.cs, BlockingFlags.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Alliances, AllianceRole.cs, AllianceRole.cs

### Community 2484 - "Entity (Community 2484)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreePointType.cs, TechTreePointType.cs

### Community 2495 - "Entity (Community 2495)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainCondition.cs, TerrainCondition.cs

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, GetAltitudeAsDouble(), AltitudeLayer()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2493 - "Entity (Community 2493)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, CorporationLeave(), if()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, MobileTeleportDeployer(), return()

### Community 2486 - "Entity (Community 2486)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, Perpetuum.AdminTool.Translations, NameOf()

### Community 2496 - "Entity (Community 2496)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, Create(), CreateWithRandomEID()

### Community 2485 - "Entity (Community 2485)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, MarketCreateSellOrder(), if()

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2489 - "Entity (Community 2489)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, if(), OnPropertyChanged()

### Community 2492 - "Entity (Community 2492)"
Cohesion: 1.00
Nodes (3): GroundType.cs, Perpetuum.Zones.Terrains, GroundType.cs

### Community 2561 - "Entity (Community 2561)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, MarketRemoveItems(), if()

### Community 2551 - "Entity (Community 2551)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2553 - "Entity (Community 2553)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs

### Community 2552 - "Entity (Community 2552)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, RechargeCore(), if()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountExtensionPenaltyType.cs, AccountExtensionPenaltyType.cs

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, ConverterExtensions.cs, Perpetuum.Converters

### Community 2549 - "Entity (Community 2549)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common, GenxyVersion.cs, GenxyVersion.cs

### Community 2556 - "Entity (Community 2556)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2560 - "Entity (Community 2560)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, OnPropertyChanged(), if()

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2547 - "Entity (Community 2547)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, EntityComparer(), if()

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2545 - "Entity (Community 2545)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, MiningAmountModifierProperty(), AddEffectModifier()

### Community 2555 - "Entity (Community 2555)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, ConnectColumns(), TeleportConnectColumns()

### Community 2558 - "Entity (Community 2558)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, RawSqlChange(), BuildDeleteLeaderboardReward()

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, Perpetuum.Accounting.Characters, CharacterConstants.cs

### Community 2625 - "Entity (Community 2625)"
Cohesion: 1.00
Nodes (3): TechTreePlacementRow.cs, TechTreePlacementRow.cs, Perpetuum.AdminTool.NewItem

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host, HostState.cs, HostState.cs

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, Perpetuum.ExportedTypes, ExtensionNames.cs

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddPresenceRowViewModel.cs

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, DefinitionNames.cs, DefinitionNames.cs

### Community 2621 - "Entity (Community 2621)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Settings, ApplyMode.cs, ApplyMode.cs

### Community 2637 - "Entity (Community 2637)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2623 - "Entity (Community 2623)"
Cohesion: 0.67
Nodes (3): GZip.cs, using(), Compress()

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): LockState.cs, LockState.cs, Perpetuum.Zones.Locking

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, StabilityBonusType.cs, Perpetuum.Zones.Intrusion

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (3): Perpetuum, ErrorCodes.cs, ErrorCodes.cs

### Community 2630 - "Entity (Community 2630)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, BuildFileName(), if()

### Community 2627 - "Entity (Community 2627)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2618 - "Entity (Community 2618)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, Perpetuum.ExportedTypes, EffectCategory.cs

### Community 2622 - "Entity (Community 2622)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, AccountUpdate(), if()

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): EconomyPriceIndexBasketItem.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, Perpetuum.Host.Requests, RequestHandlerFactory.cs

### Community 2633 - "Entity (Community 2633)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, PreMadeMailNames.cs, Perpetuum.Services.Mail

### Community 2626 - "Entity (Community 2626)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, ResearchCostRow.cs, Perpetuum.AdminTool.NewItem

### Community 2628 - "Entity (Community 2628)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, Perpetuum.AdminTool.NewItem, BasicPanelMode.cs

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, ZoneEnterType.cs, Perpetuum.Zones

### Community 2568 - "Entity (Community 2568)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, PathMovement(), if()

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2571 - "Entity (Community 2571)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2578 - "Entity (Community 2578)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, CombatEventHandler.cs, Perpetuum.Zones.CombatLogs

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, Perpetuum.Reactive, ObservableExtensions.cs

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, ZonePositionFinder(), Perpetuum.Zones.Finders

### Community 2574 - "Entity (Community 2574)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, if(), AggressorAI()

### Community 2577 - "Entity (Community 2577)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, if(), EnergyTransfererModule()

### Community 2575 - "Entity (Community 2575)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, Perpetuum.Modules, SlotFlags.cs

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs

### Community 2572 - "Entity (Community 2572)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, Perpetuum.Zones.Terrains.Materials, MaterialType.cs

### Community 2576 - "Entity (Community 2576)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): WellKnownConstants.cs, WellKnownConstants.cs, Open.Nat.Utils

### Community 2563 - "Entity (Community 2563)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, BaseSetDockingRights(), if()

### Community 2562 - "Entity (Community 2562)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, if(), MarketCreateBuyOrder()

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): Faction.cs, Perpetuum.Zones.NpcSystem, Faction.cs

### Community 2564 - "Entity (Community 2564)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, NewBonusRow.cs, Perpetuum.AdminTool.NewRobot

### Community 2707 - "Entity (Community 2707)"
Cohesion: 1.00
Nodes (3): PlantType.cs, PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Insurance, InsuranceType.cs, InsuranceType.cs

### Community 2696 - "Entity (Community 2696)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, PBSResearchKitForgeEnablerNode, GetFacilityType()

### Community 2686 - "Entity (Community 2686)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2703 - "Entity (Community 2703)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, Perpetuum.Units, CombatLogType.cs

### Community 2706 - "Entity (Community 2706)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting

### Community 2687 - "Entity (Community 2687)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories

### Community 2699 - "Entity (Community 2699)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, RemoteChannel(), if()

### Community 2700 - "Entity (Community 2700)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, Perpetuum, CopyToPointer()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Scanning, MaterialProbeType.cs, MaterialProbeType.cs

### Community 2695 - "Entity (Community 2695)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, if(), PBSProductionFacilityNodeHelper()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS

### Community 2693 - "Entity (Community 2693)"
Cohesion: 1.00
Nodes (3): EventType.cs, Perpetuum.Services.EventServices, EventType.cs

### Community 2692 - "Entity (Community 2692)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, MarketCancelItem(), if()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 1.00
Nodes (3): TurretType.cs, Perpetuum.Zones.RemoteControl, TurretType.cs

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs

### Community 2701 - "Entity (Community 2701)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Perpetuum, Stubs.cs

### Community 2702 - "Entity (Community 2702)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSLogType.cs, PBSLogType.cs

### Community 2704 - "Entity (Community 2704)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2684 - "Entity (Community 2684)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, RoamingFlock(), if()

### Community 2705 - "Entity (Community 2705)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, PortalSpawner(), if()

### Community 2482 - "Entity (Community 2482)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, AggregateField.cs, Perpetuum.ExportedTypes

### Community 2471 - "Entity (Community 2471)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, Perpetuum.Services.Seasons, SeasonActivityType.cs

### Community 2475 - "Entity (Community 2475)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Trading, TradeState.cs, TradeState.cs

### Community 2473 - "Entity (Community 2473)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, if(), foreach()

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, CheckRoamingConditions(), if()

### Community 2470 - "Entity (Community 2470)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, if(), SparkUnlock()

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, if(), RemoteControlledCreature()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, if(), MiningProbeRangeProperty()

### Community 2480 - "Entity (Community 2480)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, foreach(), if()

### Community 2469 - "Entity (Community 2469)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, if(), EnergyNeutralizerModule()

### Community 2479 - "Entity (Community 2479)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, NpcState.cs, NpcState.cs

### Community 2481 - "Entity (Community 2481)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, foreach(), if()

### Community 2468 - "Entity (Community 2468)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, CorporationRole.cs, Perpetuum.Groups.Corporations

### Community 2716 - "Entity (Community 2716)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs, ThreatType.cs

### Community 2720 - "Entity (Community 2720)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs, ITerraformHandler.cs

### Community 2717 - "Entity (Community 2717)"
Cohesion: 1.00
Nodes (3): TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs, Perpetuum.Zones.Training

### Community 2714 - "Entity (Community 2714)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, ZoneCommand.cs, Perpetuum.Zones

### Community 2718 - "Entity (Community 2718)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum, Perpetuum.cs

### Community 2713 - "Entity (Community 2713)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2715 - "Entity (Community 2715)"
Cohesion: 1.00
Nodes (3): Visibility.cs, Perpetuum.Zones, Visibility.cs

### Community 2719 - "Entity (Community 2719)"
Cohesion: 1.00
Nodes (3): Perpetuum.PathFinders, PathFinderNodeType.cs, PathFinderNodeType.cs

### Community 2712 - "Entity (Community 2712)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs, PlantScannerMode.cs

### Community 2711 - "Entity (Community 2711)"
Cohesion: 1.00
Nodes (3): ZoneExitType.cs, Perpetuum.Zones, ZoneExitType.cs

### Community 2710 - "Entity (Community 2710)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, Perpetuum.Zones, ZoneType.cs

### Community 2709 - "Entity (Community 2709)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, TeleportGetChannelList(), if()

### Community 2708 - "Entity (Community 2708)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitUpdateTypes.cs, UnitUpdateTypes.cs

### Community 2581 - "Entity (Community 2581)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UpdatePacketControl.cs, UpdatePacketControl.cs

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, ArmorProperty(), if()

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (3): Perpetuum, Keywords.cs, Keywords.cs

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): AccountState.cs, Perpetuum.Accounting, AccountState.cs

### Community 2594 - "Entity (Community 2594)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, if(), CorporationDonate()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (3): LogType.cs, Perpetuum.Services.TechTree, LogType.cs

### Community 2590 - "Entity (Community 2590)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine, ProductionEnums.cs, ProductionEnums.cs

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, UnitStateFlags.cs, Perpetuum.Units

### Community 2591 - "Entity (Community 2591)"
Cohesion: 1.00
Nodes (3): Perpetuum.Collections.Spatial, GridDistricts.cs, GridDistricts.cs

### Community 2583 - "Entity (Community 2583)"
Cohesion: 1.00
Nodes (3): PmpConstants.cs, Open.Nat.Pmp, PmpConstants.cs

### Community 2597 - "Entity (Community 2597)"
Cohesion: 1.00
Nodes (3): MailType.cs, Perpetuum.Services.Mail, MailType.cs

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (3): Perpetuum.EntityFramework, EntityDbState.cs, EntityDbState.cs

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (3): ProtocolType.cs, ProtocolType.cs, Open.Nat.Enums

### Community 2588 - "Entity (Community 2588)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, CategoryFlags.cs, CategoryFlags.cs

### Community 2593 - "Entity (Community 2593)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, GetAllProducts(), MtProductHelper()

### Community 2595 - "Entity (Community 2595)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AssaultRemoteControllerModule(), AddProperty()

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2544 - "Entity (Community 2544)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PresetChannelRoles.cs, PresetChannelRoles.cs

### Community 2539 - "Entity (Community 2539)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, BeamType.cs, BeamType.cs

### Community 2542 - "Entity (Community 2542)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEnergyState.cs, PBSEnergyState.cs

### Community 2538 - "Entity (Community 2538)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AttributeFlags.cs, AttributeFlags.cs

### Community 2532 - "Entity (Community 2532)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, SapState.cs, SapState.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 0.67
Nodes (3): StackTo.cs, if(), using()

### Community 2534 - "Entity (Community 2534)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs, NewEntityViewModel.cs

### Community 2533 - "Entity (Community 2533)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, PBSEventType.cs, Perpetuum.Zones.PBS

### Community 2536 - "Entity (Community 2536)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, foreach(), if()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, ArtifactType.cs, ArtifactType.cs

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, if(), HunterRetreatAI()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, Perpetuum.ExportedTypes, AggregateFormula.cs

### Community 2541 - "Entity (Community 2541)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2530 - "Entity (Community 2530)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 2543 - "Entity (Community 2543)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2540 - "Entity (Community 2540)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreeGroup.cs, TechTreeGroup.cs

### Community 2456 - "Entity (Community 2456)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, ChannelMemberRole.cs, Perpetuum.Services.Channels

### Community 2460 - "Entity (Community 2460)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitDataType.cs, UnitDataType.cs

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, Perpetuum.Services.MissionEngine, MissionEnums.cs

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, ChannelType.cs, Perpetuum.Services.Channels

### Community 2454 - "Entity (Community 2454)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2461 - "Entity (Community 2461)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, if(), NonPersistentArtifactGenerator()

### Community 2459 - "Entity (Community 2459)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, ChannelNotify.cs, Perpetuum.Services.Channels

### Community 2455 - "Entity (Community 2455)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules.Weapons, DamageType.cs, DamageType.cs

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, foreach(), if()

### Community 2457 - "Entity (Community 2457)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, using(), SendMessage()

### Community 2466 - "Entity (Community 2466)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, if(), return()

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2464 - "Entity (Community 2464)"
Cohesion: 1.00
Nodes (3): MessageConstants.cs, Perpetuum, MessageConstants.cs

### Community 2467 - "Entity (Community 2467)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2665 - "Entity (Community 2665)"
Cohesion: 1.00
Nodes (3): Perpetuum.Robots, RobotComponentType.cs, RobotComponentType.cs

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, foreach(), if()

### Community 2675 - "Entity (Community 2675)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, OneLocationTest(), if()

### Community 2670 - "Entity (Community 2670)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, TerraformDirection.cs, Perpetuum.Zones.Locking.Locks

### Community 2662 - "Entity (Community 2662)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, AppendRobotProperties(), RobotInfoPacketBuilder()

### Community 2673 - "Entity (Community 2673)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers

### Community 2674 - "Entity (Community 2674)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, if(), StaticExpiringFlock()

### Community 2680 - "Entity (Community 2680)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2678 - "Entity (Community 2678)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, AccountTransactionType.cs, Perpetuum.Accounting

### Community 2661 - "Entity (Community 2661)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, if(), CycleTimeProperty()

### Community 2664 - "Entity (Community 2664)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, MarketPriceCollector(), if()

### Community 2668 - "Entity (Community 2668)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, AddProperty(), TacticalRemoteControllerModule()

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, if(), RemoteSpawningFlock()

### Community 2672 - "Entity (Community 2672)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, PresetCorporationRoles.cs, PresetCorporationRoles.cs

### Community 2660 - "Entity (Community 2660)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, if(), FalloffProperty()

### Community 2666 - "Entity (Community 2666)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, Visit(), PackItem()

### Community 2667 - "Entity (Community 2667)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, Perpetuum, foreach()

### Community 2683 - "Entity (Community 2683)"
Cohesion: 1.00
Nodes (3): PortMapper.cs, PortMapper.cs, Open.Nat

### Community 2682 - "Entity (Community 2682)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, if(), ClosestWalkablePositionFinder()

### Community 2671 - "Entity (Community 2671)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, MissionPayOutLogEntry(), foreach()

### Community 2679 - "Entity (Community 2679)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, AccessRoles.cs, Perpetuum

### Community 2676 - "Entity (Community 2676)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, if(), StaticSpawnState()

### Community 2644 - "Entity (Community 2644)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relics.Relics, Relic.cs, Relic.cs

### Community 2645 - "Entity (Community 2645)"
Cohesion: 1.00
Nodes (3): GangRole.cs, GangRole.cs, Perpetuum.Groups.Gangs

### Community 2656 - "File (Community 2656)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2643 - "Entity (Community 2643)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, GangUpdatePacketBuilder(), if()

### Community 2639 - "Entity (Community 2639)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2651 - "Entity (Community 2651)"
Cohesion: 1.00
Nodes (3): EquipmentSetRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs

### Community 2658 - "Entity (Community 2658)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, Issue039InsuranceTransactionTests(), InvokeRefresh()

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): RelayState.cs, RelayState.cs, Perpetuum.Services.Relay

### Community 2657 - "Entity (Community 2657)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, if(), ItemErrorNotifier()

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): UpnpConstants.cs, UpnpConstants.cs, Open.Nat.Upnp

### Community 2654 - "Entity (Community 2654)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2653 - "Entity (Community 2653)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, foreach(), SortChildren()

### Community 2650 - "Entity (Community 2650)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, CharacterSocialExtensions.cs, CharacterSocialExtensions.cs

### Community 2659 - "Entity (Community 2659)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, Perpetuum, AccessLevel.cs

### Community 2648 - "Entity (Community 2648)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, if(), GangInviteReply()

### Community 2646 - "Entity (Community 2646)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, GenxyToken.cs, Perpetuum.GenXY

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, ServerMessageType.cs, Perpetuum.Services.Relay

### Community 2641 - "Entity (Community 2641)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, ServerMessageRecipient.cs, Perpetuum.Services.Relay

### Community 2647 - "Entity (Community 2647)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationDocumentType.cs, CorporationDocumentType.cs

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, if(), LockValidator()

### Community 2649 - "Entity (Community 2649)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, if(), Get()

### Community 2512 - "Entity (Community 2512)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, ArtifactScannerFactory(), foreach()

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs

### Community 2502 - "Entity (Community 2502)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs

### Community 2501 - "Entity (Community 2501)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, NewComponentRow.cs, Perpetuum.AdminTool.NewItem

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, ExtensionGive(), if()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 1.00
Nodes (3): LayerType.cs, Perpetuum.Zones.Terrains, LayerType.cs

### Community 2511 - "Entity (Community 2511)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, if(), TechTreePointsHandler()

### Community 2507 - "Entity (Community 2507)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, foreach(), if()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, EnergyVampireModule(), if()

### Community 2510 - "Entity (Community 2510)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, if(), foreach()

### Community 2509 - "Entity (Community 2509)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, PinSlot.cs, PinSlot.cs

### Community 2505 - "Entity (Community 2505)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, if(), foreach()

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, NpcSpecialType.cs, Perpetuum.Zones.NpcSystem

### Community 2528 - "Entity (Community 2528)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2518 - "Entity (Community 2518)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs

### Community 2514 - "Entity (Community 2514)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, if(), ExtensionBuyForPoints()

### Community 2516 - "Entity (Community 2516)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, Perpetuum.Zones.NpcSystem, NpcTemplateType.cs

### Community 2524 - "Entity (Community 2524)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, NewStatRow.cs, Perpetuum.AdminTool.NewItem

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs, PBSConnectionType.cs

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): EnablerExtensionRow.cs, Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TierType.cs, TierType.cs

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, TerrainControlFlags.cs, Perpetuum.Zones.Terrains

### Community 2519 - "Entity (Community 2519)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2517 - "Entity (Community 2517)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, if(), using()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Beams, BeamState.cs, BeamState.cs

### Community 2525 - "Entity (Community 2525)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, CoreAcceptHandler.cs, CoreAcceptHandler.cs

### Community 2730 - "Entity (Community 2730)"
Cohesion: 1.00
Nodes (2): Perpetuum.Log, LogType.cs

### Community 2733 - "Entity (Community 2733)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2723 - "Entity (Community 2723)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2727 - "Entity (Community 2727)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2722 - "Entity (Community 2722)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2725 - "Entity (Community 2725)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2729 - "Entity (Community 2729)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2731 - "Entity (Community 2731)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2734 - "Entity (Community 2734)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2735 - "Entity (Community 2735)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2726 - "Entity (Community 2726)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2732 - "Entity (Community 2732)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2736 - "Entity (Community 2736)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

### Community 2737 - "Entity (Community 2737)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2728 - "Entity (Community 2728)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2721 - "Entity (Community 2721)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2724 - "Entity (Community 2724)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

