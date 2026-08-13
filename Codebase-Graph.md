# Graph Report - src  (2026-08-13)

## Summary
- 20551 nodes · 34698 edges · 2713 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `SetItemName` - 3 edges
2. `IWeatherService` - 3 edges
3. `ListContainer` - 3 edges
4. `EquipModule` - 3 edges
5. `ILootItemRepository` - 3 edges
6. `TrashItems` - 3 edges
7. `RelocateItems` - 3 edges
8. `LootItemRepository` - 3 edges
9. `UnstackAmount` - 3 edges
10. `Perpetuum.RequestHandlers.Corporations` - 2 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, EPBonusSet(), CountOfPlayers(), RelayClosed(), Perpetuum.Services.Channels.ChatCommands, ShutdownCancel(), Shutdown(), TestMissions() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, OnCellChanged(), OnBroadcastPacket(), OnEffectChanged(), OnDamageTaken(), OnDead(), OnEquipChange() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, AddToSelectedItems(), AddToSelectedArtifacts(), AddParticipant(), AddToSelectedPlantMinerals(), AddToSelectedLocations(), AddToSelectedMinerals(), AdvanceTargetOrder() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, CheckLearnedExtension(), AddExtensionPointsBoostAndLog(), AddToWallet(), CheckNickAndThrowIfFailed(), CheckNextAvailableUndockTimeAndThrowIfFailed(), CompareTo(), CleanGameRelatedData() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, OnEffectChanged(), OnDead(), LoadPlayerAndAddToZone(), IsUnitPVPAggro(), ItemInfo(), OnPvpSupport(), OnLockStateChanged() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, UseSwitchRandomTarget(), TryScaleByTypeOrCopyPrimaryQuantity(), TryGetResearchableItemFromResearchTarget(), TryCopyDefinitionFromPrimaryLinkedTarget(), ToDictionary(), AcceptVisitor() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, CanSetTaxRate(), cache_removeMember(), CorporationLoggerFactory(), CheckMaxMemberCountAndThrowIfFailed(), GetCharacterMembers(), GetBoardMembersCount() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, Update(), TakeLoots(), SetType(), using(), SetOwner() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, CanHandleMissionEvent(), AlarmSwitchZoneTarget(), DrillMineralZoneTarget(), CreateSubmitItemEventInfo(), DrillMineralEventInfo(), FindArtifactZoneTarget() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, Decode(), DateTime(), GenxyReader(), for(), Dispose(), ParseEscapedString() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, AccountManager(), AddExtensionPoints(), AccountTransactionLogEvent(), CalculateBoostedExtensionPoint(), AddExtensionPointWithBoosting(), AddExtensionPointsSpent() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, TerrainUpdateNotifier(), switch(), Start(), Stop(), SendTerrainData(), SendBeamIfVisible(), Perpetuum.Zones (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, DockInMissionTarget(), CreateTargetFromConfigRecord(), FetchItemMissionTarget(), DrillMineralMissionTarget(), DrillMineralRandomTarget(), FindArtifactMissionTarget() (+37 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, CheckIfLinksAreScaled(), AcceptVisitor(), Scale(), SearchForMinimalAmountOfSpots(), Perpetuum.Services.MissionEngine.MissionTargets, LookUpSecondaryDefinitionOrSelectItem(), MissionTargetInProgressFactory() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, TryGetInvite(), ScheduleIntrusionIncome(), Stop(), Start(), FinishLeave(), default() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): Outpost.cs, GetIntrusionCorporationLog(), GetInfoDictionary(), GetFacilityPointsSpent(), GetFacilityLevelFromStack(), Perpetuum.Zones.Intrusion, OnUpdate(), OnSAPTimeOut() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, CollectFacilityNodeLevelFromInComingConnections(), CheckWallPlantingAndThrow(), DeletePBSDockingBase(), CreatePBSDockingBase(), DegradeTowardsOriginal(), GetCapsuleDefinitionByPBSObject(), DropLootToZoneFromBase() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, while(), using(), Update(), select(), return(), ScaleComponentsAmount(), ResearchItem() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, RealMaxSlotsPerCharacter(), ProcessConnectionInfo(), PrepareResearchKitMerge(), ProcessInfo(), ReturnReservedItems(), StartCPRGForge() (+36 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, OnUpdate(), OnUnitPropertyChanged(), OnUnitDamageTaken(), OnSave(), DoReinforceEndCheck(), DoEnter() (+35 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, PrepareInfoDictionary(), IsBranchNeeded(), Perpetuum.Services.MissionEngine.MissionTargets, WriteSuccessInfo(), WriteMissionTargetToSql(), CreateDeliveryHelper(), AdvanceTarget_SubmitItem() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, GetRewardItems(), GetRewardByType(), GetRequiredStandings(), GetBonusMultiplierDictionary(), GetAgent(), FilterStartItems(), GetExtensionSelectorByCategory() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_RND_fetch_item(), Visit_MissionTarget_reach_position(), Visit_MissionTarget_research(), Visit_MissionTarget_RND_drill_mineral(), Visit_MissionTarget_prototype(), Visit_MissionTarget_loot_item(), Visit_MissionTarget_massproduce() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, ToDictionary(), Visit(), GetMarketTaxRate(), GetMaxSellOrderCount(), GetMaxBuyOrderCount(), GetMarketFeeRate(), GetItemByMarketOrder() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, GetNetworkNodeRange(), GenerateTerritoryDictionary(), GetDebugInfo(), GetBandwithLoad(), OnRemovedFromZone(), OnLoadFromDb() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, ModuleState(), ITimedModuleState, LoadAmmo(), InitState(), using(), Update() (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.05
Nodes (37): Position.cs, Abs(), AddToZ(), ToCellCoord(), SqrDistance3D(), RotateCWWithTurns(), RotateCCWWithTurns(), Rotate90CW() (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, AddStaticInfoDictionary(), ChooseNpcRace(), CleanUpAllTargets(), GetFinalReward(), for(), foreach(), DisplayComponents() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): Robot.cs, VisitRobotInventory(), VisitRobotComponents(), Perpetuum.Robots, OnLockStateChanged(), OnUpdate(), AcceptVisitor(), GetRobotComponentOrThrow() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, OnDataReceived(), OnCharacterSelected(), OnCharacterDeselected(), catch(), CreateLocalRequest(), CreateRequest() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, AttachConnection(), BreakConnection(), WriteLog(), return(), RemoveAllConnections(), RemoveConnectedObject() (+25 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, InsertMissionTargetForStructure(), GenerateName(), GetClone(), AcceptVisitor(), UpdatePositionByStructureEid(), UpdatePosition(), UpdatePositionById() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, var(), Translate(), Update(), DailyPool(), AnnounceLeaderboard(), catch() (+24 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreateGroundTypeMap(), CreateIslandMaskMap(), CreateMineralBitmaps(), CreateElectroPlantMap(), CreateControlMap(), CreateDecorBlockingMap(), CreateBlockingMap() (+24 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, GetTimeEfficiencyPercentage(), GetOrCreateCalibrationProgram(), GetMaterialEfficiencyPercentage(), GetMaterialPoints(), CheckOwner(), CountLinesForCharacter(), CreateCalibratedLine() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, StrongholdExitRift(), SetTarget(), StrongholdEntryRift(), IncrementUsage(), IDespawningPortal, if() (+23 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (31): Mill.cs, QueryMaterialAndTime(), Perpetuum.Services.ProductionEngine.Facilities, PerpetuumException(), using(), RealMaxSlotsPerCharacter(), RemoveStorage(), TryNextRound() (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, ToDictionary(), TryJoinChannel(), Perpetuum.Units.DockingBases, JoinChannel(), OnDeleteFromDb(), LeaveChannel() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, foreach(), CreateSeason(), DeactivateSeason(), EXISTS(), GetCurrentPoints(), GetActivityRates(), GetClaimedTierIds() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, GetSupportCandidates(), HasFriendsNeedingSupport(), GetLockByPosition(), AcceptVisitor(), AddAssistThreat(), LookingForHarvestingTargets(), IsFriendly() (+23 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): Outpost.cs, values(), WriteNextIntrusionStartTimeToDb(), using(), SetProductionPoints(), SetDockingControlDetails(), SetIntrusionOwnerAndPoints(), SendSiteInfoToOnlineCharacters() (+22 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, ReadUtf8String(), ReadUShort(), ReadToEnd(), Perpetuum, PeekLong(), PeekByte(), PeekInt() (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, OnConnectionDeleted(), if(), GetFacilityType(), RefreshInfo(), Perpetuum.Zones.PBS.ProductionNodes, PostCoreSubtract() (+21 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, GetMaterialExtensionBonus(), GetFacilityBonus(), GetFacilityInfo(), GetFacilityPoint(), ToString(), SendFacilityInfo(), RemoveStorage() (+21 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, ScanUnitMissionTarget(), ScanMineralMissionTarget(), ScanContainerMissionTarget(), UseSwitchMissionTarget(), UseItemsupplyMissionTarget(), TeleportMissionTarget() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, GetAssignmentCount(), GetAdvertisedTransportAssignments(), DockingBaseKilled(), Get(), WHERE(), Perpetuum.Services.MissionEngine.TransportAssignments, ManualDeliverTransportAssignment() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, ValidateLock(), ResetLocks(), Update(), SetPrimaryLock(), GetLockByEid(), CancelLock() (+20 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, MarketOrderRepository(), IMarketOrderRepository, Insert(), UpdatePrice(), Perpetuum.Services.MarketEngine, Update() (+20 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, SetOnlineStatus(), SetReinforceOffset(), SendNodeUpdate(), TryCollectCoreConsumption(), SendNodeDead(), Perpetuum.Zones.PBS (+19 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, if(), HandleClosingSocket(), HandleLogout(), HandleMoveForward(), while(), UpdateLogout(), using() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, GetInfoDictionaryForMember(), foreach(), Get(), OnMemberRemoved(), IsMember(), Leave(), GetVote() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, UpdateVisibility(), ToDictionary(), UpdatePlayerVisibility(), SendUpdateToAllPossibleMembers(), Init(), IsRegistered(), OnDead() (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, switch(), WasProgress(), StartAsync(), ProcessOneAdvancedTarget(), SendRunningMissionListAsync(), ProcessTargetAdvancementLocked() (+19 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, SessionOnCharacterSelected(), SessionOnCharacterDeselected(), PinnedAnnouncement(), while(), OnSessionAdded(), KickOrBan(), LeaveAllChannels() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): Container.cs, RemoveItemByDefinition(), RemoveChild(), RebuildTree(), UnstackItem(), TraverseForStructureRootEid(), TrashItems(), SetLogging() (+18 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.08
Nodes (26): Zone.cs, OnUnitUpdated(), OnGangMemberRemoved(), OnSessionStopped(), OnUnitDead(), Stop(), SetGang(), Start() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, CreateBulletinDescriptionFromRecord(), BulletinExists(), BulletinHandler, CountEntries(), UpdateEntry(), StartBulletin() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, GetRegisteredCharactersFromDocument(), GetMyDocumentsToDictionary(), GetRegistered(), UnRegisterCharacterFromDocument(), RemoveFromAllDocuments(), Perpetuum.Groups.Corporations (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): Character.cs, DeleteAllSpentPoints(), CreateErrorMessage(), CharacterFactory(), PerpetuumException(), GetWallet(), if(), LogTransaction() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, GenxyConverter(), CreateDoubleConverter(), Deserialize(), ConvertStringArray(), ConvertString(), ConvertPosition(), ConvertPositionArray() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, RemoveStorage(), Prototyper, RealMaxSlotsPerCharacter(), GetAdditiveComponentForMaterial(), foreach(), EndPrototype() (+18 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): SAP.cs, IncrementPlayerScore(), GetWinnerCorporationEid(), IncrementNpcScore(), GetWinnerCorporation(), BuildSAPInfoPacket(), AddToZone(), AppendPlayerTopScoresToPacket() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, SetTargetPosition_RandomTarget(), SetPrimaryDefinitionFromItemPools(), SetDefinitionAsNpcFromPool(), SetDefinitionAsPlantMineralFromPool(), SetSecondaryDefinitionFromMissionItemsPool(), ScalePrimaryQuantityByType(), ScalePlantFruitAmount() (+17 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, CreateProductionInProgressFromRecord(), CalculateDurationSeconds(), cast(), LoadReservedItems(), InsertProductionInProgess(), IProductionInProgressRepository, SendProductionEventToCorporationMembersOnCommitted() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): Entity.cs, OnDeleteFromDb(), LoadParentEntity(), OnCommitedTransaction(), AddChild(), AcceptVisitor(), ToDictionary(), ToString() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, SpawnPortal(), return(), PublishMessage(), SendMessage(), Perpetuum.Zones.NpcSystem, OnSafeDespawn() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, RemoveObjectiveRow(), RemoveTierRow(), TryParseHHmm(), SeasonWizardViewModel(), RawSqlChange(), OnStartTimeTextChanged(), Perpetuum.AdminTool.ViewModels (+17 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, CorrectZone(), while(), switch(), using(), Update(), Start() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, while(), foreach(), Enter(), FindNewAttackPositionAsync(), FindNewAttackPosition(), UpdatePrimaryTarget() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, AddTier(), AddObjective(), AddLeaderboardReward(), CanExport(), SeasonDetailViewModel(), return(), RemoveLeaderboardReward() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, GetDebugInfo(), DoExplosion(), AcceptVisitor(), SetPBSObjectHelper(), TakeOver(), ToDictionary() (+16 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, FindMissionInProgressByMissionId(), DecreaseBonus(), FindMissionInProgressByMissionGuid(), Factory(), GetMissionInProgressCollector(), GetBonusMultiplierForMissionStart(), for() (+16 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, SignalParticipationByLocking(), MissionUpdateOnTileChange(), Perpetuum.Services.MissionEngine, ResetMissionHandler(), MissionNew(), InitMissions(), MissionAdvanceGroupOrder() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, FindNewAttackPosition(), BuildCombatModuleActivators(), FillModuleActivators(), Enter(), InitSelector(), foreach(), GetPrimaryHostile() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, GetVoteEntries(), GetMyOpenVotes(), GetVote(), EvaluateVote(), CreateVoteDescriptionFromRecord(), CastVote() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, GetSlotFlagMask(), GetOrThrow(), GetPropertyModifier(), GetModule(), Update(), Perpetuum.Robots, RobotComponent() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, GetDamageBuilder(), GenerateHeat(), DoDamageToPosition(), GetCleanDamages(), WeaponModule(), VisitTerrainLock() (+15 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, DrawEllipseOnPoint(), ArgumentOutOfRangeException(), CheckConditionsAroundPosition(), CleanUpOneSpot(), if(), for() (+15 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, SpawnState(), Update(), SetSpawnDelay(), OnSpawned(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, RunTask() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, JoinChannel(), GetChannelsByMember(), IChannelManager, GetPublicChannels(), GetChannelByName(), DeleteChannel() (+15 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, switch(), ReloadItems(), SetHangarAccess(), SetLogging(), Perpetuum.Groups.Corporations, CheckAccessAndThrowIfFailed(), CollectHangarRentAsync() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, GetAdditiveComponent(), CreateWithRandomEID(), CalculateNominalResearchTimeSeconds(), EndProduction(), CancelProduction(), GetFacilityInfo(), GetAdditiveComponentForTimeWithLevelDifference() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, GenerateHeat(), AcceptVisitor(), ForceUpdate(), Perpetuum.Modules, OnAction(), OnUpdateProperty(), OnError() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): Player.cs, AddInCombatWith(), SetCombatState(), SaveCombatLog(), ResurrectAndLoseCargo(), RemoveInvulnerableEffect(), SendError(), OnCombatEvent() (+14 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, TryCollectCoreConsumption(), ToDictionary(), return(), PBSEffectNode(), Perpetuum.Zones.PBS.EffectNodes, PostCoreSubtract(), IsMyTarget() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, HandleInsertAveragePrice(), GetWorldAveragePriceByTrades(), HandleGetWorldAveragePriceByTrades(), HandleGetAveragePriceByMarket(), Perpetuum.Services.MarketEngine, select() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, GetFacility(), EndProduction(), ForceEndProduction(), EndProductions(), foreach(), IsProducible(), InitLoadFacilities() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, CreateUpdatePacket(), AddUpdateInfo(), AreaUpdateInfo(), UnsubscribeLayerUpdatedEvents(), TileUpdateInfo(), SubscribeLayerUpdatedEvents() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, InsuranceInfoRecordToDictionary(), GetInsurancePrice(), GetInsuranceEndDates(), GetInsuranceState(), RemoveAll(), IsPrivateInsured(), Perpetuum.Services.Insurance (+14 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, GetValue(), GetOffset(), GetNearestMineralPosition(), GetTotalAmount(), SetValue(), OnUpdated() (+14 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, InitializeLookupsAsync(), EconomySinkRepository(), EquipmentSetRepository(), foreach(), OpenSettings(), Logout(), OnCurrentModeChanged() (+13 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, DamageToPlant(), areaAction(), CountPlantsInArea(), BuildLayerUpdatePacket(), while(), UpdateAreaFromPacket(), UpdateNatureCube() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_scan_mineral(), CalculateReward(), Visit_MissionTarget_RND_use_switch(), Visit_RandomMissionTarget() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, GetLockedEpByAccount(), GetEPData(), FreeLockedEp(), GetEpForActivityHistory(), GetActiveCharactersCount(), InsertExtensionRemoveLog() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, AddPackageItemsMergeAsync(), AddEquipmentSetThresholdsAsync(), AddLeaderboardRewardsAsync(), AddObjectivesAsync(), AddEquipmentSetsMergeAsync(), AddEquipmentSetMembersAsync() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, GetTransferEfficiency(), GetCycleTimeMs(), GetCoreTransferred(), GetItemWorkRangeOrDefault(), GetMiniDebugInfo(), GetCoreConsumption(), AddEffectsDebugInfo() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, GetUpdateDictionary(), DropLootToZone(), DropLootToZoneFromBase(), Factory(), ModifyConstructionLevel(), IsConstructionUp(), lock() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.19
Nodes (21): NewRobotDialog.xaml.cs, NewRobotDialog.xaml.cs, if(), Close(), PickPrototypeCategory_Click(), PickCategoryMain_Click(), PickCategoryInventory_Click(), PickCategoryLeg_Click() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, UpdateExpiredMissions(), SetMissionBonus(), SpawnStartItemsForConfigMissions(), UpdateExpiredBonus(), foreach(), HasCharacterRunningMissions(), GetOrCreateMissionInProgressCollector() (+13 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.10
Nodes (21): Item.cs, CreateWithRandomEid(), CheckOwnerCharacterAndCorporationAndThrowIfFailed(), ComputeHeight(), AddProperty(), BuildPropertiesDictionary(), return(), OnPropertyChanged() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, CheckSuccessAndFailMissions(), ChechBranchingMissionTargets(), InitGeoscanDocuments(), GetPeriodicMissions(), if(), InitArtifactInfos(), ResetMissionDataCache() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, Init(), return(), Update(), Perpetuum.Zones.PBS, IEnergyStateFactory, Exit(), GetCycleTimeMs() (+13 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (20): Channel.cs, IsOnline(), Perpetuum.Services.Channels, SendAddMemberToAll(), RemoveMember(), SetId(), SendMessageToAll(), SetAdmin() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, SelectPrimaryTarget(), ToAttackCombatDroneAI(), ReturnToHomePosition(), ToEscortCombatDroneAI(), WriteLog(), UpdateHostile(), Update() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, ToString(), TakeCollateral(), ToDictionary(), ToPrivateDictionary(), GetContainer(), CashInOnSubmit(), Expired() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, CreateWarmUpEnergyState(), AcceptVisitor(), CreateActiveEnergyState(), ToDictionary(), SendNodeUpdate(), SetOnlineStatus(), TakeOver() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, MissionHelper, InsertDynamicArtifacts(), InsertMissionTargetTypeToSql(), MissionAdvanceDockInTarget(), GetStandingData(), FindMissionOwnerByGuid(), ForEachTargetDoSomethingByType() (+12 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, CancelLock(), AddLock(), UnsubscribeLockEvents(), ResetLocks(), SetPrimaryLock(), SubscribeLockEvents() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.11
Nodes (19): Mission.cs, GetTypeRelatedExtensionBonus(), Init(), GetMissionAverageSeconds(), GetPossibleSuccessorMissionIds(), RandomMission(), Perpetuum.Services.MissionEngine.Missions, ToDictionary() (+11 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, CanKick(), CanSetRole(), CanInvite(), Perpetuum.Groups.Gangs, if(), HasRole() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, GetCharacter(), GetOwnerAsCharacter(), foreach(), CheckEnablerExtensionsAndThrowIfFailed(), Unpack(), StackMany() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, MessageSender(), if(), foreach(), lock(), MessageInfo, SendToOnlineCharacters() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, HasSteamApp(), GetSteamId(), DateTime(), GetSteamIdAsString(), SteamEncryptedAppTicket_BDecryptTicket(), SteamEncryptedAppTicket_BIsTicketForApp() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, RemoveItemsByCategoryFlags(), RemoveAll(), GetMaxReactorPlasmaPrice(), foreach(), GetMarketOrdersCount(), GetMarketOrdersInfo() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, DoHarvesting(), CreateBeam(), ConsumeAmmo(), catch(), Perpetuum.Modules, switch() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, UnregisterMapping(), Touch(), ToString(), switch(), DeletePortMapAsync(), GetAllMappingsAsync() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, UseRemoteChannel(), ProcessReleasedChannels(), ReleaseRemoteChannel(), Update(), GetRemoteChannelByUnit(), foreach() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, CheckFieldTerminalRange(), CheckContainer(), CheckContainerType(), CheckCombatState(), using(), OnCompleted() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, GetCapsuleDefinitionByPBSObjectDefinition(), for(), foreach(), DropLootToZoneFromBaseItems(), PushPlayersFromPosition(), if(), InsertPBSLog() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, OnDead(), OnConnectionCreated(), IsGoodHighwayTarget(), GetOutgoingLiveSegments(), OnConnectionDeleted(), GetConnectedHighwayTargets(), CreateActiveEnergyState() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, CubeAction(), Clone(), CorrectOnly(), Commit(), Perpetuum.Zones.Terrains, GrowPlantOnTile(), IsCloserThan() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, foreach(), Build(), FieldContainer(), CanRemoveIfEmpty(), SendLootListToLooters() (+11 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Update(), IsEmpty(), GetByDefinition(), ILootItemRepository, Get() (+10 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager(), UpdatePlayerState(), transaction(), using(), OnPlayerEnterZone(), IStrongholdPlayerStateManager (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, foreach(), BuildChatAnnouncement(), for(), BuildTopicFromState(), GetStateMessage(), HandleMessage() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, Perpetuum.Services.MissionEngine.MissionBonusObjects, MissionBonus(), return(), SaveToDb(), GetBonusTimeSeconds(), GetKey() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, IsInSameGang(), GetAttachedDisplayOrderForContainer(), GetAttachedDisplayOrderForNpc(), IsEveryNTurn(), OnTargetComplete(), IZoneMissionTarget, Log() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, ToHomeAI(), ToGatheringIndustrialDroneAI(), ToEscortIndustrialDroneAI(), Update(), ToAggressorAI(), if() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, OnCloneInventoryChanged(), NewRobotDialogViewModel(), OnCloneHeadChanged(), OnCloneChassisChanged(), SeedTranslations(), OnCloneSourceChanged(), SaveAsync() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, IInterzoneGroup, if(), GetRandom(), foreach(), GetId(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, IsSystemGenerated(), Builder(), GetWinnerCorporation(), if(), WithOverrideRelations(), WithOutpost() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, WithOk(), WrapToResult(), ToClient(), WithEmpty(), WithException(), ToOnlineCharacters(), ToAccount() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.11
Nodes (18): Npc.cs, HandleNpcDead(), GetTagger(), GetDebugInfo(), foreach(), for(), using(), UpdateUnitVisibility() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, AddAggregateValuesAsync(), foreach(), AddPrototypesAsync(), AddTechTreeAsync(), ExportAsync(), AddTechTreeNodePricesAsync() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, Max(), CosineInterpolate(), LimitWithFalloff(), LinearInterpolate(), unchecked(), while(), Perpetuum (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, Perpetuum.Units, RemoveDespawnEffect(), if(), IUnitDespawnHelper, UnitDespawnStrategy(), TryReApplyDespawnEffect() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, IsNPCSpawningOre(), GetNodesWithinRange(), GetNode(), HasMineral(), RemoveNode(), Perpetuum.Zones.Terrains.Materials.Minerals, Update() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, Check(), ClearGroundType(), Clear(), Equals(), UnHealPlant(), SetGroundType() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, GetFiles(), Exists(), FileSystem(), CreatePath(), CreateDirectory(), AppendAllText() (+10 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, VisitRandomMission(), VisitMission(), MissionRewardItemSelector(), MissionRewardCalculator(), Perpetuum.Services.MissionEngine.Missions, MissionStandingChangeCalculator() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, VisitSingleTileTerraformingOperation(), VisitBlurTerraformingOperation(), VisitLevelTerraformingOperation(), TryDoOperationAndCheckAffectedBySlope(), TerraformingOperationVisitor, Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, Update(), LootItem(), IsEmpty(), if(), GetByDefinition() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, TryAddNew(), OnSelectedCategoryNodeChanged(), OnFilterTextChanged(), OnIsLoadingChanged(), MatchesFilter(), TranslatedName(), RemoveRow() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, CheckReprocessCondition(), InsertProductionComponentsForRobotComponent(), DeleteComponentFromSql(), GetComponentAmountFromSql(), FindResearchKitDefinitionByLevel(), InsertComponentToSql(), SearchForAvailableComponents() (+9 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, WarmUpCycleWork(), PostCoreSubtract(), ToActiveState(), ToWarmUpState(), OnWarmUpCycle(), OnActiveCycle(), GetCoreDemand() (+9 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, QueryPrices(), GetRepairRatio(), Perpetuum.Services.ProductionEngine.Facilities, if(), RepairItems(), return() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, SetupEffect(), OnAction(), Perpetuum.Modules, RemoteControllerModule(), if(), CreateAndConfigureRcu() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, AspMvcAreaAttribute(), AspMvcActionAttribute(), HtmlElementAttributesAttribute(), ContractAnnotationAttribute(), BaseTypeRequiredAttribute(), HtmlAttributeValueAttribute() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.12
Nodes (17): Container.cs, RelocateItem(), if(), GetItems(), ReloadItems(), AddLogEntry(), catch(), foreach() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, Delete(), GetName(), GetFirstLevelChildrenByCategoryflags(), GetFirstLevelChildren_(), GetChildrenCount(), GetFirstLevelChildrenByOwner() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, Update(), FindSupportPosition(), Enter(), Exit(), FindNewSupportPositionAsync(), RunModules(), HasScreeningFriendly() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.12
Nodes (17): Market.cs, IsPlayerControlledMarketTax(), GetTaxChangeLogger(), if(), InsertVendorSellOrder(), using(), return(), PayOutToSeller() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, AStarLimited(), AStarFinder(), foreach(), for(), CompareTo(), Backtrace() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, LogActivation(), HandleSparkTeleportDevice(), HandleServerWideEpBooster(), if(), HandleRespecToken(), HandleRequest() (+9 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, KillOnDistance(), ForEachInCube(), GrowPlants(), if(), ValidatePlants(), SetPlantInfo(), SetBlockInfo() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, IsHostilePlayer(), IsFriendly(), IsHostile(), IsHostileFor(), UpdateVisibility(), UpdateUnitVisibility() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, GetMissionSpotsFromUnitsOnZone(), GetTerminalSpotsFromZone(), Init(), GetStaticObjectsFromZone(), GetAmountByType(), FromRecord(), CountSelectableByType() (+8 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, SendRunningMissionList(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, NpcPresenceExpired(), RunningMissionList(), MissionStartFromFieldTerminal(), FindMissionInProgress() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.12
Nodes (16): Flock.cs, SpawnAllMembers(), Perpetuum.Zones.NpcSystem.Flocks, OnMemberDead(), GetSpawnPosition(), RemoveAllMembersFromZone(), GetBehavior(), for() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, if(), Build(), Create(), AsRepackaged(), LootItem() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, WriteAllLines(), WriteAllBytes(), ReadAllLines(), MoveFile(), Perpetuum.IO, ReadAllBytes() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, ConsumeAmmo(), CalculateEp(), AddProperty(), catch(), OnAction(), DrillMineralEventInfo(), GenerateHeat() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, AddItem(), AcceptVisitor(), ToDictionary(), SetRandomName(), VolumeWrapperContainer, GetItems(), CheckSubmitConditionsAndThrowIfFailed() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, if(), for(), FastRandom(), Perpetuum, NextTimeSpan(), NextString() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, OnEnterZone(), if(), GetTargetUnits(), OnConnectionDeleted(), WriteLog(), PBSEffectSupplier (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, OnUpdate(), OnBeforeRemovedFromZone(), IsHostileFor(), OnUnitLockStateChanged(), SetTurretType(), Save() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, foreach(), FindRelicPosition(), DoGetRelicListDictionary(), for(), Stop(), ZoneRelicManager() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, Equals(), CleanValidSessions(), DoUpdate(), PlayerTimeout(), if(), GetHashCode() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, foreach(), DrawPixels(), DrawPassableInGreen(), DrawStringTopLeft(), for(), CreateAltitudeBitmap(), if() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, LootGeneratorItemInfo(), LoadIntrusionLootInfos(), LoadFlockLootInfosFromDb(), LoadNpcLootInfosFromDb(), foreach(), CreateNpcLootInfoFromRecord() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, ToString(), ReturnMarketItem(), Perpetuum.Services.MarketEngine, ToDictionary(), MarketOrder(), if() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, OreNpcSpawner(), GetNextWave(), GetHomePos(), if(), foreach(), ComputeFieldPercentConsumed() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, Delay(), CancelAfter(), ContainsIgnoreCase(), WhenAny(), ToPrintableXml(), return(), ReadAsMany() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, for(), DoExtractMinerals(), CreateBeam(), DrillMineralEventInfo(), catch(), while() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, CreateNewToSql(), WriteBody(), UpdateValidUntil(), UpdateOwnerToSql(), SetRegistration(), IsRegistered(), Delete() (+8 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_find_artifact(), Visit_MissionTarget_RND_kill_definition() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, if(), DynamicPresenceExtended(), foreach(), ExpiringPresence(), OnPresenceExpired(), OnFlockAllMembersDead() (+8 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, RunTestParallel(), LoadTerminalPositions(), Perpetuum.Services.MissionEngine, MissionResolveTester(), Init(), foreach() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, GetLayerTypes(), for(), Any(), SetAll(), LayerTypeFlags(), if() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, Reset(), Send(), Perpetuum.Zones, PutInt(), CreatePacketHeader(), if() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, IsAlive(), isLifeSpanExpired(), Init(), OnRemovedFromZone(), BuildAndAddToZone(), AbstractRelic, GetPosition() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, OnUpdate(), OnFlockAdded(), LoadFlocks(), OnFlockAllMembersDead(), SpawnRandomFlock(), RandomPresence() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, GetStateMessage(), foreach(), GetNpcDef(), GetNpcName(), BuildTopicFromState(), BuildChatAnnouncement(), Abbreviate() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, WithToken(), WithRadiusModifier(), WithRadius(), WithTargetSelector(), SetOwnerToSource(), Factory(), EnableModifiers() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, GetFacilityAndCheckDocking(), AddPBSBase(), Update(), Start(), return(), Stop() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.13
Nodes (15): Gate.cs, OnRemovedFromZone(), OnDamageTaken(), IsVisible(), OnEnterZone(), ToDictionary(), Rename(), PerpetuumException() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, RobotTemplatesView(), OnValidateClick(), OnStructuredEditClick(), Perpetuum.AdminTool.Views, OnReloadClick(), OnDiscardClick() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, DeactivateSpark(), ActivateSpark(), ConvertCharacterWizardSparkIdToSpark(), IsSparkUnlocked(), GetSpark(), GetUnlockedSpark(), GetUnlockedSparkData() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, ZoneUnitService, RemoveUserUnit(), RemoveUnit(), UpdateDefaultUnit(), AddUnit(), AddDefaultUnit() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, UpdateSinkWarning(), QueueSave(), RecalculateNowAsync(), ReloadAsync(), OnIsRecalculatingChanged(), LoadAsync() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, EntityRepository(), if(), foreach(), BuildTreeFromList(), Delete(), LoadAsync() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadObjectivesAsync(), LoadEquipmentSetsAsync(), LoadObjectiveCompletionAsync(), LoadLeaderboardRewardsAsync(), LoadAllSeasonsAsync(), LoadActiveLast7DaysAsync(), LoadActivityRatesAsync() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), ArgumentOutOfRangeException(), Equals(), ThrowIfZero(), ThrowIfNotNull(), ThrowIfTrue() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, Perpetuum.Zones.FieldEffectGenerators, SetDespawnTime(), OnUpdate(), if(), foreach(), GetTargetUnits() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, Perpetuum.Modules, UpdateProperty(), switch(), ConsumeAmmo(), if(), BlobEmissionRadiusProperty() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildDeleteTier(), BuildDeleteObjective(), BuildDeactivate(), BuildActivate(), BuildInsert(), BuildInsertLeaderboardReward(), BuildInsertObjective() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, SetDespawnTime(), Perpetuum.Zones.Teleporting, OnUpdate(), SetCooldownInterval(), ApplyTeleportCooldownEffect(), ApplyEffect() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, Perpetuum.Services.Sparks.Teleports, GetMaxSparkTeleportCount(), GetCostFromSparkTeleports(), GetSparkTeleportDescriptionInfos(), GetCostFromDescriptions(), Get() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, GetNextRelicType(), FindRelicPosition(), catch(), ForceSpawnRelicAt(), MakeRelic(), IsSpawnTooClose(), GetRelicListDictionary() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, CheckOneTileBySlope(), AreaTestProgramCodeSourceMethod(), CalculateSlopeByAltitude(), lock(), GetSlopeFromBuffer(), HandleRequest_real(), HandleRequest() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteFloatBytes(), WriteDecimal(), WriteArray(), WriteEscapedString(), WriteToken(), WritePosition(), WriteLong() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, IsAttributeName(), if(), GetLines(), IsEmail(), RemoveSpecialCharacters(), Perpetuum (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, GetActiveReinforcments(), ExpireWave(), FindSpawnPosition(), foreach(), CheckReinforcements(), CheckMessage() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, MatchesFilter(), Discard(), ExportTemplateAsync(), CanExport(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), OnFilterTextChanged() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, RemoveEffectsByType(), ProcessNewEffects(), RemoveEffectByToken(), RemoveEffectsByCategory(), Perpetuum.Zones.Effects, GetEffectsByCategory(), GetEffectByToken() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, foreach(), Exists(), CountNonEnabledDefinitions(), EntityDefaultReader(), GetEnablerAndRequiredExtensions(), GetAll() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, WeatherInfo(), Subscribe(), SetCurrentWeather(), Update(), GetCurrentWeather(), for() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, ReloadAsync(), OnSelectedRowChanged(), OnRowPropertyChanged(), Perpetuum.AdminTool.ViewModels, MatchesFilter(), catch(), FlocksViewModel() (+7 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, RobotTemplateRelationsViewModel(), ReloadAsync(), RemoveSelected(), ResolveTemplateName(), ResolveEntityName(), OnSelectedRowChanged(), catch() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, RelicInfo(), GetPosition(), GetLevel(), GetID(), Perpetuum.Services.Relics, ToDictionary() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, ToString(), GetHashCode(), OnPathFinderDebug(), FindPathAsync(), FindPath(), RegisterDebugHandler() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, GetAll(), GetStandingForCharacter(), Delete(), DeleteNeutralStandings(), foreach(), InsertStandingLog() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, OnEffectChanged(), OnEffectRemoved(), if(), Init(), OnApplyEffect(), ApplyCurrentEffect(), ActiveEnergyState() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, WriteStandingLog(), StandingInfo(), TryGetStanding(), ToDictionary(), Perpetuum.Services.Standing, GetReputationFor(), GetStandingLogs() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, AddMember(), RenameSet(), ReloadAsync(), RemoveThreshold(), RemoveMember(), Perpetuum.AdminTool.ViewModels, OnSelectedSetChanged() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, AddProperty(), if(), GetCleanDamages(), CalculateCleanDamages(), GetExplosionRadius(), GetPropertyModifier() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, SetRedeemed(), ToDictionary(), RedeemableItem(), GetNonRedeemedCampaignIds(), Perpetuum.Services.Relay, LoadRedeemableItemById(), ListGoodiePacks() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, Factory(), Build(), if(), SetDescription(), SelectTypeByZones(), SetId(), SetLandingSpot() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, SeasonRepository(), using(), if(), WITH(), VALUES(), TierDistributionRow(), return() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, GenerateNoise(), CreateMineralNode(), Generate(), FindStartPosition(), NormalizeNoise(), IsValid(), IsInRangeOfBaseOrTeleports() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, while(), OnDataContextChanged(), foreach(), InitializeComponent(), OnAddLanguageClick(), OnAddKeyClick(), TranslationsView() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, GetPublicCorporationHangarStorage(), GetTrainingDockingBase(), LoadUnitOrThrow(), GetStationService(), LoadUnit(), GetPublicContainer(), GetItemShop() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, SpreadDecorDelete(), SampleDecorEnvironment(), SetDecor(), SpreadDecorChanges(), InsertDecorSql(), Perpetuum.Zones.Decors (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, return(), Perpetuum.Groups.Alliances, IsMember(), IsCorporationMember(), LoadCorporationsFromDb(), PrivateAlliance (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, Update(), IsMember(), Insert(), Perpetuum.Services.Channels, HasMembers(), GetAllByCharacter() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonActivate(), SeasonAddLeaderboard(), Perpetuum.Services.Channels.ChatCommands, SeasonForceEnd(), SeasonCreate(), SeasonAddRate(), SeasonAddTier() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, IEscalatingFlocksReader, GetByPresence(), foreach(), GetFlocksForPresenceLevel(), GetMaxLevelForPresence(), EscalatingPresenceFlockSelector() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, JoinMember(), GangManager(), if(), Finish(), DisbandGang(), Perpetuum.Groups.Gangs (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, ToHomeAI(), SelectScreenFriendly(), Point(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, IsValidCoverPosition(), FindCoverPosition() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, Exists(), CalculateVolume(), EntityDefault(), TryGet(), ToString(), Perpetuum.EntityFramework (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, TerraformMultiModule(), switch(), OnAction(), SimpleTileTerraformingOperation(), PerpetuumException(), LevelTerraformingOperation() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, OnFilterTextChanged(), NpcLootViewModel(), MatchesFilter(), catch(), ResolveName(), Perpetuum.AdminTool.ViewModels, RemoveSelected() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, CreateRelicSpawnInfoFromRecord(), HasPosition(), GetPosition(), GetRate(), GetRelicInfo(), GetAll() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, Perpetuum.AdminTool.ViewModels, ModuleData, OnLegDefinitionChanged(), OnChassisDefinitionChanged(), OnHeadDefinitionChanged(), while(), SerializeSlots() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): Area.cs, ContainsInInnerCircle(), AddBorder(), Point(), Position(), Perpetuum, ToString(), IntersectsWith() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, GetAll(), Factory(), DeleteAll(), DeleteById(), Get(), MoveToFolderById() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, Delete(), AcceptVisitor(), if(), GravelConfiguration(), GravelRepository(), GravelLayer() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, FieldTerminal(), GenerateName(), GetFieldTerminalInfo(), GetPublicContainer(), if(), AcceptVisitor() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, ZoneEffectHandler(), OnZoneEffectAdded(), OnZoneEffectRemoved(), RemoveEffect(), Perpetuum.Zones.Effects.ZoneEffects, OnEnterZone() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.14
Nodes (14): Egg.cs, EndProgressBar(), AcceptVisitor(), CheckSummoners(), ClearSummoners(), Egg(), Validate(), UseItem() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, Perpetuum.Groups.Corporations, switch(), return(), GetFreelancerCorporation(), GetDockingBase(), GetBySchool() (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, for(), CreateWaveState(), CreateDelayState(), DynamicPoolPresence(), CreatePortalState(), Perpetuum.Zones.NpcSystem.Presences (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, InitStateMachine(), GrowingPresence(), foreach(), IGrowingPresence, if(), CreateAndAddFlock() (+6 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, DiscoverDevicesAsync(), NatDeviceNotFoundException(), foreach(), DiscoverDeviceAsync(), if(), Open.Nat (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, using(), IsValidPosition(), Perpetuum.Zones, ToWorldPosition(), UpdateCorporation(), IsTerrainConditionsMatchInRange(), FindPassablePointInRadius() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository(), LoadBasketAsync(), if(), LoadAgeBucketsAsync(), while(), LoadVelocityAsync() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, AnyMissionFromTheListRunning(), AddMissionInProgress(), Perpetuum.Services.MissionEngine.AdministratorObjects, GetMissionsInProgress(), MissionInProgressCollector, AnyMissionOfCategotryRunning() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, Factory(), DisplayMissionSpotsProcess(), DoBeams(), ArgumentOutOfRangeException(), CollectMissionSpots(), switch() (+5 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, CheckRequiredArgLength(), ChatCommand(), catch(), ZoneSetTilesControl(), SendMessageToAll(), if(), HandleLocalRequest() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, Open.Nat.Discovery, if(), foreach(), Discover(), CloseUdpClients(), Search() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, OnAction(), MiningProbeAccuracy(), ConsumeAmmo(), if(), GeoScannerModule(), CalculateValue() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, CreateDebugBeam(), CreateBeam(), CreateBeams(), CreateAlignedDebugBeam(), builderAction(), SendBeamsToPlayer() (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, Position(), IsWalkable(), if(), IsWalkableForNpc(), Perpetuum.Zones, GetPosition() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, Perpetuum.Zones.Intrusion, GenerateSpecimenProcessingItemList(), GetItemInfo(), IsInRangeOf3D(), IncrementPlayerScore(), AppendTopScoresToPacket(), while() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.29
Nodes (13): NewItemDialog.xaml.cs, NewItemDialog.xaml.cs, PickPrototypeCategory_Click(), PickCategoryMain_Click(), PickCalibrationAttribute_Click(), PickCalibrationCategory_Click(), PickAttributeMain_Click(), PickPrototypeAttribute_Click() (+5 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, DeleteDecor(), DeleteDecorSql(), DrawDecorEnvironment(), DecorObjectsToDictionary(), SpreadDecorChanges(), Perpetuum.Zones.Decors, Initialize() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, FindSpawnPosition(), foreach(), CheckMessage(), CleanupAllAttackers(), CheckState(), OnPresenceExpired(), GetNextWave() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, Perpetuum.RequestHandlers.Zone.Containers, InRange(), while(), if(), HandleRequest(), CheckContainerType() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, SaveAsync(), SeedTranslations(), NewItemDialogViewModel(), Perpetuum.AdminTool.ViewModels, LoadCloneAsync(), nameof(), OnCloneSourceChanged() (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, Perpetuum.Services.Relics, IsAlive(), GetPosition(), Init(), IRelic, GetRelicInfo() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, LoadRawTree(), GetFirstLevelChildrenByOwner(), GetName(), Insert(), LoadByOwner(), GetFirstLevelChildrenByCategoryflags(), GetChildrenCount() (+5 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, if(), LookingForHostiles(), foreach(), RecalculateMaxCombatRange(), CallingForHelp(), return(), SmartCreature() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.15
Nodes (13): Position.cs, Position(), IsInRangeOf2D(), IsWithinRangeOf2D(), TotalDistance2D(), Point(), GetUlongHashCode(), Equals() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, MatchesFilter(), catch(), ReloadAsync(), OnRowPropertyChanged(), PresencesViewModel(), Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.15
Nodes (13): PerpetuumBootstrapper.cs, TerrainFactory(), Start(), PerpetuumBootstrapper, Perpetuum.Bootstrapper, switch(), SteamManager(), GetContainer() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, AllianceRoleHistory(), AllianceNameOrNickTaken(), IsAnyRole(), GetAllianceInfo(), GetAllRoles(), GetAllianceEidByFractionString() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, ToString(), ToDictionary(), CalibrationProgram(), AcceptVisitor(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, if() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, UpdateUsedComponents(), ToDictionary(), SearchForAvailableComponents(), SpawnRequiredComponentsAdmin(), ToString(), ProcessComponentRequirement(), GetRequiredComponentsInfo() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, UpdateHolderCell(), TerrainUpdateNotifier(), Update(), UpdateGrid(), EnqueueNewUpdates(), foreach() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, while(), if(), ActiveLayer(), catch(), Update(), ProcessLayerActions() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.15
Nodes (13): SessionManager.cs, using(), IsOnline(), foreach(), Get(), Contains(), Start(), OnSessionRsaKeyReceived() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, LoadNicFlowAsync(), LoadCoveredMaterialsAsync(), LoadConfigAsync(), LoadDerivedMaterialsAsync(), LoadGatherBreakdownAsync(), switch(), LoadTradeListAsync() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, while(), IsUniqueCategoryFlags(), IsCategory(), IsCategoryExists(), Perpetuum, return() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, ProcessOverheat(), OverheatHandler(), lock(), Perpetuum.Robots, Increase(), ItemPropertyModifier() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, OnSubscribe(), Subscribe(), Unsubscribe(), Perpetuum.Reactive, OnError(), foreach() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, OpenMail(), if(), foreach(), NewMassMailCount(), ListFolder(), WriteToOutbox() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.15
Nodes (13): Area.cs, Clamp(), Area(), if(), FromRadius(), for(), Equals(), Distance() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, switch(), StartSending(), fixed(), CreatePacket(), Dispose(), ReceiveCallback(), OnDisconnected() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, LoadAsync(), AddItem(), DeletePackage(), BuildEnglishNameMap(), RemoveItem(), PackagesViewModel(), OnFilterTextChanged() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, Perpetuum.Host, CancelShutdown(), HostShutDownManager(), CreateShutdownTask(), if(), StopShutDown() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, using(), Update(), Insert(), Perpetuum.Zones.Terrains.Materials.Minerals, MineralNodeRepository(), NullMineralNodeRepository (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, Perpetuum.Groups.Corporations, LoadAll(), LoadAllianceRaces(), IsAllianceDefault(), LoadCorporationInfo(), GetPureCorpsByAlliance(), GetByAlliance() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, OnAction(), AddProperty(), ItemPropertyModifier(), if(), foreach(), SetupEffect() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, RemoveBasketItem(), if(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), RefreshAsync(), QueueSaveBasketItem() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, Factory(), CharacterWizardInfo(), DoTeleport(), CreateRewardItems(), TrainingExitStrategy(), switch() (+5 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, GetStarterMaster(), GetRandomIndustrialNpc(), GetRandomDummyDecoyOthers(), GetRelatedTemplate(), GetRelatedTemplateOrDefault(), GetRandomByMissionLevelAndRaceID() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, CorporationHangarRentInfo, AddItem(), AcceptVisitor(), PerpetuumException(), GetCorporationHangarRentInfo(), GetParentDockingBase() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, TryGet(), Perpetuum.EntityFramework, GetByEid(), GetByName(), GetDefinitionsByCategoryFlag(), IEntityDefaultReader (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, Perpetuum.Zones.Beams, Build(), IBeamBuilder, Beam(), WithVisibility(), WithTarget(), WithState() (+4 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, VisitTerraformingOperation(), Point(), Perpetuum.Zones.Terrains.Terraforming, Factory(), FeedbackTypeSelector, VisitLevelTerraformingOperation(), Update() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, HandleRequest(), if(), using(), RelocateItems, Perpetuum.RequestHandlers (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, Stop(), InitRelayManager(), Map(), InitGame(), ReleaseAllUpnp(), return(), if() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.17
Nodes (12): Damage.cs, foreach(), IDamageBuilder, Perpetuum.Modules.Weapons, WithAllDamageTypes(), WithDamages(), Damage(), Build() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, RefineQuery(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialMultiplier(), Refine(), RealMaxSlotsPerCharacter(), GetMaterialExtensionBonus() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, if(), MissionAgent(), GetConfigMissionsByCategoryAndLevel(), Init(), Perpetuum.Services.MissionEngine.Missions, foreach() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, if(), foreach(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, GetMostValuableTarget(), IndustrialValueManager, ToDebugString() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, FindSpawnPosition(), CheckTimer(), foreach(), SetSpawnDelay(), IsValidSpawnPosition(), RunTask(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, GetOrThrow(), return(), GetMaximumProbeAmount(), Perpetuum.Groups.Corporations, GetProximityProbeEids(), Get() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, ToVector2(), IsInRange(), return(), OffsetInDirection(), Perpetuum, GetNearestPoint(), FloodFill() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, if(), GetServerInfo(), Deserialize(), ServerInfoManager(), Serialize(), IServerInfoManager (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.17
Nodes (12): Presence.cs, ToString(), OnFlockNpcCreated(), Perpetuum.Zones.NpcSystem.Presences, LoadFlocks(), ToDictionary(), RemoveFlock(), FlockFactory() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, IsUnitWithCategoryInRange(), GetUnitsWithinRange2D(), GetUnits(), IsAnyConstructibleWithinRadius2D(), IsOverlappingWithCategory(), GetUnitOrThrow(), GetBuildingsDictionaryForCharacter() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, AddItemInfo(), AddEntityInfo(), Visit(), Perpetuum.RequestHandlers, HandleRequest(), InfoBuilder() (+4 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, SendTerrainData(), SendBeamIfVisible(), SendPacket(), SendBeam(), ResetLogoutTimer(), Perpetuum.Zones (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, GetVisibleUnits(), GetVisibility(), GetUnitsWithinRange2D(), foreach(), UpdatePlayerVisibility(), IsInRangeOf3D(), IsDetected() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, SetRenewRequired(), Perpetuum.Modules.EffectModules, RemoveEffect(), if(), OnApplyingEffect(), Update() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, SendWelcomeMailBeginTutorial(), NewMailCount(), OpenMail(), MoveToFolder(), Perpetuum.Services.Mail, DeleteFolder(), DeleteMail() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, HandleRequest(), if(), using(), UnstackAmount, Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, Update(), RemovePlayer(), Perpetuum.Zones, QueueItem, ProcessQueue(), ProcessQueueAsync(), foreach() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, while(), LoadTop10Async(), LoadTotalNicAsync(), Perpetuum.AdminTool.Economy, LoadTop10CorpAsync(), LoadAsync() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, GetSpecificMappingAsync(), for(), GetExternalIPAsync(), GetAllMappingsAsync(), Touch(), RegisterMapping(), ReleaseSessionMappings() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, GetOrLoadParentEntity(), AcceptVisitor(), Ammo, if(), GetParentRobot(), ModifyFalloff() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, CreateInteractionBeam(), CanUseAndCheckError(), catch(), AcceptVisitor(), Update(), IsInAlarmSwitchRange(), GetUseResult() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, CheckContainerType(), CheckActiveModules(), CheckCombatState(), UnequipAmmo, if(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, ArgumentOutOfRangeException(), DrawOneCategory(), DrawEllipseOnPoint(), DrawMissionTargetLog(), while(), switch(), SendBitmapFinished() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, SetNetworkVisibleOnTerritoryMap(), SetDockingBaseVisibleOnMap(), NetworkMapVisibility(), Perpetuum.Zones.PBS, PBSTerritorialVisibilityHelper(), OnSave() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, return(), OnLoadFromDb(), ReloadItems(), Perpetuum.Groups.Corporations, if(), CorporateHangarFolder (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, while(), if(), GetCells(), GetCellCoordIndex(), Grid(), GetCell() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, ToString(), if(), foreach(), ReadAll(), MineralConfigurationReader, IMineralConfigurationReader (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, UpdateUnitVisibility(), OnUpdate(), OnUnitLockStateChanged(), Perpetuum.Zones.RemoteControl, OnAggression(), IsHostileFor(), AcceptVisitor() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, SetDespawnTime(), SendDeviceCreated(), OnDeviceDead(), OnUnitsFound(), ReloadRegistration(), IsAllProbesVisible(), GetMaxRegisteredCount() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetRequiredExtensions(), GetExtensionName(), GetExtensionPrerequireTree(), GetPrerequiredExtensionsOf(), GetExtensionsByAggregateField(), GetExtensionIDByName(), Extension() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, DirectClear(), Clear(), StackFSM, Perpetuum.StateMachines, Pop(), Push() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, HasFlag(), AppendToPacket(), Unit, return(), ToString(), SetFlag() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, EnqueueLayerUpdates(), CancelLogout(), SendPacket(), ResetLogoutTimer(), SendBeam(), SendBeamIfVisible() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, RawSqlChange(), BuildInsertSet(), Perpetuum.AdminTool.EquipmentSets, BuildUpsertThreshold(), BuildRenameSet(), BuildDeleteMember() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, ToDictionary(), MissionStandingChange(), Perpetuum.Services.MissionEngine.Missions, MissionStandingRequirement(), MissionReward(), MissionIssuer() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, GetAllActivePresences(), GetActivePresence(), for(), Perpetuum.Zones.NpcSystem.SapAttackers, if(), HasActivePresence() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, GetAsUnit(), Equals(), DeleteFromDb(), DebugDictionary(), return(), ToDictionary(), Perpetuum.Zones.PBS.Connections (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, Initialize(), GetConstructionRadius(), CheckDefinitionRelatedConditionsOrThrow(), catch(), Perpetuum.Zones.PBS, OnEnterZone(), OnRemovedFromZone() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, GetValue(), Contains(), GetStepper(), default(), DataRecordStepper(), valueFactory(), Perpetuum.Data (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, SendHandshakeAsync(), Perpetuum.Network, SendHandshake(), Send(), SendAsync(), if() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, DisbandGang(), CreateGang(), ChangeLeader(), RemoveMember(), GetGangByMember(), Perpetuum.Groups.Gangs (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, ToString(), for(), GetHashCode(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, IsRoamingPosition(), FindSpawnPosition(), while() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, ValidateSelectedPoints(), foreach(), CreateValidator(), TargetSelectionValidator(), LoadAllValidators(), ITargetSelectionValidator (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, TrySpawnRift(), IN(), Perpetuum.Services.RiftSystem, ToString(), IsExcluded(), GetExclusionCategories(), foreach() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, Start(), TakeSnapshotAsync(), Stop(), Perpetuum.Services.Economy, TakeSnapshot(), if() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, GetDebugInfo(), CreateWarmUpEnergyState(), CreateActiveEnergyState(), AcceptVisitor(), Perpetuum.Zones.PBS.ProductionNodes, GetLevelIncrease(), IsContributing() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, ToString(), ToDebugString(), ToDictionary(), ToPropertyModifier(), Perpetuum.Items, foreach(), AppendToPacket() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, using(), if(), HandleRequest(), ChangeAmmo(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, Perpetuum.AdminTool.Views, OnRemoveClick(), OnReloadClick(), OnShowFlocksClick(), OnSaveClick(), OnAddClick() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, ResumeProduction(), if(), PauseProduction(), ProductionInProgressRepository(), ProductionInProgress(), GetAllByFacility(), Delete() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, GetWallHealerRadius(), GetWallHealerCycleTime(), CreateDeployableItem(), OnUpdate(), Initialize(), OnEnterZone(), Kill() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToClient(), SendToAll(), SendToCharacters(), SendToCharacter(), SendToAccount(), Perpetuum (+4 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, GetStandingsList(), GetStandingLogs(), GetReputationFor(), SetStanding(), WriteStandingLog(), ReloadStandingForCharacter() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, InitializeComponent(), FindParentEntitiesVm(), EntityDetailView(), Perpetuum.AdminTool.Views, OnPickCategoryClick(), OnDiscardClick(), OnSaveClick() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, FillModuleActivators(), ComputeRetreatDistance(), ComputeRetreatDestination(), Enter(), ToAggressorAI(), WriteLog(), Update() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.18
Nodes (11): SAP.cs, foreach(), BroadcastSAPInfoPacket(), ExtendTimerOnce(), if(), OnRemove(), SAPPlayerInfo(), SendSAPPlayerInfoPacketToPlayer() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, ToString(), if(), Perpetuum, return(), ToDictionary(), FromDbDataRecord() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, BlobEffectProperty(), ApplyBlobPenalty(), UpdateBlob(), Perpetuum.Zones.Blobs, if(), Update() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, PrivateCorporation(), return(), CanTransfer(), LogTransaction(), if(), GetMemberRole(), PerpetuumException() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, ToArea(), while(), ToString(), Perpetuum.Collections.Spatial, IsNeighbouring(), GetNeighbours(), Area() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), Perpetuum.Services.TechTree, GetLogEventRecords(), LogEventBase(), Perpetuum.Log (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Update(), Perpetuum.Services.Channels, Insert(), Get(), GetAllByCharacter(), IChannelMemberRepository (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, InitConnected(), if(), GetPricePerSecond(), GetStorage(), GetDockingBase(), foreach(), return() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, if(), CombatLogger(), Expired(), Factory(), catch(), Save() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Remove(), Perpetuum.Zones.Beams, Subscribe(), if(), BeamService(), foreach() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, InsertStandingLog(), IStandingRepository, InsertOrUpdate(), Perpetuum.Services.Standing, GetStandingForCharacter(), Delete() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, return(), GetHashCode(), Perpetuum.EntityFramework, if(), Equals(), ToDictionary() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, ConvertEnumerableStringObject(), ConvertInt(), ConvertLong(), foreach(), ConvertIntArray(), ConvertFloat(), switch() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, GetTimeSpan(), CreateRelicZoneConfigFromRecord(), GetMax(), RelicZoneConfigRepository(), RelicZoneConfig(), Perpetuum.Services.Relics (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, while(), using(), GetTargetPlantType(), PerpetuumException(), Perpetuum.Zones.PlantTools, Deploy(), foreach() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, AddOwnerIncome(), using(), IntrusionHelper, DoSiegeCorporationSharePayOutAsync(), foreach(), GetMySitesLog() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, LoadFromClone(), HasDuplicateIngredients(), Initialize(), if(), foreach(), Perpetuum.AdminTool.NewItem (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, RemoteChannelDeactivated(), IsHostilePlayer(), Perpetuum.Zones.RemoteControl, OnBeforeRemovedFromZone(), OnUpdate(), SetBandwidthUsage(), Scoop() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, SubmitMore(), using(), Update(), Start(), Perpetuum.Zones.PBS, HighwaySegmentInfo, BoundingArea() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, Perpetuum.Zones.Environments, Position(), Tile, ListEnvironmentDescriptions(), SampleEnvironment(), ToPosition(), CollectBlockingHeight() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, FindSpawnPosition(), CompareTo(), FindNextRoamingPosition(), TryGetMinSlope(), ToString(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, TryGetMaxHomeRange() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, SendModuleStateToPlayer(), AddProperty(), ActiveModule(), ModifyValueByOptimalRange(), if(), HandleOffensivePVPCheck(), IsInRange() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, BuildInsertPackageWithItems(), BuildDeletePackage(), BuildInsertPackage(), BuildInsertPackageItem(), BuildDeletePackageItem(), foreach() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, Perpetuum.Zones.Scanning.Modules, ScanItems(), Visit(), foreach(), BuildScanResultPacket(), ContainerScannerModule (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, OnPropertyChanged(), GetEnumerator(), GetUpdatedProperties(), if(), Add(), Get() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.18
Nodes (11): Presence.cs, Presence(), OnFlockAdded(), OnFlockRemoved(), Log(), OnUpdate(), foreach(), CreateAndAddFlock() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, foreach(), DropLootFromSecondaryDefinitionToZone(), AttachToUnit(), HandleMissionEvent(), if(), OnHandleMissionEvent(), ProgressCounter() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, Perpetuum.Services.RiftSystem, ZoneRiftConfig(), ZoneRiftConfigRepository(), GetZoneConfig(), ZoneRiftConfigReader(), GetForZone() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, AsyncProcess(), AsTimed(), ToAsync(), CompositeProcess(), if(), TimedProcess() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, ChannelLogger(), MemberLeft(), IChannelLogger, MemberJoin(), if(), Log() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, RollNextSpawnTime(), RefreshBeam(), Perpetuum.Services.Relics, MakeRelic(), GetNextRelicType(), for() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.18
Nodes (11): Module.cs, ToDictionary(), GetPropertyModifiers(), ParentIsPlayer(), SimulateRobotPropertyModifiers(), Perpetuum.Modules, AcceptVisitor(), UpdateProperty() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI(), Update(), ReturnToHomePosition(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI(), ToAggressorAI() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, ToDictionary(), TryCollectCoreConsumption(), PostCoreSubtract(), Perpetuum.Zones.PBS.ArmorRepairers, GetChargeAmount(), OnEnterZone(), OnUpdate() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.35
Nodes (11): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, Perpetuum.Services.Insurance, if(), catch(), InsurancePriceRefreshService, Start(), Stop() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, CombatTargetSelectionStrategy(), TryInvokeStrategy(), TargetWithinOptimal(), Perpetuum.Zones.NpcSystem.TargettingStrategies, primaryLockSelectionStrategy(), TargetPropagatedPrimary(), TargetMostHatedOrClosest() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, OnError(), Perpetuum.Modules, SetupEffect(), OnAction(), if(), AcceptVisitor() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, HarvestPlant(), PlantHarvester(), PerpetuumException(), if(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, switch() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, ToDebugString(), ThreatManager, foreach(), if(), GetOrAddHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, ToDictionary(), Update(), while(), foreach(), InsertAndGetIdentity(), Insert() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, LoadNicOutLast30Async(), LoadActivePlayerCountAsync(), LoadInsuranceCoverageAsync(), LoadAsync(), if(), while() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, OnTestClick(), PwdBox_PasswordChanged(), OnCancelClick(), Perpetuum.AdminTool.Views, OnSaveClick(), if() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, AcceptVisitor(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), if(), OnEnterZone(), OnRemovedFromZone() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, TryGet(), Perpetuum.Services.ExtensionService, GetAll(), GetEnumerator(), if(), GetLevel() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, _updater(), Update(), Start(), AnonymousProcess(), foreach(), CompositeProcess() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, Perpetuum.Groups.Corporations, IsAnyRole(), SetRole(), HasAllRoles(), ClearRole(), CleanUpHangarAccess(), GetRelatedRemoveAccess() (+3 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, foreach(), AddProcess(), Start(), RemoveProcess(), Perpetuum.Threading.Process, RemoveFirstProcess() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, ReadXmlResponse(), Open.Nat.Upnp, lock(), switch(), UpnpNatDeviceInfo(), IsValidClient(), CreateUdpClients() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, PerpetuumServerService2(), catch(), Perpetuum.ServerService2, if(), ExecuteAsync(), StartServer() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, Perpetuum.Services.Looting, LootGenerator(), SplittableLootGenerator(), GetInfos(), Generate(), foreach() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, ItemScoreSum(), BuildComponents(), CreateFromDictionary(), RobotTemplateFactory(), OnValidate(), OnBuild(), Perpetuum.Items.Templates (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, UpdateMemberRole(), UpdateLeader(), Insert(), Update(), Perpetuum.Groups.Gangs, GetGangIDByMember(), DeleteMember() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, ContainsEffect(), Remove(), if(), foreach(), OnEffectChanged(), EffectHandler(), Update() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, Multiply(), AppendToPacket(), AddToDictionary(), ArgumentOutOfRangeException(), Add(), Perpetuum.Items, ResetToDefaultValue() (+3 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, while(), OnRemoveClick(), OnReloadClick(), Perpetuum.AdminTool.Views, OnSaveClick(), InitializeComponent() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, DeleteFromDb(), ContainerLocator, switch(), Init(), Insert(), Perpetuum.Services.MissionEngine.MissionStructures, GetIssuerCorporationByCategory() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.18
Nodes (11): Egg.cs, Exit(), AddSummoner(), BeginSummonState(), Enter(), WaitForSummonersState(), if(), Update() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, HunterDrone(), GetVisibleUnits(), UpdateUnitVisibility(), IsInRangeOf3D(), IsDetected(), Perpetuum.Zones.RemoteControl (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, GetBySteamId(), GetAll(), Insert(), GetAccessLevel(), Perpetuum.Accounting, Update(), return() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, WriteReportByType(), if(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, switch(), GetColorBySpotType(), DrawEllipseOnPoint() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, foreach(), CreateSocketsAndAddGateways(), Discover(), catch(), IsSearchAddress(), if() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, RawSqlChange(), foreach(), ComputeDeleteChanges(), if(), Perpetuum.AdminTool.Editing, BuildStatChanges() (+3 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Update(), DeleteByID(), Perpetuum.Items.Templates, GetAll(), Insert() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, IsWallConditionsMatch(), IsWallAmountMatch(), PlantSeedDeployer(), PutPlantOrThrow(), PlaceConcreteOrThrow(), IsPositionValidForPlantingOrThrow(), if() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): Layer.cs, SetArea(), Perpetuum.Zones.Terrains, fixed(), GetValue(), GetArea(), if(), CopyFromStreamToArea() (+2 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, GetNodes(), GetItems(), for(), Remove(), TryAdd(), Perpetuum.Collections.Spatial (+2 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, while(), TerraformHandler(), SendAffectedPositions(), DequeueTerraformingOperations(), ProcessAffectedPositions(), if(), foreach() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, HandleRequest(), BackgroundProcess(), catch(), foreach(), Perpetuum.RequestHandlers.Markets, MarketModifyOrder() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, LoadFromClone(), foreach(), AddRow(), Initialize(), HasDuplicates(), ExtensionPickItem() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, lock(), TradeAccept(), if(), Perpetuum.RequestHandlers.Trades, using(), catch() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, if(), foreach(), HasDuplicateConfigColumns(), AddConfigRow(), Perpetuum.AdminTool.NewItem, RemoveConfigRow() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, SetGang(), GetUnit(), Perpetuum.Zones, GetPlayer(), IZone, RemoveUnit() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, Perpetuum.AdminTool.Entities, EntityDefaultRow(), EntityDefaultSnapshot, OnIsQueuedChanged(), CreateNew(), OnPropertyChanged() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnRollbackTransaction(), foreach(), if(), OnEnlistTransaction(), OnCompletedTransaction(), Entity(), OnPropertyChanged() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, ApplySnapshot(), CreateNew(), OnIsQueuedChanged(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Templates, OnPropertyChanged() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, OnError(), CanApplyEffect(), AddProperty(), OnApplyingEffect(), if(), RemoteSensorBoosterModule() (+2 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Delete(), foreach(), Perpetuum.Zones.ZoneEntityRepositories, Insert(), UserZoneUnitRepository(), if() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, OnReceived(), OnHandleSocketException(), Disconnect(), catch(), OnProcessReceivedRawData(), if(), while() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, foreach(), AddProperty(), AcceptVisitor(), Perpetuum.Modules, OnError(), OnAction(), ModifyValueByReactorRadiation() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, Vector2(), ToPosition(), SqrDistance(), foreach(), Position(), GetNeighbours(), if() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, Dispose(), Beam(), BeamExpiredCallback(), BeamBuilder(), NewBuilder(), Perpetuum.Zones.Beams (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonLeaderboardReward, Perpetuum.Services.Seasons, SeasonActivityRate, Season, SeasonCharacterPoints, SeasonPackageItem (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnCommitClick(), OnLogoutClick(), OnOpenSettingsClick(), MainWindow() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, using(), PackItems(), HandleRequest(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, if(), ProductionLine(), return(), LoadByProductionId(), IsActive(), GetDecalibratedEfficiencies(), CalculateDecalibrationPenalty() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SendAttackAlert(), SendNodeUpdate(), SetToDeconstruct(), SetOnlineStatus(), OnOrphanedStateChanged(), if(), ForceDeconstruct() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, RemoveAggModRow(), foreach(), LoadFromClone(), Perpetuum.AdminTool.NewItem, Initialize(), AddModPropertyRow() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, foreach(), AttributeFlagsCatalog(), Describe(), Bit(), IsSet(), Perpetuum.AdminTool.Entities (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, GetWallet(), CharacterWalletHelper(), AddToWallet(), Perpetuum.Accounting.Characters, walletFactory(), SubtractFromWallet() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, SetItemName, using(), HandleRequest(), Perpetuum.RequestHandlers, CheckFieldTerminalRange() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, ExpireWave(), CheckState(), CheckReinforcements(), CheckMessage(), GetNextWave(), GetActiveReinforcments(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, UnpackItems(), using(), HandleRequest(), Perpetuum.RequestHandlers, CheckContainerType() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, foreach(), AttachListener(), while(), Perpetuum.Services.EventServices, Update(), Stop(), Start() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, Perpetuum.Zones.PBS.DockingBases, OnUpdate(), SetDeconstructionRight(), JoinChannel(), AuthorizedCorpOfficers(), IsDeconstructAllowed(), foreach() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.20
Nodes (10): Flock.cs, AddMember(), OnNpcCreated(), if(), Log(), OnAllMembersDead(), Flock(), LootGenerator() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, SetupEffect(), Perpetuum.Zones.Effects, SetCorporationEid(), CorporationEffect, if(), OnRemoved() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, UpdatePrimaryTarget(), while(), UpdateHostiles(), BuildPath(), CombatAI(), SetLockForHostile(), ProcessHostiles() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, CleanBlockingByDefinition(), BlockingInfo(), DrawEnvironmentByDefinitionAndPosition(), ZoneExtensions, Perpetuum.Zones, DrawEnvironmentByUnit(), DrawEnvironmentForDecor() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetSlotExtensionBonus(), catch(), GetInsuranceDays(), GetFeeExtensionBonus(), GetFacilityInfo(), RealMaxSlotsPerCharacter(), Perpetuum.Services.ProductionEngine.Facilities (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, UpdateRelatedProperties(), BuildPropertiesDictionary(), InitProperties(), CamouflageUpdate(), CheckCpuForModule(), CheckPowerGridForModule(), CamouflageBonus() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, PerpetuumException(), CreateMessageToClient(), if(), using() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, GetCharacterFromEncryptedTicket(), Encrypt(), CreateAndEncryptFor(), using(), ZoneTicket(), TryDecrypt() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, while(), Traverse(), GetHashCode(), ToString(), GetEnablerExtension(), Perpetuum.Services.TechTree, ToDictionary() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, catch(), SetTurretType(), Perpetuum.Zones.RemoteControl, OnUpdate(), Save(), IsHostileFor(), OnBeforeRemovedFromZone() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, GetAll(), foreach(), Perpetuum.Zones, ToDictionary(), ZoneConfigurationReader(), ToString() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, ResetDynamicDespawnTimer(), ToString(), RemoveFlock(), OnFlockAdded(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, OnFlockAllMembersDead(), OnSpawned() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, OnSummonSuccess(), Perpetuum.Zones.Eggs, AcceptVisitor(), AreaBomb, IsHostileFor(), Initialize() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, SendVolunteerStatusToMembers(), GetExpiredVolunteers(), GetVolunteer(), IVolunteerCEOService, Perpetuum.Groups.Corporations, ClearVolunteer() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, OnPropertyChanged(), ScoringModeOption(), IsCategoryMatch(), ObjectiveFilterOption(), if(), ActivityTypeOption(), catch() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, AddProperty(), AcceptVisitor(), SetupEffect(), switch(), UpdateProperty(), Perpetuum.Modules.EffectModules (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, Sender(), SendAllPresetsToCharacter(), GetFittingPresetRepository(), Perpetuum.RequestHandlers.FittingPreset, if(), HandleRequest() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, UpdateRelics(), using(), RefreshBeam(), while(), SpawnRelic(), foreach(), AddRelicToZone() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Decrypt(), Perpetuum, Crypt(), Encrypt(), for(), lock() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, Dispose(), Write(), Perpetuum.Threading, if(), Read(), ReadLock() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, DeleteArtifactsByMissionGuid(), DeleteArtifact(), ArtifactRepository(), GetArtifactInfo() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, IsSelected(), GetOrLoadRobotForCharacter(), if(), GetRobot(), RobotHelper(), Perpetuum.Robots (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, Flush(), catch(), FileLogger(), Factory(), if(), Perpetuum.Log.Loggers (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetOriginalDefinitionFromPrototype(), GetItemReserchLevelByCalibrationProgram(), IsPrototypeDefinition(), GetPrototypePair(), GetProductionPriceModifier(), IsItemResearchable(), GetProductionDuration() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, RelayInfo, RelayInfoBuilder(), Perpetuum.Services.Relay, ToDictionary(), Factory(), ConfigOnlyAllowAdmins() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, AddChild(), CheckLoadableAmmo(), ClearChildren(), InitAmmo(), Perpetuum.Modules, VisitAmmo(), GetAmmo() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, Perpetuum.Bootstrapper.Modules, StrongholdPlayerStateManager(), if(), foreach(), Load(), WeatherEventListener() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, OnReloadClick(), InitializeComponent(), OnAddThresholdClick(), OnFirstLoaded(), OnAddMemberClick(), if() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, OnNewEntityClick(), OnApplyCategoryClick(), EntitiesView(), InitializeComponent(), OnCategoryTreeSelectedItemChanged(), OnReloadClick(), Perpetuum.AdminTool.Views (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, SetBalance(), OnCommited(), PerpetuumException(), if(), OnBalanceUpdating(), Perpetuum.Accounting (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Update(), GetCommon(), Insert(), GetAllByCharacter(), Perpetuum.Services.Sparks.Teleports, GetAllByDockingBase(), Get() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, Perpetuum, GetDefaultValue(), GetFormula(), if(), IsPublic(), AggregateFieldExtensions() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, Perpetuum.Data, CreateTransactionAsync(), CreateTransaction(), DbQueryFactory(), action(), TransactionScope() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, CreateTeleportDescriptionFromRecord(), UpdateActive(), Perpetuum.Zones.Teleporting, TeleportDescriptionRepository(), Insert(), in() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Perpetuum, IRepository, Update(), Insert(), Get(), GetAll() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, SetCurrentTargetOrder(), Init(), Perpetuum.Services.MissionEngine.Missions, GetRunningMissionsSql(), foreach(), LoadZoneTargets(), CreateFromRecord() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.20
Nodes (10): Item.cs, if(), StackTo(), GetBasePropertyModifier(), UpdateAllProperties(), Unstack(), CanStackTo(), AddPropertiesToDictionary() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, TryAddKey(), TryAddLanguage(), Save(), UnusedLanguages(), while(), Perpetuum.AdminTool.Translations, InvalidOperationException() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, GenerateFakeInfoByChoosenPosition(), foreach(), PickClosestTerminalForProduction(), GenerateFakeInfoForFetch(), PickClosestMissionLocation(), MissionTargetSuccessInfoGenerator(), if() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, RemoveBonus(), ToDictionary(), Perpetuum.Services.MissionEngine.MissionBonusObjects, MissionBonusCollector, GetBonusWithConditions(), AddBonus() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, PaybackReward(), DeleteFromDb(), if(), PaybackHalfCollateral(), PaybackCollateral(), GetLocalPublicContainer(), TransportAssignment() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, HandleRequest(), SetRadiusOnTeleports(), ZoneCreateTerraformLimit, if(), Perpetuum.RequestHandlers.Zone, for() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, Perpetuum.Data, using(), SetParameters(), return(), Timeout(), DbConnectionFactory(), CommandText() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, Perpetuum.Zones.Scanning.Scanners, if(), GetRandomModifier(), Visit(), CalculateTime(), BuildReinforcePacket() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, GetSpreadingBasedWinnerPlantType(), for(), GetPlantRule(), foreach(), GetPlantInfoForClient(), Perpetuum.Zones.Terrains.Materials.Plants (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, for(), AppendInt(), AppendGuid(), BinaryStream(), AppendByteArray(), AppendLong(), ReadBytes() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, ProcessQueue(), Start(), Stop(), StopAndDispose(), Perpetuum.Players, foreach(), EnqueueMove() (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, WarmUpCoreState(), IsHostileCorporation(), if(), IsHostile(), OnUpdate(), PBSTurret(), EnergyStateFactory() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, ToDictionary(), Perpetuum.RequestHandlers, if(), ZoneSector, LoadAll(), HandleRequest() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, if(), return(), Profiler, Perpetuum, for(), action() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, if(), GetFinishedPeriodicMissions(), GetFinishedAndLastMissions(), GetSuccessfullyFinishedMissions(), AddToFinishedMissions(), FinishedMissionsClearCache() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, using(), Update(), MarketCleanUpService(), CleanUp(), if(), foreach() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, Ice(), ExtensionPointActivator(), CreditActivator(), Activate(), SparkActivator(), PerpetuumException() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, ToDictionary(), SetOnlineStatus(), Perpetuum.Zones.PBS.EnergyWell, GetDebugInfo(), OnInsertToDb(), OnUpdateToDb(), OnLoadFromDb() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, catch(), UnregisterMapping(), PmpNatDevice(), ToString(), RegisterMapping(), Open.Nat.Pmp, GetSpecificMappingAsync() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, ToLong(), ToInt(), ToIntArray(), while(), Perpetuum.AdminTool.Templates, LoadAllAsync() (+2 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, Perpetuum.Modules, RemoteArmorRepairModule(), OnAction(), AcceptVisitor(), if(), OnRepair() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, CreatePortMapAsync(), CreatePortMapListen(), DeletePortMapAsync(), InternalCreatePortMapAsync(), while(), MappingException(), NotSupportedException() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, ArgumentOutOfRangeException(), Perpetuum.Bootstrapper.Modules, if(), TerrainsModule, Load(), switch() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, using(), SparkTeleportUse(), PerpetuumException(), Perpetuum.RequestHandlers.Sparks, CheckExtensionLevelAndThrowIfFailed(), if() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, GetIndustrialCorpByAlliance(), GetAllDefaultCorporationEid(), GetAllianceEidByRace(), if(), GetAllianceEidByPostFix(), SelectOpposingAlliance(), LoadAllianceInfo() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, if(), AutoMarketConfigViewModel(), LoadAsync(), foreach(), catch(), QueueSave() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, switch(), using(), Perpetuum.RequestHandlers.Markets, MarketAddCategory(), HandleRequest(), foreach() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, foreach(), SendStandingDataChangedToHosts(), StandingsHolder(), StandingHandler(), SetStanding(), OnStandingUpdated(), GetOrAddStandingHolder() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, AcceptVisitor(), PBSActiveObjectAction(), PBSCoreTransmitter(), if(), ToDictionary(), Perpetuum.Zones.PBS.CoreTransmitters (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, switch(), ProductionLiveComponent, ToDictionary(), Perpetuum.Services.ProductionEngine, EffectiveAmount(), IsSkipped() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, using(), DirectMessenger(), HandleMessage(), NpcChatEcho(), Perpetuum.Services.EventServices, if() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, VisitTerraformingOperation(), ProcessAreaHelper(), if(), DoTerraform(), FillBufferWithCurrentAltitude(), Prepare(), return() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, IntrusionSiteInfo(), SaveToDb(), ToDictionary(), SetOwner(), if(), Perpetuum.Zones.Intrusion (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, if(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSMakeConnection, foreach(), catch() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.22
Nodes (9): Gate.cs, DeleteAndCleanUp(), OpenOrClose(), if(), UseGateWithCharacter(), HasAccess(), Gate(), using() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, SetData(), Perpetuum, PerpetuumException(), ToString(), foreach(), Create() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, GetHashCode(), EffectToken(), Equals(), Perpetuum.Zones.Effects, ToString(), NewToken() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, WriteRegistersToDb(), Perpetuum.Zones.ProximityProbes, GetRegisteredMembers(), ClearMembersFromSql(), DeleteRegisteredMembers(), foreach() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, foreach(), MembersCount(), Perpetuum.Zones.NpcSystem.Flocks, SpawnAllMembers(), GetMembers(), GetFlock() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, TensionedEaseInEaseOut(), Vector2(), ReverseTensionedEaseInEaseOut(), DistanceFromLineSegment(), DirectionTo(), DistanceFalloff(), DirectionToVector() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, CreateEffect(), UpdateAllProperties(), EccmModule(), if(), Perpetuum.Modules.EffectModules, OnAction() (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, SpawnNpcs(), ArtifactScanner(), foreach(), Perpetuum.Zones.Artifacts.Scanners, if(), Scan() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.22
Nodes (9): Creature.cs, OnUnitEffectChanged(), switch(), UpdateUnitVisibility(), Perpetuum.Zones.NpcSystem, UpdatePlayerVisibility(), SelectOptimalLockTargetFor(), OnUnitLockStateChanged() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetRobotComponentExtensionBonus(), Perpetuum.Services.ExtensionService, GetAllSparkExtensions(), GetAllSchoolExtensions(), GetExtensions(), GetAllCorporationExtensions(), foreach() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, AddTrade(), ClearTrade(), if(), Perpetuum.Services.Trading, TradeService, lock() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, Update(), Start(), GetTimeRemained(), GetBonus(), SetEvent(), EndEvent(), Perpetuum.Services.EventServices (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, OnAfterPropertyChanging(), if(), NullProperty(), CalculateValue(), OnPropertyChanging(), SetValue(), OnPropertyChanged() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, Perpetuum.Items.Ammos, ModifyDroneRemoteRepairAmount(), ModifyDroneHarvestingAmount(), AcceptVisitor(), Initialize(), ModifyDroneDamage(), ModifyDroneArmorMax() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, Perpetuum.Zones.Scanning.Results, MineralScanResultItem(), Create(), if(), ToDictionary(), ToScanResult() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.22
Nodes (9): Lock.cs, Update(), Lock(), LockEventHandler(), Perpetuum.Zones.Locking.Locks, switch(), Start(), AcceptVisitor() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsRandomMissionAvailable(), IsMissionRunningWithThisCategoryAndLevel(), IsMissionRunningWithThisCategory(), IsConfigMissionAvailable(), Perpetuum.Services.MissionEngine, GetConfigMissionsByCategoryAndLevel(), CheckTutorialMissions() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, ToString(), DeactivatePresence(), IsActivePresence(), Perpetuum.Zones.NpcSystem.SapAttackers, ReferenceEquals(), SetActivePresence() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, ResearchKit(), Perpetuum.Services.ProductionEngine.ResearchKits, IsMatchingWithItem(), GetCalibrationDefaults(), if(), GetResearchLevel() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, CreatePassableBitmap(), Bitmap(), CreateBitmap(), SaveBitmapHelper(), SaveBitmap(), Perpetuum.Zones (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Editing, BuildInsert(), if(), foreach(), BuildDelete() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, WithError(), ToCorporation(), MessageBuilder(), SetupMessageSender(), if(), ToCharacters(), SetData() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, ToDictionary(), FittingPreset(), ModuleInfo(), CreateFrom(), Perpetuum.Robots.Fitting, if() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, foreach(), AcceptVisitor(), CoinQuantity(), CheckConsistency(), LoadIssuer(), ToString(), Perpetuum.Services.MissionEngine.Missions (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, Update(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, Enter(), IdleAI(), if() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, action(), foreach(), CreateGarden(), ClearPlantsCircle(), SetConcreteCircle(), SetTerrafomProtectionCircle(), Perpetuum.Zones.Terrains (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, return(), Set(), ToGenxyString(), Perpetuum.EntityFramework, Contains(), Clear(), EntityDynamicProperties (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, OnRemoved(), OnTick(), Perpetuum.Zones.Effects, ToString(), AuraEffect, GetTargets(), EffectTargetSelector() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, CheckDeploymentAndThrow(), GetTargetUnits(), foreach(), ApplyEffect(), SetDespawnTime(), Perpetuum.Zones.FieldEffectGenerators, OnEnterZone() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, Save(), RemoveSelectedStat(), EnqueueDelete(), Perpetuum.AdminTool.ViewModels, OnRowChanged(), EntityDetailViewModel(), Discard() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, SimulateFitting(), foreach(), CpuProperty(), if(), DecayChanceProperty(), PowerGridProperty(), CalculateValue() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, ipExtractor(), IPAddresses(), DnsAddresses(), GatewayAddresses(), IPAddressesProvider, UnicastAddresses() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository(), Remove(), GetAll(), Get(), NotImplementedException(), GetAllByAccount() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), RandomizeDirection(), Visit(), BuildPacket(), if() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, UnBanAll(), IsBanned(), GetBannedCharacters(), UnBan(), Perpetuum.Services.Channels, IChannelBanRepository (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, Perpetuum.AdminTool.Data, ToSha1(), if(), catch(), Authenticator(), AuthenticateAsync() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, ToString(), IHaveStandingLimit, Perpetuum.Zones.PBS, PBSStandingController(), IStandingController, if() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, BuildInsert(), BuildDelete(), if(), foreach(), RawSqlChange(), Perpetuum.AdminTool.Editing (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, Update(), Stop(), Perpetuum.Services.Relics, ForceSpawnRelicAt(), IRelicManager, GetRelicListDictionary() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, Perpetuum.Services.TechTree, CreateLogEventFromRecord(), GetAll(), if(), GetLogEventRecords(), WriteLog() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, OnCompleted(), IEventProcessor, NotImplementedException(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, OnError() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, CalculateBufferOffset(), HandleRequest(), foreach(), if(), return(), ZoneSmooth (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, UnBanAll(), GetBannedCharacters(), UnBan(), ChannelBanRepository, IsBanned(), Perpetuum.Services.Channels (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, PruneInactiveHostiles(), if(), CoveringAI(), foreach(), BuildPath(), while(), WriteLog() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, ReferenceEquals(), Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcementWave(), IsActivePresence(), DeactivatePresence(), ToString() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetInvolvedCharacter(), Build(), Perpetuum.Common.Loggers.Transaction, SetCharacter(), SetCreditChange(), SetCreditBalance(), TransactionLogEventBuilder (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, foreach(), CreateFromDbDataRecord(), if(), RareMaterialHandler(), Perpetuum.Zones.Terrains.Materials, RareMaterialInfo() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), if(), foreach(), ContainerMover (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.22
Nodes (9): Mission.cs, switch(), GetSlimInfo(), LoadIssuer(), InitIssuer(), GenerateMissionFromRecord(), Mission(), if() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.22
Nodes (9): LandMine.cs, OnUnitsFound(), GetNoticedUnits(), LandMine, AcceptVisitor(), IsInRangeOf3D(), UpdateUnitVisibility(), Perpetuum.Zones.LandMines (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, MarketAutoOrdersManager, ConsolidateStatisticsAsync(), ConsolidateStatistics(), Stop(), Update(), Perpetuum.Services.MarketEngine, Start() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, OnBalanceUpdating(), CharacterWallet(), GetBalance(), SetBalance(), switch(), OnCommited() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, using(), OnMineralScanned(), BuildScanOneTileResultPacket(), foreach(), Perpetuum.Zones.Scanning.Scanners, if() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, GetOrThrow(), CreateWithRandomEID(), AcceptVisitor(), PublicContainer, return(), if() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, Perpetuum.AdminTool.Seasons, OnUnitScaleChanged(), GetEffectiveRateLabel(), OnActivityTypeChanged(), OnPropertyChanged(), if() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, OnUpdate(), ApplyEffect(), OnEnterZone(), CheckDeploymentAndThrow(), foreach(), GetTargetUnits(), SetDespawnTime() (+1 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, foreach(), EnqueueAccount(), catch(), Start(), Stop(), RefreshQueue(), Update() (+1 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, Perpetuum.Zones.Effects, GetEffectInfo(), foreach(), EffectHelper(), GetEffectDefaultModifiersDictionary(), GetEffectDefaultModifiers() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, InitializeComponent(), RequestBack(), Perpetuum.AdminTool.Views, OnLoaded(), OnReloadClick(), if() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, Perpetuum.Zones.CombatLogs, Save(), if(), foreach(), SaveParticipantsToDb(), CombatLogSaver() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, Perpetuum.RequestHandlers.Zone, CreateTeleportStrategy(), GetTeleport(), GetTeleportDescription(), HandleRequest(), VisitMobileWorldTeleport(), VisitMobileStrongholdTeleport() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, if(), ZonePBSFixOrphaned, Perpetuum.RequestHandlers.Zone, using(), catch(), HandleRequest() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSResearchLabEnablerNode, PBSReprocessEnablerNode, PBSRepairEnablerNode, Perpetuum.Zones.PBS.ProductionNodes, PBSPrototyperEnablerNode, PBSCalibrationProgramForgeEnablerNode, PBSMillEnablerNode (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, Perpetuum.Zones.Terrains, return(), TerrainControlInfo, SetFlags(), HasFlags(), Equals() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, if(), RawSqlChange(), Perpetuum.AdminTool.Editing, foreach(), BuildDelete(), ComputeBulkChanges() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, ChannelRepository(), Channel(), GetAll(), Insert(), Perpetuum.Services.Channels, Delete() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, Perpetuum.AdminTool.Views, OnOkClick(), InitializeComponent(), CategoryFlagsPickerWindow(), if(), OnDoubleClick() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, Perpetuum.AdminTool.NewItem, HasDuplicateFields(), foreach(), LoadFromClone(), Initialize(), AddRow() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, RefreshNow(), Perpetuum.AdminTool.ViewModels, CanRefreshNow(), OnIsRefreshingChanged(), LoadAsync(), AutoMarketViewModel() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, Redeem(), CreateFromRecord(), if(), GoodiePackHandler(), foreach(), for(), RedeemDone() (+1 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, Perpetuum.Zones.CombatLogs, HandleCombatEvent(), if(), switch(), ToDictionary(), Factory() (+1 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, if(), BuildDelete(), ComputeBulkChanges(), BuildInsert(), foreach(), RawSqlChange() (+1 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, ArtifactInfo(), if(), NonPersistentArtifactInfo(), Perpetuum.Zones.Artifacts, GenerateArtifactInfo(), ToString() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, Perpetuum.Items, if(), ItemEnablerExtensionChecker(), CheckItemEnablerExtensions(), Check(), CheckExtensions() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, BuildPath(), while(), if(), UpdateMovement(), SupportAI(), foreach(), RunSupportModules() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, Update(), IntervalTimer(), if(), IsPassed(), Perpetuum.Timers, Reset() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, Perpetuum.Groups.Gangs, UpdateLeader(), UpdateMemberRole(), InsertMember(), GetGangIDByMember(), DeleteMember() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, OnIsInDetailChanged(), if(), foreach(), BackToList(), SeasonsViewModel(), Perpetuum.AdminTool.ViewModels, ShowSeasons() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, ActiveEnergyState(), WarmUpEnergyState(), Enter(), RefreshAll(), PBSHighwayNode(), foreach(), if() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, Perpetuum.Services.MissionEngine.MissionStructures, AcceptVisitor(), CanUseAndCheckError(), CreateSuccessBeam(), if(), SimpleSwitch (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, Perpetuum.Services.MissionEngine.MissionStructures, IsBeamPublic(), MissionStructure(), if(), CreateSuccessBeam(), CreateInteractionBeam() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, FromDictionary(), IsEmpty(), ToString(), string(), ToDictionary(), Perpetuum.GenXY, FromObject() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, Update(), while(), Stop(), Perpetuum.Threading.Process, if(), catch() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, switch(), CalculateValue(), CheckAccuracy(), GetDamageBuilder(), ApplyEffectModifiers(), Perpetuum.Modules.Weapons, AcceptVisitor() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, Perpetuum.Groups.Corporations.Applications, foreach(), GetApplications(), GetCorporationApplications(), GetApplicationsByCharacter(), DeleteAll() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, WriteLogEventToDb(), Write(), if(), PlayerDeathLogger(), Perpetuum.Players, NpcDeathLogEvent (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, Perpetuum.Items.Templates, RobotTemplateRelations(), Init(), GetAll(), Get(), CreateRobotTemplateRelationFromRecord() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel(), CanRefresh(), catch(), OnIsLoadingChanged(), Perpetuum.AdminTool.ViewModels, RefreshAsync() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, Perpetuum.AdminTool.NewItem, RawSqlChange(), FormatConfigValue(), foreach(), AppendEntityInsert(), Build() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, ItemShopEntry(), CreateItemShopEntryFromRecord(), IsInOperationRange(), GetEntry(), EntriesToDictionary(), foreach(), Perpetuum.Services.ItemShop (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, if(), using(), TransportAssignment(), SendCommandWithTransportAssignmentsAndContainer(), PrepareDeliverOneAssignment(), catch(), AdministerDelivery() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, RemovePlayer(), EnqueuePlayer(), LoadPlayerAndSendReply(), GetQueueInfoDictionary(), IZoneEnterQueueService, Perpetuum.Zones (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, AddMember(), WriteSessionToSql(), foreach(), Factory(), ReprocessSession(), Perpetuum.Services.ProductionEngine (+1 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, foreach(), CreateRelicLootFromRecord(), IRelicLoot, RelicLootReader, HasValidLoots(), Perpetuum.Services.Relics, GenerateLoot() (+1 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, ToDictionary(), RemoveFriend(), SetFriendSocialState(), ICharacterSocial, GetFriends(), GetFriendSocialState() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, TryGetNode(), foreach(), if(), GetNodesByArea(), RunAction(), GenerateNewNode(), WriteLog() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, if(), Perpetuum.RequestHandlers, using(), GetTargetContainer(), HandleRequest(), CreateItemRequestHandler() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, Perpetuum.AdminTool.Seasons, ApplySnapshot(), CreateNew(), if(), SeasonRow(), SeasonSnapshot (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, Perpetuum.Bootstrapper.Modules, Load(), if(), LoggersModule, ChannelLogger(), LoggerCache() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, ToHunterApproachAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, HunterPatrolAI(), if(), Update() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, Perpetuum.AdminTool.Common, RefreshAllAsync(), RefreshTemplatesAsync(), RefreshEntitiesAsync(), while(), LookupCache (+1 more)

### Community 647 - "Entity (Community 647)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, while(), foreach(), TakeDamage(), Perpetuum.Zones.DamageProcessors, CalculateKersValue(), CalculateAbsorbedDamage(), ProcessFirstDamage()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, PresenceLoad, Perpetuum.AdminTool.Npc, LoadAllAsync(), LoadZoneSpawnPicksAsync(), PresenceRepository(), while()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, Perpetuum.Services.Looting, ILootGenerator, GetInfos(), Generate(), GetGenerators(), ISplittableLootGenerator

### Community 829 - "Entity (Community 829)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, PBSHighwayHandler(), foreach(), if(), for(), Init(), ProcessEnquedAreas(), ProcessStuff()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, if(), Compute(), foreach(), EquipmentSetBonusCalculator(), EquipmentSetBonusResult(), Perpetuum.Robots.EquipmentSets

### Community 701 - "Entity (Community 701)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, AcceptVisitor(), AddItem(), Perpetuum.Robots, RelocateItem(), ReloadItems(), SendUpdateToOwnerAsync(), RobotInventory

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, RefreshOriginalFromCurrent(), PresenceRow(), ApplySnapshot(), Perpetuum.AdminTool.Npc, CreateNew(), PresenceSnapshot

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Remove(), Perpetuum, NotImplementedException(), CachedReadOnlyRepository(), Get(), GetAll()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, OnAltitudeAreaUpdated(), CalculateSlope(), OnAltitudeUpdated(), Perpetuum.Zones.Terrains, if(), SetValue(), return()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, GetXmlDocument(), BuildHttpWebRequest(), foreach(), catch(), BuildMessageBody(), Open.Nat.Upnp, MappingException()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, Perpetuum.AdminTool.ViewModels, CanRefresh(), OnIsLoadingChanged(), foreach(), catch(), AutoMarketRawMaterialsViewModel(), RefreshAsync()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, if(), HandleRequest(), foreach(), FittingPresetApply(), Perpetuum.RequestHandlers.FittingPreset, using()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, using(), PerpetuumException(), GangDelete(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetRobotComponentExtensionBonus(), GetCharacterDefaultExtensions(), GetExtensions(), GetEnablerExtensions(), Perpetuum.Services.ExtensionService, IExtensionReader

### Community 803 - "Entity (Community 803)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, OnSpawned(), NPCBaseGrowthState(), GrowthState(), for(), if(), GrowSpawnState(), NPCBaseSpawnState()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, SetTargetDefinition(), SetComponentsFromRunningTargets(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb(), CollectComponentsFromIndustrialMissions(), ToDictionary(), ToString()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, ToDictionary(), foreach(), GetFriends(), SetFriendSocialState(), RemoveFriend(), GetFriendSocialState(), Perpetuum.Services.Social

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, OnAction(), DoHarvesting(), if(), AcceptVisitor(), Perpetuum.Modules, RemoteControlledHarvesterModule()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, SetupEffect(), IndustrialRemoteControllerModule(), AddProperty(), CreateAndConfigureRcu(), if(), Perpetuum.Modules

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterPatrolAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterApproachAI(), HunterDroneAI(), ToHunterSelfDestructAI(), ToHunterRetreatAI()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayReward(), PayAsMineral(), Log(), PayAsArtifact(), MissionTargetRewardCalculator(), if(), PayQuantityAndReward()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, HasArtifacts(), foreach(), GenerateArtifacts(), FindArtifactPosition(), GetNextArtifactType(), while(), Perpetuum.Zones.Artifacts.Generators

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Upsert(), return(), Perpetuum.Services.EventServices, public(), DiscordPinStateRepository, if()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Insert(), Delete(), IMineralNodeRepository, GetAll(), Perpetuum.Zones.Terrains.Materials.Minerals, Update()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, RefreshOriginalFromCurrent(), NpcLootSnapshot, NpcLootRow(), CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Loot

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, PerpetuumException(), if(), GangSetLeader(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, using()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.25
Nodes (8): Npc.cs, SetEP(), Npc(), EnqueueKill(), IsWalkable(), IsHostile(), if(), SearchForMissionOwnerAndSubmitKill()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, QueueSave(), AddItem(), catch(), AutoMarketTradeListViewModel(), Perpetuum.AdminTool.ViewModels, LoadAsync(), Remove()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, RenewMappings(), ReleaseMapping(), catch(), DeletePortMapAsync(), CreatePortMapAsync(), foreach(), RenewMapping()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, GetByAccount(), Add(), GetByCharacter(), if(), OnSessionAdded(), SessionManager(), Stop()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, GetAllByAccount(), CharacterProfileRepository, CreateCharacterProfileFromRecord(), Get(), GetAll(), Perpetuum.Accounting.Characters

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), DisplayException(), if(), foreach(), catch(), Perpetuum.Server

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, Perpetuum.Zones.Training, GetTrainingCorporation(), AcceptVisitor(), if(), TrainingDockingBase(), return()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, ZonePlaceWall, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, for()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, if(), Find(), FindPositionWithinIsland(), while(), Perpetuum.Zones.Finders.PositionFinders, RandomPassablePositionFinder()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, using(), if(), HandleRequest(), ExtensionRevert, foreach(), Perpetuum.RequestHandlers.Extensions

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, ConvertBack(), Convert(), CategoryFlagsDescriptionConverter, AttributeFlagsDescriptionConverter, Perpetuum.AdminTool.Common, if()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithPropertyModifier(), WithDuration(), EffectBuilder(), foreach(), if(), Build(), WithOwner()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, MarketRobotPriceWriter(), foreach(), if(), WriteRobotPrices(), Perpetuum.Services.MarketEngine, Update()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestDescriptionToken(), BasicPanelViewModel(), LoadFromClone(), Perpetuum.AdminTool.NewItem, OnCategoryFlagsChanged(), OnDefinitionNameChanged(), SuggestName()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, HasFlags(), BlockingInfo(), Equals(), Perpetuum.Zones.Terrains, SetFlags(), return()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Perpetuum.Services.ExtensionService, CharacterExtensions(), Get(), Clear(), if(), Remove()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, using(), MineralScanResultDelete, foreach(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 614 - "Entity (Community 614)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, Stop(), Start(), Perpetuum.Services.Sessions, SessionCountWriter(), WriteSessionCountToDb(), Update()

### Community 613 - "Entity (Community 613)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, SystemContainer(), return(), if(), Perpetuum.Containers.SystemContainers, AcceptVisitor(), GetByName()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, SparkSetDefault(), if(), Perpetuum.RequestHandlers.Sparks, foreach(), HandleRequest(), using()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, return(), AcceptVisitor(), Perpetuum.Containers, InfiniteBoxContainer, Create(), if()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, PartRef(), Perpetuum.AdminTool.Export, ExportAsync(), ParsePartIds(), return(), var(), while()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, TechTreeService(), NodeUnlocked(), GetInfo(), AddInfoToDictionary(), GetUnlockedNodes(), Perpetuum.Services.TechTree

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, Log(), OnSpawned(), IRoamingPresence, OnUpdate(), Perpetuum.Zones.NpcSystem.Presences, RoamingPresence()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, SaveToDb(), ContainerLogEntry, LogsToDictionary(), in(), Perpetuum.Containers, ClearLog(), and()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Perpetuum.Groups.Corporations, Insert(), CreateVolunteerCEOFromRecord(), NotImplementedException(), Get(), Delete(), Update()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, RecordToMissionHistory(), MissionLogList, if(), HandleRequest(), GetMissionLog(), Perpetuum.RequestHandlers.Missions

### Community 677 - "Entity (Community 677)"
Cohesion: 0.25
Nodes (8): Effect.cs, AppendToStream(), Perpetuum.Zones.Effects, ApplyTo(), EffectEventHandler(), EffectFactory(), OnTick(), Update()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.25
Nodes (8): Coin.cs, RemoveFromContainer(), AddInfoToDictionary(), Perpetuum.Services.ItemShop, CreateTMCoin(), if(), PerpetuumException(), CreateASICoin()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems(), HandleRequest(), Perpetuum.RequestHandlers, if(), foreach(), using()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, using(), CorporationVoteCast, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, PerpetuumException()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, PerpetuumException(), CorporationVolunteerForCeo(), Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), using()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, Perpetuum.Items, AcceptVisitor(), if(), LotteryItem(), WeightInfo(), PickRandomItem()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Update(), catch(), foreach(), Start(), Stop(), Perpetuum.Accounting, using()

### Community 615 - "Entity (Community 615)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, OnRemoved(), if(), GangEffect, GetTargets(), Perpetuum.Zones.Effects, OnTick()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow(), OnCancelClick(), InitializeComponent(), if(), OnAddClick(), Perpetuum.AdminTool.Views

### Community 670 - "Entity (Community 670)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences, OnPresenceExpired(), GetPresences(), Factory(), LoadAll(), Update(), _presenceFactory()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, SetMemberRole(), Factory(), GetHistory(), CorporationLogger(), Perpetuum.Groups.Corporations.Loggers, WriteLogEventToDb()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Start(), Perpetuum.Threading.Process, Create(), AnonymousProcess(), Update(), Stop()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, CreateMtProductFromRecord(), GetAll(), if(), MtProductRepository, Get(), Perpetuum.Accounting

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, Perpetuum.AdminTool.Views, foreach(), OnAddClick(), AddFlockRowWindow(), InitializeComponent(), OnCancelClick()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, OnSaveClick(), NpcLootView(), OnReloadClick(), OnAddClick(), InitializeComponent(), while(), Perpetuum.AdminTool.Views

### Community 626 - "Entity (Community 626)"
Cohesion: 0.25
Nodes (8): Robot.cs, StopAllModules(), GetRobotComponent(), CheckEnergySystemAndThrowIfFailed(), InitComponents(), foreach(), if(), ResetTimer()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, OnFilterTextChanged(), if(), AddAutoMarketItemViewModel(), MatchesFilter(), foreach(), Perpetuum.AdminTool.ViewModels

### Community 650 - "Entity (Community 650)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationSnapshot, RobotTemplateRelationRow(), CreateNew(), Perpetuum.AdminTool.Templates, ApplySnapshot(), RefreshOriginalFromCurrent()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, LoadConfigAsync(), EconomyInsuranceRepository(), RecalculateAsync(), LoadPricesAsync(), Perpetuum.AdminTool.Economy, while()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule(), Perpetuum.Modules, if(), OnAction(), AcceptVisitor(), DoExtractMinerals()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, GetAll(), CreateIZGroupFromRecord(), foreach(), CreatePresenceConfigurationFromRecord(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceConfigReader

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, SetBalance(), OnBalanceUpdating(), Perpetuum.Groups.Corporations, GetBalance(), CorporationWallet(), OnCommited()

### Community 612 - "Entity (Community 612)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, Perpetuum.Zones.Teleporting.Strategies, catch(), if(), DoTeleportAsync(), Factory(), TeleportWithinZone()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, ToString(), Reset(), Perpetuum.Timers, Extend(), TimeTracker(), Update()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcements(), CreateNpcBossAddSpawn(), CreateFromRecord(), CreateOreNPCSpawn(), NpcReinforcementsRepository

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, AddLanguageWindow(), if(), OnCancelClick(), OnAddClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 832 - "Entity (Community 832)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, PerpetuumException(), CreateCorporationHangarStorage()

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, ModuleActivator(), TryActiveModule(), Perpetuum.Zones.NpcSystem.AI, Visit(), Update(), if()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, PerpetuumException(), CorporationRentHangar(), if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, if(), Get(), GetAll(), CreatePresenceConfigurationFromRecord(), PresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, UnitVisibility(), ResetLineOfSight(), Perpetuum.Units, GetLineOfSight(), ExpiringLosHolder(), if()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, MarketBuyItem(), ActivityEvent(), if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Markets

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, OnCancelClick(), AddAutoMarketItemWindow(), if(), InitializeComponent(), OnAddClick(), Perpetuum.AdminTool.Views

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow(), InitializeComponent(), foreach(), OnAddClick(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, TcpConnectionEventHandler(), Receive(), Disconnect(), ITcpConnection, Perpetuum.Network, Send()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, InterzonePresenceManager(), foreach(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, Start(), Stop(), Update()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, Trashcan, Perpetuum.Containers.SystemContainers, IsItemTrashed(), MoveToTrash(), Get(), return()

### Community 617 - "Entity (Community 617)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, Stop(), Perpetuum.Threading.Process, Start(), RemoveProcess(), AddProcess(), while(), UpdateLoop()

### Community 616 - "Entity (Community 616)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, TradeSetOffer(), Perpetuum.RequestHandlers.Trades, lock(), CheckTradersAndThrowIfFailed(), catch(), HandleRequest()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, ForceUpdate(), Perpetuum.EntityFramework, foreach(), DeleteTree(), DeleteTreeButNotRoot(), LoadOrThrow()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, using(), if(), Perpetuum.RequestHandlers.Zone, PerpetuumException(), HandleRequest(), ZoneDecorDelete

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, using(), Perpetuum.RequestHandlers, foreach(), HandleRequest(), MineralScanResultMove, if()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, IWeatherService, GetCurrentWeather(), SetCurrentWeather(), Perpetuum.Services.Weather, Perpetuum.Zones

### Community 661 - "Entity (Community 661)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, Perpetuum.Groups.Corporations, AddVolunteer(), GetVolunteer(), catch(), ClearVolunteer(), using(), TakeOverCeoRole()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, ToDictionary(), Perpetuum.Zones.Teleporting, GetRandomTargetPosition(), IsValid(), if(), TeleportDescription

### Community 668 - "Entity (Community 668)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, return(), IsApproximatelyEqual(), IsInRange(), if(), IsZero(), Mix(), Clamp()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, ListContainer, HandleRequest(), CheckContainerType(), CheckFieldTerminalRange(), using(), Perpetuum.RequestHandlers.Zone.Containers

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, AddSafeSpawnPoint(), if(), HandleRequest(), Sender()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, Perpetuum.Zones.Intrusion, AppendTopScoresToPacket(), OnModuleUse(), AppendPlayerTopScoresToPacket(), IncrementPlayerScore(), ActiveHackingSAP()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, Perpetuum.RequestHandlers, foreach(), if(), HandleRequest(), using(), RedeemableItemRedeem()

### Community 618 - "Entity (Community 618)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, using(), PerpetuumException(), HandleRequest(), if(), Perpetuum.RequestHandlers, ItemShopBuy

### Community 740 - "Entity (Community 740)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, if(), Perpetuum.Zones.Scanning.Modules, OnTargetScanned(), foreach(), BuildScanResultPacket(), UnitScannerModule, ScanItems()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, using(), Perpetuum.RequestHandlers.Gangs, GangLeave(), if(), HandleRequest(), PerpetuumException()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, using(), MixValues(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, RampSample, ZoneDrawRamp

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, ZonePutPlant, Perpetuum.RequestHandlers.Zone, PerpetuumException(), HandleRequest(), if(), using()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, MissionSwitch(), CheckErrorAndOmitSwitchActive(), CreateInteractionBeam(), CanUseAndCheckError(), GetUseResult(), Use(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 777 - "Entity (Community 777)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, RemovePlayerInfo(), Perpetuum.Zones.Intrusion, OnUpdate(), GetPlayersInSAPRange(), IncrementPlayerScore(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, Perpetuum.Services.ExtensionService, if(), ExtensionBonus(), Equals(), GetHashCode(), ToDictionary()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, while(), ToDictionary(), if(), PlantPhase, Perpetuum.Zones.Terrains.Materials.Plants, IsBlocking(), GetNextState()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, Perpetuum.AdminTool.Views, OnSaveClick(), OnAddClick(), InitializeComponent(), OnReloadClick(), while(), RobotTemplateRelationsView()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, Perpetuum.Robots.EquipmentSets, ApplySetEffect(), foreach(), if(), SetBonusEffectApplicator, Update()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, SendInsuranceListToCharacter(), IsInsured(), DeleteAndInform(), if(), DeleteInsurance(), InsuranceHelper(), return()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, Log(), if(), CheckTargetConsistency(), PerpetuumException(), ResetMyDictionary(), switch(), SetTargetPosition_ConfigTarget()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, var(), TotalIn(), RefreshAsync(), EconomyNicFlowViewModel(), catch(), Perpetuum.AdminTool.ViewModels, CanRefresh()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, Perpetuum.Services.Insurance, if(), PayOut(), InsurancePayOut(), InsuranceDescription, ToString()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, Perpetuum.AdminTool.Entities, CategoryFlagsCatalog(), if(), foreach(), Entry(), Describe()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, OnCategoryFilterChanged(), Translate(), OnIsLoadingChanged(), AutoMarketOrdersViewModel(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, catch()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, Perpetuum.RequestHandlers.Zone, GateSetName, if(), HandleRequest(), PerpetuumException(), using()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, Perpetuum, Command(), if(), CheckArguments(), foreach(), ToString()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, Perpetuum.AdminTool.ViewModels, AddSetThresholdViewModel(), OnFilterTextChanged(), MatchesFilter(), if(), foreach()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, AttributeFlagsPickerViewModel(), if(), foreach(), BitItem(), ComposeValue()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, ToActiveAI(), AttackHostile(), Enter(), SelectPrimaryTarget(), Perpetuum.Zones.NpcSystem.AI, Exit(), Update()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, SelectRandomDirection(), RandomMovement(), if(), Perpetuum.Zones.Movements, Update(), Start()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, CollectCoreConsumption(), GetTargetUnits(), foreach(), OnApplyEffect(), OnPropertyChanged(), Perpetuum.Zones.PBS.EffectNodes, PBSEffectEmitter

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, ProductionCostReader(), Perpetuum.Services.ProductionEngine, IProductionCostReader, GetProductionCostModByED(), GetProductionCostByED(), ProductionCost

### Community 681 - "Entity (Community 681)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, LootItem(), AppendToPacket(), ToString(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, Perpetuum.Zones.Terrains.Materials.Plants, foreach(), if(), LoadRuleByName(), LoadPlantRulesWithOverrides(), PlantRuleLoader()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, Perpetuum.AdminTool.Views, OnFinishOrNextClick(), InitializeComponent(), if(), Close(), SeasonWizardWindow()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, SendPacket(), SendEndProgressBar(), Perpetuum.Players.ExtensionMethods, foreach(), ToCharacters(), SendStartProgressBar()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, while(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, GenerateNoise(), if(), foreach(), RandomWalkMineralNodeGenerator()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUnitTileChanged(), AcceptVisitor(), OnUnitEffectChanged(), OnEnterZone(), AddLock(), OnUpdate(), Perpetuum.Zones.NpcSystem

### Community 690 - "Entity (Community 690)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, ToString(), ToDictionary(), GetRespawnTime(), GetNextSpawnTime(), OnMemberDead(), Perpetuum.Zones.NpcSystem.Flocks, Update()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, typeof(), CommandsModule, Perpetuum.Bootstrapper.Modules, foreach(), Load(), GetCommands()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, SetArea(), Perpetuum.Zones.Terrains, GetValue(), ILayer, GetArea(), SetValue()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, Perpetuum.Common.Loggers, LogMessage(), ChatLogFormatter, ChatLoggerFactory(), Format(), ChatLogEvent()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, StackItems, HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange(), CheckContainerType(), using()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, while(), RegisterDamage(), Unequip(), SetRenewRequired(), switch(), SetupEffect(), Perpetuum.Modules.AdaptiveAlloy

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, Perpetuum.Units.ItemProperties, if(), CalculateValue(), IsRelated(), switch(), SpeedMaxProperty()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, if(), CreateRobotTemplateFromRecord(), GetAll(), Get(), RobotTemplateReader, Perpetuum.Items.Templates

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, Perpetuum.Zones.DamageProcessors, DamageTakenEventArgs, CombatEventArgs, DemobilizerEventArgs, KillingBlowEventArgs, SensorDampenerEventArgs

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, if(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateAdd(), HandleRequest(), using(), SendRobotTemplateListWhenTransactionCompleted()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, Perpetuum.Zones.Decors, DecorDescription, FindQuaternionRotationAndMirror(), GetServerPosition(), GetHomogeneousPosition(), FindQuaternionRotation(), ToDictionary()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, Perpetuum.Units, if(), CalculateValue(), foreach(), IsRelated(), UnitProperty()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, UnitLock(), Perpetuum.Zones.Locking.Locks, Equals(), if(), AcceptVisitor(), ToString()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, AcceptVisitor(), CreateSuccessBeam(), CreateInteractionBeam(), OnPeriodOver(), catch(), Perpetuum.Services.MissionEngine.MissionStructures, using()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, Perpetuum.RequestHandlers, CheckUndockConditionsAndThrowIfFailed(), if(), HandleRequest(), PerpetuumException(), Undock

### Community 726 - "Entity (Community 726)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, VisitTeleport(), ValidatePlayer(), switch(), if(), TeleportPlayerValidator(), TeleportUse(), VisitMobileTeleport()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, Perpetuum.RequestHandlers, DockAll(), HandleRequest(), foreach(), catch(), using()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, ICentralBank, Perpetuum.Common, AddAmount(), SubAmount(), CentralBank, Update()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, MobileTeleportZoneMapCache(), foreach(), GetAll(), IMobileTeleportToZoneMap, GetDestinationZones(), Perpetuum.Zones.Teleporting

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, using(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Sparks, if(), SparkTeleportSet()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, ProductionAbort(), Perpetuum.Accounting.Characters, CleanUp(), if(), CharacterCleaner(), MissionForceAbort()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, SetupEffect(), AcceptVisitor(), if(), AddProperty(), Perpetuum.Modules.EffectModules, TargetPainterModule()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, ModifyValueByReactorRadiation(), AddProperty(), EnergyDispersionEventArgs(), if(), EnergyDispersionModule(), Perpetuum.Modules

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, DeliveryHelper(), Perpetuum.Services.MissionEngine.MissionTargets, EnqueueProgressInfo(), AddKeys(), Factory(), if()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Format(), LogEventFormatter(), MarketTaxChangeLogger(), Perpetuum.Services.MarketEngine, Log(), GetHistory()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, IsInRange(), GetAngle(), for(), if(), Perpetuum, LineTo()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, PerpetuumException(), KioskSubmitItem, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, if(), CollectTargetsFromAllGangMembers(), EnqueueMissionEventInfoLocally(), foreach(), EnqueueMissionEventInfo(), SignalParticipationAsync(), MissionHandler()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TryAddLanguage(), TranslationsViewModel(), Load(), RemoveSelected(), Save(), Perpetuum.AdminTool.ViewModels, TryAddKey()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, OnCancelClick(), AddSetMemberWindow(), InitializeComponent(), OnAddClick(), if(), Perpetuum.AdminTool.Views

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitMineralLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, GenerateMineralNode(), if(), Execute(), VisitGravelLayer()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, if(), DoTeleportAsync(), Factory(), DoTeleport(), TeleportToAnotherZone(), Perpetuum.Zones.Teleporting.Strategies

### Community 685 - "Entity (Community 685)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, AddOrRefreshExisting(), AwardPseudoThreats(), IPseudoThreatManager, Update(), Remove()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TryInvokeStrategy(), TargetRandomTile(), IndustrialTargetSelectionStrategy(), GetStrategy(), TargetPoorestTile(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TargetRichestTile()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, Perpetuum.Bootstrapper.Modules, NamedParameter(), Load(), foreach(), EntitiesModule, InitItems()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, return(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection(), AcceptVisitor(), if(), SimpleTileTerraformingOperation()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, PriorityQueue(), Perpetuum.Collections, if(), Enqueue(), while(), TryDequeue()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, Perpetuum.Zones.Terrains.Terraforming.Operations, AcceptVisitor(), BlurTerraformingOperation(), if(), foreach(), ProduceDirection()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, switch(), Perpetuum.AdminTool.ViewModels, Cancel(), LoginAsync(), LoginViewModel(), OpenSettings()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, Perpetuum.Timers, CreateWithRandom(), _action(), if(), Update(), TimerAction()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, SAPRelic, Perpetuum.Services.Relics, BuildAndAddToZone(), if(), PopRelic(), SetOutpost()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, RepathToTarget(), Enter(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, if(), HunterSelfDestructAI(), Update()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, ToString(), ChannelMember(), Perpetuum.Services.Channels, ToDictionary(), HasRole(), WithRole()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, return(), Perpetuum.AdminTool.Packages, GetTierLabel(), CategoryFlagsMask(), MatchesAnyRoot(), BuildFilteredList(), while()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, PerpetuumException(), Perpetuum.Zones.NpcSystem.Flocks, Insert(), Get(), LoadAllConfig(), foreach(), Update()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, switch(), return(), IsAnyPrivilegeSet(), Perpetuum, IsAny(), IsAdminOrGm()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, Perpetuum.Zones.Intrusion, OutpostDecay(), if(), DoDecay(), OnUpdate(), ResetDecayTimer()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, if(), GetAll(), CreateUnit(), catch(), ZoneUnitReader()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, TestAsync(), ConnectionSettingsViewModel(), Save(), BuildSnapshot(), Perpetuum.AdminTool.ViewModels, var()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithDamage(), WithOptimalRange(), WithSourcePosition(), WithAttacker(), WithExplosionRadius(), WithFalloff(), if()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, GetArtifactInfo(), Perpetuum.Zones.Artifacts.Repositories, CreateArtifactFromRecord(), GetArtifacts(), GetArtifactLoots(), if()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, return(), GetAdditiveComponent(), GetMaterialMultiplier(), foreach(), GetMaterialExtensionBonus(), GetFacilityInfo(), Perpetuum.Services.ProductionEngine.Facilities

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Start(), SetStart(), Reset(), Perpetuum.Timers, Update(), TimeKeeper()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Start(), ListenerHelper(), if(), AcceptSocketCallback(), catch(), Perpetuum.Network

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, FlockSnapshot, CreateNew(), ApplySnapshot(), FlockRow(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Npc

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, Perpetuum.Services.Daytime, GetDayState(), FromCurrentTime(), GameTimeInfo(), FromTime(), if()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Insert(), GetAll(), IChannelRepository, Delete(), Update(), Perpetuum.Services.Channels

### Community 821 - "Entity (Community 821)"
Cohesion: 0.25
Nodes (8): Mapping.cs, ToString(), IsExpired(), Open.Nat, GetHashCode(), ShoundRenew(), Equals(), switch()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitLock(), LockVisitor, ILockVisitor, Perpetuum.Zones.Locking, VisitUnitLock(), VisitTerrainLock()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, using(), if(), HandleRequest(), foreach(), MarketInsertAverageForCF(), Perpetuum.RequestHandlers.Markets

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow(), OnOkClick(), if(), InitializeComponent(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), NpcsModule, if(), return(), switch()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, return(), LoadItemAndResearchKit(), CalculateFinalResearchTimeSeconds(), EndResearch(), if(), CalculateMaterialAndTimeEfficiency(), PerpetuumException()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, GetRaceSpecificCoinDefinition(), MissionLocation(), PerpetuumException(), GetSolvableRandomMissionsAtLocation(), if(), UpdatePositionById(), Visit()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, using(), MissionStartForRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, StartAsync(), StartMission(), AdminMissionStartByRequest(), while()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, while(), SendQueueInfoToWaitingClients(), DequeueAccountInfo(), if(), lock(), LoginQueueService(), SignInInfo()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, AddProperty(), AcceptVisitor(), if(), TargetBlinderModule()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, foreach(), Perpetuum.Zones.Scanning.Scanners, CreateArtifactScanner(), BuildScanArtifactResultPacket(), Visit(), using()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, GetActivePresence(), HasActivePresence(), GetAllActivePresences(), GetNextPresence(), INpcPresences, Perpetuum.Zones.NpcSystem

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, PerpetuumException(), HandleRequest(), if(), Perpetuum.RequestHandlers.Gangs, GangKick(), using()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, catch(), CheckTradersAndThrowIfFailed(), HandleRequest(), if(), TradeBegin(), Perpetuum.RequestHandlers.Trades

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Delete(), NpcSafeSpawnPointsRepository(), GetAll(), Add(), Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, Perpetuum.RequestHandlers.TechTree, HandleRequest(), if(), foreach(), using(), TechTreeDonate()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToItem(), Perpetuum.Zones.Scanning.Results, MineralScanResult(), ToDictionary(), ToString(), ToPacket()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, SetupEffect(), MineDetectorModule(), AcceptVisitor(), if(), AddProperty(), Perpetuum.Modules.EffectModules

### Community 698 - "Entity (Community 698)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, var(), LoadFromClone(), AddResearchCost(), AddEnablerExtension(), AddTechTreeRow(), Initialize(), Perpetuum.AdminTool.NewItem

### Community 825 - "Entity (Community 825)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, MissionSpotStat(), if(), GenerateMissionSpotsFromPositions(), GetRandomPointSpotsFromTargets(), foreach(), GetTerminalPositionsFromZone(), MissionSpot()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, Perpetuum.Services.Sparks, SetRelatedExtensions(), foreach(), DeleteRelatedExtensions(), ToDictionary(), Spark

### Community 823 - "Entity (Community 823)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, ZoneEnterQueueService(), SendReplyCommand(), if(), LoadPlayerAndSendReply(), OnQueueChanged(), lock(), while()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, RemoveFromCache(), FlushCache(), LoadCorporateInfo(), Get(), GetAnyInfoDictionary(), Perpetuum.Groups.Corporations, ToDictionary()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, using(), Perpetuum.RequestHandlers.Gangs, GangSetRole(), if(), HandleRequest(), PerpetuumException()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Update(), ISafeSpawnPointsRepository, GetAll(), Add(), Delete(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 624 - "Entity (Community 624)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, LimitedCapacityContainer, AcceptVisitor(), AddItem(), CheckCapacityAndThrowIfFailed(), GetMaximalQuantity(), Perpetuum.Containers, PerpetuumException()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, for(), while(), default(), action(), return(), IsNullOrEmpty(), Perpetuum

### Community 620 - "Entity (Community 620)"
Cohesion: 0.25
Nodes (8): Transactional.cs, GetValue(), Perpetuum.Data, Commit(), Rollback(), Prepare(), Transactional, SetValue()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, Perpetuum.Modules, CreateAndConfigureRcu(), if(), AddProperty(), SupportRemoteControllerModule(), SetupEffect()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, UpdatePrimaryTarget(), BuildPath(), SetPrimaryUpdateDelay(), if(), SetLock(), CombatDroneAI(), while()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, IsRobotAllowed(), EquipModule(), InitModules(), if(), foreach(), ChangeModule(), return()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, if(), ApplyEffectModifiers(), AddEffectModifier(), CalculateValue(), Perpetuum.Modules.ModuleProperties, OptimalRangeProperty()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, OnUnitsFound(), ProximityProbe, Perpetuum.Zones.ProximityProbes, AcceptVisitor(), GetNoticedUnits(), UpdatePlayerVisibility()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, Perpetuum.Services.MissionEngine.MissionStructures, Kiosk(), if(), AcceptVisitor(), GetKioskInfo()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, foreach(), Perpetuum.Groups.Gangs, RemoveInvitesByGang(), if(), GetInvite()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Perpetuum.Threading.Process, IProcess, Start(), Stop(), Update()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, HandleRequest(), foreach(), ForceFactionStandings(), using(), Perpetuum.RequestHandlers.Standings

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, Perpetuum.Modules.EffectModules, GetProperties(), ShieldHardenerModule(), UpdateAllProperties(), CreateEffect()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Delete(), IZoneUnitRepository, Perpetuum.Zones.ZoneEntityRepositories, Update(), Insert()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Insert(), Delete(), Update(), Perpetuum.Zones.ZoneEntityRepositories, DefaultZoneUnitRepository()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, CreateFromRecord(), SapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers, SapAttackers(), CreateSapAttackersSpawn()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, using(), MissionDeliver(), Perpetuum.RequestHandlers.Missions, if(), HandleRequest()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, DbQuery(), ExecuteHelper(), foreach(), SetParameter(), if(), Execute()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationHangarSetAccess, if()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, Perpetuum.Zones, GetEnumDictionary(), foreach(), DistanceConstants, if()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest(), if()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, GetTrade(), ITradeService, Perpetuum.Services.Trading, AddTrade(), ClearTrade()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, if(), using(), Perpetuum.RequestHandlers.Production, ProductionLineSetRounds(), HandleRequest()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, SetLoots(), using(), SetAlive(), if(), incrementLifeSpan(), PopRelic()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, ArenaRelic, Perpetuum.Services.Relics.Relics, if(), PopRelic(), SetAlive()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, using(), switch(), Perpetuum.RequestHandlers, HandleRequest(), TryGetRobotFromZone(), foreach()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Identifier(), OfNullableInt(), Perpetuum.AdminTool.Editing, Of(), OfNullableLong()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, catch(), HandleRequest(), MarketGetInfo, Perpetuum.RequestHandlers.Markets, foreach()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, INpcPresence, IsActivePresence(), Perpetuum.Zones.NpcSystem, SetActivePresence(), DeactivatePresence()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, UpdateProperty(), Perpetuum.Modules, AcceptVisitor(), ArmorRepairerBaseModule(), AddProperty(), ArmorRepairModule()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, HandleRequest(), PBSSetStandingLimit, Perpetuum.RequestHandlers.Zone.PBS, using(), if()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, GenerateRandomPointsOnly(), foreach(), SendDrawFunctionFinished(), PlaceOneType()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, ToHunterPatrolAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Update(), ToHunterRetreatAI(), ToHunterSelfDestructAI()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, ITechTreeService, GetUnlockedNodes(), Perpetuum.Services.TechTree, NodeUnlocked(), AddInfoToDictionary()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), IndustrialPrimaryLockSelectionStrategySelector(), Create(), IndustrialPrimaryLockSelectionStrategyBuilder(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder(), IndustrialPrimaryLockSelectionStrategySelector(), Build()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, Factory(), EnqueueMiningLog(), Update(), while(), MiningLogEntry, Perpetuum.Zones

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, HandleRequest(), BaseGetMyItems(), if(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, foreach(), Perpetuum.Items, ItemRepairer, Visit(), Repair()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): HunterRemoteControllerModule.cs, HunterRemoteControllerModule.cs, AddProperty(), Perpetuum.Modules, HunterRemoteControllerModule(), SetupEffect(), CreateAndConfigureRcu()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, AcceptVisitor(), TerrainDegradeOperation(), Prepare(), Perpetuum.Zones.Terrains.Terraforming, DoTerraform()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, switch(), return(), HandleRequest(), GetMyKillReports, Perpetuum.RequestHandlers

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, GetDamageBuilder(), FirearmWeaponModule(), Perpetuum.Modules.Weapons, CheckAccuracy(), AddProperty()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, Factory, Perpetuum, RegisterCreator(), if(), TryCreate()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, return(), HandleRequest(), GetDefinitionConfigDict(), GetDefinitionConfigUnits(), Perpetuum.RequestHandlers

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, SaveAs(), Perpetuum.AdminTool.Export, CopyToClipboard(), if(), ExportScriptViewModel()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, if(), Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach(), CharacterGetProfiles()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, if(), AdvanceTarget_WithQuantity(), Advance_SimpleTarget(), PerpetuumException(), WriteSuccessLog(), MissionTargetInProgress()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, OnRiftRemovedFromZone(), while(), RiftSpawnPositionFinder(), Perpetuum.Services.RiftSystem, Update(), if()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, NewSeason(), NavigateToSeason(), LoadAsync(), catch(), ShowPackagesPanel(), OnPropertyChanged()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, PerpetuumException(), UpdateGlobalPurchaseCount(), ItemShop(), if(), GetAll(), CheckStanding()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, HandleRequest(), AccountBan(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), if()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, GetDebugInfo(), PBSActiveObjectAction(), ToDictionary(), FeedWithItems(), Perpetuum.Zones.PBS.Reactors, CoreFromEnergyWell()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, HandleRequest(), AccountUnban(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, if()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, foreach(), HandleRequest(), MarketFlush(), using(), Perpetuum.RequestHandlers.Markets

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, values(), DeleteArtifact(), ZoneArtifactRepository(), Perpetuum.Zones.Artifacts.Repositories, InsertArtifact()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, if(), GetAllByPresence(), FlockConfigurationRepository(), GetAll(), Delete(), cast()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, Enter(), Update(), ToAttackCombatDroneAI(), ToRetreatCombatDroneAI(), ToGuardCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, foreach(), TechTreeResearch, Perpetuum.RequestHandlers.TechTree, using(), HandleRequest()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, if(), HandleRequest(), PerpetuumException(), FieldTerminalInfo, Perpetuum.RequestHandlers.Zone

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, foreach(), LeaveChannel(), if(), DiscordIntegrationMessage(), UpdateChannel(), ChannelManager()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, Add(), foreach(), Update(), TimerList, Perpetuum.Timers

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), using(), RemoveAmmo()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, EntityDefaultOptions(), Position(), return(), ToGenxyString(), Perpetuum.EntityFramework

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, OnLoaded(), if(), InitializeComponent(), EconomyInsuranceView(), Perpetuum.AdminTool.Views

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, if(), KioskInfo, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, Parse(), ToBytes(), ToString(), Message(), Perpetuum

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, HarvestLogEntry, Factory(), EnqueueHarvestLog(), while(), Update(), Perpetuum.Zones

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, Perpetuum.RequestHandlers, HandleRequest(), ProximityProbeRegisterSet(), if(), using()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, if(), OnSpawning(), DoSpawning(), ExpireWave(), DoBeams(), CheckReinforcements()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, ToDictionary(), if(), AcceptVisitor(), GetTeleportDescriptions(), Perpetuum.Zones.Teleporting

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted(), SendRobotTemplateList(), HandleRequest(), RobotTemplateRequestHandler()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, CreateCollector(), IsVisible(), InsertAveragePrice(), Perpetuum.Services.MarketEngine, GetAveragePriceByMarket(), GetBaseEid()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveEnablerExtension(), HasDuplicatePointTypes(), foreach(), RemoveResearchCost(), if(), RemoveTechTreeRow()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithSourcePosition(), BeamBuilder(), if(), WithDuration(), WithPosition(), WithTargetPosition()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, PerpetuumException(), Check(), if(), Argument(), Perpetuum

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel(), if(), MatchesFilter(), Perpetuum.AdminTool.ViewModels, OnFilterChanged()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, Perpetuum.Services.Looting, ILootService, GetIntrusionLootInfos(), GetFlockLootInfos(), GetNpcLootInfos()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, Receive(), ISearcher, Open.Nat.Discovery, AnalyseReceivedResponse(), Search()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow(), InitializeComponent(), OnReloadClick(), Perpetuum.AdminTool.Views, OnCloseClick()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, ReloadAsync(), Perpetuum.AdminTool.ViewModels, foreach(), catch(), PresenceFlocksViewModel()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, Perpetuum.Items, GetDefaultPrice(), GetAverageWorldPriceByComponents(), GetAveragePrice(), Factory(), LoadPrices()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, ToString(), Perpetuum.Zones.NpcSystem.Reinforcements, if(), GetActivePresence(), GetAllActivePresences(), HasActivePresence()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, ToAggressorAI(), Enter(), FillModuleActivators(), Perpetuum.Zones.NpcSystem.AI, Update(), ToHomeAI()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, using(), ProductionInsuranceBuy(), if(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, StealthModule(), AddProperty(), CalculateCorePerTick(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.29
Nodes (7): IState.cs, _onUpdate(), _onExit(), _onEnter(), IState, Create(), Perpetuum.StateMachines

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Insert(), Perpetuum.Robots.Fitting, CharacterFittingPresetRepository(), GetAll(), Get()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, if(), GenerateLoot(), ArtifactLootItems(), TrainingArtifactLootGenerator(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, using(), ZoneSetReinforceCounter, Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), for()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, OnCreateClick(), Perpetuum.AdminTool.Views, InitializeComponent(), NewEntityWindow(), OnCancelClick()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, GetBySteamId(), GetAccessLevel(), Get(), Perpetuum.Accounting, IAccountRepository

### Community 991 - "Entity (Community 991)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, foreach(), SpreadAggro(), NpcReinforcementSpawner(), if(), UpdateAggro(), CleanupAllAttackers()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, InitializeComponent(), AddNpcLootRowWindow(), OnCancelClick(), OnAddClick(), Perpetuum.AdminTool.Views

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, using(), Perpetuum.RequestHandlers.Corporations, if(), CorporationDropRoles, HandleRequest()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, using(), HandleRequest(), foreach(), CorporationSetMembersNeutral(), Perpetuum.RequestHandlers.Corporations

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, ToDictionary(), Perpetuum.Services.Relay, GoodiePack, for(), if()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, FittingPresetDelete, using(), SendAllPresetsToCharacter(), HandleRequest(), Perpetuum.RequestHandlers.FittingPreset

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, AddProperty(), AcceptVisitor(), OnApplyingEffect(), Perpetuum.Modules.EffectModules, SetupEffect(), CanApplyEffect()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, RemoveInvite(), Perpetuum.Groups.Gangs, Stop(), OnGangDisbanded(), foreach(), GetInvites()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, if(), GetBossInfoByFlockID(), CreateBossInfoFromDB(), NpcBossInfoBuilder(), Perpetuum.Zones.NpcSystem

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, InitializeComponent(), AddKeyWindow(), OnAddClick(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef, Perpetuum.RequestHandlers.Zone, catch(), HandleRequest(), foreach()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, Perpetuum.RequestHandlers.Characters, CharacterRename(), HandleRequest(), if(), PerpetuumException()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, Perpetuum.RequestHandlers.Zone, PerpetuumException(), ZoneDrawBlockingByEid(), HandleRequest(), if()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckCombatState(), CheckActiveModules(), CheckPvpState(), CheckContainerType(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 914 - "Entity (Community 914)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, CreateSparksListMessage(), if(), CreateUnlockedSparkFromRecord(), SetSparkState(), UnlockSpark(), SparkHelper()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, using(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), FittingPresetSave(), SendAllPresetsToCharacter()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, PerpetuumException(), Perpetuum.RequestHandlers, if(), HandleRequest(), ItemShopList()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, HandleRequest(), SparkTeleportDelete(), using(), Perpetuum.RequestHandlers.Sparks, if()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetTargetTeleport(), SetSourceZone(), SetSourceTeleport(), TeleportDescriptionBuilder(), SetType(), SetTargetZone()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Save(), if(), AppSettingsStore, Perpetuum.AdminTool.Settings, Load()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, BuildCommand(), Perpetuum.Common.Loggers, Log(), PerpetuumException(), if()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, FromRecord(), Perpetuum.Services.MissionEngine.Missions, if(), MissionResolveInfo, InsertToDb()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, Perpetuum.RequestHandlers.AdminTools, AccountGet(), HandleRequest(), if(), PerpetuumException()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, Build(), Perpetuum.Zones.NpcSystem.TargettingStrategies, WithStrategy(), CombatPrimaryLockSelectionStrategySelector(), CombatPrimaryLockSelectionStrategyBuilder()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, if(), SocialDeleteFriend, Perpetuum.RequestHandlers.Socials, HandleRequest(), using()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Convert(), Perpetuum.Groups.Corporations.Applications, InsertToDb(), GetAllByCharacter(), Converter, DeleteFromDb()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, HandleRequest(), if(), PerpetuumException(), MarketGetDefinitionAveragePrice(), Perpetuum.RequestHandlers.Markets

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, if(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneNpcFlockSet()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetNodes(), GetGroupInfos(), TechTreeInfoService, Perpetuum.Services.TechTree, GetPrices()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, if(), SetCorePerTick(), OnTick(), CoTEffect, Perpetuum.Zones.Effects

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, Init(), IEquipmentSetRepository, GetThresholds(), GetSetIdsForDefinition(), Perpetuum.Robots.EquipmentSets

### Community 936 - "Entity (Community 936)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, return(), foreach(), InsuraceFacility(), GetInsurancePrice(), InsuranceBuy(), if()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, ProcessNpcThreats(), if(), BodyPullThreatHelper(), Perpetuum.Zones.NpcSystem.AI, Visit()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, CommandDelegate(), IsAdmin(), TryParseAdminCommand(), IsAdminCommand(), commandMethod(), Perpetuum.Services.Channels.ChatCommands

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, _calculator(), Heuristic(), HeuristicCalculator(), Calculate(), Perpetuum.PathFinders

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, AnonymousObserver(), _onCompleted(), _onNext(), Perpetuum.Reactive, _onError()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, UnitHelper(), GetAllPublicDockingBases(), if(), return(), DockingBaseHelper(), CreateUnit()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, PerpetuumException(), SignInSteam(), Perpetuum.RequestHandlers, LoadAccount(), if()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, AddSafeSpawnPoint(), NpcPlaceSafeSpawnPoint, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ScoringModeOption(), if(), foreach(), ValidateStep1(), OnPropertyChanged(), ActivityTypeOption()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostRepair, OutpostMill, OutpostPrototyper, OutpostRefinery, Perpetuum.Services.ProductionEngine, OutpostResearchLab

### Community 943 - "Entity (Community 943)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct(), GetConstructionAmmoLootOnDead(), GetByTargetDefinition(), ComputeAmountOnDead(), ComputeAmountOnDeconstruct()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, PBSSetReimburseInfo, Perpetuum.RequestHandlers, HandleRequest(), using(), if()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, catch(), DoHarvesting(), CreateBeam(), LargeHarvesterModule(), Perpetuum.Modules, if()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, PBSArmorRepairerNode(), if(), WarmUpEnergyState(), EnergyStateFactory(), foreach(), ActiveEnergyState()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, OnAction(), foreach(), if(), NeuralyzerModule(), Perpetuum.Modules

### Community 948 - "Entity (Community 948)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, if(), CheckInactivePlayers(), CheckPlayersInRange(), foreach(), PassiveHackingSAP(), UpdatePlayerScores()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnPropertyChanged(), OnSeasonCountChanged(), OnItemCountChanged(), OnNameChanged(), Perpetuum.AdminTool.Packages

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, OnTick(), InvulnerableEffect, if(), OnRemoved(), Perpetuum.Zones.Effects

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), foreach(), CorporationDocumentOpen

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, using(), PBSRenameNode, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), if()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, RemoveInvite(), IGangInviteService, GetInvites(), AddInvite(), Perpetuum.Groups.Gangs

### Community 998 - "Entity (Community 998)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, BuildStatusMessage(), using(), if(), OnFirst(), SendMailStatusAsync(), ExpiringPBSDockingBase()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, VisitGravelLayer(), CompareTo(), VisitLiquidLayer(), VisitOreLayer(), while(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, Perpetuum.RequestHandlers.Characters, CharacterCheckNick(), if(), catch(), HandleRequest()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, Perpetuum.Zones.Teleporting, VisitMobileStrongholdTeleport(), VisitTeleport(), VisitMobileWorldTeleport(), VisitMobileTeleport()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, CorporationDocument(), if(), ToDictionary(), foreach(), CorporationDocumentConfig(), DeleteAllRegistered()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, while(), Perpetuum.Threading, Update(), if(), fixed()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, OnSelectedPackageChanged(), OnActivityTypeChanged(), OnSelectedEquipmentSetChanged(), InitializeMaterialLists(), OnTargetDefinitionIdChanged(), Perpetuum.AdminTool.Seasons

### Community 921 - "Entity (Community 921)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, Perpetuum.Services.ProductionEngine, Init(), for(), Factory(), WriteToSql(), ToDictionary()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, Perpetuum.RequestHandlers.Channels, if(), foreach(), ChannelCreateForTerminals(), HandleRequest()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, foreach(), Perpetuum.Accounting.Characters, GetCharacterIDs(), ToCharacter(), if()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, foreach(), ProductionInProgressCorporation(), Perpetuum.RequestHandlers.Production, if(), HandleRequest()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, OnTakeOver(), OnDamageTaken(), IncrementNpcScore(), IncrementPlayerScore(), foreach(), Perpetuum.Zones.Intrusion

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, PerpetuumException(), IntrusionSAPGetItemInfo, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), if()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, PerpetuumException(), GangInvite()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Create(), if(), AnonymousDisposable(), Dispose(), Perpetuum.Threading

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, UnicastAddresses(), Open.Nat.Utils, DnsAddresses(), GatewayAddresses(), IIPAddressesProvider

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule(), CreateDeployableItem(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, CharacterDelete(), if(), Perpetuum.RequestHandlers.Characters, HandleRequest(), using()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, Perpetuum.AdminTool.ViewModels, while(), RobotTemplateSlotViewModel(), OnModuleDefinitionChanged(), PopulateModulePicks(), CategoryFlagsMask()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, ISparkTeleportRepository, GetCommon(), GetAllByCharacter(), GetAllByDockingBase(), Perpetuum.Services.Sparks.Teleports

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionReset(), if(), using()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, HandleRequest(), MissionFlush(), foreach(), using(), Perpetuum.RequestHandlers.Missions

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, OnPropertyChanged(), TranslationRow, Perpetuum.AdminTool.Translations, if(), HasValue()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, if(), Perpetuum.Common, SettingsLoader(), foreach(), LoadSettingsFromFile()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, return(), Get(), Perpetuum.Zones, GetNameByZoneId(), ZoneStorage

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, Contains(), Clear(), IThreatManager

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneItemShopList, PerpetuumException()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.29
Nodes (7): Module.cs, OnUpdateProperty(), Module(), if(), foreach(), AddProperty(), ApplyRobotPropertyModifiers()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, CleanEnvironmentFromLayers(), if(), using(), foreach(), CleanEnvironmentWithMirrorAndTurns(), DrawEnvironmentWithMirrorAndTurns()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, Perpetuum.RequestHandlers.Production, if(), HandleRequest(), using(), ProductionLineStart()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, TerrainLock(), if(), Perpetuum.Zones.Locking.Locks, AcceptVisitor(), Equals()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, OnAddClick(), AddTemplateRelationRowWindow(), OnCancelClick()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted(), using(), RobotTemplateDelete(), HandleRequest()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, Perpetuum.RequestHandlers, ForceDock, ForceDockAdmin(), HandleRequest(), using()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, Update(), UpdateHostile(), ToAggressorAI(), Exit(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, Perpetuum.Services.Looting, foreach(), Generate(), CompositeLootGenerator(), GetInfos()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow(), InitializeComponent(), OnCancelClick(), Perpetuum.AdminTool.Views, OnOkClick()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, IsPassable(), if(), DamageToPlantOnArea(), for(), IsBlocked(), ClearPlantBlocking()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, HandleRequest(), AccountOpenCreate(), if(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, LoadAsync(), foreach(), Refresh(), SeasonStatisticsViewModel(), Perpetuum.AdminTool.ViewModels

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap(), using(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, OnSubscribe(), GetCurrentDayTime(), if(), Subscribe(), Update(), Perpetuum.Services.Daytime

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.29
Nodes (7): LandMine.cs, OnDead(), IsDetected(), if(), GetThis(), CheckDeploymentAndThrow(), UpdateVisibility()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), foreach()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, ModifyCycleTime(), if(), IntrusionScannerAmmo()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, GetWorldTargets(), if(), foreach(), Perpetuum.Zones.Teleporting, TeleportWorldTargetHelper()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, DefaultZoneUnitReader(), foreach(), Perpetuum.Zones.ZoneEntityRepositories, if(), GetAll()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, Perpetuum.AdminTool.Views, LoginWindow(), PwdBox_PasswordChanged(), if(), InitializeComponent()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, action(), Perpetuum, using(), if(), for()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, GetCharacterHighScores(), UpdateHighScore(), HighScoreService, Perpetuum.Services.HighScores, where(), GetHighScores()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, GetCharacterHighScores(), GetHighScores(), IHighScoreService, UpdateHighScore(), Perpetuum.Services.HighScores

### Community 859 - "Entity (Community 859)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, if(), OnUpdate(), OnPresenceExpired(), foreach(), OnSpawned()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, RemoveEffect(), Perpetuum.Zones.Effects.ZoneEffects, AddEffect(), IZoneEffectHandler, OnEnterZone()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, RespawnAllDeadNpcs(), ModifyRespawnMultiplier(), CreateMemberInZone(), NormalFlock(), if(), Log()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, if(), LevelTerraformingOperation(), AcceptVisitor()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, Perpetuum.Zones.Teleporting, ITeleportDescriptionRepository, GetAll(), Insert(), UpdateActive()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, Perpetuum.RequestHandlers.Zone, ZoneCleanBlockingByDefinition(), if(), foreach(), HandleRequest()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, Perpetuum.AdminTool.Views, OnReloadClick(), InitializeComponent(), PackagesView(), if()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, if(), using(), SocialBlockFriend

### Community 984 - "Entity (Community 984)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, CanApplyEffect(), AcceptVisitor(), Perpetuum.Modules.EffectModules, OnError(), SetupEffect(), OnApplyingEffect()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, OnAction(), if(), ConsumeAmmo(), CoreBoosterModule(), Perpetuum.Modules

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, Perpetuum.Modules.EffectModules, AcceptVisitor(), SetupEffect(), if(), ArmorHardenerModule

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, IntIDGenerator(), Perpetuum.IDGenerators, CreateLongIDGenerator(), LongIDGenerator(), CreateIntIDGenerator()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, OnCancelClick(), NewTemplateWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCreateClick()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, using(), Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationHangarPayRent

### Community 890 - "Entity (Community 890)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, Perpetuum.Zones.NpcSystem.Presences, LoadFlocks(), CreateFlockConfigurationBuilder(), _flockConfigurationBuilderFactory(), for(), DirectPresence()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, CompositeArtifactGenerator(), AddGenerator(), GenerateArtifacts(), foreach()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcDeleteSafeSpawnPoint, HandleRequest(), using()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, catch(), PublishMessage(), if(), lock(), NotifyListeners(), EventListenerService()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, IIndustrialValueManager, Contains(), Clear(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Remove()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, if(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountDelete()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, Perpetuum, FromDelta(), return(), IsBetween(), GetHashCode(), ToString()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, ReadLayerAsByteArray(), CreateLayerPath(), CreatePath(), MoveLayerFile(), Perpetuum.IO

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, ProductionRemoveFacility(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production, if()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, if(), OnStateChanged(), HostStateService, Perpetuum.Host, catch()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, Pack(), Perpetuum.Items, if(), PerpetuumException(), foreach(), ItemPacker

### Community 835 - "Entity (Community 835)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Rollback(), Perpetuum.Data, _onCommit(), InDoubt(), Commit(), Prepare()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetTerritoryVisibility

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, PerpetuumException(), Activate(), Perpetuum.Items, if(), RespecToken

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, Perpetuum.Services.TechTree, AddInfoToDictionary(), CachedTechTreeService(), NodeUnlocked(), GetUnlockedNodes()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, Perpetuum.Modules, OnAction(), ModifyValueByReactorRadiation(), AddProperty(), OnError(), AcceptVisitor()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, HandleRequest(), using(), MissionStart(), Perpetuum.RequestHandlers.Missions, if()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, NotImplementedException(), foreach(), GangRepository(), InsertMember(), if(), PerpetuumException()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, foreach(), AddWithStack(), AddMany(), Perpetuum.Services.Looting, if()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Perpetuum.AdminTool.Editing, Clear(), AddNewEntityName(), Add(), ChangeQueue

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, IArtifactReader, GetArtifactLoots(), GetArtifactInfo(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), PollAnswer, using()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, Create(), CombatPrimaryLockSelectionStrategySelector(), CombatPrimaryLockSelectionStrategyBuilder(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TryUseStrategy()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, WithIDGenerator(), Factory(), Perpetuum.Zones.NpcSystem.Flocks, action(), FromDictionary(), SetHomeRange()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, FindMyStructure(), ReadMissionInProgressByRecord(), switch(), for(), if(), foreach()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneDecorSet, PerpetuumException()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, if(), Perpetuum.RequestHandlers.Zone, ZoneForceDeconstruct, using(), HandleRequest()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.29
Nodes (7): Logger.cs, DebugInfo(), Perpetuum.Log, Error(), Logger(), Exception(), DebugWarning()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, ForceRemove(), if(), Update(), GangInviteInfo(), Perpetuum.Groups.Gangs

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, SampleEnvironment(), IEnvironmentHandler, CollectEnvironmentFromPosition(), ListEnvironmentDescriptions(), Perpetuum.Zones.Environments

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, ProximityProbeRemove

### Community 960 - "Entity (Community 960)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, Remove(), Update(), if(), AwardPseudoThreats(), AddOrRefreshExisting()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, IsMatchingWithItem(), GetCalibrationDefaults(), if(), RandomResearchKit(), Perpetuum.Services.ProductionEngine.ResearchKits

### Community 927 - "Entity (Community 927)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, TriggeredMissionStart(), GetFinishedAndLastMissions(), if(), SelectAndStartRandomMission(), SelectAndStartConfigMission(), PerpetuumException()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, IsArmed(), Arm(), Detonate(), if(), Perpetuum.Zones.Effects

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, Perpetuum.RequestHandlers.Extensions, ExtensionBuyEpBoost(), if(), HandleRequest(), using()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, catch(), foreach(), Perpetuum.RequestHandlers.Zone, ZoneDrawAllDecors, HandleRequest()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, CorporationSearch, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), PerpetuumException()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Min(), Average(), Max(), Divide(), DivideTicks(), Perpetuum

### Community 903 - "Entity (Community 903)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, ToPlayerOrGetOwnerPlayer(), SendMessageToPlayers(), Perpetuum.Zones, GetPlayerOrThrow(), GetPlayer(), GetCharacters()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, Perpetuum.Zones.Teleporting, foreach(), if(), ToDictionary(), SelectMany()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, RandomFlockSelector(), Perpetuum.Zones.NpcSystem.Presences, SelectRandomFlockByPresence(), foreach(), if()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, BaseListFacilities(), if(), HandleRequest(), Perpetuum.RequestHandlers, switch()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, Perpetuum.Modules, AddProperty(), ModifyValueByReactorRadiation(), AcceptVisitor(), OnAction(), OnError()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, UpnpSearcher(), if(), Discover(), Exception(), foreach(), catch()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, LayerFileIO(), if(), for(), foreach(), while(), CreateTerrainDataFilename()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, for(), LineOfSight(), GetAltitude(), Perpetuum.Zones, CylinderIntersection(), LOSResult

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, OnConfirmClick(), OnCancelClick(), Perpetuum.AdminTool.Views, ConfirmSqlWindow(), InitializeComponent()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, OnBackClick(), while(), InitializeComponent(), SeasonDetailView(), Perpetuum.AdminTool.Views

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, IPresenceManager, GetPresences(), CreatePresence(), AddPresence(), Perpetuum.Zones.NpcSystem.Presences

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, OnFirstLoaded(), if(), InitializeComponent(), AutoMarketView(), Perpetuum.AdminTool.Views

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, Perpetuum.AdminTool.Views, OnFirstLoaded(), InitializeComponent(), await(), EconomyNicFlowView()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, Perpetuum.Services.MarketEngine, GetProfitingOwner(), if(), Visit(), ProfitingOwnerSelector

### Community 888 - "Entity (Community 888)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, FillBufferWithCurrentAltitude(), ExecuteTerraforming(), DisplaySlopesFromBuffer(), return(), if(), CalculateBufferOffset()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, CreateCharacterWizardData(), HandleRequest(), LoadCwData(), CharacterWizardData(), Perpetuum.RequestHandlers.Characters

### Community 883 - "Entity (Community 883)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, RefreshFilter(), foreach(), OnPropertyChanged(), RebuildPickItems(), catch(), if()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Perpetuum.Items, AddProperty(), ServerWideEpBooster, Activate(), Initialize()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, GetRegisteredCharacters(), GetMaxRegisteredCount(), CharactersRegisterHelper(), ReloadRegistration(), Perpetuum.Zones.PBS

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, if(), CalculateEp(), GathererModule(), OnGathererMaterial(), Perpetuum.Modules

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, AddSafeSpawnPoint(), HandleRequest(), NpcAddSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, TransportAssignmentTake, HandleRequest(), TakeTransportAssignment(), Perpetuum.RequestHandlers.TransportAssignments, using()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint, SendSafeSpawnPoints(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 919 - "Entity (Community 919)"
Cohesion: 0.29
Nodes (7): Trade.cs, Perpetuum.Services.Trading, SetOffer(), GetItems(), TransferItems(), SendFinishCommand(), Factory()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), ZoneSetRuntimeZoneEntityName, if()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, Contains(), Perpetuum.Collections, CopyTo(), TryGetValue(), ContainsKey(), Clear()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, AccountConfirmEmail(), if(), HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, ConvertBack(), Convert(), EnumIntConverter, Perpetuum.AdminTool.Common, if()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, values(), CorporationTransactionLogger, Perpetuum.Groups.Corporations, BuildCommand(), if()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, HandleRequest(), PerpetuumException(), ZoneGetZoneObjectDebugInfo(), Perpetuum.RequestHandlers, if()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, if(), HandleRequest(), CorporationInviteReply(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, return(), Perpetuum.ExportedTypes, HasFlag(), SetFlag(), EntityAttributeFlags()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, HandleRequest(), for(), Perpetuum.RequestHandlers, ZoneCopyGroundType()

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, LoadExtensionCategories(), ExtensionCategoryList(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, Perpetuum.RequestHandlers.Corporations, CorporationVoteSetTopic, HandleRequest(), using()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, SendStandingToDefaultAlliances(), Perpetuum.Services.Standing, GetStandingForDefaultCorporations(), GetStanding(), GetStandingForDefaultAlliances()

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, CheckEnablerEffect(), DrillerModule(), if(), DoExtractMinerals(), foreach()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, EjectCargo(), IndustrialTurret(), if(), Kill(), IsHostile()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, catch(), Perpetuum.Zones.Effects.ZoneEffects, CreateZoneEffectFromRecord(), GetStaticZoneEffects()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, MarketStateRequestHandler(), GetMarketState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, MissionArtifactGenerator(), GenerateArtifacts(), if()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, GenxyException(), CanUse(), switch(), PerpetuumException(), if()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, if(), Perpetuum.Services.EventServices.EventProcessors, DiscordIntegrationHandler(), HandleMessage()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, lock(), DamageProcessor(), ProcessDamage(), if(), OnRequipUnit()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, CachedRobotTemplateReader(), GetAll(), Init(), Perpetuum.Items.Templates

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, if(), Perpetuum.RequestHandlers.Zone, UseItemVisitor(), Visit()

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, if(), DirectionalScannerAmmo, Perpetuum.Zones.Scanning.Ammos, AcceptVisitor()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), TryGetValidPosition(), ValidateMessage(), return()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketTaxChange

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), CheckCombatState(), CheckFieldTerminalRange(), CheckContainerType()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, using(), MissionSpotUpdate, HandleRequest()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarFolderSectionCreate(), using()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, WeatherMonitor(), Perpetuum.Services.Weather, WeatherEventListener(), _onNext()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarLogSet, HandleRequest(), using()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, while(), Perpetuum.AdminTool.Templates, RobotTemplateRelationRepository(), LoadAllAsync()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, HasAccess(), foreach(), CheckAllowedTypesForAddAndThrowIfFailed(), return(), if()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, IRequestHandler, HandleRequest(), RequestHandlerProfiler(), Perpetuum.Host.Requests

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, CorporationMyStandings(), if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, foreach(), RebuildSlots(), PopulatePicks(), if(), LoadFromGenxy()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, Perpetuum.Zones, GetPlayer(), IZoneManager, ZoneManager, TryGetPlayer()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, ToString(), Perpetuum, FromLength(), GetHashCode(), return()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp, HandleRequest(), using(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, AddProperty(), Initialize(), RemoteControlledUnit, Perpetuum.Zones.RemoteControl

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionLineDelete(), using()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, MissionStartFromZone(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, if(), StandingList()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, if(), GetCharacterSocial(), Perpetuum.Services.Social, SocialService

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, Perpetuum.RequestHandlers.Production, using(), ProductionReprocess(), HandleRequest()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, InsertArtifact(), DeleteArtifact(), TrainingZoneArtifactRepository, Perpetuum.Zones.Artifacts.Repositories

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, AcceptVisitor(), Perpetuum.Modules.EffectModules, OnStateChanged(), OnAction(), CanApplyEffect()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneHealAllWalls

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, ZoneItemShopBuy

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), SelectActiveRobot()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Build(), Create(), ToDictionary(), Perpetuum.Items.Templates, Validate()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using(), PBSSetConnectionWeight

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, TechTreeGetLogs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, if()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, SendRobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), RobotTemplateList()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionRefine()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, Perpetuum.RequestHandlers.Characters, CharacterSettingsGet, if(), HandleRequest()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, using(), InvokeAsync(), SoapClient(), if(), GetWebResponse()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneInfo(), GetZoneConfigDictionary(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Size(), Perpetuum.Collections.Spatial, CalculateGridSize(), Grid

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, HandleRequest(), Perpetuum.RequestHandlers, TransferData(), if()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionMergeResearchKitsMulti()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, Perpetuum.AdminTool.Npc, LoadByPresenceAsync(), FlockLoad, FlockSummary, LoadAllAsync()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteDelete

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, Find(), CheckResult(), FindClosestWalkable(), GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, GetTargetsByPosition(), if(), ApplyFieldEffect(), FieldEccmEffectGenerator(), AddProperty()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), GetRifts, if()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, if(), MissionResolveTest(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, ReturnToHomePosition(), Perpetuum.Zones.NpcSystem.AI, Update(), ToAggressorAI(), Exit()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, using(), MassMailSend, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, if(), Insert(), Update(), Perpetuum.Robots.Fitting, Delete()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, ProcessCircleHardEdge(), if(), for(), UpdateControlInfoWithinRange(), using()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, Translate(), CanRefresh(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), AutoMarketStatisticsViewModel()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, Perpetuum.Robots, foreach(), RobotSetup(), if()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, while(), Query(), foreach(), Perpetuum.Collections.Spatial, for()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, CorporationHangarSetName, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, HandleRequest(), ProductionPrototypeStart(), Perpetuum.RequestHandlers.Production, using()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Tag(), ITaggable, GetTagger(), Perpetuum.Units

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, Node(), CompareTo(), GetHashCode(), Perpetuum.Zones.NpcSystem.AI

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, UpdateNews, Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.33
Nodes (6): Behavior.cs, switch(), Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior(), Create(), AggressiveBehavior()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, CachedRobotTemplateReader(), RobotTemplatesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, ToActiveAI(), TurretAI(), Update(), Perpetuum.Zones.NpcSystem.AI, Enter()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), RedeemableItemActivate()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, if(), HandleRequest(), ZoneNpcFlockSetParameter, Perpetuum.RequestHandlers.Zone

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.33
Nodes (6): Layer.cs, for(), Layer(), OnUpdating(), OnAreaUpdated(), OnUpdated()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, IUpdateableLayer, Perpetuum.Zones.Terrains, CopyFromStreamToArea(), CopyAreaToByteArray()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.33
Nodes (6): Wallet.cs, ToString(), OnCommited(), Wallet(), Perpetuum.Wallets, GetBalance()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, ArtifactScannerAmmo(), Perpetuum.Zones.Scanning.Ammos, AcceptVisitor(), if()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI(), ToEscortIndustrialDroneAI(), Enter()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, HandleRequest(), RobotTemplateBuild(), Perpetuum.RequestHandlers.RobotTemplates, using()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, IsDefinitionDynamic(), OnInsertToDb(), GetDynamicTemplateDefinition(), CheckTargetForForgeAndThrowIfFailed(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, PBSSetEffect, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, SendSafeSpawnPoints(), NpcListSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionLineCalibrate()

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, HandleRequest(), JumpAnywhere(), using(), Perpetuum.RequestHandlers.Zone

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentUpdateBody, using()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationForceInfo

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarFolderSectionDelete(), using()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, CompositeArtifactReader(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, AddReader()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetNote, if()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, using(), Perpetuum.RequestHandlers.Production, ProductionSpawnCPRG, HandleRequest()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, Perpetuum.Zones.Artifacts, Artifact(), ToDictionary(), ToString()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, GangInviteService(), AddInvite(), Start(), Update(), if()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterSetAvatar

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, PBSEnergyWell(), foreach(), if(), SaveToDb(), return()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment, HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, foreach(), GetAllBySparkID(), SparkExtensionsReader, Perpetuum.Services.Sparks

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, CompositeLogger(), foreach(), Log(), Perpetuum.Log.Loggers

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, IBlobHandler, ApplyBlobPenalty(), Perpetuum.Zones.Blobs, UpdateBlob()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Update(), NullMovement, Perpetuum.Zones.Movements, Start()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, DeliverSingleMission(), DeliverMissionByRequest(), GenerateDeliveryHelpers(), PerpetuumException(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, CreateTargetItem(), Perpetuum.Services.ItemShop, RemoveFromContainer(), CheckGlobalLimit(), ToDictionary()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationSetColor, HandleRequest()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, CharacterList(), foreach(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionCancel()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), Ping

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, HandleRequest(), FittingPresetList, Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, HandleRequest(), ZoneClearWalls, Perpetuum.RequestHandlers.Zone, if()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, PickRandom(), HandleRequest(), Perpetuum.RequestHandlers.Zone, IsGroundTypeFilled(), ZoneFillGroundTypeRandom

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, HandleRequest(), PBSGetReimburseInfo, Perpetuum.RequestHandlers, SendReimburseInfo()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, ToString(), GetBlockingHeight(), return(), CheckConsistency(), PlantRule()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, PBSFeedableInfo, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, HandleRequest(), using(), ZoneNpcFlockDelete(), Perpetuum.RequestHandlers.Zone

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, IArtifactLoot, Perpetuum.Zones.Artifacts, GetLootItemBuilder(), ArtifactLoot()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, Perpetuum.Services.ExtensionService, DoGiveExtensionPointsToAccounts(), GiveExtensionPointsService, Update(), WasExtensionPointsCheckToday()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, LootInfo(), Perpetuum.Items, Gift(), Open()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, Perpetuum.Items, randomQuantity(), GetHashCode(), ToDictionary(), ToString()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, InitializeComponent(), OnCloseClick(), ExportScriptWindow(), Perpetuum.AdminTool.Views

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, Reprocessor(), RealMaxSlotsPerCharacter(), CollectReprocessSession(), if(), ReprocessQuery()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, RandomWalkableOnCircle(), Perpetuum.Zones.Finders.PositionFinders, CheckResult(), GetRandomPos()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, Perpetuum, if(), LogExceptions(), catch()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, Perpetuum, foreach(), HandleRemovedCacheItem(), DateTimeOffset(), Clear()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, IsAllNotIdle(), Update(), FindNextRoamingPosition(), RunTask(), Perpetuum.Zones.NpcSystem.Presences.PathFinders

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, EntityFactory(), Perpetuum.EntityFramework, if(), Create()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailOpen, using()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository(), GetAll(), Perpetuum.Robots.Fitting, Get()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, using(), HandleRequest(), MineralScanResultCreateItem, Perpetuum.RequestHandlers

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, using(), MissionAbort(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, foreach(), if(), OnPeriodOver(), RegisteredPlayer(), AlarmSwitch()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, Init(), OnConnectionCreated(), Perpetuum.Zones.PBS.ProductionNodes, AddToDictionary(), OnSave()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, Perpetuum.Groups.Corporations, HandleCorporationCommand(), GetOrAddCorporation(), Factory(), switch()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, LongToForegroundConverter, Perpetuum.AdminTool.Common, Convert(), ConvertBack()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, ZoneUploadScanResult(), Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, AdminCommandData, Perpetuum.Services.Channels.ChatCommands, Create(), CommandArgs()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetMessage(), GetPlayerKiller(), Perpetuum.Services.EventServices.EventMessages, NpcMessage()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, if(), Perpetuum.Zones.Beams, GetBeamByDefinition(), GetBeamDelay()

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, GangCreate(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, using()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.33
Nodes (6): Channel.cs, Channel(), SendToAll(), if(), SendToOne(), GetMember()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, Perpetuum.Zones.Terrains, GetLayerByType(), GetMaterialLayer(), ITerrain

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, Perpetuum.EntityFramework, DefinitionConfig(), if(), ToDictionary()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, GenerateTerritoryDictionary(), Perpetuum.RequestHandlers.Zone.PBS, foreach(), PBSGetTerritories, HandleRequest()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, using(), StackSelection, HandleRequest(), Perpetuum.RequestHandlers

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailMoveToFolder, using()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails, MassMailDelete

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, using(), MissionAdminTake(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, Build(), TrainingRewardBuilder(), if(), Perpetuum.Zones.Training.Reward

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingReward(), Perpetuum.Zones.Training.Reward, GetAllRewards(), TrainingRewardRepository()

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, if(), HandleRequest(), ProductionHistory, Perpetuum.RequestHandlers.Production

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.33
Nodes (6): Observer.cs, Dispose(), Observer, OnError(), Perpetuum.Reactive, Subscribe()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToDictionary(), ExtensionInfo(), Perpetuum.Services.ExtensionService, ToString()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, HandleRequest(), MissionGetOptions(), Perpetuum.RequestHandlers.Missions, if()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, MissionAdminListAll(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Artifact(), TrainingZoneArtifactReader, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Perpetuum.Zones.Beams, Add(), Clear(), IBeamService

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, catch(), if(), SetDecor(), DecorHandler(), return()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, Update(), ToRetreatCombatDroneAI(), ToEscortCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Perpetuum.Services.Relay, Update(), if(), ServerInfoService()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, IntrusionEnabler(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, PerpetuumException(), Perpetuum.Deployers, CreateDeployableItem(), if(), CanDeploy()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, ToHunterPatrolAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), Update(), ToHunterRetreatAI()

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, Perpetuum.Services.Mail, if(), TrackedMail, toDictionary()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToDetailedDictionary(), Perpetuum.Services.Mail, ToSimpleDictionary(), MassMail

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, Builder(), TransactionLogEventBuilder(), Perpetuum.Common.Loggers.Transaction, TransactionLogEvent

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, Perpetuum.RequestHandlers, GetAggregateFields(), LoadAggregateInfos(), HandleRequest()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, GetOrThrow(), GetContainersWithItems(), Container, return(), Perpetuum.Containers

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, GetByDefinition(), Perpetuum.Items, DefaultPropertyModifierReader, Init()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, if(), PBSNodeInfo

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, GetMaterialInfo(), LoadMaterials(), Perpetuum.Zones.Terrains.Materials, MaterialHelper()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, ToString(), Threat(), Perpetuum.Zones.NpcSystem.ThreatManaging, Multiply()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, Perpetuum.RequestHandlers.Characters, if(), CharacterIsOnline(), HandleRequest()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach(), CharacterNickHistory

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, if(), Perpetuum, IsNullOrEmpty(), foreach()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, PBSFeedItemsHander, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, TradeRetractOffer(), Perpetuum.RequestHandlers.Trades, lock(), HandleRequest()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, Perpetuum.RequestHandlers, HandleRequest(), RequestStarterRobot, using()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, HandleRequest(), EquipAmmo(), using(), Perpetuum.RequestHandlers

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Initialize(), NpcEgg, OnSummonSuccess(), Perpetuum.Zones.NpcSystem

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, if(), GetLootItems(), foreach(), IsInAssignment(), PrintDebug()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadAggregateFieldsAsync(), LoadThresholdsAsync(), LoadMembersAsync(), LoadAllSetsAsync(), Perpetuum.AdminTool.EquipmentSets

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, RandomFlockReader, Perpetuum.Zones.NpcSystem.Presences, Init(), GetByPresence()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, return(), DefaultSystemContainer, Create(), Perpetuum.Containers.SystemContainers

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, if(), HandleRequest(), CorporationBulletinModerate(), Perpetuum.RequestHandlers.Corporations

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, if(), BaseGetInfo(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, AccountCreate(), if(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, using(), SignOut, Perpetuum.RequestHandlers, HandleRequest()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using(), Dock

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, foreach(), catch(), TryAdd(), OnPropertyChanged(), if()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Perpetuum.Players, Packet(), ErrorPacketBuilder(), Build()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentDeliver

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Perpetuum.Units, GetWreckBeamType(), WreckBeamBuilder(), Build()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, Perpetuum.RequestHandlers.Production, if(), HandleRequest(), ProductionInProgressHandler()

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, HandleRequest(), ProductionInsuranceDelete(), if(), Perpetuum.RequestHandlers.Production

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, GetRandomPosition(), Perpetuum, GetCenter(), Point(), Ground()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, FlockConfigurationBuilder(), Build(), SetID(), WithDefinition(), With()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetEnablerExtensions(), ExtensionReader(), if(), GetAllRaceExtensions(), GetCharacterDefaultExtensions()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.33
Nodes (6): SessionID.cs, Perpetuum.Services.Sessions, if(), int(), ToString(), GetHashCode()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, Perpetuum.Modules, ApplyMiningAmountModifier(), CalculateValue(), AddProperty(), TryGetMiningAmmoModifier()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, IRoamingPathFinder, FindNextRoamingPosition(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindSpawnPosition()

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, Update(), FiniteStateMachine, Perpetuum.StateMachines, ChangeState()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, Perpetuum.RequestHandlers, HandleRequest(), AddNews, using()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, Activate(), Perpetuum.Items, CalibrationProgramCapsule(), CalibrationCapsuleRecord()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, PresenceManager(), foreach(), CreatePresence(), AddPresence(), if()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionRepair()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, HandleRequest(), ProductionScaleComponentsAmount(), using(), Perpetuum.RequestHandlers.Production

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, using(), ProximityProbeSetName(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, using(), Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailOpen

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, for(), CheckSlope(), UpdateSlopeByArea(), UpdateSlope(), SlopeLayer()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, SendStateToClient(), ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay, IRelayStateService

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, PseudoThreat(), Update(), RefreshThreat()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, if(), EnableSelfTeleport(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, using(), ProductionCPRGForge(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, LoadAutoMarketRowsAsync(), LoadCategoryRowsAsync(), while(), Perpetuum.AdminTool.Economy, var()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, WithinRangeOfNPCBase(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, InitStateMachine(), GrowingNPCBasePresence()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, Perpetuum.RequestHandlers, RequestInfiniteBox, using(), HandleRequest()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, LazyLookup(), Perpetuum.Collections, Contains(), GetEnumerator()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, ExtensionReset, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, Perpetuum.Zones.Teleporting.Strategies, ITeleportStrategyFactories, ITeleportStrategy, DoTeleport()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, SparkTeleportRepository(), CreateFromRecord(), if(), PerpetuumException(), NotImplementedException()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, catch(), Init(), using(), RecalculatePricesAndRenewOrders(), if()

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, if(), HandleRequest(), ZoneDrawBeam, Perpetuum.RequestHandlers.Zone

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, HandleRequest(), ZoneDecorLock, Perpetuum.RequestHandlers.Zone, using()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, CalculateValue(), ApplyEffectModifiers(), switch(), Perpetuum.Modules.ModuleProperties, GetValueByPlantType()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, Perpetuum.RequestHandlers.Intrusion, using(), IntrusionUpgradeFacility, HandleRequest()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, ConvertBack(), Convert(), Perpetuum.AdminTool.Common, InverseBoolConverter

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, using(), ChannelCreate()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, Perpetuum.Builders, builder(), AnonymousBuilder(), Build()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, GetHashCode(), if(), AddWeight(), PBSConnection(), WriteLog()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, ZoneSOS(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, LazyInitCycleTime(), PBSActiveObject(), Perpetuum.Zones.PBS, OnUpdate(), PBSActiveObjectAction()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, VolunteerCEO, Perpetuum.Groups.Corporations, ToString(), ToDictionary()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, LoadCloneExtendedAsync(), for(), LoadAsync(), IN(), Perpetuum.AdminTool.NewItem

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, CorporationHangarListAll(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Corporations

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, BuildConnectionString(), ConnectionSettings, if(), Perpetuum.AdminTool.Settings

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, using(), TrashItems, HandleRequest(), Perpetuum.RequestHandlers

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, if(), HandleRequest(), CorporationBulletinEntryDelete(), Perpetuum.RequestHandlers.Corporations

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, if(), CustomRiftConfig(), GetById(), CustomRiftConfigReader(), Destination()

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationVoteStart

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, OnFlockRemoved(), OnPresenceExpired(), InterzonePresence(), if(), InterzoneRoamingPresence()

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, ToString(), ToDictionary(), FriendInfo(), Perpetuum.Services.Social

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, FindSpawnPosition(), SpawnRift(), RiftManager(), PveRiftSpawnPositionFinder(), PvpRiftSpawnPositionFinder()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, foreach(), GetStrongholdTargets(), StrongholdTeleportTargetHelper(), Perpetuum.Zones.Teleporting

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, DelegateLogger(), _logger(), Log(), Perpetuum.Log.Loggers

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentTransfer, HandleRequest()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand(), using(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, OnAction(), ConsumeAmmo(), using(), CreateBeam(), Perpetuum.Modules.Terraforming

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), Update(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter(), ToEscortIndustrialDroneAI()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, Perpetuum.Network, fixed(), catch(), SetKeepAlive()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, Perpetuum.RequestHandlers.TransportAssignments, using(), TransportAssignmentSubmit, HandleRequest()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, using(), Perpetuum.RequestHandlers.Markets, MarketInsertStats, HandleRequest()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, if(), SentryTurretIdleAI(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, AcceptVisitor(), if(), Perpetuum.Zones.Scanning.Ammos, OneTileScannerAmmo

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, if(), CorporationGetDelegates, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, HandleRequest(), ZoneClearLayer, switch(), Perpetuum.RequestHandlers.Zone

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, Perpetuum.Groups.Corporations, VolunteerCEOProcessor(), Update(), foreach()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.33
Nodes (6): Zone.cs, UpdateUnits(), if(), foreach(), MeasureUpdate(), UpdateSessions()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, if(), HandleRequest(), MailUsedFolders, Perpetuum.RequestHandlers.Mails

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, OnMineralScanned(), Factory(), Scanner(), Perpetuum.Zones.Scanning.Scanners

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, EnergyStateFactory(), PBSFacilityUpgradeNode(), ActiveEnergyState(), if(), WarmUpenergyState()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach(), if()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, foreach(), Perpetuum.Units, UnitPropertiesUpdatePacketBuilder(), Build()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, ProductionUnrepairItem, Perpetuum.RequestHandlers.Production, using(), HandleRequest()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, GetPropertyModifier(), IPropertyModifierCollection, TryGetPropertyModifier(), Perpetuum.Items

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, BuildScanResultPacket(), HandleOffensivePVPCheck(), ItemScannerModule(), ScanItems(), Perpetuum.Zones.Scanning.Modules

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, SetCredit(), Perpetuum.Accounting.Characters, ICharacterCreditService, GetCredit()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, using(), Perpetuum.RequestHandlers.Zone.MissionRequests, MissionSpotPlace, HandleRequest()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentCancel, HandleRequest(), using()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, RemoveMissionStructure

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), PBSSetReinforceOffset, HandleRequest()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, Perpetuum.RequestHandlers.Zone, ZoneMakeGotoXY(), HandleRequest(), foreach()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, GetExtensionHistory(), HandleRequest(), ExtensionHistory(), Perpetuum.RequestHandlers.Extensions

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, foreach(), if(), OnOrderTypeFilterChanged(), ApplyFilter(), CanRefresh()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, LayerAreaUpdated(), INotifyLayerUpdated, LayerUpdated(), Perpetuum.Zones.Terrains

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationDocumentDelete

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Perpetuum.Items, Visit(), ItemUnpacker, Unpack()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, ZoneSampleEnvironment, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, SetRobotTint, Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, Perpetuum.Zones, FindContainer(), FindContainerOrThrow(), foreach(), ZoneExtensions

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, GiftOpen(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceConfigurationReader, GetAll(), Get()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, OnAction(), AcceptVisitor(), OnError(), AddProperty(), Perpetuum.Modules

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, Perpetuum.Zones.Terrains.Materials, ItemInfo(), ToItem(), MaterialInfo

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, Perpetuum.RequestHandlers.Corporations, CorporationDeleteMyApplication, HandleRequest(), if()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Standings, ForceStanding()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, using(), while(), if(), new(), AutoMarketRepository()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, OnStartup(), Perpetuum.AdminTool, Shutdown(), if()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), PollGet

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, if(), Visit(), Perpetuum.Zones.Scanning.Scanners, OnMineralScanned()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, Perpetuum.RequestHandlers, HandleRequest(), MineralScanResultUploadFromItem, using()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, Visit(), PriceCalculator(), ItemPriceHelper(), foreach(), if()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, SetComponents(), foreach(), if(), RandomCalibrationProgram(), CollectComponentsFromMission()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, GetCredit(), CharacterCreditService, Perpetuum.Accounting.Characters, SetCredit()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnAmountChanged(), OnCreateBuybackOrdersChanged(), OnCreateSellOrdersChanged(), Perpetuum.AdminTool.AutoMarket

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, ITechTreeInfoService, Perpetuum.Services.TechTree, GetNodes(), GetGroupInfos()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), SendReimburseInfo()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, ApplyFieldEffect(), AddProperty(), FieldReactorStabilizerEffectGenerator(), GetTargetsByPosition(), if()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, Perpetuum.Timers, if(), IsPassed(), GlobalTimer()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, ZoneKillNPlants, HandleRequest(), Perpetuum.RequestHandlers.Zone, if()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, Load(), RelicsModule, Perpetuum.Bootstrapper.Modules, if()

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationRename()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, AdminCommandRouter(), if(), ParseAdminCommand(), TryInvokeCommand(), WriteLogToDb()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionFreeLockedEp()

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, HandleRequest(), CorporationPayOut, using(), Perpetuum.RequestHandlers.Corporations

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, PBSObjectSaver(), Perpetuum.Zones.PBS, Update(), if()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition, HandleRequest(), Perpetuum.RequestHandlers.Zone, foreach()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, INpcReinforcementsRepository, CreateOreNPCSpawn(), CreateNpcBossAddSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter(), ToGatheringIndustrialDroneAI(), ToRetreatIndustrialDroneAI()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, Perpetuum.Zones.Terrains, GetAltitude(), IAltitudeLayer, GetValue(), return()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, Modify(), switch(), Create(), if(), ItemPropertyModifier()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, AddProperty(), Perpetuum.Modules, SetupEffect(), GangModule()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateConfigMissionOptions(), GenerateRandomMissionOptions(), GetOptionsByRequest(), GetFinishedAndLastMissions()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, Perpetuum.Containers, CheckDockedState(), Create(), IContainerAccessChecker, switch()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, AddLogEntry(), foreach(), if(), WriteLog(), ContainerLogger()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, Perpetuum.RequestHandlers, ChangeModule(), HandleRequest(), using()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, ToDictionary(), Perpetuum.Zones.Teleporting, AcceptVisitor(), GetTeleportDescriptions(), Activate()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, if(), catch(), ProcessManager(), StopProcess(), foreach()

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, return(), GetNames(), if(), for(), ToEnumerable()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.33
Nodes (6): StackTo.cs, HandleRequest(), catch(), StackTo, Perpetuum.RequestHandlers, foreach()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Perpetuum.Services.ExtensionService, ICharacterExtensions, Remove(), Get()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, ToDictionary(), Activate(), AcceptVisitor(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, GenxyWriter(), for(), WriteHexInteger(), if(), WriteChar()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, ToDictionary(), ToString(), Perpetuum.Zones.Intrusion, StabilityBonusThreshold()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, LoadAveragePrice(), if(), MarketAveragePriceEntry(), Perpetuum.Services.MarketEngine

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, HandleRequest(), using(), ZoneSampleDecorEnvironment, Perpetuum.RequestHandlers.Zone

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, if(), GetIntrusionMySitesLog

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, while(), IsPassable(), Perpetuum.Zones.Terrains, Generate(), Build()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.33
Nodes (6): Guard.cs, IsNotNull(), Open.Nat.Utils, IsTrue(), ArgumentNullException(), IsInRange()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Perpetuum.Converters, DelegateConverter(), _converter(), Convert()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, Perpetuum.RequestHandlers.Characters, CharacterSearch, if(), HandleRequest()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, ItemCountOnZone()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, while(), return(), ToEnumerable(), Perpetuum.Data

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, OnBuild(), CreateFromDictionary(), Perpetuum.Items.Templates, OnValidate(), ToDictionary()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationDeleteApplication

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, ISeasonService, RecordActivity(), OnCharacterLogin(), Perpetuum.Services.Seasons

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, catch(), Perpetuum.Services.ProductionEngine.Facilities, using(), OnPBSStopFacility(), OnPBSStartFacility()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, Update(), if(), foreach(), Perpetuum.Services.RiftSystem.StrongholdRifts, return()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, TileScannerAmmo(), if(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus(), if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Update(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI(), ToEscortCombatDroneAI()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionTarget(), Visit_RandomMissionTarget(), Visit_MissionTargetProduction(), Visit_MissionTargetRunsOnZone(), Visit_MissionStructureTarget()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, HandleRequest(), RobotEmpty, using(), Perpetuum.RequestHandlers

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesSubmit()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, AppendTopScoresToPacket(), DestructionSAP(), if(), GetWinnerCorporationEid(), OnDead()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, if(), CalculateValue(), MaxLockedTargetsProperty(), Perpetuum.Zones.Locking.UnitProperties

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, HandleRequest(), Perpetuum.RequestHandlers, GoodiePackRedeem(), using()

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, BuildCommand(), CharacterTransactionLogger, Perpetuum.Accounting.Characters, if()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogClear

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketCleanUp(), foreach()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, MatchesFilter(), AddSetMemberViewModel(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), foreach()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, Perpetuum.Services.ProductionEngine, Init(), ItemResearchLevelFilter(), ProductionDecalibration(), ProductionComponent()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, Perpetuum.RequestHandlers, BaseSelect, HandleRequest(), using()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, TrainingKillSwitch, Perpetuum.Zones.Training, if(), UseItem()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, EffectPacketBuilder(), Build(), Perpetuum.Zones.Effects, if()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, IsRelated(), foreach(), CalculateValue(), AddEffectModifier(), Perpetuum.Modules.ModuleProperties

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLoot(), RelicLootGenerator(), if(), RelicLootItems(), GetLootItemBuilder()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, DetectionModule(), SetupEffect(), AddProperty(), Perpetuum.Modules.EffectModules

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, Perpetuum.Services.Sparks, ToDictionary(), UnlockedSpark(), if()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, GetNews, Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, HandleRequest(), GetIntrusionSiteInfo, Perpetuum.RequestHandlers.Intrusion, if()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, MineralLayerVisitor, Perpetuum.Zones.Terrains.Materials.Minerals, VisitLiquidLayer(), LayerVisitor, VisitGravelLayer()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, AcceptVisitor(), if(), Perpetuum.Containers, LimitedBoxContainer

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, if(), AreaBombDeployer(), CanDeploy(), Perpetuum.Deployers

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, ChannelLeave(), HandleRequest(), Perpetuum.RequestHandlers.Channels, if()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, LoadAllAsync(), while(), NpcLootRepository(), Perpetuum.AdminTool.Loot

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, CorporationDocumentCreate, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, using(), foreach(), Perpetuum.RequestHandlers, HandleRequest(), while()

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, DirectPresenceConfiguration(), PresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences, ToString()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Format(), _formater(), Perpetuum.Log.Formatters, DelegateLogEventFormatter()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, using(), IntrusionSiteSetEffectBonus, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, Perpetuum.RequestHandlers, HandleRequest(), foreach(), EpForActivityDailyLog

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, catch(), PlayerMoveChecker(), Dispose(), if(), PlayerMoveCheckQueue()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, GetInfos(), Perpetuum.Services.Looting, Generate(), NullLootGenerator

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, CorporationTransfer, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, EPBonusEventService(), Init(), using(), if(), Dispose()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, Perpetuum.RequestHandlers.Production, ProductionResearch(), HandleRequest(), using()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector, Visit(), Perpetuum.Units.DockingBases, SelectSpawnPosition()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, DeleteArtifact(), Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), IArtifactRepository

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Perpetuum.Zones.NpcSystem.AI, Enter(), ToInactiveAI(), InactiveAI()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), using()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ToDictionary(), Account, Perpetuum.Accounting, ForceConfirmEmail()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, ColoredConsoleLogger(), Log(), switch(), Perpetuum.Log.Loggers

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Start(), if(), Stop(), catch(), Perpetuum.Threading.Process

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, Perpetuum.RequestHandlers, HandleRequest(), RedeemableItemList(), using()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, Perpetuum.RequestHandlers.Corporations, CorporationCreate(), foreach(), HandleRequest()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, Update(), Perpetuum.Services, DoRefresh(), ArtifactRefresher

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSBreakConnection, using()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, Perpetuum.RequestHandlers.Extensions, ExtensionTest(), using(), HandleRequest()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, MailDeleteFolder, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, Perpetuum.RequestHandlers.Mails, using(), HandleRequest(), MailDelete

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, CachedTechTreeInfoService(), Perpetuum.Services.TechTree, GetGroupInfos(), GetNodes()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, if(), Perpetuum.Items.Helpers, PerpetuumException(), LoadItemOrThrow(), LoadItem()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Deploy(), CheckBlockingAndThrow(), GateDeployer(), Perpetuum.Zones.Gates

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, if(), for(), Perpetuum.Zones.Terrains, IsValidPosition()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, HandleMessage(), AffectOutpostStability(), if(), Perpetuum.Services.EventServices.EventProcessors

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, GetEffect(), Perpetuum.Services.EventServices.EventProcessors, TryGetGameTimeMessage(), HandleMessage(), TryGetWeatherMessage()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, CharacterTransferCredit, HandleRequest(), if(), Perpetuum.RequestHandlers.Characters

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, WallHealerDeployer(), DecreaseMedicineAmount(), if(), return(), InitMedicine()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, GetVisibleUnits(), CreateInfoDictionaryForProximityProbe(), GetThis(), UpdateVisibility(), if()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, GangInfo(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneDisplayMissionRandomPoints()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, StartRetreatPath(), if(), FleeAI(), foreach()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Perpetuum.Services.ExtensionService, CleanUpPayingCustomersService, Update()

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Create(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGeneratorFactory

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, Perpetuum.Services.ExtensionService, GetNominalExtensionPoints(), ExtensionPoints

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, StandingLogEntry, Perpetuum.Services.Standing, ToDictionary()

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, Perpetuum.Accounting.Characters, ToDictionary(), CharacterProfile

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, Perpetuum.AdminTool.Data, return(), catch()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentRegisterSet

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, OnAction(), ConsumeAmmo(), if(), Perpetuum.Zones.PBS

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterRemoveFromCache

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDecorAdd()

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, CreateNewCharacter(), Perpetuum.RequestHandlers.Characters, HandleRequest(), _characterFactory()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, if()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, ZoneServerMessage, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, Perpetuum.RequestHandlers.Markets, MarketGetMyItems(), HandleRequest()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, Perpetuum.RequestHandlers.TechTree, HandleRequest(), TechTreeInfo()

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentList

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, Perpetuum.Services.Daytime, GetCurrentDayTime(), IGameTimeService

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, HighScore(), Perpetuum.Services.HighScores, ToDictionary()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, GameTimeObserver(), Perpetuum.Services.Daytime, OnNext()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, NoxEffect, GetTargets(), Perpetuum.Zones.Effects

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, SparkList(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentLog, HandleRequest()

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, ChannelSetMemberRole(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, MailNewCount, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, Perpetuum.RequestHandlers.Mails, MailSend, HandleRequest()

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionGetPauseTime

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionStabilityLog()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, ContainsZone(), GetZone(), foreach(), if()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, if(), for(), foreach(), DrawRamp()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationInfoFlushCache

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, SendPackets(), Perpetuum.Zones, foreach()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, ExecuteAsync(), ChangeApplier(), Perpetuum.AdminTool.Editing

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorRemoteRepairAmountProperty()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.40
Nodes (5): Behavior.cs, Behavior(), NeutralBehavior(), RemoteControlledDroneBehavior(), PassiveBehavior()

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, if(), SetupEffect(), Perpetuum.Modules.EffectModules, AcceptVisitor()

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), LockingTimeProperty()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, GetByLevel(), BuildConstructionAmmoLoot(), if(), return()

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, ServerInfoGet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, LoadPackageItemsAsync(), LoadAllPackagesAsync(), Perpetuum.AdminTool.Packages, LoadSeasonUsageAsync()

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, CorporationHangarRentPrice, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, IConverter, Convert()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, Perpetuum.Deployers, GetDeployerItemDefinition(), ItemDeployerHelper()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, IfNotExistsInsert(), DeclareIdVar(), Perpetuum.AdminTool.Export

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.40
Nodes (5): MappingException.cs, ArgumentNullException(), GetObjectData(), Open.Nat.Exceptions, if()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NotImplementedException(), for(), NpcReinforcements(), GetNextPresence()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, MissileWeaponModule(), if(), ExplosionRadiusProperty(), AddProperty()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, BuildPacket(), Perpetuum.Zones.Locking, VisitUnitLock(), VisitLock()

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, OnProcessOutputPacketData(), for(), OnProcessReceivedRawData(), Perpetuum.Network

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValue(), ToString()

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Perpetuum.Network, Post(), using()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, HandleRequest(), FreshNewsCount, Perpetuum.RequestHandlers

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), TimeoutException(), ArgumentOutOfRangeException(), catch()

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, PBSDeployer(), Perpetuum.Zones.PBS, CreateDeployableItem()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage(), ToXml(), Open.Nat.Upnp.Messages.Requests

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, HandleRequest(), Perpetuum.RequestHandlers, RelayOpen()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, Perpetuum.RequestHandlers, HandleRequest(), RelayClose()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, Perpetuum.Accounting.Characters, GetAllByAccount(), ICharacterProfileRepository

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.40
Nodes (5): IState.cs, Enter(), AnonymousState(), Exit(), Update()

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, Perpetuum.AdminTool.NewRobot, RobotTemplateRelationData(), LoadFromClone()

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Perpetuum.Collections.Spatial, Cell(), ToString()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, if(), DoSelectNpcsFromPool(), CreateAndAddFlock(), DoStrictDefinitionFlocks()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), SparkTeleportList()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, ZoneCreateIsland, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, Perpetuum.RequestHandlers.Channels, ChannelSetTopic(), HandleRequest()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneUpdateStructure, HandleRequest()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, return(), if(), Set(), SetWithAbsoluteExpiration()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, CombineHashCodes(), Perpetuum, return()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.40
Nodes (5): Observer.cs, Create(), OnCompleted(), OnDispose(), OnNext()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, PropertyModifierCollection(), Perpetuum.Items.Extensions, Combine()

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, catch(), TryAdd(), OnPropertyChanged(), if()

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, Perpetuum.Items, InfoProperty(), CalculateValue()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, AddIndustrialValue(), return(), CompareTo(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, ToInactiveAI(), Exit(), WriteLog(), AttackHostile()

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, ArmorMaxProperty(), Perpetuum.Units.UnitProperties, OnAfterPropertyChanging()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, if(), Perpetuum.Units, TagHelper

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, FreeRoamingPathFinder(), Node(), catch(), if()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, SelectRandomFlockByPresence(), Perpetuum.Zones.NpcSystem.Presences, IRandomFlockSelector

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, IRandomFlockReader, GetByPresence()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, SendMail(), MailEventReport(), if(), SendWelcomeMail()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, ISparkExtensionsReader, GetAllBySparkID(), Perpetuum.Services.Sparks

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationTransactionHistory

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, IZoneEffectRepository, GetZoneEffects(), Perpetuum.Zones.Effects.ZoneEffects

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute(), SaveMineralNode()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, Add(), WeightedCollection, GetRandom(), Perpetuum.Collections

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, ToDictionary(), PunchBag, Perpetuum.Zones.PunchBags

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGenerator, Generate()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, Perpetuum.RequestHandlers.Characters, CharacterSetBlockTrades, HandleRequest()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, NodeAttackedEventArgs(), PBSEventArgs(), Perpetuum.Zones.PBS

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, GetNode(), Open.Nat.Upnp, ResponseMessageBase()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, Perpetuum.Zones.ProximityProbes, CreateDeployableItem(), ProximityProbeDeployer()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, CorporationBulletinStart(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), TeleportQueryWorldChannels

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, DoNextRound(), NextRoundProduction(), Perpetuum.Services.ProductionEngine

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, IProductionDataAccess, GetDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, AddChassisBonusAsync(), foreach(), AddRobotTemplateMergeAsync(), if()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, ILoginQueueService, EnqueueAccount(), Perpetuum.Services.Relay

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, OnApplyingEffect(), if(), EffectModule(), SetupEffect()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, Update(), IsPresenceInSpawningState(), GetSpawnPosition()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, GetSetIdsForDefinition(), Init(), GetThresholds(), Perpetuum.Robots.EquipmentSets

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, Get(), foreach(), Perpetuum.Services.Sparks, CreateSparkFromRecord()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent(), Perpetuum.Services.MarketEngine, ToDictionary()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ProductionRefreshInfo, ToString(), Perpetuum.Services.ProductionEngine

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, ProductionDecalibration(), Perpetuum.Services.ProductionEngine, DistortionMultiplier()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Perpetuum.Builders, IBuilder, Build()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetNote

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterForceDisconnect()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, return(), Perpetuum, if()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetMyProfile

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, HandleRequest(), CharacterGetZoneInfo, Perpetuum.RequestHandlers.Characters

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, Perpetuum.Services.ProductionEngine, ItemResearchLevel, ToDictionary()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, Perpetuum.Units.UnitProperties, DetectionStrengthProperty(), CalculateValue()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, GetCalibrationDefault(), if(), GetResearchLevel(), foreach()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, ProductionDataAccess(), GetDecalibration(), if(), foreach()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.40
Nodes (5): Hostile.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, AddThreat(), CompareTo(), return()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, PseudoThreatManager(), foreach(), lock(), CleanExpiredThreats()

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ChannelTypesModule

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, TechTreeGroupInfo, Perpetuum.Services.TechTree, ToDictionary()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, IArtifactScanner, Scan(), Perpetuum.Zones.Artifacts.Scanners

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.40
Nodes (5): Effect.cs, OnRemoved(), foreach(), if(), Effect()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, foreach(), MiningLogHandler(), if(), WriteMiningLogToSql()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, CalculateValue(), Perpetuum.Zones.Locking.UnitProperties, MaxTargetingRangeProperty()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI, SetPrimaryDwellTime(), InitSelector()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, InitSelector(), Perpetuum.Zones.NpcSystem.AI, SentryTurretCombatAI()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ProductionItemInfo(), ToDictionary(), Perpetuum.Services.ProductionEngine

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Perpetuum.Bootstrapper.Modules, MtProductsModule, Load()

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, return(), NormalRoamingPathFinder(), Node(), if()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, RechargeCore(), ICoreRecharger, Perpetuum.Units

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, HandleRequest(), AllianceGetDefaults(), Perpetuum.RequestHandlers

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, Perpetuum.Modules, CreateAndConfigureRcu(), if(), SetupEffect()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), CharactersOnline()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, Perpetuum.RequestHandlers, ZoneDebugLOS, HandleRequest()

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, LazyDictionary(), Remove(), Add(), GetEnumerator()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsCommandBotPrimaryLock(), CombatDrone(), IsHostile(), if()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, if(), while(), using(), NewItemRepository()

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, OnAddItemClick(), AutoMarketTradeListView(), Perpetuum.AdminTool.Views

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, using(), OnGathererMaterial(), foreach(), GenerateHeat()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, HandleRequest(), ChangeSessionPassword(), Perpetuum.RequestHandlers.AdminTools

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGetBannedMembers()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, ExtensionPrerequireList(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarListOnBase

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationGetMyInfo

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, Perpetuum.Accounting, AccountTransactionLogger, BuildCommand()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, Perpetuum.Accounting, AccountTransactionLogEvent(), ToDictionary()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, Perpetuum.Selectors, GetNext(), ModuloBasedSelector()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, CalculateValue(), Perpetuum.Units.UnitProperties, CalculateArmorByPercentage(), OnPropertyChanging()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, IZoneRequest, IRequest, Perpetuum.Host.Requests

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, HandleRequest(), Perpetuum.RequestHandlers, PBSGetLog

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, for(), if(), CollectEnvironmentFromPosition(), ZoneEnvironmentHandler()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems(), GenerateLoot(), foreach()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, AccountGetTransactionHistory(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, IUsableItem, UseItem(), Perpetuum.Zones

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, MassMailList, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, Perpetuum, if(), return()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountList()

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSettingsSet

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, CreateInstanceCore(), Perpetuum.AdminTool.Common, BindingProxy

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, CharacterSetMoodMessage, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, Perpetuum.RequestHandlers.Zone, ZonePBSTest, HandleRequest()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelRemoveBan()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, HandleRequest(), ZoneCreateGarder, Perpetuum.RequestHandlers.Zone

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, ToString(), SAPInfo(), Perpetuum.Zones.Intrusion

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, CombatLogHelper(), Perpetuum.Zones.CombatLogs, GetUnitInfo()

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Stop(), Factory(), Update(), Perpetuum.Zones.Terrains

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, CorporationVoteList, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, Perpetuum.Zones.NpcSystem.Flocks, GetAllByPresence(), IFlockConfigurationRepository

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesGet()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, AddDebugInfoToDictionary(), Perpetuum.Zones.NpcSystem.Flocks, ISmartCreatureGroup

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, Perpetuum.RequestHandlers.Zone, TeleportToZoneObject, HandleRequest()

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, PBSEgg(), DoSummon(), SetStartCore(), if()

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEffects()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, Perpetuum.RequestHandlers.Production, ProductionForceEnd(), HandleRequest()

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, foreach(), Perpetuum.Zones, GetGangMembersByGangId(), GetAlliedTurretsByPlayers()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, CheckParentRobotAndThrowIfFailed(), if(), SendUpdateToOwner(), CheckParentRobot()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketCreateGammaPlasmaOrders()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, ISessionManager, Contains(), Perpetuum.Services.Sessions, Get()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, ServerMessage, HandleRequest(), Perpetuum.RequestHandlers

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Diagonal(), Contains(), Position(), ToArea()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Build(), Perpetuum.Zones.Scanning.Results, foreach(), Create()

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, TestOne(), catch(), for(), Perpetuum.Services.MissionEngine

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Enter(), Update(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, foreach(), ItemSupply(), if(), GetSuppliedItem()

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter, Perpetuum.Services.MarketEngine, WriteRobotPrices()

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, LongIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, Perpetuum.Groups.Corporations, ToDictionary(), CorporationMember

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, IIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, foreach(), SetStatus(), if(), catch()

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, using(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, PbsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, HandleRequest(), MarketItemList(), Perpetuum.RequestHandlers.Markets

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelSetPassword()

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Format(), switch(), DefaultLogEventFormatter, Perpetuum.Log.Formatters

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, IntrusionsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Load(), Perpetuum.Bootstrapper.Modules, RequestHandlersModule

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Dispose(), BufferedLogger(), Perpetuum.Log.Loggers, Log()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailList

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Format(), Perpetuum.Log, ILogEventFormatter

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, StandingHistory(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, MarketTaxLogList, HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, MarketSetState(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, CorporationHangarLogList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationRoleHistory(), HandleRequest()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), IZoneUnitReader

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, UpdatePoints(), Perpetuum.Services.TechTree, AddAvailablePointsToDictionary(), GetAvailablePoints()

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Perpetuum.Host.Requests, ZoneRequest(), Request

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, Perpetuum.Items.Templates, OnBuild(), OnValidate(), Create()

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetAveragePrices

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, ToDictionary(), Perpetuum.Groups.Corporations, CorporationAlias()

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitterUnit, OnUpdate()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, HandleRequest(), GetMyHighScores(), Perpetuum.RequestHandlers

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, HandleRequest(), ZoneDisplayMissionSpots(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, MissionGetSupply, HandleRequest()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, AmmoProperty(), Perpetuum.Items.Ammos, CalculateValue()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionCPRGForgeQuery()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, ProductionComponentsList(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, MarketGetState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, HandleRequest(), CreateMessageToClient(), Perpetuum.RequestHandlers.Socials

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, GetIntrusionLog(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetCharacter(), Perpetuum.Accounting.Characters, SetInvolvedCharacter()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, HandleRequest(), ProductionRefineQuery(), Perpetuum.RequestHandlers.Production

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, BuildCommand(), Perpetuum.Accounting, EpForActivityLogger

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, RefreshAsync(), Perpetuum.AdminTool.ViewModels, EconomyMoneySupplyViewModel(), CanRefresh()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, SocialGetMyList

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, MissionListRunning(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneRemoveObject()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, Perpetuum.Zones.NpcSystem.SapAttackers, ISapAttackersRepository, CreateSapAttackersSpawn()

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, SafeSpawnPoint, ToDictionary(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, CorporationBulletinList(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, CharacterForceDeselect(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, CorporationCharacterInvite(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, Perpetuum.RequestHandlers.Corporations, CorporationCancelLeave(), HandleRequest()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, OnIsLoadingChanged(), if(), foreach(), catch()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, Perpetuum.Items.Templates, if(), OnBuild(), foreach()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, if(), foreach(), Perpetuum

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals, OreLayer()

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Remove(), QuadTreeItem(), Perpetuum.Collections.Spatial

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, Open.Nat.Upnp, if(), UpnpNatDeviceInfo()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, return(), Perpetuum, for()

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationMemberRoleHistory()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, Perpetuum.Reactive, AnonymousObservable(), _onSubscribe()

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DrawResultOnBitmap(), DisplaySpots(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, AlarmStart, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, ReloadStandingForCharacter(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll()

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, if(), OnPropertyChanging(), Clear(), Perpetuum.EntityFramework

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, Perpetuum.RequestHandlers.Corporations, CorporationGetReputation(), HandleRequest()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Start(), Perpetuum.Zones.Movements, foreach(), Update()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, Perpetuum.Services.EventServices.EventMessages, ToString(), SpawnPortalMessage()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, GetFromStructure(), ContainerHelper(), if(), GetWithItems()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, CheckTradersAndThrowIfFailed(), HandleRequest(), Perpetuum.RequestHandlers.Trades

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, CheckAccess(), ContainerAccessChecker(), Visit(), if()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, TradeCancel(), HandleRequest(), Perpetuum.RequestHandlers.Trades

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, Perpetuum.RequestHandlers.Characters, CharacterListNpcDeath, HandleRequest()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, CharacterDeselect(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelJoin()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, AllianceDescription, ToDictionary(), Perpetuum.Groups.Alliances

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, HandleRequest(), GetCommands, Perpetuum.RequestHandlers

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, AttackCombatDroneAI(), ReturnToHomePosition(), if(), WriteLog()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, HandleRequest(), GetDistances

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, LoadChassisBonusesAsync(), if(), Perpetuum.AdminTool.NewRobot, RobotTemplateRelationData()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, HandleRequest(), TriggerMissionStructure, Perpetuum.RequestHandlers.Zone

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, UseItem

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationListMyApplications

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, ToSql(), Perpetuum.AdminTool.Editing, RawSqlChange()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, Remove(), Perpetuum, ToInsertString(), return()

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, IPendingChange, ToSql(), Perpetuum.AdminTool.Editing

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, Perpetuum.Zones.Terrains.Materials, GetName(), ToMaterialType()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, public(), Perpetuum.AdminTool.NewItem, CloneExtendedData

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, ToDictionary(), IsEnoughCapacity(), GetCapacityInfo(), if()

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, ProductionGetInsurance, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, Perpetuum.RequestHandlers.Production, ProductionInsuranceQuery(), HandleRequest()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, Perpetuum.RequestHandlers.Production, GetResearchLevels(), HandleRequest()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, MtProductPriceList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, Perpetuum.RequestHandlers, ZoneSelfDestruct(), HandleRequest()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, Perpetuum.RequestHandlers.Markets, MarketGlobalAveragePrices(), HandleRequest()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, Perpetuum.RequestHandlers, PerpetuumException(), using(), HandleRequest()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, HandleRequest(), MissionReloadCache(), Perpetuum.RequestHandlers.Missions

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, MarketListFacilities(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, PBSMiningTower, Perpetuum.Zones.PBS.EffectNodes, FeedWithItems()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, for(), if(), MineralExtractor(), MineralDistance()

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, IUnitVisibility, GetLineOfSight(), Perpetuum.Units

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesDelete(), HandleRequest()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationInfo

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, Perpetuum.RequestHandlers, DecorCategoryList, HandleRequest()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionLearntList

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, Perpetuum.Zones.Effects, OnRemoved(), SelfDestructCountdownEffect

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, using(), Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, Extension(), using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, PinToString(), Roll(), Perpetuum.Services.Looting

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, Perpetuum.Services.Social, ISocialService, GetCharacterSocial()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, SparkExtension, ToDictionary(), Perpetuum.Services.Sparks

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, ItemTradeInfoBuilder, GetTradeInfo(), ToDictionary(), Perpetuum.Services.Trading

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneGetQueueInfo

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, switch(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), foreach()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Quit, Perpetuum.RequestHandlers, HandleRequest()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, EffectsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, TransferToConnections(), Perpetuum.Zones.PBS, ICorePumpHandler, AddToDictionary()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Perpetuum.Bootstrapper.Modules, MissionsModule, Load()

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, Perpetuum.Zones.Locking.Locks, TerrainLockParametersPacketBuilder(), Build()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, CorporationListApplications, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, Perpetuum.RequestHandlers.Missions, MissionData(), HandleRequest()

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot, IArtifactLootGenerator

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionGetCPRGFromLineQuery()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, SetMaxUserCount(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, SignInRequestHandler(), Perpetuum.RequestHandlers, HandleRequest(), LoadAccount()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest(), foreach()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, Perpetuum.RequestHandlers, HandleRequest(), ProximityProbeList()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionReprocessQuery()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneMoveUnit()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, Clear(), Perpetuum.EntityFramework, IDynamicProperty

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelListAll()

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, HandleRequest(), GetAccountsWithCharacters(), Perpetuum.RequestHandlers.AdminTools

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, HarvestLogHandler(), foreach(), WriteHarvestLogToSql(), if()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Build(), GetOrThrow(), Perpetuum.Robots, Robot

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, ISelector, GetNext(), Perpetuum.Selectors

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterTransactionHistory

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentConfig(), HandleRequest()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, GetJoinChannelData(), HandleRequest(), Perpetuum.RequestHandlers.Characters, foreach()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, Perpetuum.AdminTool.Entities, CategoryFlagsNode, ParentOf(), ContainsOrEquals()

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, OnTargetScanned(), OnAction(), if(), GetProbability()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, IDataRecordStepper, Perpetuum.Data, DataRecordStepper()

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, Perpetuum.Data, if(), foreach()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ZoneRequestHandlersModule

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, Load(), AutoActivatedTypesModule, Perpetuum.Bootstrapper.Modules

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, HandleRequest(), TeleportList(), Perpetuum.RequestHandlers

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Perpetuum.Bootstrapper.Modules, SeasonModule, Load()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.40
Nodes (5): Turret.cs, Turret(), IsHostile(), LockHostile(), if()

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, EventMessageSimple(), GetMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, ITrainingRewardRepository, GetAllRewards(), Perpetuum.Zones.Training.Reward

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, if(), Perpetuum.Modules, GetModifiers(), Init()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionGetPointParameters()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, Perpetuum.Zones.NpcSystem, GetEpForNpc(), if()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, ICombatLogSaver, Perpetuum.Zones.CombatLogs, Save()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, if(), while(), Perpetuum

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Activate(), Paint(), Perpetuum.Items

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningCycleTimeModifierProperty(), if(), MiningAmmo(), MiningAmmoModifier()

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, if(), Perpetuum.Groups.Gangs, IsMember()

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, ConvertTo(), IConvertible

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, GetDictionary(), Perpetuum, ICustomDictionary, catch()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, Create(), _onRollback(), AnonymousEnlistmentNotification(), _onCompleted()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.40
Nodes (5): Chat.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), catch()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, CorporationAcceptApplication, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinDelete(), HandleRequest()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Perpetuum.Builders, Build(), ProxyBuilder()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, HandleRequest(), ProductionInsuranceList, Perpetuum.RequestHandlers.Production

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceRoleHistory

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, Perpetuum.RequestHandlers.Production, ProductionPrototypeQuery(), HandleRequest()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, RawSqlChange(), StripPartRefKeys(), Perpetuum.AdminTool.NewRobot, Build()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, Perpetuum.RequestHandlers, GetEnums, HandleRequest()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, Perpetuum.RequestHandlers.Extensions, ExtensionGetAll(), HandleRequest()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets, PerpetuumException()

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, IRobotTemplateRepository, DeleteByID(), Perpetuum.Items.Templates

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity, EntityAttributeFlags(), Perpetuum.AdminTool.Templates

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnValidate(), OnBuild(), if(), ItemTemplate()

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelGetMutedCharacters

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, IPBSEventHandler, HandlePBSEvent(), Perpetuum.Zones.PBS

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, HandleRequest(), Perpetuum.RequestHandlers, EPBonusEvent()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, using()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, GetHighScores(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceGetMyInfo

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Perpetuum, Commands(), GetCommandByText()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelBan()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawAllTargetsOnZone(), foreach(), DrawEntriesOnBitmap(), if()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, HandleRequest(), CorporationNameHistory, Perpetuum.RequestHandlers.Corporations

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, HighScore(), SendHighScoreToPlayer(), CreateHighScoreFromRecord(), if()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Perpetuum.Services.RiftSystem, IRiftManager, Update()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, Perpetuum.Services.Insurance, ToDictionary(), InsurancePrice

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneListPresences

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionMergeResearchKitsMultiQuery()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionLineList()

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, Perpetuum.Items, DefaultItemPropertyModifiers(), GetPropertyModifiers()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Find(), IFinder, Perpetuum

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, GetIntrusionPublicLog, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, Perpetuum.Robots.Fitting, DeleteById(), IFittingPresetRepository

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionFacilityDescription()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, HandleRequest(), ZoneSetPlantsMode, Perpetuum.RequestHandlers.Zone

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionFacilityOnOff()

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, Perpetuum.Log.Loggers, ConsoleLogger(), Log()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Perpetuum.Items, EPBoost, Activate()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, BeamPacketBuilder(), Perpetuum.Zones.Beams, Build()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, ToDictionary(), GetAllByCorporation(), CorporationApplication(), ConvertTo()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, Perpetuum.IDGenerators, IntIDGenerator(), GetNextID()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Check(), IArgument, Perpetuum

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, IMessage, ToBytes()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorArmorMaxProperty()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, LoadEnvironmentSql(), EntityEnvironmentDescription(), Perpetuum.Zones.Environments, ConvertTilesToList()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, HandleRequest(), Perpetuum.RequestHandlers, NewsCategory()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorDamageProperty()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSwitchDegrade

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, OnSelectedPickItemChanged(), Perpetuum.AdminTool.Packages, if()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, Perpetuum.Services.TechTree, ToDictionary(), Points()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, ServerInfoSet(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators, FieldEccmEffectGeneratorDeployer()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, EntityEnvironmentDescription, ToDictionary(), Perpetuum.Zones.Environments

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, UnitOptionalProperty(), PropertyOnPropertyChanged(), Perpetuum.Units

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, if(), Perpetuum.Services.ProductionEngine, Factory(), Collect()

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.40
Nodes (5): Mill.cs, foreach(), EndMassProduction(), if(), return()

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, OnAction(), if(), switch(), OnRepair()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, DeliverMissionByTargetList(), foreach(), LookUpContainerForMissionDeliverItems(), if()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, LiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinEntry(), HandleRequest()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinNewEntries(), HandleRequest()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, Build(), UnitUpdatePacketBuilder(), Perpetuum.Units

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, Perpetuum.RequestHandlers.TechTree, HandleRequest(), using(), foreach()

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), BaseGetOwnershipInfo

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, MissionArtifactReader(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentRegisterList

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, HandleRequest(), CharacterCorrectNick(), Perpetuum.RequestHandlers.Characters

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailNewCount

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionCPRGInfo()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, ProductionFacilityInfo(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDown()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionSetPauseTime

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, HandleRequest(), GetStabilityBonusThresholds, Perpetuum.RequestHandlers.Intrusion

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditQueue(), if(), AccountCreditHandler(), ProcessCreditPayments()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, HandleRequest(), ProductionRepairQuery(), Perpetuum.RequestHandlers.Production

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, ZoneGetBuildings, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinDetails(), HandleRequest()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, HarvestPlant(), IPlantHarvester, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, CorporationHangarClose(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), SystemInfo

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, ComputeChanges(), Perpetuum.AdminTool.Editing, StringEqualsNullSafe(), ComputeDeleteChanges()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, AddProperty(), GeoScannerAmmo(), CalculateValue()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, SocialFriendRequest, switch()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentListContent, HandleRequest()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, ChannelKick(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, HandleRequest(), ChannelList(), Perpetuum.RequestHandlers.Channels

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCancelEnterQueue

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, NullLogger, Log(), Perpetuum.Log.Loggers

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, ToXml(), DeletePortMappingRequestMessage(), Open.Nat.Upnp.Messages.Requests

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, ToXml(), GetGenericPortMappingEntry(), Open.Nat.Upnp.Messages.Requests

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, GetExternalIPAddressRequestMessage, ToXml()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, ToXml(), GetSpecificPortMappingEntryRequestMessage(), Open.Nat.Upnp.Messages.Requests

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, ZoneGetPlantsMode, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, MissionListAgents(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, Perpetuum.Accounting, EpForActivityLogEvent(), ToDictionary()

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Log(), ILogger, Perpetuum.Log

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage(), Open.Nat.Upnp.Messages.Responses, if()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSetInsurance

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, Perpetuum.Data, if(), catch(), OnCommited()

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, return(), if(), EconomyRepository(), using()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, Perpetuum.Modules, SiegeHackModule(), OnAction()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, if(), SiegeItem(), SendProgressToPlayer(), SpecimenProcessingSAP()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, CharacterClearHomeBase, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted(), using(), HandleRequest()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneEntityChangeState

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, CharacterSetCredit, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, foreach(), TotalOut(), OnIsLoadingChanged(), OnPropertyChanged()

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Execute(), ILayerAction, Perpetuum.Zones.Terrains

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, CharacterSetHomeBase, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, NullArtifactGenerator, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.40
Nodes (5): Trade.cs, TransferCredit(), Trade(), if(), foreach()

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, CorporationApply(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, ToDictionary(), Perpetuum.Zones.Effects, EffectInfo()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, HasFreeSlot(), DeselectCharacter(), Perpetuum.Services.Sessions

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, Perpetuum.Services.Social, FilterWhoBlockedMe(), SendOnlineStateToFriends()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, if(), GetExpiredVolunteers(), VolunteerCEOService(), SendVolunteerStatusToMembers()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Compute(), Perpetuum.Robots.EquipmentSets, IEquipmentSetBonusCalculator

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, ILoggerCache, Perpetuum, LoggerCache()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, Perpetuum.Zones.Terrains, if(), OnUpdating(), for()

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, if(), GetPrimaryLockedTileOrThrow(), GetPlayerByCharacterId(), TryGetPlayer()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules, CreateAndConfigureRcu(), if()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, OnAction(), Perpetuum.Modules, AcceptVisitor(), AddProperty()

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, HandleRequest(), CorporationDocumentRent, Perpetuum.RequestHandlers.Corporations

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, HandleRequest_old(), using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, IsDefinitionMatching(), MissionEventInfo(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, NotifyClient(), if(), SetPauseInFacility(), foreach()

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, foreach(), GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, GetNonPersistentArtifactIds()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, getWeatherState(), CreateUpdatePacket(), Update(), Perpetuum.Services.Weather

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, DeleteMineralNode()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetContainer(), SetItem(), SetCorporation(), SetInvolvedCorporation()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, while(), Perpetuum.AdminTool.Entities, BuildRoots(), if()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, ChannelGlobalMute, Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, HandleRequest(), ChannelTalk(), Perpetuum.RequestHandlers.Channels

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Stop(), Perpetuum.Host, Update(), if()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, GetStandingForDefaultAlliances()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, CountPlants(), foreach()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, HandleRequest(), CharacterCorporationHistory, Perpetuum.RequestHandlers

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.40
Nodes (5): Creature.cs, OnUnitTileChanged(), if(), UpdateVisibility(), SelectOptimalLockIndustrialTargetFor()

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.40
Nodes (5): IntRange.cs, if(), return(), GetHashCode(), Perpetuum

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, FlockConfiguration(), ToString()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, Perpetuum.RequestHandlers.Zone, ZoneSetQueueLength, HandleRequest()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, Perpetuum.RequestHandlers, MineralScanResultList, HandleRequest()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, HandleRequest(), CorporationLogHistory, Perpetuum.RequestHandlers.Corporations

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Upsert(), IDiscordPinStateRepository, Perpetuum.Services.EventServices

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, if(), GiveExtensionPointsToAccounts(), foreach(), InformAffectedCharacters()

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionServerInfo()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionResearchQuery()

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentList, HandleRequest()

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, TransportAssignmentRunning, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), using(), foreach()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, AnonymousDisposable(), _dispose(), Perpetuum.Threading

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, PerpetuumException(), if(), GetAll(), VolunteerCEORepository()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, DeleteById(), Get(), CreateRobotFittingPresetFromRecord(), GetAll()

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Perpetuum.Zones.Terrains, Terrain, GetLayerByType(), GetMaterialLayer()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, Perpetuum.RequestHandlers, LoadAccount(), SignIn()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, Perpetuum.RequestHandlers.TechTree, SendInfoToCorporation(), HandleRequest()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Perpetuum.Timers, Reset(), Update(), if()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneNpcFlockKill

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, IArtifactGenerator

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockNew()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, IEntityVisitor, Visit(), Perpetuum.EntityFramework

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, GetEnumerator(), foreach(), NotOfTypeHolder(), if()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AccountEpForActivityHistory()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, Perpetuum.RequestHandlers, ItemCount(), HandleRequest()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, ChannelMyList(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentContainerInfo

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDownCancel()

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, ProductionSpawnComponents(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, if(), Perpetuum, GetCallStack()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDownState()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, HandleRequest(), GoodiePackList(), Perpetuum.RequestHandlers

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, CorporationDocumentMonitor, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, Perpetuum.Services.Sparks.Teleports, ToDictionary(), SparkTeleport

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, ConfigOnlyAllowAdmins(), SendStateToClient(), Perpetuum.Services.Relay, if()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, Perpetuum.Units, UnitUpdatedEventArgs

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, Perpetuum.AdminTool.Entities, EntitiesSnapshot

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, Perpetuum.Zones.RemoteControl, if(), AcceptVisitor()

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.50
Nodes (4): Wallet.cs, if(), OnBalanceUpdating(), SetBalance()

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, Perpetuum.Services.Seasons, ActivityEvent()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, StrongholdRiftManager(), SpawnRift(), SpawnAll()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, IWallet, Perpetuum.Wallets

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Equals(), Perpetuum.Zones.RemoteControl, RemoteChannelEventHandler()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, PveZone(), Perpetuum.Zones

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, EconomyVelocityRow, Perpetuum.AdminTool.Economy

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, Clear(), if(), while()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, QuadTree(), Add(), if()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketOrdersView()

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Perpetuum.Comparers, Equals(), GetHashCode()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, DiscoveryResponseMessage(), Open.Nat.Upnp

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged(), OnSelectedPackageChanged()

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, catch(), ReloadAsync(), if()

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendNewPlayerTutorialMessage(), SendWelcomeMessageExitTutorial(), Perpetuum.Services.Channels

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, TranslationStore(), if(), foreach()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, Perpetuum.AdminTool.NewItem, TechTreeGroupPickItem()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, if(), switch(), ZoneMissionInProgress()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, if(), foreach(), MissionFilter()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, catch(), OnIsLoadingChanged(), foreach()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, Perpetuum.AdminTool.NewItem, NewItemLookups

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, EnlistVolatile(), OnCompleted(), action()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, CustomDictionary(), foreach(), if()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, BaseReown(), ReownDefaultStructure(), if()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, if(), CharacterSelect(), PerpetuumException()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, OnSpawned(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IsInRange()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.50
Nodes (4): Transactional.cs, Enlist(), if(), InDoubt()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): Chat.cs, Chat(), GetChatLogger(), _chatLoggerFactory()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, CorporationConfiguration, Perpetuum

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockInfo

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, Perpetuum.Zones.Artifacts.Scanners, if(), CreateArtifactScanner()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, Perpetuum.Units, ReadOnlyOptionalProperty()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, DeviceEventArgs(), Open.Nat.EventArgs

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, if(), ToAttackCombatDroneAI(), GuardCombatDroneAI()

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, CalculateBarrier(), BarrierInfo(), TerraformableAltitude()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, Perpetuum.Zones.Blobs, IBlobableUnit

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, CoreRecharger, Perpetuum.Units, NullCoreRecharger

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, OnUnitVisibilityUpdated(), if(), UpdateUnitVisibility()

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, ArtifactScanResult, Perpetuum.Zones.Artifacts.Scanners

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, SendStateToAll(), CreateStateMessageBuilder(), RelayStateService()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): SessionID.cs, Equals(), SessionID(), New()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, if(), ForceGrowWall(), WallBuilderModule()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, CalculateValue(), if(), Perpetuum.Modules.ModuleProperties

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, Perpetuum, if()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, OnFlushing(), Flush(), if()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, PerpetuumException(), RobotTemplateUpdate(), if()

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Perpetuum.Players, while(), Update()

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, Perpetuum.EntityFramework, IEntityFactory, IEntityServices

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSCheckDeployment

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, MobileStrongholdTeleport(), if(), CheckDeploymentAndThrow()

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, MobileWorldTeleport(), if(), CheckDeploymentAndThrow()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Sparks

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, CorePumpHandler(), foreach(), if()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, SetMemberPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, Equals(), if(), GenxyString()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, CorporationDescription, ToDictionary(), Perpetuum.Groups.Corporations

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage(), Open.Nat.Upnp.Messages.Responses

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, ExtensionResetCharacter(), PerpetuumException(), if()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, IPresenceConfiguration, Perpetuum.Zones.NpcSystem.Presences

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitLayer(), VisitOreLayer(), VisitMineralLayer()

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow, Perpetuum.AdminTool.AutoMarket

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, AutoMarketOrderRow, Perpetuum.AdminTool.AutoMarket

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, AddReactorInfo(), if(), PBSReactor()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, PBSControlTower, Perpetuum.Zones.PBS.ControlTower

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, UnitScanner(), AddScannedItem(), Visit()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, GetHashCode(), if(), Perpetuum.Zones.Effects.ZoneEffects

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, IntervalLayerSaver(), if(), SaveLayer()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): Lock.cs, if(), Equals(), OnChanged()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, WriteLog(), if(), HomingAI()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, HarvestingIndustrialTurretAI()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, RoamingState(), if(), foreach()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, if(), catch(), OnPropertyChanged()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.50
Nodes (4): Hostile.cs, Hostile(), if(), OnThreatUpdated()

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, WriteToStream(), TryGetOptionalPropertiesForLooting(), Perpetuum.Units

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, GetMostHatedHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, WriteLog(), RetreatCombatDroneAI(), if()

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, foreach(), if(), catch()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, if(), FindHostiles(), StationaryCombatAI()

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Build(), Perpetuum.AdminTool.Editing, foreach()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, Perpetuum.AdminTool.Economy, EconomySinkRow

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, UpdateStatus(), if(), catch()

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, MiningIndustrialTurretAI()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerEventArgs(), if(), SensorJammerModule()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, ZoneFixPBS, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, using(), PerpetuumException(), CreateMessageToClient()

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SendAmmoUpdatePacketToPlayer(), if(), SetAmmo()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, if(), foreach(), PackageItemPickItem()

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, if(), WebberModule(), OnError()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, ApplyEffectToTargets(), SetupEffect(), if()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, MaterialPickItem(), Perpetuum.AdminTool.Seasons

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, AddEffectModifier(), HarvestingAmountModifierProperty(), if()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, IBlobEmitter, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, WriteLog(), RetreatIndustrialDroneAI(), if()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, foreach(), if(), AppendPartStats()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow(), Perpetuum.AdminTool.Seasons

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, CollectProductionComponents(), ProductionComponentCollector(), Visit()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, if(), WriteLog(), EscortIndustrialDroneAI()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, if(), ProductionDescription(), foreach()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, OnEffectRemoved(), GetTargetsByPosition(), if()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, if(), TimeRange(), Equals()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, if(), ToGatheringIndustrialDroneAI(), GuardIndustrialDroneAI()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, Perpetuum.Units, INotifyOptionalPropertyChanged

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, ReprocessSessionMember(), foreach(), if()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, if(), RobotTemplate(), foreach()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, Perpetuum, if()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, Perpetuum.Zones, ZoneEnterInfo()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, WriteLog(), if(), EscortCombatDroneAI()

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.50
Nodes (4): Logger.cs, Warning(), Log(), Info()

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, ILogEvent, Perpetuum.Log

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, RandomWalkMineralNodeGenerator(), NullGenerator

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, ConfirmRetreat(), if(), AddProperty()

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, TrainingZone(), Perpetuum.Zones

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, if(), ContainerFinder(), Visit()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, OnDebugLOS(), if(), IsInLineOfSight()

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, HandleRequest(), PBSSetOnline, Perpetuum.RequestHandlers.Zone.PBS

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, CreateDeployableItem(), if(), Perpetuum.Zones.Teleporting

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, Perpetuum.Zones, PvpZone()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, AccountWalletFactory(), Perpetuum.Accounting

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, for(), MineralScanResultBuilder(), if()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyWealthRow

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, using(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, if(), catch(), Perpetuum.RequestHandlers

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, ZoneCreateTeleportColumn, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateUniversalCoin(), CreateICSCoin(), Coin()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, PerpetuumException(), ItemShopEntry(), if()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, Perpetuum.Modules, OnAction(), AcceptVisitor()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Markets

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, IFlockConfiguration, Perpetuum.Zones.NpcSystem.Flocks

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, TargetMostHated(), TrySetPrimaryLock(), if()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks, GetHomePosition()

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, if(), Multiply(), ToHumanTimeString()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, EconomyNicFlowRow, Perpetuum.AdminTool.Economy

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, RandomMission(), if(), CheckForBrokenLinks()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, PassiveBehavior()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, AggressiveBehavior()

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, for(), if(), RandomWalkableAroundPositionFinder()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, PersistentArtifactGenerator(), if(), ArtifactSpawnRate()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, TradeItem(), AddItemTradeInfo(), Visit()

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, SapStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), if(), NpcStateAnnouncer()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, WeatherEventMessage()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, if(), OnStateChange(), EnvironmentalEffectHandler()

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, if(), Perpetuum.Services.ExtensionService, foreach()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, SendDayTimeNotification(), GameTimeService(), RefreshCurrentDayTime()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, Perpetuum.AdminTool.Common, EntityPickItem

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddTemplateRelationRowViewModel()

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, foreach(), if(), RefreshDerivedAsync()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, for(), if(), foreach()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationSetInfo

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, if(), OnPropertyChanged(), QueueSave()

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, AbortMissionByRequest()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveLog(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveToDb()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, AppSettings, Perpetuum.AdminTool.Settings

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, Perpetuum.Items.Templates, IRobotTemplateRelation

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, OnPropertyChanged(), RefreshAvailableMaterials(), if()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, IRobotTemplateReader, Perpetuum.Items.Templates

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, Perpetuum.Items, SparkTeleportDevice

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, foreach(), if(), RobotComponentTemplate()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, ConstructionModule(), CreateBeam(), DoConstruct()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, action(), ShiftedConsumerTimer(), IsPassed()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, Get(), if(), CreateAccountFromRecord()

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, AggregateFieldPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, Perpetuum.Zones.Terrains.Materials, IMaterialLayer

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, PunchBagDeployer(), Perpetuum.Zones.PunchBags

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, Perpetuum.EntityFramework, IEntity

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitTerrainLock(), VisitUnitLock(), Perpetuum.Zones.Locking

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, Perpetuum.Zones.LandMines, CreateDeployableItem(), CanDeploy()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, StrongHoldZone(), Perpetuum.Zones

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, Perpetuum.Zones.NpcSystem.Presences, INotifyPresenceExpired

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Update(), Perpetuum.Zones.NpcSystem.AI, SupportModuleActivator()

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, RepathToTarget(), if(), HunterApproachAI()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Kernel, Perpetuum.Services.TechTree

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, GlobalConfiguration, Perpetuum

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, NewRobotRepository(), ChassisBonusRow(), while()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, TechTreeNode(), Equals(), if()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, Perpetuum.AdminTool.NewItem, ExtensionPickItem()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, Select(), CorporationData(), if()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, Perpetuum.Zones.NpcSystem.Presences, GetPresenceOrThrow()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, foreach(), PassableMapBuilder(), if()

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, PresenceFactory(), Perpetuum.Zones.NpcSystem.Presences

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, StationaryIdleAI(), ToAggressorAI(), if()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, if(), RebuildAmmoPicks(), foreach()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, VisitTerrainLock(), AppendTo(), LockPacketBuilder()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, while(), PackageRepository(), PackageUsageRow()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, if(), ItemInfo(), Equals()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, AddDynamicPresenceToPosition(), Perpetuum.Zones

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, WeatherInfo(), ToString(), if()

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, foreach(), RebuildAvailableFields(), if()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, if(), GetGangMembers(), SendPacketToGang()

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, if(), SendMessageToAll(), SeasonRepository()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, if(), ModuleProperty(), ApplyEffectModifiers()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RiftsModule

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, CreateAndJoinChannel(), Perpetuum.Services.Channels, GetChannelMemberRoleByCorporationRole()

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesSearch

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, GetAll(), SparkRepository(), if()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, Perpetuum.Services.MarketEngine, MarketInfoService()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByAccount(), GetByCharacter(), IsOnline()

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, while(), LoadPresencePicksAsync(), FlockRepository()

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, foreach(), return(), if()

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, NatDeviceNotFoundException(), Open.Nat.Exceptions

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, Perpetuum.Units, ExpiringLosHolder()

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, ScorcherModule(), if(), GetAffectedTargetsRecursively()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, AddProperty(), SensorBoosterModule(), OnApplyingEffect()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, Perpetuum.Modules.EffectModules, if(), SetupEffect()

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, ExcavatorModule()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, SensorDampenerModule(), if(), AddProperty()

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, InterlockedAddWithOverflowCheck(), ItemPropertyModifier(), if()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, InsurancePriceRow, Perpetuum.AdminTool.Economy

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, Perpetuum.AdminTool.AutoMarket, OnParamValueChanged()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem, Perpetuum.AdminTool.AutoMarket

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, Perpetuum.AdminTool.AutoMarket, LabelMeta()

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketCoveredMaterialRow

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketGatherRow

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, if(), OnRemoveStatClick(), OnPickAttributeClick()

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, MissionContainer(), Perpetuum.Services.Looting

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView(), Perpetuum.AdminTool.Views

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMarketHealthView()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView(), Perpetuum.AdminTool.Views

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, RobotTemplateServices, Perpetuum.Bootstrapper

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, DiscordPinnableMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, CalculateValue(), ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, RobotHead(), Perpetuum.Robots

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Perpetuum.Items, Dispose(), AddError()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, Build(), foreach(), Perpetuum.Robots

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, foreach(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, foreach(), ExtensionRemoveLevel(), if()

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, Perpetuum.AdminTool.Economy, EconomySnapshotRow

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, OnValidate(), RobotInventoryTemplate(), Create()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Find(), while(), Perpetuum.Zones.Finders.PositionFinders

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, Perpetuum.Bootstrapper, EntityAggregateServices

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, GameTimeMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, ToDictionary(), if(), DynamicCalibrationProgram()

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, OnUpdated(), GetOrAdd(), if()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, IRandomStaticPresence, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, IsPresenceInSpawningState(), GetSpawnPosition()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, foreach(), if(), while()

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, InitStateMachine(), RandomSpawningExpiringPresence(), ResetDynamicDespawnTimer()

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Perpetuum.EntityFramework, Fix(), RandomIDGenerator

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, ItemDeployer(), Deploy(), LogTransaction()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, Equals(), DateTimeRange(), if()

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, Perpetuum.Accounting, IMtProductRepository

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogEvent

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Perpetuum.Groups.Gangs, Build(), foreach()

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, Perpetuum.Accounting, MtProduct

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetProductInfos(), GetByAccountTransactionType(), Perpetuum.Accounting

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, Perpetuum.Accounting, IAccountWallet

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, TechTreeUnlock(), if(), PerpetuumException()

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, IVolunteerCEORepository, Perpetuum.Groups.Corporations

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, OnNameChanged(), Perpetuum.AdminTool.NewRobot

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, DynamicCalibrationTemplate()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, MissionStructureNameGenerator, Generate(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, CalibrationDefault(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, Perpetuum.AdminTool.Templates, while(), LoadAllAsync()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetMemberRow

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, Perpetuum.AdminTool.Entities, StatRow()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, Perpetuum.AdminTool.Entities, AggregateFieldInfo

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, while(), for(), if()

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordIntegrationMessage()

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Encode(), Open.Nat.Upnp.Messages

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow, Perpetuum.AdminTool.Economy

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexRow

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, Perpetuum.AdminTool.Economy, EconomySinkData

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, Perpetuum.AdminTool.Economy, EconomyMarketData

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, ArgumentOutOfRangeException(), CorporationHandler(), if()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, if(), HybridRobotBuilder(), return()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo(), Perpetuum.AdminTool.NewItem

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, GetLastOnline(), Perpetuum.Host

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, if(), RawSqlChange(), BuildInsert()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, RobotChassis(), Perpetuum.Robots

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, if(), Equals(), CellCoord()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, Perpetuum.RequestHandlers.Zone, NPCCheckCondition, HandleRequest()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSGetNetwork

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, Perpetuum.Collections, WeightedEntry()

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.Economy

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, return(), CreateItem(), ItemHelper()

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, Perpetuum.Services.Sparks, ISparkRepository

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, PerpetuumException(), CharacterCreate(), if()

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, CreateNewSteamAccount(), if(), SteamListAccounts()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, if(), CharacterSocial(), LoadFromDb()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, ICharacterTransactionLogger, Perpetuum.Accounting.Characters

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, Perpetuum.Common, AppendProperty()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Perpetuum.Zones.Movements, Start(), Update()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, AutoMarketOrderData(), Perpetuum.AdminTool.AutoMarket

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, Update(), TimedProcess(), ProcessDecorator()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, ToString(), OnPropertyChanged(), DynamicProperty()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, Perpetuum.AdminTool.Economy, EconomyMoneySupplyData

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, Open.Nat.Upnp, ToXml()

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, PresencePickItem, Perpetuum.AdminTool.Common

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, Perpetuum.AdminTool.Common, ZoneSpawnPickItem

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, OnIndustrialValueUpdated(), if(), IndustrialTarget()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, GetItemSummary, Perpetuum.RequestHandlers, HandleRequest()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.50
Nodes (4): GZip.cs, fixed(), Decompress(), Perpetuum

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, SendStandingToDefaultCorps(), GetStandingServerEntityToPlayerHierarchy(), if()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): IntRange.cs, Equals(), IntRange(), ToString()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, ConvertFromString(), WriteEnvironmentToSql(), if()

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, TemplatePickItem, Perpetuum.AdminTool.Common

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets, Perpetuum.AdminTool.Economy

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, if(), foreach(), ActiveAI()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, PerpetuumException(), if(), GetRobotInfo()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, Perpetuum.Items.Templates, IRobotTemplateServices

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, TryGetPropertyModifier(), GetPropertyModifier(), Perpetuum.Items

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitter()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, SetGroundTypeWithCircle(), for(), if()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, Create(), if(), ModuleTemplate()

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, MiningAmountModifierProperty(), AddEffectModifier()

### Community 2455 - "Entity (Community 2455)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, Perpetuum.Robots, RobotComponentType.cs

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, ProcessData(), EncryptedTcpConnection()

### Community 2444 - "Entity (Community 2444)"
Cohesion: 1.00
Nodes (3): Perpetuum, Stubs.cs, Stubs.cs

### Community 2451 - "Entity (Community 2451)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AddProperty(), AssaultRemoteControllerModule()

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, if(), FalloffProperty()

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, GangUpdatePacketBuilder(), if()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, EnergyVampireModule(), if()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2456 - "Entity (Community 2456)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, AppendRobotProperties(), RobotInfoPacketBuilder()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2454 - "Entity (Community 2454)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2458 - "Entity (Community 2458)"
Cohesion: 1.00
Nodes (3): GangRole.cs, Perpetuum.Groups.Gangs, GangRole.cs

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, ChannelCommand.cs, Perpetuum.Services.Channels

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (3): Perpetuum.Collections.Spatial, GridDistricts.cs, GridDistricts.cs

### Community 2583 - "Entity (Community 2583)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, BuildDeleteLeaderboardReward(), RawSqlChange()

### Community 2581 - "Entity (Community 2581)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs, PropertyModifierRow.cs

### Community 2587 - "Entity (Community 2587)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, ConnectColumns(), TeleportConnectColumns()

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs, AddKeyViewModel.cs

### Community 2574 - "Entity (Community 2574)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, ArtifactScannerFactory(), foreach()

### Community 2576 - "Entity (Community 2576)"
Cohesion: 1.00
Nodes (3): LayerType.cs, LayerType.cs, Perpetuum.Zones.Terrains

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, if(), foreach()

### Community 2577 - "Entity (Community 2577)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials, MaterialType.cs, MaterialType.cs

### Community 2590 - "Entity (Community 2590)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, CheckRoamingConditions(), if()

### Community 2588 - "Entity (Community 2588)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, foreach(), if()

### Community 2580 - "Entity (Community 2580)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneCommand.cs, ZoneCommand.cs

### Community 2591 - "Entity (Community 2591)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, if(), using()

### Community 2586 - "Entity (Community 2586)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, DefinitionNames.cs, Perpetuum.ExportedTypes

### Community 2575 - "Entity (Community 2575)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, Perpetuum.Services.Relay, ServerMessageRecipient.cs

### Community 2578 - "Entity (Community 2578)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs, PlantScannerMode.cs

### Community 2692 - "Entity (Community 2692)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, foreach(), if()

### Community 2696 - "Entity (Community 2696)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, OnPropertyChanged(), if()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (3): ProtocolType.cs, ProtocolType.cs, Open.Nat.Enums

### Community 2694 - "Entity (Community 2694)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2693 - "Entity (Community 2693)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2688 - "Entity (Community 2688)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainControlFlags.cs, TerrainControlFlags.cs

### Community 2690 - "Entity (Community 2690)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, NameOf(), Perpetuum.AdminTool.Translations

### Community 2695 - "Entity (Community 2695)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, if(), OnRemoveClick()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, TechTreeGroup.cs, Perpetuum.ExportedTypes

### Community 2686 - "Entity (Community 2686)"
Cohesion: 1.00
Nodes (3): Open.Nat.Upnp, UpnpConstants.cs, UpnpConstants.cs

### Community 2687 - "Entity (Community 2687)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, if(), OnPropertyChanged()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TierType.cs, TierType.cs

### Community 2683 - "Entity (Community 2683)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainCondition.cs, TerrainCondition.cs

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, Perpetuum.ExportedTypes, AggregateFormula.cs

### Community 2631 - "Entity (Community 2631)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, MtProductHelper(), GetAllProducts()

### Community 2618 - "Entity (Community 2618)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewRobot, NewBonusRow.cs, NewBonusRow.cs

### Community 2615 - "Entity (Community 2615)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, Perpetuum.AdminTool.NewItem, NewStatRow.cs

### Community 2626 - "Entity (Community 2626)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, CorporationRemoveMember(), if()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, ApplyMode.cs, Perpetuum.AdminTool.Settings

### Community 2632 - "Entity (Community 2632)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2630 - "Entity (Community 2630)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2628 - "Entity (Community 2628)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, if(), MarketCreateBuyOrder()

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, if(), CorporationLeave()

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, Perpetuum.Zones.PBS, PBSLogType.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, CategoryFlags.cs, Perpetuum.ExportedTypes

### Community 2621 - "Entity (Community 2621)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, Perpetuum.ExportedTypes, ArtifactType.cs

### Community 2617 - "Entity (Community 2617)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs, TechTreePlacementRow.cs

### Community 2623 - "Entity (Community 2623)"
Cohesion: 1.00
Nodes (3): BeamType.cs, BeamType.cs, Perpetuum.ExportedTypes

### Community 2635 - "Entity (Community 2635)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, if(), PBSProductionFacilityNodeHelper()

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, Perpetuum.AdminTool.NewItem, ResearchCostRow.cs

### Community 2622 - "Entity (Community 2622)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, AttributeFlags.cs, Perpetuum.ExportedTypes

### Community 2627 - "Entity (Community 2627)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2614 - "Entity (Community 2614)"
Cohesion: 1.00
Nodes (3): EnablerExtensionRow.cs, Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, OnRemoveClick(), if()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 1.00
Nodes (3): PmpConstants.cs, Open.Nat.Pmp, PmpConstants.cs

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, if(), BaseSetDockingRights()

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, if(), foreach()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, AccountUpdate(), if()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs, EquipmentSetRow.cs

### Community 2423 - "Entity (Community 2423)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, ExtensionNames.cs, ExtensionNames.cs

### Community 2426 - "Entity (Community 2426)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, Perpetuum.AdminTool.NewItem, BasicPanelMode.cs

### Community 2424 - "Entity (Community 2424)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, EffectCategory.cs, EffectCategory.cs

### Community 2425 - "Entity (Community 2425)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, AggregateField.cs, Perpetuum.ExportedTypes

### Community 2427 - "Entity (Community 2427)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs

### Community 2537 - "Entity (Community 2537)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs

### Community 2528 - "Entity (Community 2528)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements

### Community 2525 - "Entity (Community 2525)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, if(), StaticSpawnState()

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs

### Community 2530 - "Entity (Community 2530)"
Cohesion: 1.00
Nodes (3): IndustrialPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2524 - "Entity (Community 2524)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, NpcTemplateType.cs, Perpetuum.Zones.NpcSystem

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcSpecialType.cs, NpcSpecialType.cs

### Community 2532 - "Entity (Community 2532)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, Perpetuum.Zones.PBS, PBSEnergyState.cs

### Community 2531 - "Entity (Community 2531)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs, PBSConnectionType.cs

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, if(), RemoteControlledCreature()

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 2521 - "Entity (Community 2521)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, RoamingFlock(), if()

### Community 2536 - "Entity (Community 2536)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs, TeleportDescriptionType.cs

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, if(), RemoteChannel()

### Community 2520 - "Entity (Community 2520)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2533 - "Entity (Community 2533)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEventType.cs, PBSEventType.cs

### Community 2473 - "Entity (Community 2473)"
Cohesion: 1.00
Nodes (3): PreMadeChatMessageNames.cs, Perpetuum.Services.Channels, PreMadeChatMessageNames.cs

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): EventType.cs, Perpetuum.Services.EventServices, EventType.cs

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine, MissionEnums.cs, MissionEnums.cs

### Community 2472 - "Entity (Community 2472)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, CharacterSocialExtensions.cs, CharacterSocialExtensions.cs

### Community 2460 - "Entity (Community 2460)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, PresetChannelRoles.cs, Perpetuum.Services.Channels

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2464 - "Entity (Community 2464)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, PortalSpawner(), if()

### Community 2468 - "Entity (Community 2468)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, if(), MarketPriceCollector()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, PinSlot.cs, PinSlot.cs

### Community 2463 - "Entity (Community 2463)"
Cohesion: 1.00
Nodes (3): SapState.cs, Perpetuum.Services.EventServices.EventMessages, SapState.cs

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): NpcState.cs, Perpetuum.Services.EventServices.EventMessages, NpcState.cs

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, JoinChannel(), SetMemberRole()

### Community 2470 - "Entity (Community 2470)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2466 - "Entity (Community 2466)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, CharacterDefaultExtensionHelper(), IsStartingExtension()

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Log

### Community 2543 - "Entity (Community 2543)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, if(), HunterRetreatAI()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): GroundType.cs, Perpetuum.Zones.Terrains, GroundType.cs

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, AltitudeLayer(), GetAltitudeAsDouble()

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, BlockingFlags.cs, Perpetuum.Zones.Terrains

### Community 2540 - "Entity (Community 2540)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, Perpetuum.Services.Seasons, SeasonScoringMode.cs

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneEnterType.cs, ZoneEnterType.cs

### Community 2549 - "Entity (Community 2549)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountState.cs, AccountState.cs

### Community 2553 - "Entity (Community 2553)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, PackItem(), Visit()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountTransactionType.cs, AccountTransactionType.cs

### Community 2551 - "Entity (Community 2551)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, CombatLogType.cs, Perpetuum.Units

### Community 2542 - "Entity (Community 2542)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, TechTreePointsHandler(), if()

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, foreach(), if()

### Community 2544 - "Entity (Community 2544)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects

### Community 2552 - "Entity (Community 2552)"
Cohesion: 1.00
Nodes (3): HostState.cs, Perpetuum.Host, HostState.cs

### Community 2539 - "Entity (Community 2539)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, Perpetuum.Zones.Finders, ZonePositionFinder()

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, if(), Get()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitDataType.cs, UnitDataType.cs

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, return(), if()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, RechargeCore(), if()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, UnitStateFlags.cs, Perpetuum.Units

### Community 2481 - "Entity (Community 2481)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2486 - "Entity (Community 2486)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonActivityType.cs, SeasonActivityType.cs

### Community 2482 - "Entity (Community 2482)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, Perpetuum, AccessLevel.cs

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, AccessRoles.cs, Perpetuum

### Community 2484 - "Entity (Community 2484)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, CharacterConstants.cs, Perpetuum.Accounting.Characters

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2485 - "Entity (Community 2485)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2480 - "Entity (Community 2480)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs, ThreatType.cs

### Community 2478 - "Entity (Community 2478)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, Perpetuum, CopyToPointer()

### Community 2475 - "Entity (Community 2475)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, CorporationRole.cs, Perpetuum.Groups.Corporations

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, if(), TeleportGetChannelList()

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, if(), using()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, foreach(), if()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, if(), MarketCancelItem()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, MarketRemoveItems(), if()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, if(), foreach()

### Community 2439 - "Entity (Community 2439)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, foreach(), if()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, NewComponentRow.cs, Perpetuum.AdminTool.NewItem

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, foreach(), if()

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, if(), OnPropertyChanged()

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, foreach(), SortChildren()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs, NewEntityViewModel.cs

### Community 2641 - "Entity (Community 2641)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2644 - "Entity (Community 2644)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, LogReimbursement(), ReimburseItemRequestHandler()

### Community 2651 - "Entity (Community 2651)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers

### Community 2652 - "Entity (Community 2652)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, Perpetuum.Groups.Corporations, PresetCorporationRoles.cs

### Community 2645 - "Entity (Community 2645)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, if(), SetStanding()

### Community 2637 - "Entity (Community 2637)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2638 - "Entity (Community 2638)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, if(), MiningProbeRangeProperty()

### Community 2649 - "Entity (Community 2649)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, Perpetuum.Containers, ContainerAccess.cs

### Community 2655 - "Entity (Community 2655)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, if(), PropertyModifierCollection()

### Community 2653 - "Entity (Community 2653)"
Cohesion: 0.67
Nodes (3): GZip.cs, Compress(), using()

### Community 2640 - "Entity (Community 2640)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, if(), GangInviteReply()

### Community 2643 - "Entity (Community 2643)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, SparkUnlock(), if()

### Community 2656 - "Entity (Community 2656)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Perpetuum, Keywords.cs

### Community 2639 - "Entity (Community 2639)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): TransactionType.cs, TransactionType.cs, Perpetuum.Common.Loggers.Transaction

### Community 2636 - "Entity (Community 2636)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, PBSResearchKitForgeEnablerNode, GetFacilityType()

### Community 2642 - "Entity (Community 2642)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, if(), MarketCreateSellOrder()

### Community 2658 - "Entity (Community 2658)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2657 - "Entity (Community 2657)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, AddProperty(), DreadnoughtModule()

### Community 2647 - "Entity (Community 2647)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common, GenxyVersion.cs, GenxyVersion.cs

### Community 2650 - "Entity (Community 2650)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationDocumentType.cs, CorporationDocumentType.cs

### Community 2654 - "Entity (Community 2654)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, RequestHandlerFactory.cs, Perpetuum.Host.Requests

### Community 2646 - "Entity (Community 2646)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): WellKnownConstants.cs, WellKnownConstants.cs, Open.Nat.Utils

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, Perpetuum.Zones, ZoneType.cs

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): EntityDbState.cs, EntityDbState.cs, Perpetuum.EntityFramework

### Community 2596 - "Entity (Community 2596)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs

### Community 2611 - "Entity (Community 2611)"
Cohesion: 1.00
Nodes (3): Finalizer.cs, Open.Nat, Finalizer.cs

### Community 2599 - "Entity (Community 2599)"
Cohesion: 1.00
Nodes (3): PortMapper.cs, PortMapper.cs, Open.Nat

### Community 2609 - "Entity (Community 2609)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2607 - "Entity (Community 2607)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Scanning, MaterialProbeType.cs, MaterialProbeType.cs

### Community 2605 - "Entity (Community 2605)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2603 - "Entity (Community 2603)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, ExtensionGive(), if()

### Community 2597 - "Entity (Community 2597)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, Perpetuum, EpForActivityType.cs

### Community 2593 - "Entity (Community 2593)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, EntityComparer(), if()

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, ErrorCodes.cs, Perpetuum

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, ConverterExtensions.cs, Perpetuum.Converters

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageType.cs, ServerMessageType.cs

### Community 2602 - "Entity (Community 2602)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, ExtensionBuyForPoints(), if()

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): TurretType.cs, TurretType.cs, Perpetuum.Zones.RemoteControl

### Community 2601 - "Entity (Community 2601)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs

### Community 2612 - "Entity (Community 2612)"
Cohesion: 0.67
Nodes (3): Mapping.cs, Mapping(), if()

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relics.Relics, Relic.cs, Relic.cs

### Community 2560 - "Entity (Community 2560)"
Cohesion: 1.00
Nodes (3): PathFinderNodeType.cs, Perpetuum.PathFinders, PathFinderNodeType.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, if(), EnergyTransfererModule()

### Community 2561 - "Entity (Community 2561)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, foreach(), Perpetuum

### Community 2568 - "Entity (Community 2568)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationProgramBase.cs

### Community 2571 - "Entity (Community 2571)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, Perpetuum.Services.Seasons, SeasonServiceLocator.cs

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, foreach(), if()

### Community 2562 - "Entity (Community 2562)"
Cohesion: 1.00
Nodes (3): Perpetuum.Reactive, ObservableExtensions.cs, ObservableExtensions.cs

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, ChannelType.cs, Perpetuum.Services.Channels

### Community 2556 - "Entity (Community 2556)"
Cohesion: 1.00
Nodes (3): Perpetuum, MessageConstants.cs, MessageConstants.cs

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, TacticalRemoteControllerModule(), AddProperty()

### Community 2567 - "Entity (Community 2567)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2558 - "Entity (Community 2558)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, CycleTimeProperty(), if()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelNotify.cs, ChannelNotify.cs

### Community 2572 - "Entity (Community 2572)"
Cohesion: 1.00
Nodes (3): TradeState.cs, Perpetuum.Services.Trading, TradeState.cs

### Community 2563 - "Entity (Community 2563)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, ChannelMemberRole.cs, Perpetuum.Services.Channels

### Community 2555 - "Entity (Community 2555)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2564 - "Entity (Community 2564)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, using(), SendMessage()

### Community 2569 - "Entity (Community 2569)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine, ProductionEnums.cs, ProductionEnums.cs

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2518 - "Entity (Community 2518)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, AggressorAI(), if()

### Community 2513 - "Entity (Community 2513)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockState.cs, LockState.cs

### Community 2517 - "Entity (Community 2517)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, WaypointMovement(), if()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories

### Community 2504 - "Entity (Community 2504)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, Perpetuum.Groups.Alliances, AllianceRole.cs

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs

### Community 2510 - "Entity (Community 2510)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, StabilityBonusType.cs, Perpetuum.Zones.Intrusion

### Community 2509 - "Entity (Community 2509)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UpdatePacketControl.cs, UpdatePacketControl.cs

### Community 2511 - "Entity (Community 2511)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2512 - "Entity (Community 2512)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking.Locks, TerraformDirection.cs, TerraformDirection.cs

### Community 2506 - "Entity (Community 2506)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2516 - "Entity (Community 2516)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, if(), PathMovement()

### Community 2519 - "Entity (Community 2519)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, Faction.cs, Faction.cs

### Community 2515 - "Entity (Community 2515)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2490 - "Entity (Community 2490)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, NonPersistentArtifactGenerator(), if()

### Community 2493 - "Entity (Community 2493)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, Perpetuum.Units, UnitUpdateTypes.cs

### Community 2491 - "Entity (Community 2491)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, CombatEventHandler.cs, Perpetuum.Zones.CombatLogs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, IntrusionEvents.cs, Perpetuum.Zones.Intrusion

### Community 2503 - "Entity (Community 2503)"
Cohesion: 1.00
Nodes (3): Perpetuum.GenXY, GenxyToken.cs, GenxyToken.cs

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): Visibility.cs, Perpetuum.Zones, Visibility.cs

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs, Perpetuum.Zones.Training

### Community 2495 - "Entity (Community 2495)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, CoreAcceptHandler.cs, CoreAcceptHandler.cs

### Community 2497 - "Entity (Community 2497)"
Cohesion: 1.00
Nodes (3): PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs

### Community 2502 - "Entity (Community 2502)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, CreateWithRandomEID(), Create()

### Community 2501 - "Entity (Community 2501)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, ZoneSaveLayer(), SaveZoneLayers()

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, Position(), if()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs, ITerraformHandler.cs

### Community 2666 - "Entity (Community 2666)"
Cohesion: 1.00
Nodes (3): MailFolder.cs, Perpetuum.Services.Mail, MailFolder.cs

### Community 2672 - "Entity (Community 2672)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): DamageType.cs, Perpetuum.Modules.Weapons, DamageType.cs

### Community 2661 - "Entity (Community 2661)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, Perpetuum.Modules, SlotFlags.cs

### Community 2679 - "Entity (Community 2679)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, ArtifactLootGenerator(), if()

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Insurance, InsuranceType.cs, InsuranceType.cs

### Community 2674 - "Entity (Community 2674)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, TechTreePointType.cs, Perpetuum.ExportedTypes

### Community 2675 - "Entity (Community 2675)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, if(), using()

### Community 2667 - "Entity (Community 2667)"
Cohesion: 1.00
Nodes (3): MailType.cs, MailType.cs, Perpetuum.Services.Mail

### Community 2670 - "Entity (Community 2670)"
Cohesion: 1.00
Nodes (3): RelayState.cs, Perpetuum.Services.Relay, RelayState.cs

### Community 2660 - "Entity (Community 2660)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, SelfDestructModule(), if()

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, MissionPayOutLogEntry(), foreach()

### Community 2665 - "Entity (Community 2665)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, Perpetuum.Services.Looting, LootContainerType.cs

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, ClosestWalkablePositionFinder(), if()

### Community 2668 - "Entity (Community 2668)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, PreMadeMailNames.cs, PreMadeMailNames.cs

### Community 2671 - "Entity (Community 2671)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2676 - "Entity (Community 2676)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountExtensionPenaltyType.cs, AccountExtensionPenaltyType.cs

### Community 2678 - "Entity (Community 2678)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2673 - "Entity (Community 2673)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers

### Community 2680 - "Entity (Community 2680)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Beams, BeamState.cs, BeamState.cs

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, foreach(), if()

### Community 2659 - "Entity (Community 2659)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, foreach(), ModulePropertyModifiersReader()

### Community 2705 - "Entity (Community 2705)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2708 - "Entity (Community 2708)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2702 - "Entity (Community 2702)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

### Community 2700 - "Entity (Community 2700)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2704 - "Entity (Community 2704)"
Cohesion: 1.00
Nodes (2): Perpetuum.Services.TechTree, LogType.cs

### Community 2706 - "Entity (Community 2706)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2709 - "Entity (Community 2709)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2710 - "Entity (Community 2710)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2701 - "Entity (Community 2701)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2707 - "Entity (Community 2707)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2711 - "Entity (Community 2711)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2712 - "Entity (Community 2712)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2703 - "Entity (Community 2703)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

