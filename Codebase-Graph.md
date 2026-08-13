# Graph Report - src  (2026-08-13)

## Summary
- 20469 nodes · 34564 edges · 2700 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `RelocateItems` - 3 edges
2. `PackItems` - 3 edges
3. `UnpackItems` - 3 edges
4. `RemoveModule` - 3 edges
5. `ILootItemRepository` - 3 edges
6. `LootItemRepository` - 3 edges
7. `SeasonRepository` - 3 edges
8. `IWeatherService` - 3 edges
9. `UnstackAmount` - 3 edges
10. `ListContainer` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, ZoneSetPlantSpeed(), ZoneSetPlantMode(), EPBonusSet(), CountOfPlayers(), cmd(), AddToChannel(), GiveItem() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, OnEffectChanged(), OnDead(), OnDamageTaken(), OnPropertyChanged(), OnEquipChange(), OnEnterZone() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, AddToSelectedItems(), AddParticipant(), AddToSelectedArtifacts(), AddToSelectedPlantMinerals(), AddToSelectedLocations(), AddToSelectedMinerals(), CalculateEp() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, GetTableIndexForAccountExtensionSpent(), GetPublicContainerWithItems(), CheckLearnedExtension(), AddExtensionPointsBoostAndLog(), AddToWallet(), CheckPrivilegedTransactionsAndThrowIfFailed(), CheckNickAndThrowIfFailed() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, OnBroadcastPacket(), OnAggression(), IsDetected(), HandlePlayerDeadAsync(), LoadPlayerAndAddToZone(), ItemInfo(), OnEffectChanged() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, UseSwitchRandomTarget(), TryScaleByTypeOrCopyPrimaryQuantity(), TryGetResearchableItemFromResearchTarget(), TryCopyDefinitionFromPrimaryLinkedTarget(), ToDictionary(), SetSecondaryDefinitionFromMissionItemsPool() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, cache_addOrUpdateMember(), AddMember(), CheckCeoLastActivityAndThrowIfFailed(), cache_removeMember(), CanSetTaxRate(), Exists() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, RemoveFromZone(), Remove(), SendLootListToLooters(), ResetOwner(), SendPacketToLooters() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, catch(), AlarmSwitchZoneTarget(), CanHandleMissionEvent(), DrillMineralZoneTarget(), CreateSubmitItemEventInfo(), DrillMineralEventInfo() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, Decode(), Area(), DateTime(), GenxyReader(), Dispose(), for() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, GetEPData(), GetEpBonusFromEvent(), GetEpBonusFromSubscription(), AccountManager(), AddExtensionPointsBoostAndLog(), AddExtensionPoints() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, HandleTakeLoot(), HandleSetTerrainLockParameters(), LogoutPlayer(), HandleUseItem(), lock(), OnNext(), OnDisconnected() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, DockInMissionTarget(), CreateTargetFromConfigRecord(), DrillMineralMissionTarget(), DrillMineralRandomTarget(), FindArtifactMissionTarget(), FetchItemRandomTarget() (+37 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, DoResearchKitMerge(), CancelProduction(), CreateWithRandomEID(), GetReserchKitMergePrice(), GetMaterialExtensionBonus(), GetPointExtensionBonus() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, LoadCorporationMembersWithAnyRole(), Perpetuum.Groups.Corporations, RecordToRoleHistoryEntry(), Start(), ScheduleCollectRend(), return() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): Outpost.cs, SelectNextIntrusionStartTime(), PublishSAPEvent(), SAPInfo(), Perpetuum.Zones.Intrusion, UpgradeFacility(), SetSiteMessage(), SetDefenseStandingLimit() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, using(), select(), StartCalibrationProgramForge(), Update(), LineStartInMill(), LineQuery(), IsUpdateRunning() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, AcceptVisitor(), CheckPrimaryQuantityAndThrow(), CheckMineralAsPrimaryDefinition(), CheckIfLinksAreScaled(), CreateTargetInProgress(), CopyQuantityFromPrimaryLinkOrScaleAsNpc(), GetCombinedDefinitionFromPools() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, CreatePBSDockingBase(), CollectFacilityNodeLevelFromInComingConnections(), GetNearestPosition(), GetMinimalDistance(), GetLootFromCapsule(), PBSFlattenTerrain(), PBSConnection() (+36 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, AdvanceTarget_LootItem(), AdvanceTarget_MassProduce(), AdvanceTarget_LockUnit(), AdvanceTarget_ScanUnit(), AdvanceTarget_SummonNPCEgg(), AdvanceTarget_SubmitItem(), ToDictionary() (+35 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, SetReinforceCounter(), SetNextReinforceCounterIncreaseFromNow(), Perpetuum.Zones.PBS, ReinforceStateBase(), GetReinforceDetails(), GoOfflineOnReinforce() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, GetRequiredExtensions(), GetRequiredStandings(), GetRequiredMissions(), while(), FilterStartItems(), CreateSlimMissionInfo(), FilterRequiredExtensions() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionTarget_use_switch(), Visit_MissionTarget_RND_find_artifact(), Visit_MissionTarget_RND_fetch_item(), Visit_MissionTarget_RND_drill_mineral(), Visit_MissionTarget_harvest_plant(), Visit_MissionTarget_find_artifact() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, CreateBuyOrder(), ClearVendorItems(), AddOtherStuffToGammaMarket(), AutoProcessSellorders(), GetMaxBuyOrderCount(), GetItemsCount(), GetMarketFeeRate() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, SendNodeUpdate(), return(), Save(), GetBandwithLoad(), GenerateTerritoryDictionary(), foreach() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, DecreaseCore(), Enter(), CreateFromCurrentAmmo(), CheckAmmo(), catch(), CheckCore() (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.05
Nodes (37): Position.cs, IsInRangeOf3D(), IsNeighbouring2DInt(), IsEqual2D(), Vector3(), ToVector3(), Vector2(), Abs() (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): Robot.cs, OnEnterZone(), OnLockStateChanged(), OnLockError(), InitProperties(), IsDetected(), NotImplementedException(), VisitRobotInventory() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, TrySnapToPeviousMissionStructureTarget(), SpawnTargets(), SumRewardsFromTargets(), SubtractFetchItemsFromComponents(), PerpetuumException(), InitStaticInfos(), OnMissionFailure() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, RsaKeyReceived(), PerpetuumException(), Perpetuum.Services.Sessions, OnRsaKeyReceived(), OnDataReceived(), OnDisconnected() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, foreach(), ContainsConnection(), DebugInfo(), DeleteConnectionFromDb(), GetOutConnectionsMax(), GetInConnectionsMax() (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, ModifyWithRecord(), MissionTarget(), MissionTargetInProgressFactory(), UpdatePositionByStructureEid(), while(), UpdatePositionById(), DeleteByStrucureEid() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, SendTierUnlockMail(), SendObjectiveCompleteMail(), SendIntroMail(), Update(), while(), var() (+24 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, DrawMissionTargetsOnGraphics(), DrawLayers(), DrawMissionByLevels(), DrawMissionTargetLog(), return(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, HandleRequest() (+24 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, GetMarketOrThrow(), GetItemShop(), GetMarket(), ToDictionary(), Perpetuum.Units.DockingBases, OnDeleteFromDb() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): Mill.cs, GetAdditiveComponentForTime(), GetFacilityInfo(), GetLinesList(), RemoveStorage(), PerpetuumException(), RealMaxSlotsPerCharacter(), QueryMaterialAndTime() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, GetLinesByFacilityEid(), GetMaterialAmountMultiplier(), GetLinesByCharacter(), GetTimeMultiplier(), GetMaterialPoints(), GetOrCreateCalibrationProgram(), GetTimeEfficiencyPercentage() (+23 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, IsUsageExceeded(), IsExcluded(), IsHostileFor(), OnUpdate(), OnEnterZone(), LogTransaction() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, GetLeaderboardRewards(), GetClaimedTierIds(), GetCurrentPoints(), GetActivityRates(), AddLeaderboardReward(), AddActivityRate(), CloneSeasonForNextIteration() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, LookingForMiningTargets(), IsInAggroRange(), LookingForHarvestingTargets(), IsFriendly(), OnUnitTileChanged(), OnTileChanged(), OnUnitLockStateChanged() (+23 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): Outpost.cs, SetDockingControlDetails(), RefreshEffectBonus(), SendSiteInfoToOnlineCharacters(), InformAllPlayers(), DeploySAP(), foreach(), if() (+22 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, Skip(), ReadUtf8String(), PeekLong(), Perpetuum, Position(), AtEnd(), AppendUInt64Array() (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, PBSProductionFacilityNode(), Perpetuum.Zones.PBS.ProductionNodes, OnUpdateToDb(), GetConnectedDockingBase(), DisableFacility(), Enter() (+21 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, SetConnected(), ToString(), SendFacilityInfo(), OnLoadFromDb(), MoveItemsToStorage(), MyMissionLocationId(), LoadParentEntity() (+21 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, GetAdvertisedTransportAssignments(), GetAssignmentCount(), GetAverageTimeInPast20Days(), DockingBaseKilled(), ContainerDestroyed(), DeliverTransportAssignmentAsync(), GetRunningTransportAssignments() (+20 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, GetAll(), foreach(), Get(), IMarketOrderRepository, if(), GetOrdersToCleanup() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, GetSecondaryLocks(), GetLockByUnit(), GetPrimaryLock(), OnOwnerPropertyChanged(), Perpetuum.Zones.Locking, OnLockStateChanged() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, KillDefinitionMissionTarget(), FindArtifactMissionTarget(), HarvestPlantMissionTarget(), FetchItemMissionTarget(), SummonNpcEggMissionTarget(), SubmitItemMissionTarget() (+20 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, OnStopped(), PerpetuumException(), SendBeam(), WritePacketLog(), ZoneSession(), WriteLocalChatLog(), using() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, OnEnterZone(), IsRegistered(), OnDead(), OnDeviceCreated(), Perpetuum.Zones.ProximityProbes, OnUpdate(), OnUpdateToDb() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, IsReinforced(), Perpetuum.Zones.PBS, ModifyConstructionLevel(), IPBSFeedable, if(), IPBSCorePump (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, MissionTargetAdvanced(), MissionTargetAdvanceByType(), MissionTargetAdvanceById(), lock(), if(), GetTargetInProgress_and_missionInProgress() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, StartVote(), SendInsuranceList(), SetVoteTopic(), foreach(), Create(), DeleteVote(), CastVote() (+19 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, return(), RealMaxSlotsPerCharacter(), Prototyper, RemoveStorage(), GetAdditiveComponentForTime(), EndPrototype() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, return(), HasValue(), Perpetuum.GenXY, ConvertByteArray(), ConvertColor(), ConvertDateTime(), ConvertNumber() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): Zone.cs, RemoveUnit(), Perpetuum.Zones, ProcessUpdatedUnits(), profiler(), OnUnitDead(), OnSessionStopped(), OnGangMemberRemoved() (+18 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.08
Nodes (26): Container.cs, UnstackItem(), TrashItems(), TraverseForStructureRootEid(), IsLogging(), GetItemByDefinition(), GetItemOrThrow(), for() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): Character.cs, SetExtensions(), RemoveAccountIdFromCache(), SetExtension(), GetCorporation(), Get(), GetCacheKey(), PerpetuumException() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, KickOrBan(), LeaveAllChannels(), OnSessionAdded(), GetPublicChannels(), GetChannelsByMember(), GetChannelNameByDiscordId(), SessionOnCharacterSelected() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, UnRegisterCharacterFromDocument(), RemoveViewer(), RemoveFromAllDocuments(), GetSingleDocumentFromSql(), GetRegisteredCharactersFromDocument(), GetViewerByDocumentId() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, GetBulletinList(), GetBulletin(), foreach(), GetBulletinEntries(), BulletinHandler, BulletinDescription (+18 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, GetRunningProductionsByFacilityAndCharacter(), GetCorporationPaidProductionsByFacililtyAndCharacter(), GetResultingAmount(), GetReservedItems(), GetCorporationPaidProductionsByCharacter(), ToString(), TryWithdrawCredit() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, SeasonWizardViewModel(), TryParseHHmm(), RemoveTierRow(), Back(), AddTierRow(), ApplyTimeText(), AddObjectiveRow() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, TryCopyQuantityFromPrimaryLink(), TryCopyQuantityFromSecondaryLink(), while(), ScaleNpcAmount(), PerpetuumException(), ProcessMyQuantity(), ScaleMineralAmount() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): SAP.cs, GetWinnerCorporation(), GetPlayerInfo(), GetPlayerTopScores(), GetPlayerScore(), GetPlayersWithScore(), GetCorporationScores(), AppendPlayerTopScoresToPacket() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): Entity.cs, ToDictionary(), RemoveChild(), SetMaxHealth(), Save(), switch(), OnDynamicPropertiesUpdated(), OnCommitedTransaction() (+17 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, GetNextSpawnTime(), CommunicateDeath(), GetHashCode(), Equals(), OnDeAggro(), OnAggro() (+17 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, Perpetuum.Services.MissionEngine.AdministratorObjects, PerpetuumException(), MissionInProgressCollector(), MissionBonus(), DecreaseBonus(), CollectRunningGangMissions(), for() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, if(), IndustrialAI(), IsValidAttackPosition(), IsLockValidTarget(), FindNewAttackPosition(), Enter() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, ProcessPlants(), Perpetuum.Zones.Terrains.Materials.Plants, PlantHandler(), PopulateZone(), GetNextArea(), if() (+16 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, OnObjectiveFilterChanged(), ExportAsync(), LoadAsync(), OnIsExportingChanged(), SaveGeneral(), SeasonDetailViewModel(), RemoveTier() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, GetDebugInfo(), AcceptVisitor(), DoExplosion(), OnDead(), ModifyConstructionLevel(), OnConnectionDeleted() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, DealDamageToPosition(), CheckAccuracy(), DoDamageToPosition(), DoAction(), AcceptVisitor(), WeaponModule() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, Update(), SelectPrimaryTarget(), SetPrimaryDwellTime(), TryMakeFreeLockSlotFor(), return(), IsValidAttackPosition(), IsLockValidTarget() (+15 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, UpdateRelatedProperties(), AddChild(), CanEquipModule(), ChangeModuleOrThrow(), CanChangeModule(), UpdateAllProperties(), RobotComponent() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, GetTargetsByProgressUpdate(), GetKioskMissionInfo(), GetDefinitionAndQuantityInfo(), Factory(), GetArtifactTargets(), SignalParticipationByLocking(), Perpetuum.Services.MissionEngine (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, KickOrBan(), GetPublicChannels(), IChannelManager, JoinChannel(), SetMemberRole(), PinnedAnnouncement() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, DrawEllipseOnPoint(), CleanUpOneSpot(), CheckConditionsAroundPosition(), ArgumentOutOfRangeException(), AccuracyInfo, IsKeepDistance() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, VoteHandler, VoteEntry, values(), UpdateTopic(), Vote(), ToDictionary() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, Update(), SpawnFlocks(), SetSpawnDelay(), SpawnState(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, OnExit() (+15 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, Equals(), DecreaseValue(), GetOffset(), GetHashCode(), GetMaxAmount(), GetNearestMineralPosition() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, OnAreaUpdated(), if(), IntersectsWith(), Notify(), UnsubscribeLayerUpdatedEvents(), TerrainUpdateMonitor() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, AddToRunningProductions(), CancelProduction(), catch(), AddFacilityToCache(), ForceEndProduction(), EndProduction(), EndProductions() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, GenerateHeat(), AcceptVisitor(), ForceUpdate(), LockChangedHandler(), InitAmmo(), InitState(), Initialize() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, RemoveStorage(), ResearchQuery(), ResearchLab, ReturnReservedItems(), GetAdditiveComponent(), CreateWithRandomEID(), CancelProduction() (+14 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, AddInsurance(), foreach(), CleanUpOnCorporationLeave(), CleanUpInsurances(), CountInsurances(), SendEmptyCorporationInsuranceList(), RemoveAll() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): Player.cs, Reload(), if(), foreach(), OnCombatEvent(), UpdateVisibility(), UpdateCombat(), using() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, GetDebugInfo(), GetTargetUnits(), CreateWarmUpEnergyState(), foreach(), PostCoreSubtract(), PBSEffectNode(), OnWarmUpCycle() (+14 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, CorporateHangar, Create(), CollectHangarRentAsync(), Contains(), CheckAccessAndThrowIfFailed(), AddLogEntry(), AddItem() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, in(), HandleGetWorldAveragePriceByTrades(), HandleInsertAveragePrice(), if(), HandleGetAveragePriceByMarket(), GetPriceCollectorByMarket() (+14 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, foreach(), CollectSetMemberDefsAsync(), CollectPackageItemDefsAsync(), ExportAsync(), AddSeasonMergeAsync(), AddObjectivesAsync() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Perpetuum.Services.MissionEngine.MissionTargets, CalculateReward(), GetRewardMultiplierByLevel(), Init(), Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_loot_definition() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, DropLootToZone(), AddToDictionary(), ConstructionLevelChange(), IsConstructionUp(), Factory(), Init(), GetUpdateDictionary() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, AddStubChange(), ApplyPendingTranslationKeys(), AutoMarketRepository(), EquipmentSetRepository(), foreach(), EconomySinkRepository(), InitializeLookupsAsync() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, AddNewMissionInProgress(), AddMissionInProgress(), foreach(), CacheRunningMissions(), CheckBonusExpire(), catch(), LoadMissionBonuses() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.19
Nodes (21): NewRobotDialog.xaml.cs, NewRobotDialog.xaml.cs, PickAttributeMain_Click(), PickAttributeHead_Click(), PickAttributeLeg_Click(), PickAttributeInventory_Click(), PickCategoryInventory_Click(), PickCalibrationCategory_Click() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, WarmUpRawCoreState(), VisitWarmUpState(), Update(), VisitEnergyState(), VisitActiveState(), Perpetuum.Zones.PBS, IEnergyState (+13 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, GetCoreTransferred(), GetBlockingRadiusOrDefault(), GetCoreConsumption(), GetConstructionRadius(), Perpetuum.Units, IsPlaceableOutsideOfDockingbaseRange(), KillAll() (+13 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, ChechBranchingMissionTargets(), foreach(), CollectConfigMissionByLocation(), for(), CollectRandomMissionsByLocation(), MissionDataCache(), InitMissionConstants() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, CalculateCurrentEp(), AddExtensionPoints(), AddExtensionPointsSpent(), AddExtensionPointsBoostAndLog(), GetEpForActivityHistory(), FreeLockedEp() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): Item.cs, GetPropertyModifier(), CreateWithRandomEid(), GetOrThrow(), GetChangedProperties(), PropertyModifierCollectionFactory(), Item, Perpetuum.Items (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, action(), areaAction(), BuildLayerUpdatePacket(), GetRandomIslandPosition(), GetMaterialTypeAtPosition(), GetPlantPositionsInArea(), GetMineralLayerOrThrow() (+13 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, TakeCollateral(), SendCommandWithTransportAssignmentsAndContainer(), SendDeliveryMessage(), return(), UpdateToDb(), ToDictionary(), ToPrivateDictionary() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): Channel.cs, SetMember(), SetAdmin(), SetId(), SendMessageToAll(), switch(), SetTopic(), ToDictionary() (+12 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, PlaceRandomPoint(), Perpetuum.Services.MissionEngine, MissionHelper, MissionAdvanceDockInTarget(), InsertMissionTargetTypeToSql(), FindMissionOwnerByGuid(), ArgumentOutOfRangeException() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, UpdateHostile(), Update(), WriteLog(), ToGuardCombatDroneAI(), ToAttackCombatDroneAI(), SelectPrimaryTarget(), ToEscortCombatDroneAI() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, UnsubscribeLockEvents(), SetPrimaryLock(), ResetLocks(), SubscribeLockEvents(), Perpetuum.Robots, InitLockHander() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, TryCollectCoreConsumption(), TakeOver(), SetOnlineStatus(), ToDictionary(), Perpetuum.Zones.PBS.Turrets, OnEnterZone(), OnRemovedFromZone() (+12 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, OnGathererMaterial(), OnAction(), if(), Perpetuum.Modules, ConsumeAmmo(), AddProperty() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, GetNewPlantRule(), foreach(), GetBlockInfo(), Equals(), ProcessAll(), GrowPlantOnTile(), Perpetuum.Zones.Terrains (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, InsertGammaPlasmaOrders(), GetMarketOrdersInfo(), GetMaxReactorPlasmaPrice(), Init(), if(), RemoveAll() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, for(), DoTerraformProtectionForEgg(), CheckZoneForDeployment(), CollectConditions(), DropLootToZoneFromBaseItems(), WritePBSLog(), WaitForLootGenerator() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, CheckFieldTerminalRange(), CheckCombatState(), CheckContainer(), CheckContainerType(), GetContainer(), CheckPvpState() (+11 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, GetOnlineMembers(), Gang(), GetMembers(), GetGangData(), RemoveMember(), if() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, DeletePortMapAsync(), catch(), CreatePortMapAsync(), Open.Nat.Upnp, Mapping(), RegisterMapping() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, if(), GetRemoteChannelByUnit(), HasFreeBandwidthFor(), GetRemoteChannelByEid(), Update(), ProcessNewChannels() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, HasSteamApp(), GetSteamId(), GetSteamIdAsString(), DateTime(), SteamManager(), UnixTimeStampToDateTime() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, AcceptVisitor(), GetOutgoingLiveSegments(), CreateWarmUpEnergyState(), GetDebugInfo(), GetConnectedHighwayTargets(), OnOnlineStatusChanged(), OnConnectionDeleted() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, SendToOnlineCharacters(), SendToCharacter(), SendToCharacters(), SendToClient(), SendToAccount(), ProcessMessageQueue() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.11
Nodes (19): Mission.cs, CheckConsistency(), AcceptVisitor(), ToDictionary(), MatchStandingToLevel(), Perpetuum.Services.MissionEngine.Missions, RandomMission(), GetTypeRelatedExtensionBonus() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, SendErrorMessageToOwner(), PackMany(), Repair(), Perpetuum.Items, Unpack(), using() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, PinCodePacketBuilder(), PutLoots(), SendPacketToLooters(), SendLootListToLooters(), if() (+11 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithOverrideRelations(), StabilityAffectingEvent, StabilityAffectBuilder(), WithOutpost(), AddParticipants(), AddParticipant() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, Perpetuum, extraInfoBuilder(), Factory(), FromRequest(), WithOk(), ToOnlineCharacters(), WithException() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, Create(), ApplyDespawnEffect(), Cancel(), CancellableDespawnHelper(), Update(), UnitDespawnHelper() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, IInterzoneGroup, GetId(), GetRandom(), if(), UpdatePresence(), ToString() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, ToFixedFloat(), SplitIntoChunks(), ToByte(), ToBool(), unchecked(), while(), Perpetuum (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, ToString(), Timeout(), SendUpdateToClient(), ToDictionary(), GetBonusTimeSeconds(), DecreaseBonus() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, using(), StrongholdPlayerStateManager(), transaction(), UpdatePlayerState(), ApplyDespawn(), SendRemovalMessage() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.11
Nodes (18): Npc.cs, HandleNpcDeadAsync(), HandleNpcDead(), GetTagger(), GetDebugInfo(), using(), Tag(), UpdateUnitVisibility() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, GetNearestNode(), CreateNode(), AcceptVisitor(), for(), LoadMineralNodes(), GetNodesWithinRange(), HasMineral() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), GetStateMessage(), if(), IsUpdatable(), HandleMessage(), foreach() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, WriteLog(), ToGatheringIndustrialDroneAI(), ToHomeAI(), Update(), ToEscortIndustrialDroneAI(), return() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, AddEnablerExtensionsAsync(), AddComponentsAsync(), AddAggregateValuesAsync(), AddBeamAssignmentAsync(), AddDefinitionConfigAsync(), AddTechTreeNodePricesAsync() (+10 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, UnHealPlant(), SetPlant(), SetGroundType(), PlantInfo, Perpetuum.Zones.Terrains.Materials.Plants, IsWallInLastFewStates() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, DropLootFromSecondaryDefinition(), AddToDictionary(), CanHandleMissionEvent(), AttachToNpc(), SendReportToMissionEngine(), SpawnNpcOnSuccess(), OnTargetComplete() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, ToString(), WriteAllBytes(), WriteAllLines(), MoveFile(), Perpetuum.IO, ReadAllBytes() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, Perpetuum.AdminTool.ViewModels, SaveAsync(), SeedTranslations(), OnCloneLegChanged(), OnCloneChassisChanged(), OnCloneHeadChanged(), OnCloneInventoryChanged() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository, IsEmpty(), GetByDefinition(), GetAll(), Get() (+10 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, LoadFacilityEidsFromActiveZones(), LoadAllLiveFacilityEids(), InsertComponentToSql(), InsertProductionComponentsForRobotComponent(), GetComponentAmountFromSql(), ProductionLogList(), LoadStorageEid() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, HandlePaint(), HandleEPBoost(), HandleCalibrationTemplateItem(), HandleLottery(), if(), HandleServerWideEpBooster() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, TerraformingOperationVisitor, Perpetuum.Zones.Terrains.Terraforming.Operations, ITerraformingOperation, ProduceDirection(), TerraformingOperation(), VisitSingleTileTerraformingOperation(), VisitLevelTerraformingOperation() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, AcceptVisitor(), GetCoreDemand(), DelayedStartState(), CoreUseHandler(), Enter(), OnWarmUpCycle(), OnActiveCycle() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.12
Nodes (17): Container.cs, using(), Save(), RemoveItemOrThrow(), RelocateItems(), RelocateItem(), RemoveItem(), CreateAndAddItem() (+9 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, MatchesFilter(), ExportEntityAsync(), foreach(), EntitiesViewModel(), OpenNewItemDialogAsync(), OnSelectedCategoryNodeChanged(), OnIsLoadingChanged() (+9 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, GetFirstLevelChildrenByOwner(), GetChildrenCount(), GetFirstLevelChildren_(), GetFirstLevelChildrenByCategoryflags(), LoadByOwner(), Insert() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, CalculateEstimation(), CalculateAllRewards(), CollectStandingChanges(), foreach(), if(), Init() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, if(), LootItem(), IsEmpty(), GetByDefinition(), Update() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, FindSupportPosition(), Exit(), Enter(), FindNewSupportPositionAsync(), ToAggressorAI(), SelectSupportTarget(), ScoreCandidate() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, ConsumeAmmo(), GetSpawnPosition(), CreateAndConfigureRcu(), CloseAllChannels(), RemoteControllerModule(), Perpetuum.Modules (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, Perpetuum, NotifyPropertyChangedInvocatorAttribute(), PathReferenceAttribute(), MeansImplicitUseAttribute(), StringFormatMethodAttribute(), UsedImplicitlyAttribute() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, if(), GetNeighbors(), HasPath(), foreach(), while(), OnPathFinderDebug() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, GetMaterialExtensionBonus(), GetAdditiveComponent(), GetDockingBase(), GetFacilityInfo(), catch(), QueryPrices() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.12
Nodes (17): Market.cs, using(), PayOutToSeller(), return(), SeasonActivityEvent(), RecordWeeklyRawMatPurchase(), GetDockingBase(), FiniteVendorBuyOrderTakesTheItem() (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, AcceptVisitor(), IsHostilePlayer(), IsHostileFor(), if(), IsFriendly(), IsHostile() (+8 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.12
Nodes (16): Flock.cs, ToString(), Update(), ToDictionary(), SpawnOriginSelector(), SpawnAllMembers(), RemoveAllMembersFromZone(), switch() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, OnBeforeRemovedFromZone(), IsHostile(), IndustrialDrone(), IsHostileFor(), SetTurretType(), OnUpdate() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, LoadNpcLootInfosFromDb(), LoadFlockLootInfosFromDb(), IntrusionLootInfo(), LoadIntrusionLootInfos(), if(), GetFlockLootInfos() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, Update(), SendRunningMissionListAsync(), ServerAddsParticipant(), Start(), RunningMissionList(), NpcPresenceExpired() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, using(), OnGathererMaterial(), Perpetuum.Modules, LargeDrillerModule(), while(), GenerateHeat() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, GetRegisteredDictionary(), Delete(), CreateNewToSql(), SetBody(), Rent(), ReadBody(), SetRegistration() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, WhenAll(), WhenAny(), ToPrintableXml(), ReadAsMany(), return(), string(), LogWarn() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, return(), NextString(), NextTimeSpan(), Perpetuum, if(), for() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, VolumeWrapperContainer, SetItemName(), ToDictionary(), SetRandomName(), ClearAssignmentId(), AcceptVisitor(), CheckSubmitConditionsAndThrowIfFailed() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, foreach(), if(), GenerateNewFlagsMap(), for(), RegisterCreator(), DrawPixels(), CreateTeleportDecorMaps() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, CountSelectableSpots(), CountSelectableByType(), GetTerminalSpotsFromZone(), GetMissionSpotsFromUnitsOnZone(), GetStaticObjectsFromZone(), FromRecord(), GetAmountByType() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, Enter(), CleanUpState(), CollectCoreConsumption(), EmitState(), OnEnterZone(), if() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, foreach(), CleanValidSessions(), DoUpdate(), Equals(), Update(), RemoveExpiredOrphansFromZone() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, GetActiveReinforcments(), FindSpawnPosition(), ExpireWave(), foreach(), GetNextWave(), OreNpcSpawner() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, AppendAllLines(), CreateDirectory(), AppendAllText(), ReadAllBytes(), WriteAllBytes(), ReadAllText() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, IsAffectsAverage(), GetValidModifyInfo(), GetMarket(), if(), ToString(), ReturnMarketItem() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, Extract(), CreateBeam(), ConsumeAmmo(), DrillMineralEventInfo(), switch(), OnAction(), Perpetuum.Modules (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_fetch_item(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionTarget_RND_drill_mineral(), Visit_MissionStructureTarget(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_loot_definition() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, Stop(), ZoneRelicManager(), Update(), RollNextSpawnTime(), MakeRelic(), RefreshBeam() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, ResetDynamicDespawnTimer(), Perpetuum.Zones.NpcSystem.Presences, OnFlockRemoved(), OnUpdate(), OnPresenceExpired(), ClearFlocks() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, ValidateTile(), ValidatePlants(), NatureCube(), RenewMaterial(), SetPlantInfo(), SetBlockInfo(), if() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, SetQuantity(), SetRepackaged(), SetDamaged(), LootItemBuilder(), AsRepackaged() (+8 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, IsUpdatable(), GetStateMessage(), GetNpcName(), HandleMessage(), Strip(), switch(), UpdateState() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, ReloadAsync(), UpdateSinkWarning(), RecalculateNowAsync(), foreach(), CanRecalculate(), catch() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, SetSource(), Factory(), Perpetuum.Zones.Effects, SetOwnerToSource(), WithTargetSelector(), WithRadiusModifier(), WithToken() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, RandomFlockSpawner(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences, OnFlockAllMembersDead(), OnFlockAdded(), if() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, Start(), Stop(), Update(), RollNextSpawnTime(), IsSpawnTooClose(), Perpetuum.Services.Relics, IsValidPos() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadEquipmentSetsAsync(), LoadAllSeasonsAsync(), LoadAvgPointsPerDayAsync(), LoadActivityRatesAsync(), LoadTiersAsync(), LoadTodaysDailyObjectivesAsync(), Perpetuum.AdminTool.Seasons (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteInteger(), WriteEscapedString(), WriteDecimal(), WriteFloatBytes(), writeAction(), Perpetuum.GenXY, Dispose() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildInsert(), BuildDeleteObjective(), BuildDeleteTier(), BuildDeactivate(), BuildUpdateLeaderboardReward(), BuildInsertTier(), BuildUpdate() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, GetRelicInfo(), GetLifeSpan(), BuildAndAddToZone(), GetPosition(), OnUpdate(), isLifeSpanExpired(), IsAlive() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, GetLayerTypes(), Any(), for(), return(), LayerTypeFlags(), if() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, BlobEmissionProperty(), AddProperty(), AcceptVisitor(), BlobEmissionModulatorModule(), OnAction(), ConsumeAmmo() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, RemoveEffectByToken(), RemoveEffectsByCategory(), RemoveEffectsByType(), GetEffectByToken(), CanApplyEffect(), EffectPropertyUpdateHelper, ContainsOrPending() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, foreach(), if(), EntityRepository(), BuildTreeFromList(), Perpetuum.AdminTool.Entities, LoadFieldsAsync() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, while(), Perpetuum.Services.MissionEngine, FlushInsertList(), EnqueSuccesLogInfo(), catch(), InsertChunk() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.13
Nodes (15): Gate.cs, Save(), Rename(), UseItem(), ToDictionary(), OnEnterZone(), OnRemovedFromZone(), PerpetuumException() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, OnStructuredEditClick(), OnReloadClick(), OnSaveClick(), OnNewClick(), InitializeComponent(), catch() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, CheckDeploymentAndThrow(), ApplyEffect(), AddProperty(), ApplyFieldEffect(), Perpetuum.Zones.FieldEffectGenerators, OnUpdate() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), ThrowIfZero(), ThrowIfNullOrEmpty(), ThrowIfNotNull(), ThrowIfTrue(), exceptionFactory() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, return(), RemoveComment(), Perpetuum, RemoveSpecialCharacters(), Clamp(), AllowExtras() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, OnEnterZone(), if(), GetTeleportDescriptions(), MobileTeleport(), CheckDeploymentAndThrow(), AcceptVisitor() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, Init(), GetByEid(), GetAll(), GetEnablerAndRequiredExtensions(), Perpetuum.EntityFramework, TryGet() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, sizeof(), Reset(), PutInt(), Send(), Packet(), CreatePacketHeader() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, GetNextWeather(), for(), GetCurrentWeather(), OnSubscribe(), if(), SendWeatherUpdate() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, UnlockedSpark(), ResetSparks(), SendSparksList(), switch(), GetActiveSparkId(), ActivateSpark(), ConvertCharacterWizardSparkIdToSpark() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, ReloadAsync(), OnIsLoadingChanged(), OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels, RobotTemplatesViewModel(), Save(), ValidateGenxy() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, SparkTeleportHelper(), GetMaxSparkTeleportCount(), Perpetuum.Services.Sparks.Teleports, GetSparkTeleportDescriptionInfos(), GetCostFromSparkTeleports(), Get() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, AddUserUnit(), AddDefaultUnit(), AddUnit(), RemoveUnit(), RemoveDefaultUnit(), IZoneUnitService (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, while(), Update(), Stop(), Start(), if(), GetFacilityAndCheckDocking() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, SapAttackerSpawner(), if(), GetNextWave(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, CheckState(), CheckReinforcements() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, using(), TryDoOperationAndCheckAffectedBySlope(), ZoneTerraformTest, while(), lock(), HandleRequest(), HandleRequest_real() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, OnRowPropertyChanged(), MatchesFilter(), FlocksViewModel(), OnFilterTextChanged(), TryAddNew(), ResolvePresenceName(), SaveAll() (+7 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, TrySerialize(), SerializeSlots(), RobotTemplateEditorViewModel(), ToInt(), ReadModules(), OnLegDefinitionChanged(), ModuleData (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, CreateRelicInfoFromRecord(), GetPosition(), GetID(), GetLevel(), GetEP(), GetFaction() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, switch(), GetDockingBase(), GetBySchool(), AddNewCharacter(), DefaultCorporation(), AddMember() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, LoadRedeemableItemById(), GetMyRedeemableItems(), GetNonRedeemedCampaignIds(), ListGoodiePacks(), GetGoodiePacks(), RedeemPackBySelection(), RedeemableItem() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, GenerateNoise(), CreateMineralNode(), FindStartPosition(), Generate(), NormalizeNoise(), IsValid(), IsKeepOutMaterial() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, GetFieldTerminalInfo(), FieldTerminal(), GenerateName(), AcceptVisitor(), catch(), SendInfoToCharacter() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.14
Nodes (14): Egg.cs, Validate(), StartProgressBar(), RemoveSummoner(), SendBeamToPlayer(), UseItem(), Perpetuum.Zones.Eggs, ClearSummoners() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, RemoveMember(), RenameSet(), ReloadAsync(), RemoveThreshold(), AddMember(), OnSelectedSetChanged(), CreateSet() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, CreatePortalState(), CreateDelayState(), Init(), for(), if(), GetSummonerPlayer() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, RelicSpawnInfoRepository(), RelicSpawnInfoReader(), GetPosition(), GetAll(), CreateRelicSpawnInfoFromRecord(), RelicSpawnInfo() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, StandingInfo(), GetStandingLogs(), InsertOrUpdate(), Perpetuum.Services.Standing, InsertStandingLog(), GetStandingForCharacter() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, AddMany(), TryGetStanding(), StandingInfo(), Remove(), ToDictionary(), ReloadStandingForCharacter(), Perpetuum.Services.Standing (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, Perpetuum.AdminTool.ViewModels, MatchesFilter(), OnFilterTextChanged(), OnSelectedRowChanged(), OnRowPropertyChanged(), SaveAll(), ResolveEntityName() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, LoadUnitOrThrow(), LoadUnit(), Perpetuum.Units.DockingBases, GetStationService(), GetMarket(), GetProductionFacilities(), GetPublicCorporationHangarStorage() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, GetCleanDamages(), CalculateCleanDamages(), AddProperty(), Perpetuum.Modules.Weapons, if(), Initialize() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, Perpetuum.Zones.Decors, IDecorHandler, DrawDecorEnvironment(), InsertDecorSql(), DeleteDecorSql(), SetDecor() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, Enter(), ActiveEnergyState(), EnergyStateFactory(), ApplyCurrentEffect(), ActiveWork(), WarmUpEnergyState(), SaveToDb() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, IsMember(), GetCharacterMembers(), GetOrThrow(), IsCorporationMember(), if(), PrivateAlliance (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, OnZoneEffectRemoved(), if(), InitCollection(), OnEnterZone(), OnZoneEffectAdded(), ZoneEffectHandler() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, Perpetuum.Zones.Scanning.Results, InsertOrThrow(), MineralScanResultRepository(), MoveToFolderById(), if(), Factory() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetListable(), SetSourceRange(), SetId(), SetLandingSpot(), SetTargetRange(), SetActive(), Factory() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, GetAll(), Delete(), AcceptVisitor(), foreach(), for(), Update() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, ResolveName(), SuggestNextDefinition(), SaveAll(), TryAddNew(), RemoveSelected(), OnSelectedRowChanged(), ReloadAsync() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, foreach(), InitializeComponent(), OnSaveClick(), OnLanguagesChanged(), OnRemoveSelectedClick(), OnReloadClick(), OnDataContextChanged() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, OnWaveSpawn(), OnPresenceExpired(), if(), LoadFlocks(), IGrowingPresence (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, Finish(), GangManager(), ChangeLeader(), DisbandGang(), CreateGang(), SetRole() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, ToHomeAI(), Update(), Point(), SelectScreenFriendly(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, FindScreenPath() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, USING(), SeasonRepository, if(), for(), INSERT(), public(), ObjectiveCompletionRow() (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, GetAllByCharacter(), ChannelMemberRepository, Delete(), Get(), ChannelMember(), IsMember() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonCreate(), SeasonDeactivate(), SeasonAddTier(), SeasonForceEnd(), SeasonInfo(), var(), SeasonAddObjective() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, return(), ToString(), RegisterDebugHandler(), PathFinderNode(), OnProcessNode(), PathFinderDebugHandler() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, switch(), TerraformMultiModule(), CreateBeam(), ConsumeAmmo(), BlurTerraformingOperation(), PerpetuumException() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, EscalatingFlocksReader, Init(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IEscalatingPresenceFlockSelector, if(), IEscalatingFlocksReader (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, TryGet(), ToDictionary(), GetOrThrow(), if(), Perpetuum.EntityFramework, GetByName() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.14
Nodes (14): Area.cs, ToString(), Point(), Position(), ForEachXY(), ContainsInInnerCircle(), AddBorder(), Perpetuum (+6 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, while(), return(), Perpetuum.AdminTool.Economy, var(), LoadVelocityAsync(), LoadMarketDataAsync() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, IsAnyRole(), GetAllRoles(), GetAllianceInfo(), if(), GetAllianceEidByFractionString(), AllianceRoleHistory() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, while(), UpdateProgess(), GenerateSpecimenProcessingItemList(), AppendPlayerTopScoresToPacket(), AppendTopScoresToPacket(), UpdateOrDeleteItem(), Perpetuum.Zones.Intrusion (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, GetFirstLevelChildrenByOwner(), GetChildrenCount(), GetChildByDefinition(), GetFirstLevelChildrenByCategoryflags(), CreateEntityFromRecord(), Perpetuum.EntityFramework, LoadByOwner() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, Perpetuum, return(), while(), IsUniqueCategoryFlags(), GetCategoryFlagsTree(), foreach() (+5 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, ReceiveCallback(), Perpetuum.Network, OnDisconnected(), IsConnected(), OnProcessOutputPacketData(), OnProcessOutputRawData(), StartSending() (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.15
Nodes (13): Position.cs, if(), for(), DirectionTo(), GetRandomPositionInRange2D(), GetUlongHashCode(), Equals(), Point() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Observable, Create(), foreach(), if(), Subscribe(), OnSubscribe() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, RemovePseudoThreat(), UpdatePseudoThreats(), SmartCreature(), return(), LookingForHostiles(), CallingForHelp(), AddThreat() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, InRange(), CheckPvpState(), if(), GetFieldTerminal(), HandleRequest(), CheckCombatState() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, HandleMessage(), foreach(), GetNextWave(), GetHomePos(), FindSpawnPosition(), NpcSpawnEventHandler(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.29
Nodes (13): NewItemDialog.xaml.cs, NewItemDialog.xaml.cs, PickCalibrationAttribute_Click(), PickAttributeMain_Click(), PickPrototypeAttribute_Click(), PickCalibrationCategory_Click(), PickCategoryMain_Click(), NewItemDialog() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, MiningProbeAccuracy(), GeoScannerModule(), Perpetuum.Zones.Scanning.Modules, if(), OnAction(), ConsumeAmmo() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, Receive(), if(), Open.Nat.Discovery, foreach(), RaiseDeviceFound(), while() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, SwitchZoneDegrade(), HandleLocalRequest(), SendMessageToAll(), LockOrUnlockZoneLayers(), if(), ZoneSetTilesControl(), catch() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, SampleDecorEnvironment(), foreach(), Perpetuum.Zones.Decors, Initialize(), InsertDecorSql(), DeleteDecor(), DecorObjectsToDictionary() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.15
Nodes (13): Area.cs, if(), Equals(), for(), Distance(), FromRadius(), Contains(), Area() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, DecompressNodeValues(), CompressNodeValues(), Perpetuum.Zones.Terrains.Materials.Minerals, Insert(), foreach(), GetAll() (+5 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, CanRefresh(), AddBasketItem(), RefreshAsync(), QueueSaveBasketItem(), RemoveBasketItem(), Perpetuum.AdminTool.ViewModels (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, ResolveSpawnName(), ReloadAsync(), PresencesViewModel(), Perpetuum.AdminTool.ViewModels, RemoveSelected(), OnSelectedRowChanged(), MatchesFilter() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, IsWalkable(), GetZ(), GetPosition(), if(), FixZ(), GetPassablePositionFromDb() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, ScaleComponents(), GetPrototypeDefinition(), ProcessComponentRequirement(), Perpetuum.Services.ProductionEngine, GetRequiredComponentsInfo(), SearchForAvailableComponents(), UpdateUsedComponents() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, UpdateCorporation(), IsValidPosition(), IsTerrainConditionsMatchInRange(), ILayerFileIO, ToWorldPosition(), Perpetuum.Zones, FindWalkableArea() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, switch(), ProcessOverheat(), RemoveAllOverheatEffects(), Perpetuum.Robots, lock(), if() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, Init(), GetRelicInfo(), GetPosition(), ToDebugDictionary(), RemoveFromZone(), PopRelic() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, SendStateToAll(), HostShutDownManager(), if(), Perpetuum.Host, CreateShutdownTask(), StartShutdown() (+5 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.15
Nodes (13): SessionManager.cs, OnSessionDisconnected(), IsOnline(), foreach(), OnConnectionAccepted(), Get(), Remove(), using() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, if(), ForceUpdateGrids(), foreach(), GetVisibleArea(), EnqueueNewUpdates(), Update() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), OnSelectedPackageChanged(), PackagesViewModel(), NewPackage(), LoadAsync(), AddItem() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, CreateBeams(), builderAction(), CreateAlignedDebugBeam(), CreateBeam(), Perpetuum.Zones, for() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, OpenMail(), ListFolder(), if(), NewMassMailCount(), foreach(), catch() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, Perpetuum.Groups.Corporations, GetByAlliance(), GetAllianceEidByCorporationEid(), GetCorporationName(), GetAllianceName(), LoadAllianceRaces(), IsAllianceDefault() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, SaveAsync(), SeedTranslations(), Perpetuum.AdminTool.ViewModels, nameof(), InitializeAsync(), foreach(), LoadCloneAsync() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, AddMissionInProgress(), IsMissionCurrentlyRunning(), AnyMissionFromTheListRunning(), AnyMissionOfCategotryAndLevelRunning(), GetMissionsInProgress(), AnyMissionOfCategotryRunning() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, SetTargetFromConfig(), OnInsertToDb(), LookUpTargetFromConfig(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, IsBetterThanOther(), if() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, LoadTradeListAsync(), LoadNicFlowAsync(), LoadGatherBreakdownAsync(), LoadPricingTraceAsync(), LoadOrdersAsync(), switch(), RefreshNowAsync() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, TrainingExitStrategy(), if(), HardcodedLookUp(), Perpetuum.Zones.Teleporting.Strategies, switch(), GetCharacterWizardInfo() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, NatDeviceNotFoundException(), DiscoverDeviceAsync(), if(), foreach(), DiscoverAsync(), DiscoverDevicesAsync() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, Start(), while(), Stop(), Update(), ProcessLayerActions(), catch() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, SetupEffect(), Perpetuum.Modules.RemoteControl, ItemPropertyModifier(), OnApplyingEffect(), OnStateChanged(), OnAction() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.15
Nodes (13): PerpetuumBootstrapper.cs, SteamManager(), Perpetuum.Bootstrapper, Init(), PerpetuumBootstrapper, Start(), TryInitUpnp(), WriteCommandsToFile() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, switch(), Update(), Start(), if(), DisplayMissionSpotsProcess(), foreach() (+5 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, foreach(), CollectMyMissions(), Init(), if(), GetConfigMissionsByCategoryAndLevel(), FromRecord() (+4 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, using(), OnSummonSuccess(), OnDead(), OnRemovedFromZone(), OnEnterZone(), Initialize(), GetConstructionRadius() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, Refine(), GetMaterialMultiplier(), Perpetuum.Services.ProductionEngine.Facilities, RealMaxSlotsPerCharacter(), GetMaterialExtensionBonus(), GetAdditiveComponent() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, AcceptVisitor(), Update(), RemoveEffect(), Perpetuum.Modules.EffectModules, CanApplyEffect(), if() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, while(), PresencesView(), if(), OnShowFlocksClick(), OnAddClick(), OnReloadClick() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, foreach(), Delete(), ToDictionary(), ProductionInProgressRepository(), PauseProduction(), GetAllByFacility(), ProductionInProgress() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, SapAttackers(), ToString(), Perpetuum.Zones.NpcSystem.SapAttackers, GetAllActivePresences(), HasActivePresence(), GetNextPresence() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, foreach(), ToString(), Perpetuum.Zones.Terrains.Materials.Minerals, IMineralConfigurationReader, MineralConfiguration, MineralConfigurationReader (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo(), using(), if(), HandleRequest(), CheckCombatState() (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, LoadTotalNicAsync(), LoadTop10Async(), LoadSnapshotsAsync(), LoadTop10CorpAsync(), LoadIdleNicAsync(), LoadAllBalancesAsync() (+4 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, IEntityDefaultReader, GetByCategoryFlags(), GetDefinitionsByCategoryFlag(), GetByEid(), GetByName(), Get() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, using(), RelocateItems, if(), HandleRequest(), catch() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, GetRelatedTemplateOrDefault(), GetRandomDummyDecoyOthers(), GetRandomIndustrialNpc(), GetRelatedTemplate(), GetRandomByMissionLevelAndRaceID(), FilterByMissionLevel() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, IsRelated(), ToDebugString(), ItemProperty(), ToDictionary(), Perpetuum.Items, foreach(), AppendToPacket() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, Deserialize(), ServerInfoManager(), SaveServerInfoToDb(), Perpetuum.Services.Relay, if(), PostCurrentServerInfoToWebService() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, UnitStates(), Unit, ToString(), OnArmorChanged(), Perpetuum.Units, SetFlag() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, GetMaximumProbeAmount(), Perpetuum.Groups.Corporations, GetLandMineEids(), GetProximityProbeEids(), GetOrThrow(), Create() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.17
Nodes (12): Presence.cs, LoadFlocks(), OnFlockNpcCreated(), Perpetuum.Zones.NpcSystem.Presences, RemoveFlock(), ToDictionary(), ClearFlocks(), AddDebugInfoToDictionary() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, return(), InitRelayManager(), Map(), ReleaseAllUpnp(), InitGame(), TypedParameter(), Stop() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, ModifyFalloff(), GetParentModule(), GetParentRobot(), if(), ModifyCycleTime(), Ammo (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, Perpetuum.Groups.Gangs, GetGang(), GetGangByMember(), JoinMember(), IGangManager, CreateGang() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, ToDictionary(), InsertToDb(), return(), Perpetuum.Zones.PBS.Connections, GetDisplayType(), DeleteFromDb(), DebugDictionary() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, EconomySnapshotService, catch(), Start(), Init(), Perpetuum.Services.Economy, Stop() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, Update(), SpawnNextWave(), FindSpawnPosition(), CheckTimer(), RunTask(), IsLocalRadiusClearForBase(), IsValidSpawnPosition() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, SendDrawFunctionFinished(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, FromRecord(), SendBitmapFinished(), MissionTargetSuccessLogEntry, DrawOneCategory(), ArgumentOutOfRangeException() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, Perpetuum.Services.MissionEngine.MissionStructures, GetUseResult(), CreateSuccessBeam(), OnUpdate(), IsInAlarmSwitchRange(), Use(), CanUseAndCheckError() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, SendBeamIfVisible(), ResetLogoutTimer(), Perpetuum.Zones, IZoneSession, SendBeam(), EnqueueLayerUpdates() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, SendWelcomeMailExitTutorial(), using(), ListMails(), DeleteMail(), DeleteFolder(), Perpetuum.Services.Mail, ListUsedFolders() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.17
Nodes (12): Damage.cs, CalculatePlantDamages(), CalculateDamages(), Build(), Perpetuum.Modules.Weapons, DamageInfo(), foreach(), IDamageBuilder (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, SendHandshakeAsync(), EnqueueCompletionSource(), ClientConnection(), Connect(), Send(), Perpetuum.Network (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, ToString(), IsExcluded(), ICustomRiftConfigReader, GetPosition(), IN(), Perpetuum.Services.RiftSystem, TrySpawnRift() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, for(), GetAllMappingsAsync(), UnregisterMapping(), Touch(), ReleaseAll(), GetSpecificMappingAsync(), if() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, while(), ToString(), CompareTo(), Distance(), CalculateCost(), IsRoamingPosition(), FindSpawnPosition() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, ToDictionary(), GetCorporationHangarRentInfo(), CorporationHangarRentInfo, if(), Perpetuum.Containers, GetParentDockingBase() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, Perpetuum.Services.ExtensionService, Extension(), GetExtensionByID(), GetExtensionByName(), GetExtensionIDByName(), GetPrerequiredExtensionsOf(), GetExtensionName() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, GetCells(), Grid(), foreach(), GetCellCoordIndex(), GetCell(), Perpetuum.Collections.Spatial (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, Perpetuum.RequestHandlers, Visit(), AddItemInfo(), AddEntityInfo(), InfoBuilder(), HandleRequest() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, if(), HandleRequest(), using(), UnstackAmount, Perpetuum.RequestHandlers (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, Perpetuum.Units, IsDetected(), GetVisibleUnits(), IsInRangeOf3D(), IsVisible(), UpdateVisibilityOf(), GetUnitsWithinRange2D() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, GetWallHealerRadius(), GetWallHealerCycleTime(), CreateDeployableItem(), WallHealer, IsMedicineLeft(), HealWallsInRadius(), Kill() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, Clear(), while(), Push(), Perpetuum.StateMachines, OnStateChanged(), Pop() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, SetIdExpr(), BuildDeleteMember(), BuildDeleteSet(), Perpetuum.AdminTool.EquipmentSets, BuildRenameSet(), BuildInsertSet() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, return(), if(), ReloadItems(), Perpetuum.Groups.Corporations, OnLoadFromDb(), AddItem() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, FromRecord(), CheckStanding(), Perpetuum.Services.MissionEngine.Missions, MissionProgressUpdate, MissionStandingRequirement(), MissionReward() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, foreach(), CreateValidator(), ValidateSelectedPoints(), TwoPointIslandValidator(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, if() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, IsHostileFor(), IsDetected(), AcceptVisitor(), HasCommandBotPrimaryLock(), Perpetuum.Zones.RemoteControl, OnUnitLockStateChanged(), OnAggression() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, CreateWarmUpEnergyState(), CreateActiveEnergyState(), AcceptVisitor(), Perpetuum.Zones.PBS.ProductionNodes, GetLevelIncrease(), OnUpdate(), OnEnterZone() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, foreach(), IndustrialValueManager, if(), GetMostValuableTarget(), Remove() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToCharacters(), SendByCorporationRole(), SendToCharacter(), SendToAll(), SendToAccount(), ICorporationMessageSender (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, Factory(), EnqueuePlayer(), catch(), Update(), ProcessQueueAsync(), GetQueueInfoDictionary(), foreach() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, IBeamBuilder, Beam(), Build(), WithVisibility(), WithType(), WithSlot(), WithState() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, Perpetuum, GetNonDiagonalNeighbours(), IsInRange(), GetNearestPoint(), OffsetInDirection(), while(), ToVector2() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, RecordToDictionary(), GetValue(), IsDBNull(), Perpetuum.Data, RecordsToDictionary(), GetStepper(), default() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, SetDespawnTime(), SendDeviceDead(), GetProbeInfo(), GetMaxRegisteredCount(), if(), ReloadRegistration(), OnUnitsFound() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, Perpetuum.Zones, UpdateUnitRelations(), IsUnitWithCategoryInRange(), GetUnits(), IsOverlappingWithCategory(), IsAnyConstructibleWithinRadius2D(), GetUnitsWithinRange2D() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, if(), CheckFieldTerminalRange(), CheckContainerType(), CheckPvpState(), HandleRequest(), CheckCombatState() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, SendTerrainData(), Stop(), EnqueueLayerUpdates(), CancelLogout(), SendBeamIfVisible(), Perpetuum.Zones (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, FeedbackTypeSelector, Factory(), Perpetuum.Zones.Terrains.Terraforming, VisitLevelTerraformingOperation(), switch(), VisitBlurTerraformingOperation(), using() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, AddToDictionary(), SetNetworkVisibleOnTerritoryMap(), PBSTerritorialVisibilityHelper(), Init(), if(), OnSave() (+4 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, catch(), StartServer(), Perpetuum.ServerService2, ServerStart(), PerpetuumServerService2(), ExecuteAsync() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, switch(), if(), SerializeObject(), ConvertLong(), ConvertEnumerableStringObject(), ConvertIntArray(), ConvertFloat() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, GetPricePerSecond(), InitConnected(), if(), GetStorage(), GetDockingBase(), return(), OnRemoveFromGame() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.18
Nodes (11): SAP.cs, using(), SAPPlayerInfo(), OnTakeOver(), SendSAPPlayerInfoPacketToPlayer(), OnRemove(), foreach(), BroadcastSAPInfoPacket() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, Update(), using(), SubmitMore(), HighwaySegmentInfo, Start(), Perpetuum.Zones.PBS, GetLiveHighwaySegments() (+3 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, CompositeProcess(), AsTimed(), AsyncProcess(), ToCompositeProcess(), TimedProcess(), Perpetuum.Threading.Process (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, Perpetuum.Threading.Process, CompositeProcess(), AnonymousProcess(), foreach(), AddProcess(), Update() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, GetAll(), Delete(), DeleteNeutralStandings(), Perpetuum.Services.Standing, InsertOrUpdate(), GetStandingLogs() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, if(), CreateBeam(), GetLineOfSight(), HandleOffensivePVPCheck(), AddProperty(), ModifyValueByOptimalRange(), SendModuleStateToPlayer() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow(), catch(), PwdBox_PasswordChanged(), OnSaveClick(), OnTestClick(), Perpetuum.AdminTool.Views (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, ToDictionary(), TeleportColumn(), OnRemovedFromZone(), if(), GetTeleportDescriptions(), OnEnterZone() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ReturnToHomePosition(), ToAggressorAI(), if(), UpdateIndustrialTarget() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, Generate(), for(), foreach(), SplittableLootGenerator(), GetInfos(), Perpetuum.Services.Looting (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, Perpetuum.Groups.Corporations, HasAllRoles(), HasRole(), IsAnyRole(), GetRelatedRemoveAccess(), ClearRole(), CleanUpCharacterPBSRoles() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, Insert(), foreach(), CalculateHashCode(), if(), while(), ToDictionary() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, IsNeighbouring(), GetHashCode(), FromXY(), GetNeighbours(), ComputeDistrict(), ToString(), while() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, OnTargetScanned(), ContainerScannerModule, ContainerScanner(), if(), foreach(), Visit() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, Perpetuum.AdminTool.Views, OnSaveClick(), while(), OnRemoveClick(), OnAddClick(), if() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, ZoneRiftConfigReader(), Perpetuum.Services.RiftSystem, GetZoneConfig(), ZoneRiftConfig(), GetMaxRifts(), GetMaxLevel() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, IsSearchAddress(), if(), Discover(), CreateSocketsAndAddGateways(), foreach(), PmpSearcher() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, using(), return(), while(), PerpetuumException(), Perpetuum.Zones.PlantTools, foreach(), GetTargetPlantType() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Delete(), Perpetuum.Services.Channels, HasMembers(), IsMember(), Insert(), IChannelMemberRepository (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, GetHashCode(), CompareTo(), Equals(), TierInfo(), ToDictionary(), if() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, UpnpNatDeviceInfo(), for(), BuildUpnpNatDeviceInfo(), CreateUdpClients(), switch(), Open.Nat.Upnp, ReadXmlResponse() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, UpdateCategory(), AddComponent(), RemoveComponent(), Initialize(), Perpetuum.AdminTool.NewItem, LoadFromClone() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), CharacterTechTreeLogger(), ToDictionary(), Perpetuum.Log, GetLogEventRecords() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, OnHandleMissionEvent(), ToDictionary(), ZoneMissionTarget(), ToString(), ProgressCounter(), HandleMissionEvent(), AttachToUnit() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, return(), PrivateCorporation(), PerpetuumException(), CanTransfer(), GetMemberRole(), LogTransaction(), if() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, GetHarvestedAmountPerCycle(), HarvestPlant(), Factory(), if(), PlantHarvester() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, while(), TryGetMinSlope(), TryGetMaxHomeRange(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, foreach(), FindSpawnPosition(), GetHashCode() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, ApplyBlobPenalty(), UpdateBlobLevel(), Update(), if(), CalculateValue(), Perpetuum.Zones.Blobs (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, Perpetuum.Accounting, Insert(), GetBySteamId(), PerpetuumException(), return(), GetAccessLevel(), Delete() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, ComputeRetreatDestination(), WriteLog(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), ShouldStopFleeing(), FillModuleActivators() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, TryGet(), SelectById(), if(), GetEnumerator(), GetLevel(), GetAll() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, if(), ChannelLogger(), IChannelLogger, ChannelLoggerFactory(), Perpetuum.Services.Channels, TopicChanged() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, using(), foreach(), Perpetuum.Zones.Intrusion, GetMySitesLog(), DoSiegeCorporationSharePayOutAsync(), IntrusionHelper (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, RemoveEffects(), while(), Update(), Remove(), if(), ContainsEffect(), foreach() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, Perpetuum.AdminTool.Packages, BuildInsertPackageWithItems(), foreach(), BuildUpdatePackage(), BuildInsertPackageItem(), RawSqlChange() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, Perpetuum.Zones.PBS.ArmorRepairers, GetChargeAmount(), OnUpdate(), OnEnterZone(), GetDebugInfo(), CreateActiveEnergyState(), ToDictionary() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, GetStrategy(), CombatTargetSelectionStrategy(), TryInvokeStrategy(), TargetWithinOptimal(), TargetPropagatedPrimary(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TargetMostHatedOrClosest() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, OnError(), SetupEffect(), Perpetuum.Modules, if(), ConsumePlasma(), AddProperty() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, Update(), Stop(), Start(), catch(), Perpetuum.Services.Insurance, if() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.18
Nodes (11): Egg.cs, OnSummonSuccess(), Summoner(), WaitForSummonersState(), Update(), foreach(), AddSummoner(), Enter() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, RefreshBeam(), RollNextSpawnTime(), Perpetuum.Services.Relics, if(), OutpostRelicManager(), MakeRelic() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.18
Nodes (11): Presence.cs, CreateAndAddFlock(), if(), CreateAndAddFlocks(), AddFlock(), foreach(), OnFlockRemoved(), Presence() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, BuildInsertEntityWithStats(), AddIfChanged(), RawSqlChange(), Perpetuum.AdminTool.Editing, ComputeDeleteChanges(), if() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, SetStanding(), GetStandingsList(), IStandingHandler, ReloadStandingForCharacter(), Perpetuum.Services.Standing, GetReputationFor() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, SetCommandRobot(), Scoop(), SetBandwidthUsage(), RemoteChannelDeactivated(), Perpetuum.Zones.RemoteControl, RemoveFromZone(), OnUpdate() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, CreateRelicZoneConfigFromRecord(), GetMax(), RelicZoneConfigReader(), GetZoneRelicConfiguration(), RelicZoneConfig(), Perpetuum.Services.Relics (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, UpdateLeader(), Perpetuum.Groups.Gangs, GetGangIDByMember(), Update(), Insert(), Get(), Delete() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.18
Nodes (11): Module.cs, SimulateRobotPropertyModifiers(), GetPropertyModifiers(), ParentIsPlayer(), Perpetuum.Modules, GetPropertyModifier(), UpdateProperty(), Unequip() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, AppendToPacket(), Add(), AddToDictionary(), ToDictionary(), NormalizeExtensionBonus(), ResetToDefaultValue(), Perpetuum.Items (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, ToPosition(), SampleEnvironment(), Position(), Tile, ToDictionary(), ListEnvironmentDescriptions(), CollectBlockingHeight() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, Init(), ContainerLocator, GetIssuerCorporationByCategory(), FromRecord(), DeleteFromDb(), ToDictionary(), switch() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, OnBuild(), CreateFromDictionary(), ModulesFromDictionary(), ItemsFromDictionary(), ItemScoreSum(), RobotTemplateFactory(), Perpetuum.Items.Templates (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, LoadActivePlayerCountAsync(), EconomySinkRepository(), if(), while(), LoadRawmatLast30Async(), LoadNicOutLast30Async() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Log(), Perpetuum.Zones.CombatLogs, Update(), Save(), Factory(), catch() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, if(), BeamService(), Clear(), foreach(), Add(), Remove() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, ArgumentOutOfRangeException(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawWorstSpotsMap(), if(), GetColorBySpotType(), foreach() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, FromDbDataRecord(), Extension(), Equals(), Perpetuum, ToDictionary(), ToString() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, IProcessManager, AddProcess(), if(), foreach(), Stop(), Perpetuum.Threading.Process (+3 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, Perpetuum.AdminTool.Views, OnDiscardClick(), OnPickCategoryClick(), OnSaveClick(), OnDeleteEntityClick(), InitializeComponent(), FindParentEntitiesVm() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, OptionalPropertyCollection, OptionalPropertyChangeEventHandler(), Perpetuum.Units, OnPropertyChanged(), GetUpdatedProperties(), Get() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, ToDebugString(), Remove(), ThreatManager, GetOrAddHostile(), foreach() (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, GetDecalibratedEfficiencies(), CalculateDecalibrationPenalty(), CreateFromRecord(), ProductionLine(), LoadByProductionId(), SetRounds(), IsActive() (+2 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, MissionTargetSuccessInfoGenerator(), GenerateFakeInfoForFetch(), GenerateFakeInfoByChoosenPosition(), if(), GenerateFakeInfoForArtifact(), GenerateFakeInfoWithSearchOriginAndRandom(), PickClosestTerminalForProduction() (+2 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Get(), DeleteByID(), Delete(), Perpetuum.Items.Templates, Update() (+2 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, if(), catch(), HandleRequest(), CheckTradersAndThrowIfFailed(), TradeAccept(), using() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, ClearVolunteer(), AddVolunteer(), Perpetuum.Groups.Corporations, SendVolunteerStatusToMembers(), IVolunteerCEOService, GetVolunteer() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, ZoneSectorList(), ZoneSector, Perpetuum.RequestHandlers, foreach(), if(), LoadAll() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, OnAddThresholdClick(), OnFirstLoaded(), Perpetuum.AdminTool.Views, OnReloadClick(), OnAddMemberClick(), InitializeComponent() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, Perpetuum.Zones, GetCharacterFromEncryptedTicket(), CreateAndEncryptFor(), Encrypt(), if(), TryDecrypt() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, Initialize(), Perpetuum.AdminTool.NewItem, RemoveAggModRow(), foreach(), LoadFromClone(), RemoveModPropertyRow() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnSaveToDb(), OnRollbackTransaction(), OnEnlistTransaction(), Entity(), if(), foreach(), BaseInfoToDictionary() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent(), RobotTemplateSnapshot, Perpetuum.AdminTool.Templates, RobotTemplateRow() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, Perpetuum.Services.Seasons, SeasonActivityRate, SeasonCharacterPoints, SeasonLeaderboardReward, SeasonTier, SeasonPackageItem (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Insert(), Update(), Perpetuum.Services.Sparks.Teleports, GetAllByDockingBase(), Delete(), Get(), GetAll() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, for(), if(), Perpetuum, ExecutionTimeOf(), CreateUpdateProfiler(), Profiler (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, TryAddLanguage(), Perpetuum.AdminTool.Translations, Save(), TryAddKey(), RemoveRow(), Load(), InvalidOperationException() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, HandleRequest(), SetItemName(), using(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, PackItems, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers, Perpetuum.RequestHandlers (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, RemoveBonus(), Perpetuum.Services.MissionEngine.MissionBonusObjects, ToDictionary(), ActiveBonuses(), AddBonus(), foreach() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, ObjectiveFilterOption(), OnPropertyChanged(), ScoringModeOption(), foreach(), BuildMaterialLists(), catch(), ActivityTypeOption() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, GetOrLoadRobotForCharacter(), Perpetuum.Robots, if(), IsSelected(), LoadRobot(), LoadRobotOrThrow() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, ZonesModule, WeatherEventListener(), foreach(), if(), Load(), StrongholdPlayerStateManager() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, Activate(), SparkActivator(), ExtensionPointActivator(), PerpetuumException(), Perpetuum.Services.MarketEngine, if() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, Traverse(), while(), ToString(), ToDictionary(), CreateFromDataRecord(), Perpetuum.Services.TechTree, GetHashCode() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), foreach(), Insert(), Delete(), if() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, GetFormula(), GetDefaultValue(), AggregateFieldExtensions(), IsPublic(), switch(), return() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, VisitAmmo(), UnequipAmmoToContainer(), ClearChildren(), GetAmmo(), ConsumeAmmo(), InitAmmo(), Perpetuum.Modules (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, OnReloadClick(), OnShowAllCategoriesClick(), while(), Perpetuum.AdminTool.Views, OnNewEntityClick(), EntitiesView(), InitializeComponent() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, while(), FileLogger(), foreach(), Flush(), Perpetuum.Log.Loggers, if() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, foreach(), BuildIntrusionPacket(), CalculateTime(), BuildReinforcePacket(), Perpetuum.Zones.Scanning.Scanners, if() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, TransactionScope(), using(), Query(), DbQueryFactory(), action(), CreateTransactionAsync() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, ApplySnapshot(), EntityDefaultRow(), EntityDefaultSnapshot, OnIsQueuedChanged(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Entities (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, using(), Update(), foreach(), MarketCleanUpService(), Perpetuum.Services.MarketEngine, if() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.20
Nodes (10): Layer.cs, fixed(), CopyAreaToByteArray(), CopyFromStreamToArea(), Perpetuum.Zones.Terrains, SetArea(), if(), SetValue() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, using(), SetParameters(), Timeout(), ExecuteNonQuery(), ExecuteSingleRow(), return(), Perpetuum.Data (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, GetUnit(), SetGang(), RemoveUnit(), IZone, Perpetuum.Zones, GetPlayer() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, StopAndDispose(), Stop(), ProcessQueue(), IsUpdateValid(), foreach(), Perpetuum.Players, EnqueueMove() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, foreach(), for(), Position(), ToPosition(), SqrDistance(), GetNeighbours(), if() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, TeleportDescriptionRepository(), UpdateActive(), Perpetuum.Zones.Teleporting, GetAll(), if(), CreateTeleportDescriptionFromRecord() (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, LoadFromClone(), foreach(), AddConfigRow(), Initialize(), HasDuplicateConfigColumns(), if() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, PutPlantOrThrow(), PlaceConcreteOrThrow(), IsPositionValidForPlantingOrThrow(), for(), IsWallAmountMatch(), if(), IsWallConditionsMatch() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, UpdateHostiles(), SetLockForHostile(), while(), SetPrimaryUpdateDelay(), UpdatePrimaryTarget(), ProcessHostiles(), BuildPath() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, GetPlantRule(), for(), GetPlantInfoForClient(), foreach(), Perpetuum.Zones.Terrains.Materials.Plants, if() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, RelayInfoBuilder(), if(), ConfigOnlyAllowAdmins(), RelayInfo, Perpetuum.Services.Relay, Factory() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, Perpetuum.Zones.PBS.DockingBases, SetDeconstructionRight(), OnUpdate(), OnEnterZone(), AuthorizedCorpOfficers(), JoinChannel(), Kill() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SetOnlineStatus(), OnOnlineStatusChanged(), SendNodeUpdate(), SendAttackAlert(), OnOrphanedStateChanged(), OnConstructionLevelChanged(), SetToDeconstruct() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, TransferCredit(), SubtractFromWallet(), walletFactory(), Perpetuum.Accounting.Characters, GetWallet(), AddToWallet() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, TransportAssignment(), WriteLog(), PaybackReward(), if(), GetLocalPublicContainer(), PaybackHalfCollateral(), DeleteFromDb() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, Perpetuum.Zones, DrawBlockingByDefinition(), DrawEnvironmentByDefinitionAndPosition(), DrawEnvironmentByUnit(), CleanEnvironmentByUnit(), DrawEnvironmentForDecor(), BlockingInfo() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.20
Nodes (10): Item.cs, AddPropertiesToDictionary(), UpdateAllProperties(), GetBasePropertyModifier(), Unstack(), if(), StackTo(), foreach() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, GetPropertyModifier(), InitProperties(), Perpetuum.Robots, UpdateRelatedProperties(), CheckCpuForModule(), CamouflageBonus(), CamouflageUpdate() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Encrypt(), Decrypt(), Crypt(), Rc4(), lock(), Perpetuum (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, while(), UpdateRelics(), foreach(), if(), SpawnRelic(), DoGetRelicListDictionary(), RefreshBeam() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, PBSActiveObjectAction(), Perpetuum.Zones.PBS.EnergyWell, ToDictionary(), SetOnlineStatus(), OnUpdateToDb(), OnInsertToDb(), ExtractWithinRange() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCommitClick(), InitializeComponent(), OnOpenSettingsClick(), MainWindow(), OnLogoutClick() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, ResetDynamicDespawnTimer(), ToString(), RemoveFlock(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, foreach(), OnUpdate(), OnFlockAllMembersDead() (+2 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, RemoveRow(), HasDuplicates(), Initialize(), LoadFromClone(), Perpetuum.AdminTool.NewRobot, foreach() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, SendAffectedPositions(), DequeueTerraformingOperations(), ProcessAffectedPositions(), EnqueueTerraformingOperation(), foreach(), if(), AffectedTile() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.20
Nodes (10): Flock.cs, RemoveMember(), OnNpcCreated(), OnAllMembersDead(), Log(), AddMember(), CreateMemberInZone(), if() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, AttributeFlagsCatalog(), Bit(), if(), IsSet(), Perpetuum.AdminTool.Entities, foreach() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, ExpireWave(), OnSpawning(), FindSpawnPosition(), GetNextWave(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetActiveReinforcments(), CheckReinforcements() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, if(), GetBalance(), AccountWallet(), Perpetuum.Accounting, SetBalance(), OnCommited() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, Perpetuum.Zones.Eggs, Initialize(), foreach(), if(), OnSummonSuccess(), AreaBomb (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, InsuranceQuery(), GetFacilityInfo(), catch(), GetFeeExtensionBonus(), GetSlotExtensionBonus(), GetTimeExtensionBonus(), GetInsuranceDays() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, using(), HandleRequest(), SocialConfirmPendingFriendRequest, Perpetuum.RequestHandlers.Socials, if(), switch() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, GetAllMappingsAsync(), catch(), UnregisterMapping(), PmpNatDevice(), Open.Nat.Pmp, ToString(), GetSpecificMappingAsync() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, Sender(), SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, if(), HandleRequest(), CharacterFittingPresetRepository() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Log(), AttachListener(), foreach(), Perpetuum.Services.EventServices, while(), Update(), Stop() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, if(), ResetFinishedMissionsOnServer(), GetSuccessfullyFinishedMissions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetFinishedPeriodicMissions(), GetFinishedAndLastMissions() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, IReadOnlyRepository, Delete(), GetAll(), Insert(), Get(), Perpetuum (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, IsHostileFor(), catch(), foreach(), Perpetuum.Zones.RemoteControl, SetTurretType(), Save(), using() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, OnError(), SetupEffect(), Perpetuum.Modules.EffectModules, RemoteSensorBoosterModule(), OnApplyingEffect(), AddProperty() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, OnUpdate(), WarmUpCoreState(), PBSTurret(), IsHostile(), Enter(), EnergyStateFactory(), ActiveCoreState() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, Perpetuum.Zones, GetAll(), GetStorage(), IZoneConfigurationReader, foreach(), ZoneConfigurationReader() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, foreach(), AddProperty(), AcceptVisitor(), OnError(), Perpetuum.Modules, UnitVisibility(), OnAction() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, GetArtifactLoots(), ArtifactRepository(), GetArtifactInfo(), DeleteArtifactsByMissionGuid(), DeleteArtifact(), InsertArtifact() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, ShieldGeneratorModule(), AcceptVisitor(), Perpetuum.Modules.EffectModules, SetupEffect(), AddProperty(), if() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, Write(), Perpetuum.Threading, TimeoutException(), ReadLock(), Read(), if() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, Receive(), while(), TcpConnection(), OnReceived(), if(), catch(), Disconnect() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, HandleRequest(), Clear(), foreach(), for(), SetRadiusOnTeleports(), Perpetuum.RequestHandlers.Zone (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetItemReserchLevelByCalibrationProgram(), IsPrototypeDefinition(), GetProductionPriceModifier(), GetPrototypePair(), IsItemResearchable(), GetProductionDuration(), GetResultingDefinitionFromCalibrationDefinition() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, HandleRequest(), UnpackItems, using(), Perpetuum.RequestHandlers, CheckFieldTerminalRange() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, BackgroundProcess(), using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Markets, foreach() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, Perpetuum.Services.MissionEngine.Missions, CreateFromProgressUpdate(), CreateFromRecord(), LoadZoneTargets(), Init(), foreach(), GetRunningMissionsSql() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, GetItems(), for(), if(), QuadTreeNode(), TryAdd(), Remove() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, ReadBytes(), for(), AppendInt(), AppendGuid(), BinaryStream(), AppendByteArray(), AppendLong() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, if(), BeamExpiredCallback(), Beam(), BeamBuilder(), Dispose(), NewBuilder() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, Perpetuum.AdminTool.Templates, ToLong(), RobotTemplateEditorRepository(), while(), ToIntArray(), ToInt() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, Perpetuum.Zones.Effects, CorporationEffect, GetTargets(), if(), OnTick(), OnRemoved() (+2 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.22
Nodes (9): Gate.cs, HasAccess(), UseGateWithCharacter(), OpenOrClose(), Gate(), if(), using(), for() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, OnReloadClick(), Perpetuum.AdminTool.Views, RequestBack(), SeasonsView(), OnLoaded(), InitializeComponent() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, GetAll(), values(), CreateLogEventFromRecord(), Perpetuum.Services.TechTree, GetLogEventRecords(), if() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, Start(), EndEvent(), Perpetuum.Services.EventServices, SetEvent(), GetBonus(), GetTimeRemained(), Update() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, using(), PBSMakeConnection, catch(), if(), HandleRequest(), foreach() (+1 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, EnqueueAccount(), catch(), RefreshQueue(), Start(), Stop(), Update(), Perpetuum.Services.Relay (+1 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, Perpetuum.AdminTool.Views, OnOkClick(), OnCancelClick(), if(), CategoryFlagsPickerWindow(), InitializeComponent() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, DirectionTo(), DistanceFromLineSegment(), Vector2(), ReverseTensionedEaseInEaseOut(), Perpetuum, TensionedEaseInEaseOut(), DirectionToVector() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, SetFlags(), return(), TerrainControlInfo, Perpetuum.Zones.Terrains, ClearAllConcrete(), Equals() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, FillBufferWithCurrentAltitude(), AcceptVisitor(), DoTerraform(), ProcessAreaHelper(), VisitTerraformingOperation(), Prepare(), return() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, ToString(), Perpetuum.Zones.Effects, EffectToken(), NewToken(), if(), Equals() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, GenerateNewNode(), AddNode(), foreach(), if(), WriteLog(), RunAction(), TryGetNode() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, Perpetuum.Zones.PBS, ToString(), PBSStandingController(), AddStandingInfoToDictonary(), if(), IStandingController (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, ToString(), Perpetuum.Zones.Artifacts, DynamicArtifactInfo(), NonPersistentArtifactInfo(), GenerateArtifactInfo(), if() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, foreach(), EffectHelper(), GetEffectInfosDictionary(), Perpetuum.Zones.Effects, GetEffectInfo(), GetEffectDefaultModifiers() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, while(), UpdateMovement(), WriteLog(), PruneInactiveHostiles(), if(), BuildPath(), CoveringAI() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, Perpetuum.Zones.PBS.ProductionNodes, PBSResearchLabEnablerNode, PBSMillEnablerNode, PBSRepairEnablerNode, PBSReprocessEnablerNode, PBSCalibrationProgramForgeEnablerNode, PBSRefineryEnablerNode (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, VisitMobileStrongholdTeleport(), GetTeleportDescription(), HandleRequest(), using(), GetTeleport(), Perpetuum.RequestHandlers.Zone, CreateTeleportStrategy() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, SetStanding(), SendStandingDataChangedToHosts(), OnStandingUpdated(), StandingsHolder(), StandingHandler(), if(), GetOrAddStandingHolder() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, CombatSummary(), Perpetuum.Zones.CombatLogs, HandleCombatEvent(), ToDictionary(), switch(), if() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, QueueSave(), LoadAsync(), if(), foreach(), catch(), Perpetuum.AdminTool.ViewModels (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, GetBalance(), SetBalance(), switch(), OnCommited(), OnBalanceUpdating(), Perpetuum.Accounting.Characters (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.22
Nodes (9): Creature.cs, SelectOptimalLockTargetFor(), OnUnitVisibilityUpdated(), Perpetuum.Zones.NpcSystem, OnUnitEffectChanged(), OnUnitLockStateChanged(), UpdateUnitVisibility(), switch() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetTerrafomProtectionCircle(), ClearPlantsCircle(), SetConcreteCircle(), Perpetuum.Zones.Terrains, foreach(), CreateGarden(), action() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, Perpetuum.Groups.Corporations.Applications, DeleteAll(), GetCorporationApplications(), foreach(), GetApplications(), GetApplicationsByCharacter() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, GetHistory(), Write(), Perpetuum.Players, WriteLogEventToDb(), PlayerDeathLogger(), if() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, IsCorporationDefault(), LoadAllianceInfo(), SelectOpposingAlliance(), if(), GetAllDefaultCorporationEid(), GetIndustrialCorpByAlliance(), GetAllianceEidByRace() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, if(), MineralScanResultItem(), return(), Perpetuum.Zones.Scanning.Results, ToDictionary(), ToScanResult() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, Perpetuum.RequestHandlers, using(), if(), HandleRequest(), CreateItemRequestHandler(), CreateItem() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, ipExtractor(), IPAddresses(), IPAddressesProvider, DnsAddresses(), GatewayAddresses(), UnicastAddresses() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets, switch(), using() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, AppendEntityInsert(), FormatConfigValue(), foreach(), if(), Perpetuum.AdminTool.NewItem, RawSqlChange() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, PublicContainer, GetOrThrow(), AcceptVisitor(), Perpetuum.Containers, if(), CreateWithRandomEID() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, PrepareDeliverOneAssignment(), if(), catch(), foreach(), AdministerDelivery(), TransportAssignment(), using() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, OnEnterZone(), GetTargetUnits(), foreach(), CheckDeploymentAndThrow(), ApplyEffect(), Perpetuum.Zones.FieldEffectGenerators, SetDespawnTime() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, Discard(), EnqueueDelete(), AddStat(), RemoveSelectedStat(), Perpetuum.AdminTool.ViewModels, OnRowChanged(), Save() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, UnBan(), Perpetuum.Services.Channels, Ban(), GetBannedCharacters(), IsBanned(), IChannelBanRepository (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, ChannelBanRepository, Ban(), Perpetuum.Services.Channels, GetBannedCharacters(), IsBanned(), UnBanAll() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, EnergyStateFactory(), ActiveEnergyState(), if(), WarmUpEnergyState(), PBSHighwayNode(), RefreshAll(), foreach() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, Perpetuum.Services.Trading, ClearTrade(), AddTrade(), GetTrade(), if(), lock() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, InternalCreatePortMapAsync(), CreatePortMapListen(), DeletePortMapAsync(), if(), CreatePortMapAsync(), while(), NotSupportedException() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, IdleAI(), Enter(), ToHomeAI(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, Update() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, RobotTemplateRelations(), Init(), GetAll(), Perpetuum.Items.Templates, foreach(), Get() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, PerpetuumException(), if(), HandleRequest(), Perpetuum.RequestHandlers.Sparks, CheckExtensionLevelAndThrowIfFailed(), using() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, if(), ArgumentOutOfRangeException(), foreach(), Perpetuum.Bootstrapper.Modules, TerrainsModule, switch() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, ForceSpawnRelicAt(), Perpetuum.Services.Relics, Stop(), Update(), IRelicManager, Start() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, SeasonSnapshot, if(), SeasonRow(), RefreshOriginalFromCurrent(), CreateNew(), Perpetuum.AdminTool.Seasons (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, while(), Stop(), Update(), catch(), AsyncProcess(), Perpetuum.Threading.Process (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, Perpetuum.Services.ProductionEngine, AddMember(), GetQueryDictionary(), foreach(), Factory(), WriteSessionToSql() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetCreditBalance(), SetCharacter(), Build(), Perpetuum.Common.Loggers.Transaction, SetInvolvedCharacter(), SetTransactionType(), TransactionLogEventBuilder (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, foreach(), CreateRelicLootFromRecord(), HasValidLoots(), RelicLootReader, Perpetuum.Services.Relics, GetRelicLoots(), IRelicLoot (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnUnitScaleChanged(), OnActivityTypeChanged(), OnPropertyChanged(), if(), GetEffectiveRateLabel(), OnPointsPerUnitChanged() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, ToDictionary(), ICharacterSocial, SetFriendSocialState(), RemoveFriend(), Perpetuum.Services.Social, GetFriendSocialState() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, SupportAI(), while(), UpdateMovement(), RunSupportModules(), EnsureLock(), BuildPath(), if() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, CreateLoots(), Scan(), if(), Perpetuum.Zones.Artifacts.Scanners, ArtifactScanner(), foreach() (+1 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, OnPropertyChanged(), CalculateValue(), if(), NullProperty(), OnAfterPropertyChanging(), Update(), SetValue() (+1 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, IntervalTimer(), if(), action(), Perpetuum.Timers, Reset(), Update() (+1 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, ToString(), SapAttackerPresence(), DeactivatePresence(), IsActivePresence(), Perpetuum.Zones.NpcSystem.SapAttackers, ReferenceEquals() (+1 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, GetCalibrationDefaults(), IsMatchingWithItem(), GetResearchLevelByDefinition(), Perpetuum.Services.ProductionEngine.ResearchKits, if(), ResearchKit() (+1 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.22
Nodes (9): Lock.cs, switch(), Cancel(), Lock(), LockEventHandler(), Start(), Perpetuum.Zones.Locking.Locks, AcceptVisitor() (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, GoodiePackHandler(), for(), CreateFromRecord(), foreach(), if(), Redeem(), RedeemableItemInfo() (+1 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, ToDictionary(), PBSActiveObjectAction(), AcceptVisitor(), if(), GetDebugInfo(), Perpetuum.Zones.PBS.CoreTransmitters (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.22
Nodes (9): LandMine.cs, AcceptVisitor(), OnUpdate(), UpdateUnitVisibility(), Perpetuum.Zones.LandMines, LandMine, OnUnitsFound(), IsInRangeOf3D() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, Start(), ConsolidateStatisticsAsync(), ConsolidateStatistics(), RecalculatePricesAndRenewOrdersAsync(), Perpetuum.Services.MarketEngine, MarketAutoOrdersManager, Stop() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, OnIsLoadingChanged(), EconomySinkEffectivenessViewModel(), CanRefresh(), catch(), foreach(), Perpetuum.AdminTool.ViewModels (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, Perpetuum.Zones, SendReplyCommand(), RemovePlayer(), IZoneEnterQueueService, EnqueuePlayer(), GetQueueInfoDictionary() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, AddRow(), LoadFromClone(), HasDuplicateFields(), RemoveRow(), Initialize(), Perpetuum.AdminTool.NewItem (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, AcceptVisitor(), Perpetuum.Items.Ammos, Initialize(), ModifyDroneArmorMax(), ModifyDroneDamage(), ModifyDroneHarvestingAmount(), ModifyDroneRemoteRepairAmount() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, IGangRepository, DeleteMember(), GetGangIDByMember(), Perpetuum.Groups.Gangs, UpdateLeader(), UpdateMemberRole() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, Visit(), if(), OnMineralScanned(), using(), Perpetuum.Zones.Scanning.Scanners, foreach() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures, CreateSuccessBeam(), Use(), SimpleSwitch, if() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, Perpetuum.Zones.NpcSystem.Flocks, foreach(), MembersCount(), GetFlockOrThrow(), GetMembers(), GetFlock() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, IsBeamPublic(), if(), AcceptVisitor(), CreateInteractionBeam(), CreateSuccessBeam(), Perpetuum.Services.MissionEngine.MissionStructures (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, catch(), AuthenticateAsync(), Authenticator(), AuthOutcome, ToSha1(), if() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, Get(), CachedCharacterProfileRepository(), GetAllByAccount(), GetAll(), Perpetuum.Accounting.Characters, NotImplementedException() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, AcceptVisitor(), OnRepair(), if(), OnAction(), OnError(), Perpetuum.Modules (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, return(), Clear(), Remove(), Contains(), EntityDynamicProperties, Perpetuum.EntityFramework, Set() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, FromObject(), FromDictionary(), Perpetuum.GenXY, string(), IsEmpty(), ToDictionary(), ToString() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, Perpetuum.Bootstrapper.Modules, if(), LoggerCache(), ChannelLogger(), LoggersModule, Load() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, RefreshEntitiesAsync(), LookupCache, foreach(), Perpetuum.AdminTool.Common, RefreshAllAsync(), while() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, RawSqlChange(), foreach(), BuildInsert(), Perpetuum.AdminTool.Editing, ComputeBulkChanges(), if() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, Perpetuum.AdminTool.Editing, foreach(), RawSqlChange(), if(), ComputeBulkChanges(), BuildInsert() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, if(), BuildInsert(), BuildDelete(), foreach(), ComputeBulkChanges(), RawSqlChange() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, if(), CreateFrom(), FittingPreset(), ToDictionary(), ToGenxyString(), Perpetuum.Robots.Fitting (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, EccmModule(), CreateEffect(), Perpetuum.Modules.EffectModules, OnAction(), if(), UpdateAllProperties() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, Perpetuum.AdminTool.Editing, BuildInsert(), BuildDelete(), foreach(), ComputeBulkChanges(), if() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, GetDamageBuilder(), AcceptVisitor(), ApplyEffectModifiers(), CheckAccuracy(), CalculateValue(), UpdateProperty(), switch() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, CreateBitmap(), Bitmap(), Perpetuum.Zones, SaveBitmapHelper(), SaveBitmap(), if() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, RareMaterialInfo(), if(), RareMaterialHandler(), Perpetuum.Zones.Terrains.Materials, foreach(), GenerateRareMaterials() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, PerpetuumException(), foreach(), Perpetuum, if(), Create(), SetData() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, OnMineralScanned(), Visit(), RandomizeDirection(), Perpetuum.Zones.Scanning.Scanners, if(), BuildPacket() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, using(), Perpetuum.RequestHandlers, ContainerFinder(), foreach(), ContainerMover, if() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, SaveParticipantsToDb(), Perpetuum.Zones.CombatLogs, CombatLogSaver(), CreateReportData(), foreach(), if() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, ChannelRepository(), Channel(), Insert(), GetAll(), Perpetuum.Services.Channels, Update() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, Perpetuum.RequestHandlers.Zone, ZoneSmooth, return(), HandleRequest(), foreach(), CalculateBufferOffset() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, using(), DirectMessenger(), HandleMessage(), if(), Perpetuum.Services.EventServices, NpcChatEcho() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, OnCompleted(), IEventProcessor, NotImplementedException(), HandleMessage(), OnNext(), Perpetuum.Services.EventServices.EventProcessors (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, CanRefreshNow(), AutoMarketViewModel(), OnIsRefreshingChanged(), Perpetuum.AdminTool.ViewModels, LoadAsync(), RefreshNow() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, IsActivePresence(), ReferenceEquals(), Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcementWave(), SetActivePresence(), ToString() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, Perpetuum.RequestHandlers.Zone, catch(), if(), foreach(), HandleRequest(), ZonePBSFixOrphaned (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, CreateItemShopEntryFromRecord(), EntriesToDictionary(), Buy(), IsInOperationRange(), ItemShopEntry(), Perpetuum.Services.ItemShop, GetEntry() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, CheckTutorialMissions(), IsMissionRunningWithThisCategory(), IsRandomMissionAvailable(), IsConfigMissionAvailable(), IsMissionRunningWithThisCategoryAndLevel(), Perpetuum.Services.MissionEngine, GetConfigMissionsByCategoryAndLevel() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, PowerGridProperty(), CpuProperty(), foreach(), CalculateValue(), if(), DecayChanceProperty(), SimulateFitting() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, Get(), IntrusionSiteInfo(), if(), ToDictionary(), SetOwner(), SaveToDb() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, MessageBuilder(), if(), SetupMessageSender(), ToCorporation(), WithError(), ToCharacters(), SetCommand() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): Mission.cs, ArgumentOutOfRangeException(), Mission(), GetSlimInfo(), InitIssuer(), if(), LoadIssuer(), GenerateMissionFromRecord() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, LoadIssuer(), CheckConsistency(), IsExistingIndex(), AcceptVisitor(), CoinQuantity(), foreach(), ToString() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, foreach(), DeleteRegisteredMembers(), ClearMembersFromSql(), PBSRegGetEidsByRegisteredCharacter(), GetRegisteredMembers(), WriteRegistersToDb() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, EffectiveAmount(), switch(), Perpetuum.Services.ProductionEngine, ProductionComponent(), ToDictionary(), ProductionLiveComponent (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, Perpetuum.Zones.FieldEffectGenerators, foreach(), CheckDeploymentAndThrow(), OnEnterZone(), GetTargetUnits(), OnUpdate(), ApplyEffect() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetAllSparkExtensions(), GetAllCorporationExtensions(), foreach(), GetAllSchoolExtensions(), GetAllMajorExtensions(), GetRobotComponentExtensionBonus(), Perpetuum.Services.ExtensionService (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, foreach(), EffectTargetSelector(), AuraEffect, OnRemoved(), Perpetuum.Zones.Effects, ToString(), OnTick() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, OnShowPackagesChanged(), OnIsInDetailChanged(), if(), foreach(), SeasonsViewModel(), Perpetuum.AdminTool.ViewModels, BackToList() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, Visit(), if(), Check(), CheckItemEnablerExtensions(), CheckExtensions(), Perpetuum.Items (+1 more)

### Community 797 - "Entity (Community 797)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUnitEffectChanged(), OnEnterZone(), AddLock(), AcceptVisitor(), Perpetuum.Zones.NpcSystem, OnUnitTileChanged(), OnUpdate()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, MissionSpot(), MissionSpotStat(), GetRandomPointSpotsFromTargets(), foreach(), GenerateMissionSpotsFromPositions(), if(), GetTerminalPositionsFromZone()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, if(), AddProperty(), AcceptVisitor(), Perpetuum.Modules.EffectModules, MineDetectorModule(), SetupEffect()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, Perpetuum.AdminTool.Views, SeasonWizardWindow(), if(), Close(), OnFinishOrNextClick(), InitializeComponent()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, GetRespawnTime(), GetNextSpawnTime(), OnMemberDead(), Perpetuum.Zones.NpcSystem.Flocks, ToDictionary(), ToString(), Update()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, Perpetuum.Zones.PBS.EffectNodes, PBSEffectEmitter, GetTargetUnits(), CollectCoreConsumption(), foreach(), OnPropertyChanged(), OnApplyEffect()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent(), PresenceRow(), PresenceSnapshot, Perpetuum.AdminTool.Npc

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, Perpetuum.Services.ProductionEngine, ProductionCostReader(), ProductionCost, IProductionCostReader, GetProductionCostModByED(), GetProductionCostByED()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, LootItem(), AppendToPacket(), ToString(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, using(), MarketInsertAverageForCF(), Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach(), if()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, if(), GetRandomTargetPosition(), Perpetuum.Zones.Teleporting, ToDictionary(), TeleportDescription, IsValid()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, TeleportToAnotherZone(), if(), Perpetuum.Zones.Teleporting.Strategies, Factory(), DoTeleportAsync(), DoTeleport()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, GrowthState(), for(), GrowSpawnState(), NPCBaseGrowthState(), OnSpawned(), NPCBaseSpawnState(), if()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Update(), Insert(), Perpetuum.Services.Channels, GetAll(), Delete(), IChannelRepository

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, if(), GenerateMineralNode(), Execute(), VisitGravelLayer(), VisitMineralLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, Perpetuum.Zones.NpcSystem, INpcPresences, GetNextPresence(), GetActivePresence(), GetAllActivePresences(), HasActivePresence()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, if(), foreach(), GenerateNoise(), RandomWalkMineralNodeGenerator(), while(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, Perpetuum.AdminTool.ViewModels, switch(), LoginAsync(), Cancel(), OpenSettings(), LoginViewModel()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetExtensions(), GetEnablerExtensions(), GetCharacterDefaultExtensions(), IExtensionReader, Perpetuum.Services.ExtensionService, GetRobotComponentExtensionBonus()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, Perpetuum.Services.Daytime, if(), FromTime(), FromCurrentTime(), GetDayState(), GameTimeInfo()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, if(), FindPositionWithinIsland(), Find(), RandomPassablePositionFinder(), while(), Perpetuum.Zones.Finders.PositionFinders

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, switch(), return(), NpcsModule, if(), Load(), Perpetuum.Bootstrapper.Modules

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, DockAll(), foreach(), HandleRequest(), catch(), Perpetuum.RequestHandlers, using()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, SensorDampenerEventArgs, DemobilizerEventArgs, CombatEventArgs, DamageTakenEventArgs, Perpetuum.Zones.DamageProcessors, KillingBlowEventArgs

### Community 815 - "Entity (Community 815)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, GetPlayersInSAPRange(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), Perpetuum.Zones.Intrusion, RemovePlayerInfo(), OnUpdate(), IncrementPlayerScore()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, InitModules(), return(), IsRobotAllowed(), foreach(), ChangeModule(), EquipModule(), if()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, GetHashCode(), Equals(), ExtensionBonus(), ToDictionary(), Perpetuum.Services.ExtensionService, if()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, OnAddClick(), NpcLootView(), InitializeComponent(), Perpetuum.AdminTool.Views, while(), OnReloadClick(), OnSaveClick()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, OptimalRangeProperty(), if(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers(), AddEffectModifier(), CalculateValue()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, if(), HandleRequest(), ZoneDecorDelete, PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Perpetuum.Network, Start(), ListenerHelper(), if(), catch(), AcceptSocketCallback()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, LoadAsync(), AutoMarketTradeListViewModel(), AddItem(), catch(), QueueSave(), Remove(), Perpetuum.AdminTool.ViewModels

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, InitItems(), foreach(), EntitiesModule, Perpetuum.Bootstrapper.Modules, NamedParameter(), Load()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, Perpetuum.RequestHandlers, using(), MineralScanResultDelete, HandleRequest(), foreach(), if()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, GetHistory(), Format(), MarketTaxChangeLogger(), Perpetuum.Services.MarketEngine, LogEventFormatter(), Log()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, PlantPhase, while(), ToDictionary(), if(), IsBlocking(), GetNextState(), Perpetuum.Zones.Terrains.Materials.Plants

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, ItemShopBuy, HandleRequest(), if(), using(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, return(), Trashcan, Perpetuum.Containers.SystemContainers, MoveToTrash(), IsItemTrashed(), Get()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, HandleRequest(), GangSetLeader(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, using(), if()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, HandleRequest(), GangLeave(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, if()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, if(), CorporationVolunteerForCeo(), HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Corporations

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, Perpetuum.Bootstrapper.Modules, typeof(), Load(), CommandsModule, GetCommands(), foreach()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, if(), CorporationVoteCast, HandleRequest(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), foreach(), ExtensionRevert, if()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, ChatLoggerFactory(), ChatLogEvent(), ChatLogFormatter, Perpetuum.Common.Loggers, LogMessage(), Format()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, SAPRelic, SetOutpost(), PopRelic(), if(), BuildAndAddToZone(), Perpetuum.Services.Relics

### Community 615 - "Entity (Community 615)"
Cohesion: 0.25
Nodes (8): Mapping.cs, IsExpired(), Equals(), GetHashCode(), switch(), ToString(), ShoundRenew(), Open.Nat

### Community 614 - "Entity (Community 614)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, RecalculateAsync(), while(), Perpetuum.AdminTool.Economy, LoadPricesAsync(), EconomyInsuranceRepository(), LoadConfigAsync()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, if(), GetByCharacter(), Add(), GetByAccount(), SessionManager(), Stop(), OnSessionAdded()

### Community 618 - "Entity (Community 618)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, if(), Perpetuum.AdminTool.Common, Convert(), AttributeFlagsDescriptionConverter, CategoryFlagsDescriptionConverter, ConvertBack()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, Start(), SessionCountWriter(), Perpetuum.Services.Sessions, WriteSessionCountToDb(), Update(), Stop()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationSnapshot, RobotTemplateRelationRow(), CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Templates

### Community 655 - "Entity (Community 655)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, catch(), BuildMessageBody(), BuildHttpWebRequest(), Open.Nat.Upnp, MappingException(), foreach(), GetXmlDocument()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, PerpetuumException(), using(), if(), HandleRequest(), CreateCorporationHangarStorage(), Perpetuum.RequestHandlers.Corporations

### Community 697 - "Entity (Community 697)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, foreach(), catch(), CanRefresh(), AutoMarketRawMaterialsViewModel(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, if(), Perpetuum.AdminTool.ViewModels, foreach(), AttributeFlagsPickerViewModel(), BitItem(), ComposeValue()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, AwardPseudoThreats(), AddOrRefreshExisting(), Remove(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, IPseudoThreatManager

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, if(), AcceptVisitor(), WeightInfo(), Perpetuum.Items, PickRandomItem(), LotteryItem()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, while(), var(), return(), Perpetuum.AdminTool.Export, ParsePartIds(), ExportAsync(), PartRef()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, lock(), if(), LoadPlayerAndSendReply(), ZoneEnterQueueService(), while(), SendReplyCommand(), OnQueueChanged()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, RedeemableItemRedeem(), Perpetuum.RequestHandlers, using(), HandleRequest(), foreach(), if()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent(), FlockSnapshot, Perpetuum.AdminTool.Npc, FlockRow()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, RefreshOriginalFromCurrent(), NpcLootSnapshot, Perpetuum.AdminTool.Loot, CreateNew(), ApplySnapshot(), NpcLootRow()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, ToCharacters(), SendEndProgressBar(), SendStartProgressBar(), SendPacket(), Perpetuum.Players.ExtensionMethods, foreach()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, GetUnlockedNodes(), AddInfoToDictionary(), GetInfo(), TechTreeService(), Perpetuum.Services.TechTree, NodeUnlocked()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToString(), ToPacket(), MineralScanResult(), Perpetuum.Zones.Scanning.Results, ToItem(), ToDictionary()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, Perpetuum.Services.Looting, ILootGenerator, ISplittableLootGenerator, GetGenerators(), Generate(), GetInfos()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, DeleteAndInform(), DeleteInsurance(), if(), SendInsuranceListToCharacter(), return(), IsInsured(), InsuranceHelper()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, InsuranceDescription, if(), ToString(), Perpetuum.Services.Insurance, PayOut(), InsurancePayOut()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, RobotInventory, SendUpdateToOwnerAsync(), RelocateItem(), Perpetuum.Robots, AddItem(), AcceptVisitor(), ReloadItems()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, EnergyDispersionModule(), AddProperty(), EnergyDispersionEventArgs(), Perpetuum.Modules, ModifyValueByReactorRadiation(), if()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Get(), CharacterExtensions(), Clear(), Perpetuum.Services.ExtensionService, Remove(), if()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Update(), TimeKeeper(), Start(), Reset(), Perpetuum.Timers, SetStart()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Reset(), Perpetuum.Timers, Extend(), Update(), TimeTracker(), ToString()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, while(), ProcessFirstDamage(), CalculateKersValue(), Perpetuum.Zones.DamageProcessors, CalculateAbsorbedDamage(), foreach(), TakeDamage()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, GetArtifactLoots(), CreateArtifactFromRecord(), GetArtifactInfo(), if(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, StartMission(), while(), using(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, MissionStartForRequest(), AdminMissionStartByRequest(), StartAsync()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, while(), HasArtifacts(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), foreach(), FindArtifactPosition(), GetNextArtifactType()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, AddFlockRowWindow(), InitializeComponent(), foreach(), Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Update(), using(), catch(), foreach(), Perpetuum.Accounting, Start(), Stop()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, BuildScanArtifactResultPacket(), CreateArtifactScanner(), Visit(), Perpetuum.Zones.Scanning.Scanners, using(), foreach()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, Perpetuum.Containers.SystemContainers, SystemContainer(), return(), if(), GetByName(), AcceptVisitor()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, ForceUpdate(), DeleteTree(), DeleteTreeButNotRoot(), LoadOrThrow(), Perpetuum.EntityFramework, foreach()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, GetMaterialMultiplier(), Perpetuum.Services.ProductionEngine.Facilities, return(), GetFacilityInfo(), foreach(), GetAdditiveComponent(), GetMaterialExtensionBonus()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, foreach(), CalculateValue(), Perpetuum.Units, UnitProperty(), if(), IsRelated()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, Perpetuum.Zones.Teleporting.Strategies, TeleportWithinZone(), if(), DoTeleportAsync(), catch(), Factory()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, if(), Perpetuum.AdminTool.Entities, Entry(), Describe(), CategoryFlagsCatalog(), foreach()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), AddSetThresholdWindow(), if(), OnAddClick()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, if(), CheckUndockConditionsAndThrowIfFailed(), HandleRequest(), PerpetuumException(), Undock, Perpetuum.RequestHandlers

### Community 679 - "Entity (Community 679)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, Mix(), return(), IsZero(), Clamp(), IsApproximatelyEqual(), if(), IsInRange()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.25
Nodes (8): Effect.cs, OnTick(), EffectEventHandler(), AppendToStream(), ApplyTo(), EffectFactory(), Update(), Perpetuum.Zones.Effects

### Community 670 - "Entity (Community 670)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithPropertyModifier(), WithDuration(), WithOwner(), foreach(), EffectBuilder(), Build(), if()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent(), if(), AddLanguageWindow(), OnAddClick()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, LoadPlantRulesWithOverrides(), foreach(), if(), PlantRuleLoader(), Perpetuum.Zones.Terrains.Materials.Plants, LoadRuleByName()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, SaveToDb(), Perpetuum.Containers, and(), in(), ClearLog(), ContainerLogEntry, LogsToDictionary()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, switch(), if(), VisitMobileTeleport(), VisitTeleport(), ValidatePlayer(), TeleportPlayerValidator(), TeleportUse()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, Perpetuum.RequestHandlers.Markets, MarketBuyItem(), HandleRequest(), ActivityEvent(), if(), using()

### Community 658 - "Entity (Community 658)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, OnAddClick(), InitializeComponent(), RobotTemplateRelationsView(), while(), Perpetuum.AdminTool.Views, OnReloadClick(), OnSaveClick()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, SetArea(), Perpetuum.Zones.Terrains, GetValue(), GetArea(), SetValue(), ILayer

### Community 616 - "Entity (Community 616)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, SignInInfo(), while(), SendQueueInfoToWaitingClients(), lock(), DequeueAccountInfo(), if(), LoginQueueService()

### Community 617 - "Entity (Community 617)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, HandleRequest(), if(), ZonePutPlant, PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone

### Community 613 - "Entity (Community 613)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, return(), SimpleTileTerraformingOperation(), if(), AcceptVisitor(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 610 - "Entity (Community 610)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, OnBalanceUpdating(), GetBalance(), CorporationWallet(), SetBalance(), Perpetuum.Groups.Corporations, OnCommited()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Perpetuum.Data, GetValue(), Commit(), Transactional, SetValue(), Rollback(), Prepare()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, if(), Perpetuum.Items.Templates, RobotTemplateReader, GetAll(), Get(), CreateRobotTemplateFromRecord()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, ToDictionary(), ChannelMember(), Perpetuum.Services.Channels, HasRole(), ToString(), WithRole()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, ToDictionary(), Perpetuum.Groups.Corporations, GetAnyInfoDictionary(), FlushCache(), Get(), LoadCorporateInfo(), RemoveFromCache()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb(), CollectComponentsFromIndustrialMissions(), ToString(), ToDictionary(), SetTargetDefinition(), SetComponentsFromRunningTargets()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, Perpetuum.AdminTool.ViewModels, BuildSnapshot(), ConnectionSettingsViewModel(), var(), Save(), TestAsync()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, HandleRequest(), ListContainer, CheckFieldTerminalRange(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers, using()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, StackItems, Perpetuum.RequestHandlers.Zone.Containers, using(), HandleRequest(), CheckContainerType(), CheckFieldTerminalRange()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, OnUpdate(), if(), DoDecay(), Perpetuum.Zones.Intrusion, ResetDecayTimer(), OutpostDecay()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, MatchesFilter(), foreach(), if(), AddSetThresholdViewModel(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TargetRichestTile(), TargetRandomTile(), TryInvokeStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, GetStrategy(), IndustrialTargetSelectionStrategy(), TargetPoorestTile()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, foreach(), InterzonePresenceManager(), Update(), Start(), Stop(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences

### Community 770 - "Entity (Community 770)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, Perpetuum.Zones.Terrains, SetValue(), return(), OnAltitudeUpdated(), CalculateSlope(), OnAltitudeAreaUpdated(), if()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, GetAll(), Delete(), Perpetuum.Zones.Terrains.Materials.Minerals, Update(), Insert(), IMineralNodeRepository

### Community 767 - "Entity (Community 767)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, foreach(), Insert(), Get(), PerpetuumException(), Update(), LoadAllConfig(), Perpetuum.Zones.NpcSystem.Flocks

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, OnTick(), OnRemoved(), Perpetuum.Zones.Effects, GangEffect, GetTargets(), if()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, AddTechTreeRow(), AddResearchCost(), AddEnablerExtension(), Perpetuum.AdminTool.NewItem, var(), LoadFromClone(), Initialize()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, while(), PresenceLoad, PresenceRepository(), LoadZoneSpawnPicksAsync(), LoadAllAsync(), Perpetuum.AdminTool.Npc

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, if(), foreach(), Update(), Perpetuum.Services.MarketEngine, WriteRobotPrices(), MarketRobotPriceWriter()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, ZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories, if(), GetAll(), CreateUnit(), catch()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, CheckCapacityAndThrowIfFailed(), AcceptVisitor(), AddItem(), LimitedCapacityContainer, Perpetuum.Containers, PerpetuumException(), GetMaximalQuantity()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, Perpetuum.AdminTool.ViewModels, EconomyNicFlowViewModel(), CanRefresh(), catch(), var(), TotalIn(), RefreshAsync()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayQuantityAndReward(), PayAsMineral(), PayReward(), Log(), MissionTargetRewardCalculator(), if(), PayAsArtifact()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, if(), DoExtractMinerals(), AcceptVisitor(), Perpetuum.Modules, RemoteControlledDrillerModule(), OnAction()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), Perpetuum.Server, DisplayException(), catch(), if(), foreach()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, if(), AddProperty(), AcceptVisitor(), TargetPainterModule(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, PerpetuumException(), using(), if(), HandleRequest(), GangKick(), Perpetuum.RequestHandlers.Gangs

### Community 799 - "Entity (Community 799)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, Perpetuum.Services.MissionEngine.MissionStructures, using(), CreateSuccessBeam(), CreateInteractionBeam(), AcceptVisitor(), catch(), OnPeriodOver()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, Perpetuum, IsNullOrEmpty(), action(), for(), default(), while(), return()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Update(), Get(), NotImplementedException(), Perpetuum.Groups.Corporations, Delete(), Insert(), CreateVolunteerCEOFromRecord()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, ICentralBank, AddAmount(), Update(), SubAmount(), Perpetuum.Common, CentralBank

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, using(), Perpetuum.RequestHandlers, MineralScanResultMove, if(), HandleRequest(), foreach()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, GetCurrentWeather(), SetCurrentWeather(), IWeatherService, Perpetuum.Services.Weather, Perpetuum.Zones

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Perpetuum.Zones.Movements, if(), Start(), Update(), RandomMovement(), SelectRandomDirection()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, Update(), ToActiveAI(), SelectPrimaryTarget(), Perpetuum.Zones.NpcSystem.AI, Exit(), AttackHostile(), Enter()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, TradeSetOffer(), Perpetuum.RequestHandlers.Trades, CheckTradersAndThrowIfFailed(), catch(), lock(), HandleRequest()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, if(), GateSetName, HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone

### Community 736 - "Entity (Community 736)"
Cohesion: 0.25
Nodes (8): Coin.cs, Perpetuum.Services.ItemShop, if(), AddInfoToDictionary(), CreateASICoin(), CreateTMCoin(), RemoveFromContainer(), PerpetuumException()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, HandleRequest(), CheckTradersAndThrowIfFailed(), catch(), Perpetuum.RequestHandlers.Trades, TradeBegin(), if()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, Save(), Load(), Perpetuum.AdminTool.ViewModels, RemoveSelected(), TranslationsViewModel(), TryAddKey(), TryAddLanguage()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, using(), if(), Perpetuum.RequestHandlers.FittingPreset, FittingPresetApply(), foreach(), HandleRequest()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, Perpetuum.Services.MissionEngine.MissionStructures, Use(), GetUseResult(), CheckErrorAndOmitSwitchActive(), CanUseAndCheckError(), CreateInteractionBeam(), MissionSwitch()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Perpetuum.Services.MissionEngine.MissionTargets, if(), EnqueueProgressInfo(), DeliveryHelper(), AddKeys(), Factory()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, DeletePortMapAsync(), catch(), CreatePortMapAsync(), ReleaseMapping(), RenewMapping(), RenewMappings(), foreach()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, InitializeComponent(), AddSetMemberWindow(), if(), Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, ITcpConnection, Disconnect(), TcpConnectionEventHandler(), Receive(), Send(), Perpetuum.Network

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, if(), HandleRequest(), SendRobotTemplateListWhenTransactionCompleted(), using(), RobotTemplateAdd(), Perpetuum.RequestHandlers.RobotTemplates

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, Command(), if(), foreach(), CheckArguments(), Perpetuum, ToString()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, GetTierLabel(), CategoryFlagsMask(), BuildFilteredList(), return(), Perpetuum.AdminTool.Packages, while(), MatchesAnyRoot()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, Init(), foreach(), for(), if(), ProcessEnquedAreas(), ProcessStuff(), PBSHighwayHandler()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, Get(), CreatePresenceConfigurationFromRecord(), if(), PresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences, GetAll()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, if(), AddAutoMarketItemViewModel(), foreach(), Perpetuum.AdminTool.ViewModels, MatchesFilter(), OnFilterTextChanged()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), if(), AddAutoMarketItemWindow(), OnAddClick()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.25
Nodes (8): Robot.cs, StopAllModules(), ResetTimer(), InitComponents(), GetRobotComponent(), CheckEnergySystemAndThrowIfFailed(), foreach(), if()

### Community 611 - "Entity (Community 611)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, Perpetuum.Services.Social, foreach(), GetFriends(), GetFriendSocialState(), SetFriendSocialState(), ToDictionary(), RemoveFriend()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, HandleRequest(), if(), PerpetuumException(), SparkTeleportSet(), using(), Perpetuum.RequestHandlers.Sparks

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, Perpetuum.Zones.NpcSystem.AI, ModuleActivator(), if(), Visit(), Update(), TryActiveModule()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, Perpetuum.Zones.NpcSystem.Presences, RoamingPresence(), OnSpawned(), Log(), IRoamingPresence, OnUpdate()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, OnTargetScanned(), if(), BuildScanResultPacket(), foreach(), ScanItems(), Perpetuum.Zones.Scanning.Modules, UnitScannerModule

### Community 792 - "Entity (Community 792)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Perpetuum.Threading.Process, AnonymousProcess(), Create(), Update(), Start(), Stop()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, if(), HandleRequest(), GangDelete(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, Update(), SetBonusEffectApplicator, foreach(), ApplySetEffect(), Perpetuum.Robots.EquipmentSets, if()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, HandleRequest(), foreach(), SparkSetDefault(), using(), Perpetuum.RequestHandlers.Sparks, if()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, Perpetuum.Accounting.Characters, ProductionAbort(), if(), CleanUp(), CharacterCleaner(), MissionForceAbort()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, EnqueueMissionEventInfoLocally(), EnqueueMissionEventInfo(), CollectTargetsFromAllGangMembers(), MissionHandler(), SignalParticipationAsync(), if(), foreach()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems(), using(), Perpetuum.RequestHandlers, HandleRequest(), foreach(), if()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, NpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements, CreateNpcBossAddSpawn(), CreateFromRecord(), NpcReinforcements(), CreateOreNPCSpawn()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, Perpetuum.Zones.Decors, ToDictionary(), GetServerPosition(), FindQuaternionRotation(), GetHomogeneousPosition(), FindQuaternionRotationAndMirror(), DecorDescription

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, using(), Perpetuum.RequestHandlers.Zone, PerpetuumException(), if(), HandleRequest(), KioskSubmitItem

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, Perpetuum.RequestHandlers.TechTree, TechTreeDonate(), using(), if(), HandleRequest(), foreach()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithSourcePosition(), WithFalloff(), WithOptimalRange(), WithDamage(), WithAttacker(), if(), WithExplosionRadius()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, GetAll(), Get(), CachedReadOnlyRepository(), Remove(), NotImplementedException(), Perpetuum

### Community 699 - "Entity (Community 699)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Delete(), Add(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Update(), NpcSafeSpawnPointsRepository(), GetAll()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, while(), UpdatePrimaryTarget(), if(), CombatDroneAI(), BuildPath(), SetPrimaryUpdateDelay(), SetLock()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, OnDefinitionNameChanged(), LoadFromClone(), OnCategoryFlagsChanged(), BasicPanelViewModel(), SuggestName(), SuggestDescriptionToken(), Perpetuum.AdminTool.NewItem

### Community 612 - "Entity (Community 612)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, OnIsLoadingChanged(), OnCategoryFilterChanged(), catch(), AutoMarketOrdersViewModel(), Translate(), RefreshAsync(), Perpetuum.AdminTool.ViewModels

### Community 623 - "Entity (Community 623)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, ZonePlaceWall, using(), if(), for(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceConfigReader, foreach(), CreateIZGroupFromRecord(), CreatePresenceConfigurationFromRecord(), GetAll()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, GetTrainingCorporation(), AcceptVisitor(), return(), TrainingDockingBase(), Perpetuum.Zones.Training, if()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, Perpetuum.Units.ItemProperties, SpeedMaxProperty(), switch(), if(), CalculateValue(), IsRelated()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, HandleRequest(), AddSafeSpawnPoint(), Sender(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), if()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, return(), LoadItemAndResearchKit(), PerpetuumException(), if(), EndResearch(), CalculateMaterialAndTimeEfficiency(), CalculateFinalResearchTimeSeconds()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, Perpetuum.AdminTool.Views, RobotTemplateEditorWindow(), InitializeComponent(), if(), OnOkClick(), OnCancelClick()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, HandleRequest(), CorporationRentHangar(), using(), Perpetuum.RequestHandlers.Corporations, PerpetuumException(), if()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Update(), GetPresences(), _presenceFactory(), Factory(), OnPresenceExpired(), LoadAll(), Perpetuum.Zones.NpcSystem.Presences

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, Perpetuum.Units, UnitVisibility(), ResetLineOfSight(), GetLineOfSight(), ExpiringLosHolder(), if()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, Perpetuum, IsInRange(), LineTo(), GetAngle(), for(), if()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, ZoneDrawRamp, using(), RampSample, Perpetuum.RequestHandlers.Zone, MixValues(), HandleRequest(), PerpetuumException()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, while(), UpdateLoop(), Stop(), Start(), Perpetuum.Threading.Process, AddProcess(), RemoveProcess()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, Unequip(), while(), SetupEffect(), RegisterDamage(), Perpetuum.Modules.AdaptiveAlloy, SetRenewRequired(), switch()

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent(), AddPresenceRowWindow(), foreach(), OnAddClick()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, if(), EquipmentSetBonusResult(), EquipmentSetBonusCalculator(), Compute(), foreach()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, ToDictionary(), Spark, SetRelatedExtensions(), foreach(), DeleteRelatedExtensions(), Perpetuum.Services.Sparks

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, SupportRemoteControllerModule(), Perpetuum.Modules, SetupEffect(), CreateAndConfigureRcu(), AddProperty(), if()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule(), OnAction(), Perpetuum.Modules, DoHarvesting(), AcceptVisitor(), if()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, TargetBlinderModule(), SetupEffect(), if(), AddProperty(), AcceptVisitor(), Perpetuum.Modules.EffectModules

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, TimerAction(), Update(), _action(), CreateWithRandom(), Perpetuum.Timers, if()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, TryDequeue(), while(), PriorityQueue(), Enqueue(), if(), Perpetuum.Collections

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, Perpetuum.Modules, SetupEffect(), IndustrialRemoteControllerModule(), if(), AddProperty(), CreateAndConfigureRcu()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, IncrementPlayerScore(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), ActiveHackingSAP(), OnModuleUse(), Perpetuum.Zones.Intrusion

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, MtProductRepository, Perpetuum.Accounting, Get(), CreateMtProductFromRecord(), if(), GetAll()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, HandleRequest(), GangSetRole(), PerpetuumException(), using(), if(), Perpetuum.RequestHandlers.Gangs

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ISafeSpawnPointsRepository, Update(), Delete(), Add(), GetAll()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection(), foreach(), BlurTerraformingOperation(), AcceptVisitor(), if()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, Perpetuum, IsAnyPrivilegeSet(), IsAdminOrGm(), IsAny(), switch(), return()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, return(), InfiniteBoxContainer, Perpetuum.Containers, Create(), AcceptVisitor(), if()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, UpdatePositionById(), PerpetuumException(), Visit(), GetSolvableRandomMissionsAtLocation(), if(), GetRaceSpecificCoinDefinition(), MissionLocation()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, Log(), if(), CheckTargetConsistency(), switch(), SetTargetPosition_ConfigTarget(), ResetMyDictionary(), PerpetuumException()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.25
Nodes (8): Npc.cs, SearchForMissionOwnerAndSubmitKill(), SetEP(), Npc(), if(), EnqueueKill(), IsHostile(), IsWalkable()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Upsert(), DiscordPinStateRepository, if(), public(), Perpetuum.Services.EventServices, return()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, SetFlags(), HasFlags(), BlockingInfo(), Equals(), return(), Perpetuum.Zones.Terrains

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, GetDestinationZones(), foreach(), GetAll(), IMobileTeleportToZoneMap, Perpetuum.Zones.Teleporting, MobileTeleportZoneMapCache()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitTerrainLock(), VisitUnitLock(), ILockVisitor, LockVisitor, VisitLock(), Perpetuum.Zones.Locking

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, UnitLock(), Perpetuum.Zones.Locking.Locks, ToString(), AcceptVisitor(), Equals(), if()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, using(), catch(), AddVolunteer(), Perpetuum.Groups.Corporations, ClearVolunteer(), GetVolunteer(), TakeOverCeoRole()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, GetAll(), Get(), CharacterProfileRepository, CreateCharacterProfileFromRecord(), GetAllByAccount(), Perpetuum.Accounting.Characters

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, Perpetuum.RequestHandlers.Missions, MissionLogList, RecordToMissionHistory(), if(), GetMissionLog(), HandleRequest()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, SetMemberRole(), Factory(), CorporationLogger(), Perpetuum.Groups.Corporations.Loggers, GetHistory(), WriteLogEventToDb()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, OnFirstLoaded(), AutoMarketView(), if(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 846 - "Entity (Community 846)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, ModifyValueByReactorRadiation(), Perpetuum.Modules, AddProperty(), OnError(), OnAction(), AcceptVisitor()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, if(), PBSSetStandingLimit, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, if(), GetProfitingOwner(), Perpetuum.Services.MarketEngine, ProfitingOwnerSelector, Visit()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, Perpetuum.Zones.Terrains.Materials.Minerals, CompareTo(), while(), VisitOreLayer(), VisitLiquidLayer(), VisitGravelLayer()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, HandleRequest(), if(), ProductionInsuranceBuy(), Perpetuum.RequestHandlers.Production, using()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, ITradeService, Perpetuum.Services.Trading, ClearTrade(), AddTrade(), GetTrade()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, TimerList, Add(), foreach(), Perpetuum.Timers, Update()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, if(), foreach(), RandomFlockSelector(), Perpetuum.Zones.NpcSystem.Presences, SelectRandomFlockByPresence()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, Perpetuum.Zones.Intrusion, IncrementPlayerScore(), OnDamageTaken(), OnTakeOver(), IncrementNpcScore(), foreach()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, while(), OnBackClick(), SeasonDetailView(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.29
Nodes (7): LandMine.cs, GetThis(), CheckDeploymentAndThrow(), OnDead(), IsDetected(), UpdateVisibility(), if()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, Calculate(), Perpetuum.PathFinders, HeuristicCalculator(), _calculator(), Heuristic()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow(), Perpetuum.AdminTool.Views, OnReloadClick(), InitializeComponent(), OnCloseClick()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, Init(), GetSetIdsForDefinition(), GetThresholds(), IEquipmentSetRepository, Perpetuum.Robots.EquipmentSets

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Perpetuum.Robots.Fitting, GetAll(), Get(), CharacterFittingPresetRepository(), Insert()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, ToDictionary(), if(), GoodiePack, for(), Perpetuum.Services.Relay

### Community 993 - "Entity (Community 993)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, WriteToSql(), ToDictionary(), Factory(), for(), Init(), Perpetuum.Services.ProductionEngine

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, if(), GetKioskInfo(), AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures, Kiosk()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, Perpetuum.Services.MissionEngine.Missions, MissionResolveInfo, InsertToDb(), FromRecord(), if()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, using(), CorporationHangarPayRent, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Perpetuum.AdminTool.Editing, OfNullableLong(), OfNullableInt(), Identifier(), Of()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, Perpetuum.RequestHandlers.Zone, if(), PerpetuumException(), HandleRequest(), ZoneDecorSet

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, Perpetuum.Services.Looting, AddWithStack(), AddMany(), foreach(), if()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, Log(), PerpetuumException(), Perpetuum.Common.Loggers, if(), BuildCommand()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, CreateLayerPath(), CreatePath(), Perpetuum.IO, ReadLayerAsByteArray(), MoveLayerFile()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, TryParseAdminCommand(), IsAdmin(), IsAdminCommand(), commandMethod(), CommandDelegate(), Perpetuum.Services.Channels.ChatCommands

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, _onCompleted(), _onError(), _onNext(), AnonymousObserver(), Perpetuum.Reactive

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, PlaceOneType(), SendDrawFunctionFinished(), GenerateRandomPointsOnly(), foreach()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, NewEntityWindow(), OnCreateClick(), Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, if(), EnumIntConverter, ConvertBack(), Convert(), Perpetuum.AdminTool.Common

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, NotifyListeners(), lock(), PublishMessage(), if(), catch(), EventListenerService()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, if(), HandleRequest(), PerpetuumException(), KioskInfo, Perpetuum.RequestHandlers.Zone

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, Perpetuum.RequestHandlers.Production, if(), ProductionRemoveFacility(), using(), HandleRequest()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, Perpetuum.RequestHandlers, if(), LoadAccount(), SignInSteam(), PerpetuumException()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.TechTree, TechTreeResearch, foreach()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, if(), GetBossInfoByFlockID(), CreateBossInfoFromDB(), Perpetuum.Zones.NpcSystem, NpcBossInfoBuilder()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, Perpetuum.Zones.NpcSystem, INpcPresence, IsActivePresence(), SetActivePresence(), DeactivatePresence()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, ReloadRegistration(), GetMaxRegisteredCount(), GetRegisteredCharacters(), CharactersRegisterHelper(), Perpetuum.Zones.PBS

### Community 903 - "Entity (Community 903)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Remove(), Update(), AwardPseudoThreats(), AddOrRefreshExisting(), if(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, Perpetuum.AdminTool.Export, CopyToClipboard(), if(), ExportScriptViewModel(), SaveAs()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, if(), DockingBaseHelper(), UnitHelper(), CreateUnit(), GetAllPublicDockingBases(), return()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, Perpetuum.Modules, if(), ConsumeAmmo(), OnAction(), CoreBoosterModule()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, foreach(), if(), UpnpSearcher(), Exception(), Discover(), catch()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.29
Nodes (7): IState.cs, _onUpdate(), Perpetuum.StateMachines, _onEnter(), _onExit(), Create(), IState

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionLineStart(), if()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, OnCancelClick(), InitializeComponent(), OnAddClick(), AddNpcLootRowWindow(), Perpetuum.AdminTool.Views

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Visit(), foreach(), Perpetuum.Items, Repair(), ItemRepairer

### Community 849 - "Entity (Community 849)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, Perpetuum.AdminTool.ViewModels, OnModuleDefinitionChanged(), CategoryFlagsMask(), while(), PopulateModulePicks(), RobotTemplateSlotViewModel()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, OnReloadClick(), if(), InitializeComponent(), Perpetuum.AdminTool.Views, PackagesView()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, Perpetuum.AdminTool.ViewModels, foreach(), LoadAsync(), SeasonStatisticsViewModel(), Refresh()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, Perpetuum.Services.MarketEngine, GetBaseEid(), IsVisible(), InsertAveragePrice(), GetAveragePriceByMarket(), CreateCollector()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, Update(), UpdateHostile(), ToRetreatCombatDroneAI(), ToAggressorAI(), Exit(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, CreateEffect(), GetProperties(), UpdateAllProperties(), Perpetuum.Modules.EffectModules, ShieldHardenerModule()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, Perpetuum.RequestHandlers.Zone, if(), using(), HandleRequest(), ZoneSetReinforceCounter

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackers(), Perpetuum.Zones.NpcSystem.SapAttackers, SapAttackersRepository, CreateFromRecord(), CreateSapAttackersSpawn()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, WithStrategy(), IndustrialPrimaryLockSelectionStrategySelector(), IndustrialPrimaryLockSelectionStrategyBuilder(), Build(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnFirstLoaded(), await(), EconomyNicFlowView()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, OnError(), OnAction(), Perpetuum.Modules, AddProperty(), AcceptVisitor(), ModifyValueByReactorRadiation()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, switch(), ReadMissionInProgressByRecord(), foreach(), for(), FindMyStructure(), if()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, NavigateToSeason(), LoadAsync(), OnPropertyChanged(), NewSeason(), catch(), ShowPackagesPanel()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, PerpetuumException(), AdvanceTarget_WithQuantity(), Advance_SimpleTarget(), if(), MissionTargetInProgress(), WriteSuccessLog()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, HandleRequest(), PerpetuumException(), FieldTerminalInfo, Perpetuum.RequestHandlers.Zone, if()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, WarmUpEnergyState(), ActiveEnergyState(), EnergyStateFactory(), foreach(), PBSArmorRepairerNode(), if()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Intrusion, if()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, AcceptVisitor(), DoTerraform(), TerrainDegradeOperation(), Prepare(), Perpetuum.Zones.Terrains.Terraforming

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, using(), HandleRequest(), NpcPlaceSafeSpawnPoint, AddSafeSpawnPoint(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, TerrainLock(), if(), AcceptVisitor(), Equals(), Perpetuum.Zones.Locking.Locks

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, GetAllByDockingBase(), GetAllByCharacter(), Perpetuum.Services.Sparks.Teleports, ISparkTeleportRepository, GetCommon()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, Perpetuum.RequestHandlers, if(), PerpetuumException(), HandleRequest(), AccountConfirmEmail()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, if(), HandleRequest(), using(), SocialDeleteFriend, Perpetuum.RequestHandlers.Socials

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, using(), if(), Perpetuum.RequestHandlers.Socials, SocialBlockFriend, HandleRequest()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, GetArtifactLoots(), GetArtifacts(), IArtifactReader, GetArtifactInfo(), Perpetuum.Zones.Artifacts.Repositories

### Community 960 - "Entity (Community 960)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, InsertArtifact(), DeleteArtifact(), ZoneArtifactRepository(), Perpetuum.Zones.Artifacts.Repositories, values()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.29
Nodes (7): Trade.cs, GetItems(), SetOffer(), Perpetuum.Services.Trading, SendFinishCommand(), Factory(), TransferItems()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Average(), Max(), Perpetuum, Min(), DivideTicks(), Divide()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, if(), HandleRequest(), foreach(), ZoneCleanBlockingByDefinition(), Perpetuum.RequestHandlers.Zone

### Community 916 - "Entity (Community 916)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, Perpetuum.Services.ProductionEngine, OutpostRepair, OutpostResearchLab, OutpostPrototyper, OutpostMill, OutpostRefinery

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, ArmorHardenerModule, AcceptVisitor(), Perpetuum.Modules.EffectModules, SetupEffect(), if()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, OnApplyingEffect(), OnError(), Perpetuum.Modules.EffectModules, SetupEffect(), CanApplyEffect(), AcceptVisitor()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral(), foreach(), using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Perpetuum.Groups.Corporations.Applications, InsertToDb(), DeleteFromDb(), Convert(), Converter, GetAllByCharacter()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, foreach(), CorporationDocument(), CorporationDocumentConfig(), DeleteAllRegistered(), ToDictionary(), if()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, Perpetuum.Zones.Effects, OnTick(), OnRemoved(), if(), InvulnerableEffect

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, if(), PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest(), BaseGetMyItems()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), PerpetuumException(), AccountBan(), if()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, return(), Perpetuum.ExportedTypes, HasFlag(), EntityAttributeFlags(), SetFlag()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, CopyTo(), Contains(), Perpetuum.Collections, TryGetValue(), ContainsKey(), Clear()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, Perpetuum.RequestHandlers.Zone, foreach(), catch(), ZoneDrawAllDecors, HandleRequest()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow(), Perpetuum.AdminTool.Views, OnCancelClick(), OnOkClick(), InitializeComponent()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, using(), Perpetuum.RequestHandlers.Standings, HandleRequest(), ForceFactionStandings(), foreach()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, if(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), AccountUnban(), HandleRequest()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, catch(), OnStateChanged(), Perpetuum.Host, if(), HostStateService

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, Perpetuum.Items, GetAverageWorldPriceByComponents(), Factory(), GetDefaultPrice(), LoadPrices(), GetAveragePrice()

### Community 925 - "Entity (Community 925)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, HandleRequest(), foreach(), using(), switch(), TryGetRobotFromZone(), Perpetuum.RequestHandlers

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, Perpetuum.RequestHandlers, return(), HandleRequest(), GetDefinitionConfigUnits(), GetDefinitionConfigDict()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, HandleRequest(), if(), CharacterDelete(), Perpetuum.RequestHandlers.Characters, using()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, CharacterWizardData(), HandleRequest(), LoadCwData(), Perpetuum.RequestHandlers.Characters, CreateCharacterWizardData()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), PBSRenameNode, HandleRequest(), if()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, ZoneDrawBlockingByEid()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, Update(), MiningLogEntry, Factory(), EnqueueMiningLog(), Perpetuum.Zones, while()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, AccountOpenCreate(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), HandleRequest(), if()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, GenerateArtifacts(), CompositeArtifactGenerator(), AddGenerator(), foreach(), Perpetuum.Zones.Artifacts.Generators

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, using(), if(), HandleRequest(), CorporationHangarSetAccess, Perpetuum.RequestHandlers.Corporations

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, Perpetuum.RequestHandlers.Corporations, foreach(), CorporationDocumentOpen, HandleRequest(), if()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, GetBySteamId(), Get(), GetAccessLevel(), Perpetuum.Accounting, IAccountRepository

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, Perpetuum.RequestHandlers, if(), using(), HandleRequest(), ProximityProbeRegisterSet()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, Perpetuum.IDGenerators, CreateIntIDGenerator(), CreateLongIDGenerator(), IntIDGenerator(), LongIDGenerator()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, GetDebugInfo(), ToDictionary(), Perpetuum.Zones.PBS.Reactors, PBSActiveObjectAction(), FeedWithItems(), CoreFromEnergyWell()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, RemoveAmmo(), Perpetuum.RequestHandlers, using(), if(), HandleRequest()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetNodes(), GetPrices(), Perpetuum.Services.TechTree, GetGroupInfos(), TechTreeInfoService

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, Perpetuum.Services.TechTree, CachedTechTreeService(), AddInfoToDictionary(), GetUnlockedNodes(), NodeUnlocked()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), AddTemplateRelationRowWindow(), OnAddClick(), OnCancelClick()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, CreateSparksListMessage(), CreateUnlockedSparkFromRecord(), SetSparkState(), SparkHelper(), if(), UnlockSpark()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, SetParameter(), DbQuery(), ExecuteHelper(), Execute(), if(), foreach()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Rollback(), Commit(), Perpetuum.Data, InDoubt(), Prepare(), _onCommit()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckCombatState(), CheckActiveModules(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange(), CheckPvpState(), CheckContainerType()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, UpdateHighScore(), Perpetuum.Services.HighScores, GetHighScores(), GetCharacterHighScores(), IHighScoreService

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), if(), using(), ProductionLineSetRounds()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, using(), Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationDropRoles

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted(), SendRobotTemplateList(), RobotTemplateRequestHandler()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Remove(), Contains(), IIndustrialValueManager, Clear(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 966 - "Entity (Community 966)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, RespawnAllDeadNpcs(), NormalFlock(), ModifyRespawnMultiplier(), Log(), CreateMemberInZone(), if()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveTechTreeRow(), RemoveEnablerExtension(), RemoveResearchCost(), HasDuplicatePointTypes(), if(), foreach()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, if(), InsuranceBuy(), GetInsurancePrice(), InsuraceFacility(), return(), foreach()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, GetTeleportDescriptions(), AcceptVisitor(), Perpetuum.Zones.Teleporting, ToDictionary(), if()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, ModifyCycleTime(), IntrusionScannerAmmo(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, if()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, if(), SparkTeleportDelete(), using()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, using(), SendMailStatusAsync(), OnFirst(), ExpiringPBSDockingBase(), BuildStatusMessage(), if()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, EntityDefaultOptions(), ToGenxyString(), return(), Position(), Perpetuum.EntityFramework

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, Perpetuum.RequestHandlers, HandleRequest(), GetMyKillReports, return(), switch()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, PerpetuumException(), HandleRequest(), CharacterRename(), if(), Perpetuum.RequestHandlers.Characters

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), if(), MissionStart(), using()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcAddSafeSpawnPoint, AddSafeSpawnPoint(), HandleRequest()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, OnSelectedPackageChanged(), OnActivityTypeChanged(), InitializeMaterialLists(), OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons, OnTargetDefinitionIdChanged()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, AccountDelete(), if(), HandleRequest()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileStrongholdTeleport(), Perpetuum.Zones.Teleporting, VisitMobileWorldTeleport(), VisitTeleport(), VisitMobileTeleport()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository, UpdateActive(), Insert(), Perpetuum.Zones.Teleporting, GetAll()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, IPresenceManager, GetPresences(), Perpetuum.Zones.NpcSystem.Presences, AddPresence(), CreatePresence()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, Perpetuum.Zones.NpcSystem.Presences, LoadFlocks(), CreateFlockConfigurationBuilder(), DirectPresence(), for(), _flockConfigurationBuilderFactory()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, OnUnitsFound(), AcceptVisitor(), GetNoticedUnits(), Perpetuum.Zones.ProximityProbes, ProximityProbe, UpdatePlayerVisibility()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ProximityProbeRemove

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), NpcSetSafeSpawnPoint, SendSafeSpawnPoints()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap(), using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, Perpetuum.Services.Looting, foreach(), CompositeLootGenerator(), Generate(), GetInfos()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, PerpetuumException(), UpdateGlobalPurchaseCount(), ItemShop(), CheckStanding(), GetAll(), if()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, UpdateHighScore(), Perpetuum.Services.HighScores, HighScoreService, GetCharacterHighScores(), GetHighScores(), where()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef, Perpetuum.RequestHandlers.Zone, HandleRequest(), catch(), foreach()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, SettingsLoader(), Perpetuum.Common, if(), foreach(), LoadSettingsFromFile()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, using(), HandleRequest(), RobotTemplateDelete(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, using(), MarketFlush(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 887 - "Entity (Community 887)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, OnRiftRemovedFromZone(), if(), Perpetuum.Services.RiftSystem, RiftSpawnPositionFinder(), while(), Update()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, ITechTreeService, NodeUnlocked(), Perpetuum.Services.TechTree, GetUnlockedNodes(), AddInfoToDictionary()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Perpetuum.Groups.Gangs, Update(), ForceRemove(), if(), GangInviteInfo()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, values(), CorporationTransactionLogger, if(), Perpetuum.Groups.Corporations, BuildCommand()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, if(), CorporationInviteReply(), HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, if(), ArenaRelic, Perpetuum.Services.Relics.Relics, SetAlive(), PopRelic()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Delete(), IZoneUnitRepository, Insert(), Update(), Perpetuum.Zones.ZoneEntityRepositories

### Community 943 - "Entity (Community 943)"
Cohesion: 0.29
Nodes (7): Logger.cs, DebugWarning(), DebugInfo(), Perpetuum.Log, Exception(), Logger(), Error()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, AddProperty(), Initialize(), ServerWideEpBooster, Perpetuum.Items, Activate()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, AddProperty(), AcceptVisitor(), SetupEffect(), OnApplyingEffect(), Perpetuum.Modules.EffectModules, CanApplyEffect()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, for(), LOSResult, LineOfSight(), GetAltitude(), Perpetuum.Zones, CylinderIntersection()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, Perpetuum.Modules, CalculateEp(), GathererModule(), OnGathererMaterial(), if()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, ToString(), Perpetuum, Message(), Parse(), ToBytes()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, using(), SendSafeSpawnPoints(), NpcDeleteSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, Update(), Perpetuum.Threading, if(), while(), fixed()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, IProcess, Update(), Stop(), Start(), Perpetuum.Threading.Process

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, CreateDeployableItem(), FieldContainerCapsule(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, StealthModule(), SetupEffect(), AddProperty(), Perpetuum.Modules.EffectModules, CalculateCorePerTick()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, AnonymousDisposable(), Create(), Dispose(), Perpetuum.Threading, if()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, using(), Perpetuum.RequestHandlers, if(), HandleRequest(), PollAnswer

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, catch(), HandleRequest(), MarketGetInfo, foreach(), Perpetuum.RequestHandlers.Markets

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Update(), Insert(), Perpetuum.Zones.ZoneEntityRepositories, Delete(), DefaultZoneUnitRepository()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, if(), MatchesFilter(), CategoryFlagsPickerViewModel(), Perpetuum.AdminTool.ViewModels, OnFilterChanged()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, if(), CharacterCheckNick(), catch(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, if(), Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest(), ItemShopList()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, Perpetuum.Zones.Effects.ZoneEffects, IZoneEffectHandler, OnEnterZone(), RemoveEffect(), AddEffect()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, Perpetuum.Items, PerpetuumException(), ItemPacker, if(), foreach(), Pack()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, ToGuardCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), ToRetreatCombatDroneAI(), Update(), ToAttackCombatDroneAI()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, Activate(), RespecToken, if(), Perpetuum.Items, PerpetuumException()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition(), foreach(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, Perpetuum.RequestHandlers.Missions, using(), if(), HandleRequest(), MissionDeliver()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, PresenceFlocksViewModel(), foreach(), Perpetuum.AdminTool.ViewModels, ReloadAsync(), catch()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, if(), Perpetuum.Services.Daytime, Subscribe(), GetCurrentDayTime(), Update(), OnSubscribe()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName, HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Zone

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, PerpetuumException(), Perpetuum, if(), Check(), Argument()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, Open.Nat.Utils, IIPAddressesProvider, UnicastAddresses(), GatewayAddresses(), DnsAddresses()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), if(), OnLoaded(), EconomyInsuranceView()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, GetIntrusionLootInfos(), GetNpcLootInfos(), GetFlockLootInfos(), ILootService, Perpetuum.Services.Looting

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, using(), TransportAssignmentTake, TakeTransportAssignment(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, OnAction(), NeuralyzerModule(), if(), foreach(), Perpetuum.Modules

### Community 946 - "Entity (Community 946)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, if(), LargeHarvesterModule(), CreateBeam(), catch(), Perpetuum.Modules, DoHarvesting()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSSetTerritoryVisibility, HandleRequest(), if(), using()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, DefaultZoneUnitReader(), foreach(), if(), GetAll(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, LayerFileIO(), while(), if(), for(), CreateTerrainDataFilename(), foreach()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), IndustrialPrimaryLockSelectionStrategyBuilder(), IndustrialPrimaryLockSelectionStrategySelector(), Create(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 845 - "Entity (Community 845)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, InitializeComponent(), NewTemplateWindow(), OnCreateClick(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 844 - "Entity (Community 844)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), ConfirmSqlWindow(), OnConfirmClick()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, OnPropertyChanged(), TranslationRow, Perpetuum.AdminTool.Translations, if(), HasValue()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, OnPropertyChanged(), foreach(), catch(), if(), RefreshFilter(), RebuildPickItems()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, if(), GetAll(), FlockConfigurationRepository(), cast(), GetAllByPresence(), Delete()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ValidateStep1(), ScoringModeOption(), OnPropertyChanged(), foreach(), if(), ActivityTypeOption()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, if(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, AccountGet(), HandleRequest()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, Perpetuum.RequestHandlers, ZoneGetZoneObjectDebugInfo(), if(), PerpetuumException(), HandleRequest()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Save(), AppSettingsStore, Perpetuum.AdminTool.Settings, Load(), if()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, MissionReset(), if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Missions

### Community 893 - "Entity (Community 893)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, BeamBuilder(), WithPosition(), WithTargetPosition(), WithDuration(), WithSourcePosition(), if()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, SelectAndStartRandomMission(), SelectAndStartConfigMission(), PerpetuumException(), GetFinishedAndLastMissions(), TriggeredMissionStart(), if()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, PassiveHackingSAP(), CheckPlayersInRange(), if(), CheckInactivePlayers(), foreach(), UpdatePlayerScores()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetSourceZone(), SetType(), SetTargetTeleport(), TeleportDescriptionBuilder(), SetSourceTeleport(), SetTargetZone()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, Perpetuum.Zones, GetEnumDictionary(), foreach(), DistanceConstants, if()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, SetCorePerTick(), Perpetuum.Zones.Effects, if(), CoTEffect, OnTick()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, IEnvironmentHandler, CollectEnvironmentFromPosition(), ListEnvironmentDescriptions(), SampleEnvironment(), Perpetuum.Zones.Environments

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategyBuilder(), TryUseStrategy(), Create(), CombatPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Contains(), Perpetuum.Zones.NpcSystem.ThreatManaging, Remove(), IThreatManager, Clear()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, DoSpawning(), OnSpawning(), CheckReinforcements(), if(), ExpireWave(), DoBeams()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, foreach(), OnSpawned(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnUpdate(), OnPresenceExpired(), if()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, Perpetuum.Zones.Teleporting, GetWorldTargets(), if(), foreach(), TeleportWorldTargetHelper()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetPlayerOrThrow(), Perpetuum.Zones, ToPlayerOrGetOwnerPlayer(), GetPlayer(), SendMessageToPlayers(), GetCharacters()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, CleanEnvironmentFromLayers(), using(), if(), CleanEnvironmentWithMirrorAndTurns(), foreach(), DrawEnvironmentWithMirrorAndTurns()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategyBuilder(), Build(), WithStrategy()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, ToString(), if(), GetActivePresence(), GetAllActivePresences(), HasActivePresence(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, SelectMany(), Perpetuum.Zones.Teleporting, if(), ToDictionary(), foreach()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, GetInvites(), foreach(), RemoveInvite(), Perpetuum.Groups.Gangs, Stop(), OnGangDisbanded()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, foreach(), NotImplementedException(), InsertMember(), if(), GangRepository(), PerpetuumException()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, Visit(), ProcessNpcThreats(), if(), Perpetuum.Zones.NpcSystem.AI, BodyPullThreatHelper()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, using(), FittingPresetDelete, HandleRequest(), Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), PBSSetReimburseInfo, using()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, Perpetuum.RequestHandlers.Gangs, PerpetuumException(), HandleRequest(), GangInvite(), if()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.29
Nodes (7): Module.cs, Module(), OnUpdateProperty(), if(), foreach(), ApplyRobotPropertyModifiers(), AddProperty()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, AddProperty(), Perpetuum.Modules.Weapons, GetDamageBuilder(), CheckAccuracy(), FirearmWeaponModule()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, if(), foreach(), CharacterGetProfiles(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 875 - "Entity (Community 875)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, foreach(), CleanupAllAttackers(), SpreadAggro(), UpdateAggro(), NpcReinforcementSpawner(), if()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, HandleRequest(), ZoneRestoreOriginalGamma, Perpetuum.RequestHandlers.Zone, if(), for()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, SetLoots(), if(), incrementLifeSpan(), SetAlive(), PopRelic(), using()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, foreach(), if(), GetInvite(), RemoveInvitesByGang(), Perpetuum.Groups.Gangs

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, foreach(), ToCharacter(), GetCharacterIDs(), Perpetuum.Accounting.Characters, if()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, HandleRequest(), ChannelCreateForTerminals(), foreach(), Perpetuum.RequestHandlers.Channels, if()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, Perpetuum.RequestHandlers.Zone, ZoneNpcFlockSet(), PerpetuumException(), if(), HandleRequest()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, if(), ZoneForceDeconstruct

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, MissionFlush(), HandleRequest(), Perpetuum.RequestHandlers.Missions, using(), foreach()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, Perpetuum.RequestHandlers, ForceDockAdmin(), HandleRequest(), using(), ForceDock

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, return(), ZoneStorage, Get(), Perpetuum.Zones, GetNameByZoneId()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, IsPassable(), if(), IsBlocked(), DamageToPlantOnArea(), for(), ClearPlantBlocking()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, HandleRequest(), FittingPresetSave(), SendAllPresetsToCharacter(), using(), Perpetuum.RequestHandlers.FittingPreset

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, PerpetuumException(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, ZoneItemShopList

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, Perpetuum.Zones, while(), Update(), HarvestLogEntry, Factory(), EnqueueHarvestLog()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, InitializeComponent(), OnCancelClick(), OnAddClick(), AddKeyWindow(), Perpetuum.AdminTool.Views

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, Perpetuum.Zones.NpcSystem.Flocks, Factory(), FromDictionary(), action(), WithIDGenerator(), SetHomeRange()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, using(), Perpetuum, if(), for(), action()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, GetHashCode(), IsBetween(), ToString(), FromDelta(), return(), Perpetuum

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, if(), BaseListFacilities(), switch(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, if(), ExtensionBuyEpBoost(), using()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, PerpetuumException(), if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationSearch

### Community 905 - "Entity (Community 905)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, GetConstructionAmmoLootOnDead(), GetConstructionAmmoLootOnDeconstruct(), ComputeAmountOnDead(), ComputeAmountOnDeconstruct(), Perpetuum.Zones.PBS, GetByTargetDefinition()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, if(), Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot(), ArtifactLootItems(), TrainingArtifactLootGenerator()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, Perpetuum.AdminTool.Packages, OnItemCountChanged(), OnPropertyChanged(), OnNameChanged(), OnSeasonCountChanged()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, Search(), Open.Nat.Discovery, AnalyseReceivedResponse(), ISearcher, Receive()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, RandomResearchKit(), Perpetuum.Services.ProductionEngine.ResearchKits, if(), IsMatchingWithItem(), GetCalibrationDefaults()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, LoginWindow(), Perpetuum.AdminTool.Views, PwdBox_PasswordChanged(), InitializeComponent(), if()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, IGangInviteService, GetInvites(), Perpetuum.Groups.Gangs, AddInvite(), RemoveInvite()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, AcceptVisitor(), LevelTerraformingOperation(), ProduceDirection(), if(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, AddNewEntityName(), Add(), Perpetuum.AdminTool.Editing, ChangeQueue, Clear()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), Update(), ToHomeAI(), FillModuleActivators()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, HandleRequest(), MarketGetDefinitionAveragePrice(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Markets

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, RegisterCreator(), TryCreate(), Perpetuum, if(), Factory

### Community 833 - "Entity (Community 833)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, DiscordIntegrationMessage(), foreach(), LeaveChannel(), UpdateChannel(), ChannelManager(), if()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, ArmorRepairerBaseModule(), Perpetuum.Modules, AcceptVisitor(), AddProperty(), ArmorRepairModule(), UpdateProperty()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Production, ProductionInProgressCorporation()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, if(), DisplaySlopesFromBuffer(), ExecuteTerraforming(), CalculateBufferOffset(), FillBufferWithCurrentAltitude(), return()

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, InitMedicine(), if(), DecreaseMedicineAmount(), WallHealerDeployer(), return()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, ToRetreatCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Update(), Enter(), ToEscortCombatDroneAI()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, GetBeamDelay(), GetBeamByDefinition(), Perpetuum.Zones.Beams, if()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, WriteLog(), PBSConnection(), GetHashCode(), AddWeight(), if()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, Init(), GetAll(), Perpetuum.Items.Templates, CachedRobotTemplateReader()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, Perpetuum.RequestHandlers.Zone, using(), ZoneSampleEnvironment, HandleRequest()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, AddNews, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, RelicsModule, Perpetuum.Bootstrapper.Modules, if(), Load()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, Activate(), CalibrationProgramCapsule(), CalibrationCapsuleRecord(), Perpetuum.Items

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, CharacterTransferCredit, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLootItems(), RelicLootGenerator(), if(), GetLootItemBuilder(), RelicLoot()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionMySitesLog, HandleRequest(), if()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, using(), HandleRequest(), TrashItems(), Perpetuum.RequestHandlers

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, IArtifactRepository, Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), DeleteArtifact()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, CalculateGridSize(), Perpetuum.Collections.Spatial, Size(), Grid

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnCloseClick(), ExportScriptWindow()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, GetBlockingHeight(), CheckConsistency(), ToString(), PlantRule(), return()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, if(), Perpetuum, IsNullOrEmpty(), foreach()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, WriteLogToDb(), TryInvokeCommand(), ParseAdminCommand(), if(), AdminCommandRouter()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, using(), HandleRequest(), ProductionMergeResearchKitsMulti(), Perpetuum.RequestHandlers.Production

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, if(), UseItemVisitor(), Visit(), Perpetuum.RequestHandlers.Zone

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, Perpetuum.Services.EventServices.EventProcessors, TryGetValidPosition(), return(), HandleMessage(), ValidateMessage()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.33
Nodes (6): Channel.cs, SendToOne(), GetMember(), SendToAll(), if(), Channel()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, EnableSelfTeleport(), HandleRequest(), Perpetuum.RequestHandlers, if()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, using(), HandleRequest(), RequestStarterRobot, Perpetuum.RequestHandlers

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, if(), CalculateValue(), Perpetuum.Zones.Locking.UnitProperties, MaxLockedTargetsProperty()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, AddProperty(), CalculateValue(), Perpetuum.Modules, ApplyMiningAmountModifier(), TryGetMiningAmmoModifier()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, HandleMessage(), DiscordIntegrationHandler(), Perpetuum.Services.EventServices.EventProcessors, if()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, AddProperty(), RemoteControlledUnit, Initialize(), Perpetuum.Zones.RemoteControl

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Point(), Perpetuum, Ground(), GetRandomPosition(), GetCenter()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, Convert(), LongToForegroundConverter, Perpetuum.AdminTool.Common, ConvertBack()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Update(), NullMovement, Start(), Perpetuum.Zones.Movements

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, NotImplementedException(), if(), CreateFromRecord(), SparkTeleportRepository(), PerpetuumException()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, var(), while(), Perpetuum.AdminTool.Economy, LoadCategoryRowsAsync(), LoadAutoMarketRowsAsync()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, WithinRangeOfNPCBase(), GrowingNPCBasePresence(), InitStateMachine(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, AddProperty(), SetupEffect(), GangModule(), Perpetuum.Modules

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), GetEffect(), TryGetWeatherMessage(), TryGetGameTimeMessage()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, for(), ZoneCopyGroundType(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, Perpetuum.Groups.Corporations, ToString(), VolunteerCEO, ToDictionary()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Perpetuum.Players, ErrorPacketBuilder(), Build(), Packet()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, Perpetuum.RequestHandlers.Zone, using(), ZoneNpcFlockDelete(), HandleRequest()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, if(), Perpetuum.Services.Mail, toDictionary(), TrackedMail

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, MissionSpotUpdate, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), using()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, PBSBreakConnection, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionRefine(), using()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, ProductionRepair(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, ZoneDrawBeam, Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, Init(), catch(), if(), RecalculatePricesAndRenewOrders(), using()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, ToDictionary(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), Activate(), AcceptVisitor()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, MissionResolveTest(), Perpetuum.RequestHandlers.Missions, HandleRequest(), if()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, TileScannerAmmo(), if()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, Perpetuum.AdminTool.NewItem, LoadCloneExtendedAsync(), IN(), for(), LoadAsync()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, Enter(), Update(), ToEscortCombatDroneAI(), ToRetreatCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Perpetuum.Threading.Process, Start(), catch(), Stop(), if()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, if(), HandleRequest(), ProductionHistory, Perpetuum.RequestHandlers.Production

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, if(), HandleRequest(), CorporationGetDelegates, Perpetuum.RequestHandlers.Corporations

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, BuildScanResultPacket(), ScanItems(), Perpetuum.Zones.Scanning.Modules, ItemScannerModule(), HandleOffensivePVPCheck()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, IUpdateableLayer, Perpetuum.Zones.Terrains, CopyFromStreamToArea(), CopyAreaToByteArray()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnUpdated(), for(), OnAreaUpdated(), OnUpdating(), Layer()

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, if(), Visit(), PriceCalculator(), ItemPriceHelper(), foreach()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, OnPeriodOver(), foreach(), if(), AlarmSwitch(), RegisteredPlayer()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, if(), AcceptVisitor(), ArtifactScannerAmmo(), Perpetuum.Zones.Scanning.Ammos

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetEffect, using()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), MissionStartFromZone()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCeoTakeOverStatus(), if()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToString(), ToDictionary(), Perpetuum.Zones.Artifacts, Artifact()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, CorporationCreate(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Corporations

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), MatchesFilter(), foreach(), AddSetMemberViewModel()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, UpdateBlob(), Perpetuum.Zones.Blobs, ApplyBlobPenalty(), IBlobHandler

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, foreach(), if(), TryAdd(), OnPropertyChanged(), catch()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, if(), foreach(), HasAccess(), CheckAllowedTypesForAddAndThrowIfFailed(), return()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Build(), Validate(), Perpetuum.Items.Templates, Create(), ToDictionary()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, Perpetuum.Groups.Corporations, Factory(), GetOrAddCorporation(), HandleCorporationCommand(), switch()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, using(), RemoveMissionStructure, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, HandleRequest(), foreach(), CorporationHangarListAll(), Perpetuum.RequestHandlers.Corporations

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, using(), HandleRequest(), ExtensionFreeAllLockedEpByCommand(), Perpetuum.RequestHandlers.Extensions

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, ApplyFieldEffect(), AddProperty(), if(), FieldEccmEffectGenerator(), GetTargetsByPosition()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, foreach(), return(), Update(), if(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, for(), if(), ToEnumerable(), GetNames(), return()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, ProximityProbeSetName(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, CorporationBulletinModerate(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, PBSGetTerritories, Perpetuum.RequestHandlers.Zone.PBS, GenerateTerritoryDictionary(), foreach(), HandleRequest()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, if(), ZoneNpcFlockSetParameter, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb(), CheckTargetForForgeAndThrowIfFailed(), GetDynamicTemplateDefinition(), IsDefinitionDynamic()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, using(), Perpetuum.RequestHandlers.Gangs, GangCreate(), HandleRequest()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, switch(), IContainerAccessChecker, Create(), CheckDockedState(), Perpetuum.Containers

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, CorporationDeleteApplication, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinEntryDelete()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, CanDeploy(), Perpetuum.Deployers, if(), AreaBombDeployer()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), if(), CharacterIsOnline()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, Perpetuum.RequestHandlers.Characters, foreach(), HandleRequest(), CharacterList()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, catch(), LogExceptions(), Perpetuum, if()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, CreateNpcBossAddSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements, INpcReinforcementsRepository, CreateOreNPCSpawn()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, Perpetuum.RequestHandlers, ZoneSOS(), if(), HandleRequest()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, PBSSetReinforceOffset, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.33
Nodes (6): Observer.cs, Perpetuum.Reactive, OnError(), Subscribe(), Observer, Dispose()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository(), Perpetuum.Robots.Fitting, GetAll(), Get()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, foreach(), catch(), ProcessManager(), StopProcess(), if()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, CharacterSetNote, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), CheckContainerType(), CheckCombatState(), CheckFieldTerminalRange()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences, GetAll(), IPresenceConfigurationReader, Get()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, Perpetuum.RequestHandlers.Markets, using(), MarketTaxChange, HandleRequest()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, Perpetuum.RequestHandlers, ItemCountOnZone(), HandleRequest(), if()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, Perpetuum.RequestHandlers.Extensions, using(), ExtensionReset, HandleRequest()

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, using(), HandleRequest(), ExtensionTest(), Perpetuum.RequestHandlers.Extensions

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, Update(), Perpetuum.StateMachines, ChangeState(), FiniteStateMachine

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Threat(), ToString(), Perpetuum.Zones.NpcSystem.ThreatManaging, Multiply()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach(), if()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, Perpetuum.RequestHandlers, HandleRequest(), ChangeModule(), using()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, ConfigOnlyAllowAdmins(), IRelayStateService, SendStateToClient(), Perpetuum.Services.Relay

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, ZoneItemShopBuy, Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, Perpetuum.Common.Loggers.Transaction, TransactionLogEventBuilder(), Builder(), TransactionLogEvent

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, MarketAveragePriceEntry(), Perpetuum.Services.MarketEngine, if(), LoadAveragePrice()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, if(), using(), while(), new(), AutoMarketRepository()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, GetZoneInfo(), GetZoneConfigDictionary()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, LayerVisitor, MineralLayerVisitor, VisitLiquidLayer(), VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, VolunteerCEOProcessor(), foreach(), Perpetuum.Groups.Corporations, Update()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, GetHashCode(), FromLength(), ToString(), return(), Perpetuum

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, SignOut

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, using(), Perpetuum.RequestHandlers.Production, ProductionLineDelete(), HandleRequest()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionReprocess(), using()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, if(), TechTreeGetLogs, Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, INotifyLayerUpdated, LayerAreaUpdated(), Perpetuum.Zones.Terrains, LayerUpdated()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, GetMaterialLayer(), Perpetuum.Zones.Terrains, GetLayerByType(), ITerrain

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, if(), CharacterTransactionLogger, BuildCommand(), Perpetuum.Accounting.Characters

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, RedeemableItemActivate(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionFreeLockedEp()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindNextRoamingPosition(), FindSpawnPosition(), IRoamingPathFinder

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, Build(), With(), SetID(), FlockConfigurationBuilder(), WithDefinition()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, if(), foreach(), Perpetuum.Robots, RobotSetup()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, Perpetuum.Zones.Teleporting.Strategies, DoTeleport(), ITeleportStrategyFactories, ITeleportStrategy

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, PseudoThreat(), Update(), RefreshThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, CorporationForceInfo, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate(), HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, Node(), Perpetuum.Zones.NpcSystem.AI, CompareTo(), GetHashCode()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, using(), TransportAssignmentRetrieve, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ExtensionInfo(), ToDictionary(), ToString(), Perpetuum.Services.ExtensionService

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, using(), MailMoveToFolder, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, Perpetuum.RequestHandlers.Zone, foreach(), HandleRequest(), ZoneMakeGotoXY()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, GetStanding(), GetStandingForDefaultAlliances(), Perpetuum.Services.Standing, SendStandingToDefaultAlliances(), GetStandingForDefaultCorporations()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Format(), Perpetuum.Log.Formatters, DelegateLogEventFormatter(), _formater()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, LoadAllAsync(), Perpetuum.AdminTool.Npc, FlockLoad, LoadByPresenceAsync(), FlockSummary

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, ICharacterCreditService, Perpetuum.Accounting.Characters, GetCredit(), SetCredit()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Scanner(), Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), Factory()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, GetByPresence(), RandomFlockReader, Perpetuum.Zones.NpcSystem.Presences, Init()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, switch(), ColoredConsoleLogger(), Log(), Perpetuum.Log.Loggers

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, using(), Perpetuum.RequestHandlers.Intrusion, IntrusionSiteSetEffectBonus, HandleRequest()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionAdminTake()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, NpcEgg, Perpetuum.Zones.NpcSystem, OnSummonSuccess(), Initialize()

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, Init(), Perpetuum.Zones.PBS.ProductionNodes, AddToDictionary(), OnSave(), OnConnectionCreated()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, EnergyStateFactory(), if(), PBSFacilityUpgradeNode(), ActiveEnergyState(), WarmUpenergyState()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, foreach(), HandleRemovedCacheItem(), Perpetuum, Clear(), DateTimeOffset()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, while(), Perpetuum.RequestHandlers, foreach(), HandleRequest(), using()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, HandleRequest(), CharacterSettingsGet, Perpetuum.RequestHandlers.Characters, if()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Get(), Remove(), ICharacterExtensions, Perpetuum.Services.ExtensionService

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, if(), CharacterSearch

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, Translate(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, AutoMarketStatisticsViewModel(), CanRefresh()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, Perpetuum.Zones.Training.Reward, TrainingRewardRepository(), TrainingReward(), GetAllRewards()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, InvokeAsync(), if(), GetWebResponse(), SoapClient(), using()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Enter(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToEscortIndustrialDroneAI(), Update()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, ChannelCreate(), using(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailOpen, using()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, PickRandom(), IsGroundTypeFilled(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneFillGroundTypeRandom

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, StabilityBonusThreshold(), ToString(), ToDictionary(), Perpetuum.Zones.Intrusion

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, ToDictionary(), DefinitionConfig(), if(), Perpetuum.EntityFramework

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), Ping

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, RobotEmpty, Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationRename()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, CorporationMyStandings(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, UpdateVisibility(), GetThis(), if(), GetVisibleUnits(), CreateInfoDictionaryForProximityProbe()

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ToDictionary(), Account, Perpetuum.Accounting, ForceConfirmEmail()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, ConvertBack(), Convert(), Perpetuum.AdminTool.Common, InverseBoolConverter

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, HandleRequest(), if(), TransferData(), Perpetuum.RequestHandlers

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, EquipAmmo(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Update(), if(), Perpetuum.Services.Relay, ServerInfoService()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationSetColor, HandleRequest()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionInsuranceDelete(), if()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, CheckBlockingAndThrow(), Deploy(), Perpetuum.Zones.Gates, GateDeployer()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, if(), OnDead(), AppendTopScoresToPacket(), GetWinnerCorporationEid(), DestructionSAP()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, while(), Perpetuum.Data, return(), ToEnumerable()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GenerateConfigMissionOptions(), GetOptionsByRequest(), GetFinishedAndLastMissions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateRandomMissionOptions()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, BaseSelect

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), BaseGetInfo()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, Dispose(), Init(), if(), using(), EPBonusEventService()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Add(), Perpetuum.Zones.Beams, IBeamService, Clear()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, ExtensionHistory(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), GetExtensionHistory()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, ToDictionary(), ToString(), FriendInfo(), Perpetuum.Services.Social

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, RunTask(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindNextRoamingPosition(), Update(), IsAllNotIdle()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, RobotTemplatesModule, CachedRobotTemplateReader(), Load(), Perpetuum.Bootstrapper.Modules

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, HandleRequest(), ProductionUnrepairItem, using(), Perpetuum.RequestHandlers.Production

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, if(), CorporationDeleteMyApplication, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, if(), HandleRequest(), CorporationDocumentDelete, Perpetuum.RequestHandlers.Corporations

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, RecordActivity(), ISeasonService, Perpetuum.Services.Seasons, OnCharacterLogin()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using(), CorporationDocumentTransfer

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, WeatherMonitor(), WeatherEventListener(), _onNext(), Perpetuum.Services.Weather

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, Perpetuum.RequestHandlers, RequestInfiniteBox, HandleRequest(), using()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, LoadAllAsync(), Perpetuum.AdminTool.Loot, while(), NpcLootRepository()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, MineralScanResultCreateItem, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, if(), OnPresenceExpired(), InterzonePresence(), InterzoneRoamingPresence(), OnFlockRemoved()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, CorporationHangarLogClear, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, RobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), SendRobotTemplateList()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, using(), ProductionPrototypeStart()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, PBSObjectSaver(), if(), Perpetuum.Zones.PBS, Update()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, ProductionSpawnCPRG, Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, AddReader(), CompositeArtifactReader(), GetArtifacts()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, IPropertyModifierCollection, Perpetuum.Items, TryGetPropertyModifier(), GetPropertyModifier()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, Perpetuum.RequestHandlers, HandleRequest(), GetAggregateFields(), LoadAggregateInfos()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, YellowPagesSubmit(), if(), Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, PBSActiveObjectAction(), LazyInitCycleTime(), PBSActiveObject(), OnUpdate(), Perpetuum.Zones.PBS

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, ToInactiveAI(), Enter(), Perpetuum.Zones.NpcSystem.AI, InactiveAI()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, MarketInsertStats, using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, HandleRequest(), using(), UpdateNews, Perpetuum.RequestHandlers

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, Perpetuum.RequestHandlers.Mails, MailOpen, using(), HandleRequest()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, HandleRequest(), Perpetuum.RequestHandlers, GoodiePackRedeem(), using()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, HandleRequest(), NpcListSafeSpawnPoint, SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, Perpetuum.Zones.NpcSystem.AI, if(), ToAggressorAI(), SentryTurretIdleAI()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, GetEnumerator(), Contains(), Perpetuum.Collections, LazyLookup()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, GetLootItems(), foreach(), IsInAssignment(), PrintDebug(), if()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, SaveToDb(), return(), foreach(), if(), PBSEnergyWell()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, _converter(), DelegateConverter(), Convert(), Perpetuum.Converters

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, using(), TransportAssignmentDeliver, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, Visit(), Perpetuum.Units.DockingBases, UndockSpawnPositionSelector, SelectSpawnPosition()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, LoadMaterials(), Perpetuum.Zones.Terrains.Materials, MaterialHelper(), GetMaterialInfo()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Update(), Delete(), if(), Perpetuum.Robots.Fitting, Insert()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, Dispose(), catch(), PlayerMoveCheckQueue(), PlayerMoveChecker(), if()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, FindContainer(), ZoneExtensions, FindContainerOrThrow(), Perpetuum.Zones, foreach()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, Update(), ToGatheringIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, using(), Perpetuum.RequestHandlers, SetRobotTint, HandleRequest()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, if(), EffectPacketBuilder(), Build(), Perpetuum.Zones.Effects

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarFolderSectionDelete()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, HandleRequest(), IRequestHandler, RequestHandlerProfiler(), Perpetuum.Host.Requests

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Generate(), Build(), IsPassable(), while(), Perpetuum.Zones.Terrains

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, if(), GenxyWriter(), for(), WriteHexInteger(), WriteChar()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, IsValidPosition(), for(), if(), Perpetuum.Zones.Terrains

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), ZoneClearWalls

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, UseItem(), TrainingKillSwitch, Perpetuum.Zones.Training, if()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, ApplyFieldEffect(), AddProperty(), FieldReactorStabilizerEffectGenerator(), GetTargetsByPosition(), if()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, Perpetuum.Zones.Artifacts, GetLootItemBuilder(), IArtifactLoot, ArtifactLoot()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.33
Nodes (6): Zone.cs, if(), foreach(), UpdateUnits(), UpdateSessions(), MeasureUpdate()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach(), CharacterNickHistory

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.33
Nodes (6): StackTo.cs, Perpetuum.RequestHandlers, StackTo, HandleRequest(), foreach(), catch()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, CanUse(), switch(), PerpetuumException(), GenxyException(), if()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, SetComponents(), RandomCalibrationProgram(), CollectComponentsFromMission(), if(), foreach()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadThresholdsAsync(), LoadMembersAsync(), Perpetuum.AdminTool.EquipmentSets, LoadAllSetsAsync(), LoadAggregateFieldsAsync()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarLogSet, HandleRequest(), using()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, while(), Perpetuum.Collections.Spatial, foreach(), for(), Query()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, DefaultSystemContainer, Create(), return(), Perpetuum.Containers.SystemContainers

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, using(), CorporationTransfer, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, PerpetuumException(), DeliverSingleMission(), DeliverMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateDeliveryHelpers()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, IndustrialTurret(), Kill(), IsHostile(), EjectCargo(), if()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, if(), OnOrderTypeFilterChanged(), ApplyFilter(), foreach(), CanRefresh()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, if(), ZoneHealAllWalls, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, HandleRequest(), AccountCreate(), Perpetuum.RequestHandlers.AdminTools, if()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, using(), Perpetuum.RequestHandlers.Missions, MissionAbort(), HandleRequest()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Tag(), ITaggable, GetTagger(), Perpetuum.Units

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, for(), CheckSlope(), SlopeLayer(), UpdateSlope(), UpdateSlopeByArea()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, SpawnRift(), RiftManager(), PveRiftSpawnPositionFinder(), FindSpawnPosition(), PvpRiftSpawnPositionFinder()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, foreach(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneRemoveByDefinition

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionUpgradeFacility, using()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, using(), Dock, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, if(), Perpetuum.RequestHandlers.Zone.PBS, PBSNodeInfo, HandleRequest()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, ZoneManager, IZoneManager, GetPlayer(), Perpetuum.Zones, TryGetPlayer()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, MassMailDelete, Perpetuum.RequestHandlers.Mails, HandleRequest(), using()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.33
Nodes (6): Behavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior(), switch(), Create(), AggressiveBehavior()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, AnonymousBuilder(), Perpetuum.Builders, Build(), builder()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, ToDictionary(), Activate(), AcceptVisitor(), GetTeleportDescriptions(), Perpetuum.Zones.Teleporting

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, DamageProcessor(), ProcessDamage(), if(), OnRequipUnit(), lock()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, Log(), _logger(), Perpetuum.Log.Loggers, DelegateLogger()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Build(), foreach(), Perpetuum.Units, UnitPropertiesUpdatePacketBuilder()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, OnAction(), CanApplyEffect(), AcceptVisitor(), Perpetuum.Modules.EffectModules, OnStateChanged()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, Perpetuum.Modules.Terraforming, using(), OnAction(), ConsumeAmmo(), CreateBeam()

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, CanDeploy(), CreateDeployableItem(), Perpetuum.Deployers, PerpetuumException(), if()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, Perpetuum.RequestHandlers, SendReimburseInfo(), PBSGetReimburseInfo, HandleRequest()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, TurretAI(), Update(), Enter(), Perpetuum.Zones.NpcSystem.AI, ToActiveAI()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, Modify(), switch(), Create(), ItemPropertyModifier(), if()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToEscortIndustrialDroneAI(), ToRetreatIndustrialDroneAI(), Update()

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, GetValue(), Perpetuum.Zones.Terrains, IAltitudeLayer, GetAltitude(), return()

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionStructureTarget(), Visit_MissionTarget(), Visit_MissionTargetProduction(), Visit_RandomMissionTarget(), Visit_MissionTargetRunsOnZone()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), Exit(), ReturnToHomePosition()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, MissionAdminListAll(), Perpetuum.RequestHandlers.Missions, foreach(), HandleRequest()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, Perpetuum.Services.ProductionEngine.Facilities, using(), catch(), OnPBSStartFacility(), OnPBSStopFacility()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader, Init(), Perpetuum.Items, GetByDefinition()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, ItemUnpacker, Visit(), Perpetuum.Items, Unpack()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Perpetuum.Services.Looting, GetInfos(), Generate(), NullLootGenerator

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, MissionGetOptions(), Perpetuum.RequestHandlers.Missions, HandleRequest(), if()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), MineralScanResultUploadFromItem

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, RandomWalkableOnCircle(), CheckResult(), Perpetuum.Zones.Finders.PositionFinders, GetRandomPos()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, HandleRequest(), PBSFeedableInfo, Perpetuum.RequestHandlers.Zone.PBS, if()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, RealMaxSlotsPerCharacter(), Reprocessor(), ReprocessQuery(), CollectReprocessSession(), if()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, ProductionLineCalibrate(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, if(), ProductionInProgressHandler()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, if(), LimitedBoxContainer, Perpetuum.Containers, AcceptVisitor()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, Perpetuum.RequestHandlers.Corporations, CorporationVoteStart, HandleRequest(), using()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, HandleRequest(), FittingPresetList, SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateBuild(), using()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), GetRifts, if()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneKillNPlants, if()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, HandleRequest(), LoadExtensionCategories(), ExtensionCategoryList(), Perpetuum.RequestHandlers.Extensions

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, ToDictionary(), RemoveFromContainer(), Perpetuum.Services.ItemShop, CheckGlobalLimit(), CreateTargetItem()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, HandleRequest(), CorporationVoteSetTopic, using(), Perpetuum.RequestHandlers.Corporations

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, foreach(), IntrusionEnabler()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule, Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailUsedFolders, if()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, MarketStateRequestHandler(), GetMarketState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, GetNews, HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.33
Nodes (6): Guard.cs, IsInRange(), IsNotNull(), IsTrue(), Open.Nat.Utils, ArgumentNullException()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToSimpleDictionary(), ToDetailedDictionary(), Perpetuum.Services.Mail, MassMail

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository(), Perpetuum.AdminTool.Templates, LoadAllAsync(), while()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, Perpetuum.Modules.ModuleProperties, GetValueByPlantType(), switch(), ApplyEffectModifiers(), CalculateValue()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, catch(), return(), DecorHandler(), SetDecor(), if()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, SparkExtensionsReader, GetAllBySparkID(), foreach(), Perpetuum.Services.Sparks

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, DirectPresenceConfiguration(), PresenceConfiguration(), ToString(), Perpetuum.Zones.NpcSystem.Presences

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Perpetuum.Units, Build(), GetWreckBeamType(), WreckBeamBuilder()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneClearLayer, switch()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders, Find(), CheckResult(), FindClosestWalkable()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetConnectionWeight, using()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), CorporationDocumentCreate

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, AcceptVisitor(), AddProperty(), OnAction(), Perpetuum.Modules, OnError()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, Perpetuum.RequestHandlers, GiftOpen(), HandleRequest(), using()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.33
Nodes (6): SessionID.cs, Perpetuum.Services.Sessions, GetHashCode(), if(), ToString(), int()

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, PollGet, Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, using(), Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionCPRGForge()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, if(), ConnectionSettings, BuildConnectionString(), Perpetuum.AdminTool.Settings

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, HandleRequest(), JumpAnywhere(), using(), Perpetuum.RequestHandlers.Zone

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ProductionDecalibration(), ItemResearchLevelFilter(), Init(), ProductionComponent(), Perpetuum.Services.ProductionEngine

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, foreach(), CompositeLogger(), Perpetuum.Log.Loggers, Log()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), Artifact(), TrainingZoneArtifactReader

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, CommandArgs(), AdminCommandData, Create(), Perpetuum.Services.Channels.ChatCommands

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper(), Perpetuum.Zones.Teleporting, foreach(), GetStrongholdTargets()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, SetupEffect(), AddProperty(), DetectionModule(), Perpetuum.Modules.EffectModules

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, ProductionResearch(), HandleRequest(), using(), Perpetuum.RequestHandlers.Production

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Mails, MailDelete

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, OneTileScannerAmmo, if(), AcceptVisitor()

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, if(), ToDictionary(), UnlockedSpark(), Perpetuum.Services.Sparks

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, HandleMessage(), AffectOutpostStability(), if(), Perpetuum.Services.EventServices.EventProcessors

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, MissionSpotPlace

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, InsertArtifact(), TrainingZoneArtifactRepository, Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, MassMailSend, using(), HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, GetGroupInfos(), CachedTechTreeInfoService(), GetNodes(), Perpetuum.Services.TechTree

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, Update(), Perpetuum.Services.ExtensionService, WasExtensionPointsCheckToday(), GiveExtensionPointsService, DoGiveExtensionPointsToAccounts()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, ArtifactRefresher, Update(), DoRefresh(), Perpetuum.Services

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), if(), Visit()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), SelectActiveRobot()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, Perpetuum.Services.Social, SocialService, if(), GetCharacterSocial()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, WriteLog(), AddLogEntry(), ContainerLogger(), foreach(), if()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, AddEffectModifier(), Perpetuum.Modules.ModuleProperties, CalculateValue(), foreach(), IsRelated()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnCreateBuybackOrdersChanged(), OnAmountChanged(), OnCreateSellOrdersChanged(), Perpetuum.AdminTool.AutoMarket

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.33
Nodes (6): Wallet.cs, OnCommited(), GetBalance(), ToString(), Wallet(), Perpetuum.Wallets

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, if(), DoExtractMinerals(), foreach(), CheckEnablerEffect(), DrillerModule()

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, GetCredit(), CharacterCreditService, SetCredit(), Perpetuum.Accounting.Characters

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, Perpetuum.RequestHandlers, SendReimburseInfo(), if(), HandleRequest()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, Perpetuum.Timers, IsPassed(), if(), GlobalTimer()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, CharacterSetAvatar, if(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, if(), CreatePresence(), foreach(), PresenceManager(), AddPresence()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, ZoneDecorLock, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, Perpetuum.RequestHandlers.Channels, ChannelLeave(), HandleRequest(), if()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, HandleRequest(), Perpetuum.RequestHandlers, foreach(), EpForActivityDailyLog

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, using(), if(), for(), UpdateControlInfoWithinRange(), ProcessCircleHardEdge()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, HandleRequest(), lock(), Perpetuum.RequestHandlers.Trades, TradeRetractOffer()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, HandleRequest(), foreach(), ZoneDisplayMissionRandomPoints(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), StackSelection

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Perpetuum.EntityFramework, if(), Create(), EntityFactory()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, LoadFromGenxy(), PopulatePicks(), RebuildSlots(), if(), foreach()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, SetKeepAlive(), Perpetuum.Network, catch(), fixed()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, Update(), GangInviteService(), Start(), if(), AddInvite()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, foreach(), MarketCleanUp(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, TransportAssignmentSubmit, Perpetuum.RequestHandlers.TransportAssignments, using(), HandleRequest()

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, catch(), Perpetuum.Zones.Effects.ZoneEffects, CreateZoneEffectFromRecord(), GetStaticZoneEffects()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentGiveUp, using(), HandleRequest()

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationPayOut

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, using(), Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLine(), HandleRequest()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, HandleRequest(), ZoneUploadScanResult(), using(), Perpetuum.RequestHandlers.Zone

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, Perpetuum.RequestHandlers, HandleRequest(), RedeemableItemList(), using()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, Perpetuum.RequestHandlers.Standings, ForceStanding(), HandleRequest(), using()

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationVoteDelete

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), ZoneSampleDecorEnvironment

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, HandleRequest(), ZoneDrawDecorEnvironment, using(), Perpetuum.RequestHandlers.Zone

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, GetContainersWithItems(), Container, return(), Perpetuum.Containers, GetOrThrow()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, GetHashCode(), Perpetuum.Items, ToString(), randomQuantity(), ToDictionary()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, PerpetuumException(), LoadItemOrThrow(), if(), LoadItem(), Perpetuum.Items.Helpers

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Gift(), Perpetuum.Items, Open(), LootInfo()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, Perpetuum.AdminTool, OnStartup(), if(), Shutdown()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, Perpetuum.Zones.Training.Reward, Build(), TrainingRewardBuilder(), if()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, Perpetuum.Zones.Terrains.Materials, ToItem(), MaterialInfo, ItemInfo()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, ExtensionReader(), GetEnablerExtensions(), if(), GetAllRaceExtensions(), GetCharacterDefaultExtensions()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, Perpetuum.RequestHandlers.Standings, if(), HandleRequest(), StandingList()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, MailDeleteFolder, Perpetuum.RequestHandlers.Mails, HandleRequest(), using()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, AcceptVisitor(), if(), DirectionalScannerAmmo, Perpetuum.Zones.Scanning.Ammos

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, Perpetuum.RequestHandlers.Gangs, HandleRequest(), if(), GangInfo()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, Perpetuum.RequestHandlers.Intrusion, if(), GetIntrusionSiteInfo, HandleRequest()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarSetName

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, ITechTreeInfoService, GetGroupInfos(), Perpetuum.Services.TechTree, GetNodes()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), MissionArtifactGenerator(), if()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, OnBuild(), ToDictionary(), OnValidate(), Perpetuum.Items.Templates, CreateFromDictionary()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetBaseDeconstruct, using()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, PBSFeedItemsHander, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionCancel()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, TransportAssignmentCancel, Perpetuum.RequestHandlers.TransportAssignments, using(), HandleRequest()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, CustomRiftConfigReader(), if(), Destination(), GetById(), CustomRiftConfig()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetPlayerKiller(), Perpetuum.Services.EventServices.EventMessages, GetMessage(), NpcMessage()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, HandleRequest(), CorporationMemberRoleHistory(), Perpetuum.RequestHandlers.Corporations

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteList

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, ProductionRepairQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, Perpetuum.RequestHandlers.Socials, HandleRequest(), CreateMessageToClient()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, HandleRequest(), ZoneGetBuildings, Perpetuum.RequestHandlers.Zone

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneServerMessage

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Load(), Perpetuum.Bootstrapper.Modules, ZoneRequestHandlersModule

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, ReloadStandingForCharacter(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, Perpetuum.RequestHandlers.AdminTools, GetAccountsWithCharacters(), HandleRequest()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, if(), TryGetPlayer(), GetPlayerByCharacterId(), GetPrimaryLockedTileOrThrow()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, ZoneGetPlantsMode, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockKill

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneMoveUnit()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage, ToXml(), Open.Nat.Upnp.Messages.Requests

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, ResponseMessageBase(), GetNode(), Open.Nat.Upnp

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, GetSpecificPortMappingEntryRequestMessage(), ToXml()

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, GetNext(), Perpetuum.Selectors, ModuloBasedSelector()

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, MissionReloadCache(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionPublicLog

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, GoodiePackList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, Perpetuum.RequestHandlers, HandleRequest(), GetHighScores()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, Perpetuum.Data, DataRecordStepper(), IDataRecordStepper

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, OnCommited(), if(), catch(), Perpetuum.Data

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, AutoMarketRawMaterialsView()

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, ItemDeployerHelper(), GetDeployerItemDefinition(), Perpetuum.Deployers

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGeneratorFactory, Create()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), GetResearchLevels()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, WriteLog(), ReturnToHomePosition(), AttackCombatDroneAI(), if()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, Perpetuum.Services.ProductionEngine, NextRoundProduction(), DoNextRound()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, MaxTargetingRangeProperty(), CalculateValue()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, Perpetuum.RequestHandlers.Characters, CharacterClearHomeBase, HandleRequest()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, Perpetuum.RequestHandlers.Zone, TeleportToZoneObject, HandleRequest()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelSetTopic()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, HandleRequest(), Perpetuum.RequestHandlers, TeleportList()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, ChannelGlobalMute, HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, foreach(), if(), Perpetuum

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Cell(), Perpetuum.Collections.Spatial, ToString()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Perpetuum.Robots.EquipmentSets, Init(), GetSetIdsForDefinition(), GetThresholds()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, _onSubscribe(), Perpetuum.Reactive, AnonymousObservable()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, CharacterSetMoodMessage, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, CharacterSetBlockTrades, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, CharacterSetCredit, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, HandleRequest(), CharacterSetHomeBase, Perpetuum.RequestHandlers.Characters

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, SendPackets(), Perpetuum.Zones, foreach()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, foreach(), GetZone(), ContainsZone(), if()

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCreateGarder

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGetMutedCharacters

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, HandleRequest(), AllianceGetMyInfo, Perpetuum.RequestHandlers

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, CharacterCorrectNick(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, HandleRequest(), CreateNewCharacter(), _characterFactory(), Perpetuum.RequestHandlers.Characters

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, Perpetuum.RequestHandlers.Channels, ChannelKick(), HandleRequest()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, foreach(), if(), DrawEntriesOnBitmap(), DrawAllTargetsOnZone()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, return(), if(), SetWithAbsoluteExpiration(), Set()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, Perpetuum.Modules, if(), GetModifiers(), Init()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DisplaySpots(), DrawResultOnBitmap(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, Perpetuum.Zones.NpcSystem.AI, InitSelector(), SentryTurretCombatAI()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, IInterzonePresenceConfigurationReader, GetAll()

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Update(), Enter(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, ZoneUpdateStructure, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, PBSEventArgs(), Perpetuum.Zones.PBS, NodeAttackedEventArgs()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, IConverter, Convert(), Perpetuum.Converters

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, Perpetuum.Services.Social, GetCharacterSocial(), ISocialService

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, SendOnlineStateToFriends(), FilterWhoBlockedMe(), Perpetuum.Services.Social

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, IConvertible, ConvertTo()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, ZonePBSTest, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockNew()

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, EPBoost, Perpetuum.Items, Activate()

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, Perpetuum.Zones.PunchBags, PunchBag, ToDictionary()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers(), Perpetuum.Items, GetPropertyModifiers()

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.40
Nodes (5): Effect.cs, OnRemoved(), foreach(), Effect(), if()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, MailList, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, ProductionSetInsurance, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetState()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailNewCount

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, Perpetuum.RequestHandlers.Mails, MassMailList, HandleRequest()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, ProductionForceEnd(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, Perpetuum.RequestHandlers.Gangs, using(), PerpetuumException(), HandleRequest()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, Perpetuum.RequestHandlers, GetMyHighScores(), HandleRequest()

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, GetEnums, Perpetuum.RequestHandlers, HandleRequest()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, MailSend, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, using()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, IPlantHarvester, HarvestPlant()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, LockingTimeProperty(), CalculateValue()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor(), OreLayer()

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, foreach(), CountPlants(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, if(), WriteMiningLogToSql(), foreach(), MiningLogHandler()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, AddToDictionary(), TransferToConnections(), Perpetuum.Zones.PBS, ICorePumpHandler

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, IArtifactLootGenerator, Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, CalculateValue(), Perpetuum.Items, InfoProperty()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, PropertyModifierCollection(), Combine(), Perpetuum.Items.Extensions

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Update(), Perpetuum.Services.RiftSystem, IRiftManager

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, CheckAccess(), Visit(), if(), ContainerAccessChecker()

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Perpetuum.Services.ProductionEngine, Factory(), if(), Collect()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, if(), ToDictionary(), IsEnoughCapacity(), GetCapacityInfo()

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, Perpetuum.Services.Sparks, ISparkExtensionsReader, GetAllBySparkID()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, StandingLogEntry, ToDictionary(), Perpetuum.Services.Standing

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, HandleRequest(), CorporationTransactionHistory, Perpetuum.RequestHandlers.Corporations

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, GetTradeInfo(), ToDictionary(), Perpetuum.Services.Trading, ItemTradeInfoBuilder

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, NotOfTypeHolder(), GetEnumerator(), foreach(), if()

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorArmorMaxProperty()

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Sparks

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, GeoScannerAmmo(), Perpetuum.Zones.Scanning.Ammos, CalculateValue(), AddProperty()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, return(), AddIndustrialValue(), CompareTo(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Start(), Perpetuum.Zones.Movements, foreach(), Update()

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, ProductionCPRGInfo(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, HandleRequest(), ZoneGetQueueInfo, Perpetuum.RequestHandlers.Zone

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, ZoneEntityChangeState, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, ZoneDebugLOS, HandleRequest(), Perpetuum.RequestHandlers

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetPlantSpeed

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, HandleRequest(), ChannelGetBannedMembers(), Perpetuum.RequestHandlers.Channels

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach(), GetJoinChannelData()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, ChannelJoin(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterForceDeselect()

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, SparkList()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.40
Nodes (5): Behavior.cs, Behavior(), NeutralBehavior(), PassiveBehavior(), RemoteControlledDroneBehavior()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, TriggerMissionStructure, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationData(), LoadFromClone(), Perpetuum.AdminTool.NewRobot

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.40
Nodes (5): Turret.cs, Turret(), LockHostile(), IsHostile(), if()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, FlockConfiguration(), ToString()

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, DistortionMultiplier(), Perpetuum.Services.ProductionEngine, ProductionDecalibration()

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), ZoneDisplayMissionSpots()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, ZoneDecorAdd(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, if(), Open.Nat.Upnp, UpnpNatDeviceInfo()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, ToDictionary(), SparkExtension, Perpetuum.Services.Sparks

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, SocialGetMyList, Perpetuum.RequestHandlers.Socials, HandleRequest()

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, Perpetuum.Services.ProductionEngine, ToDictionary(), ItemResearchLevel

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, ProductionLineList(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, GetAvailablePoints(), Perpetuum.Services.TechTree, UpdatePoints(), AddAvailablePointsToDictionary()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, Perpetuum.Services.EventServices.EventMessages, SpawnPortalMessage(), ToString()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, using(), OnGathererMaterial(), foreach(), GenerateHeat()

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarRentPrice

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, Perpetuum.Services.Daytime, IGameTimeService, GetCurrentDayTime()

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, Perpetuum.Services.HighScores, ToDictionary(), HighScore()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, foreach(), GiveExtensionPointsToAccounts(), if(), InformAffectedCharacters()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, foreach(), if(), GetResearchLevel(), GetCalibrationDefault()

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, HandleRequest(), Perpetuum.RequestHandlers, ItemCount()

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, ZoneSetPlantsMode, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, GetAllRewards(), Perpetuum.Zones.Training.Reward, ITrainingRewardRepository

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, ZoneRemoveObject(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, Open.Nat.Upnp.Messages.Responses, GetExternalIPAddressResponseMessage(), if()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, ToDictionary(), Perpetuum.Services.Sparks.Teleports, SparkTeleport

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Perpetuum.Services.Sessions, ISessionManager, Get(), Contains()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, ToDictionary(), Points(), Perpetuum.Services.TechTree

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionListAgents()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, if(), Perpetuum.RequestHandlers, foreach(), HandleRequest()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionFacilityOnOff()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, HandleRequest(), Perpetuum.RequestHandlers, PBSGetLog

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, DeleteById(), IFittingPresetRepository, Perpetuum.Robots.Fitting

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, CalculateValue(), RemoteCommandTranslatorMiningAmountProperty(), Perpetuum.Modules.ModuleProperties

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Build(), Perpetuum.Builders, IBuilder

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, HandleRequest_old(), using(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, GetLineOfSight(), Perpetuum.Units, IUnitVisibility

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, EffectInfo(), ToDictionary(), Perpetuum.Zones.Effects

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, ExtensionPrerequireList(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Load(), IntrusionsModule, Perpetuum.Bootstrapper.Modules

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Load(), SeasonModule, Perpetuum.Bootstrapper.Modules

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, StandingHistory(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, HandleRequest(), AccountGetTransactionHistory(), Perpetuum.RequestHandlers

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, Perpetuum.Zones.Intrusion, SAPInfo(), ToString()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, if(), SendProgressToPlayer(), SiegeItem(), SpecimenProcessingSAP()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, AccountList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationListApplications

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, CorporationLogHistory, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, HandleRequest(), CorporationListMyApplications, Perpetuum.RequestHandlers.Corporations

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, ZoneListPresences, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, ZoneSwitchDegrade, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentRunning

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetQueueLength

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterGetNote

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, Perpetuum.RequestHandlers.Characters, CharacterDeselect(), HandleRequest()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.40
Nodes (5): Observer.cs, Create(), OnCompleted(), OnDispose(), OnNext()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, HandleRequest(), TransportAssignmentLog, Perpetuum.RequestHandlers.TransportAssignments

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, Perpetuum.AdminTool.Common, CreateInstanceCore(), BindingProxy

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, ServerMessage, Perpetuum.RequestHandlers, HandleRequest()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, ICoreRecharger, Perpetuum.Units, RechargeCore()

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, TradeCancel(), HandleRequest(), Perpetuum.RequestHandlers.Trades

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, HandleRequest(), ProductionGetInsurance, Perpetuum.RequestHandlers.Production

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, YellowPagesDelete(), Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, BuildPacket(), VisitUnitLock(), VisitLock(), Perpetuum.Zones.Locking

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, Perpetuum.RequestHandlers, HandleRequest(), AllianceGetDefaults()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationRoleHistory()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, TryAdd(), OnPropertyChanged(), catch(), if()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, QuadTreeItem(), Remove(), Perpetuum.Collections.Spatial

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, GetCommandByText(), Commands(), Perpetuum

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, IIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), AutoActivatedTypesModule

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, CorporationCancelLeave(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), CharactersOnline()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationNameHistory

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, ChannelBan(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, ServerShutDownCancel(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, if(), LookUpContainerForMissionDeliverItems(), foreach(), DeliverMissionByTargetList()

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, HandleRequest(), SystemInfo, Perpetuum.RequestHandlers

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, HandleRequest(), CharacterGetMyProfile, Perpetuum.RequestHandlers.Characters

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, Perpetuum.RequestHandlers, PerpetuumException(), using(), HandleRequest()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, Perpetuum.RequestHandlers, ZoneSelfDestruct(), HandleRequest()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, HandleRequest(), CharacterForceDisconnect(), Perpetuum.RequestHandlers.Characters

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, Perpetuum.RequestHandlers.Zone, UseItem, HandleRequest()

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, IFlockConfigurationRepository, Perpetuum.Zones.NpcSystem.Flocks, GetAllByPresence()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, OnPropertyChanging(), CalculateArmorByPercentage(), Perpetuum.Units.UnitProperties, CalculateValue()

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, IRandomFlockSelector, SelectRandomFlockByPresence(), Perpetuum.Zones.NpcSystem.Presences

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.PBS, PBSDeployer()

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRent, HandleRequest()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, ChangeSessionPassword()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, HandleRequest(), ProductionComponentsList(), Perpetuum.RequestHandlers.Production

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, FreshNewsCount, HandleRequest(), Perpetuum.RequestHandlers

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentUnmonitor

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCharacterInvite()

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, Perpetuum.Groups.Gangs, IsMember(), if()

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, Perpetuum.RequestHandlers.Characters, CharacterGetZoneInfo, HandleRequest()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.40
Nodes (5): Chat.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), catch()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionListRunning()

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, ToDictionary(), MarketTaxChangeLogEvent(), Perpetuum.Services.MarketEngine

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, MarketGetAveragePrices, HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, MissionData(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, DeleteByID(), Perpetuum.Items.Templates, IRobotTemplateRepository

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, PseudoThreatManager(), lock(), foreach(), CleanExpiredThreats()

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnBuild(), OnValidate(), ItemTemplate(), if()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, foreach(), if(), Perpetuum.Items.Templates, OnBuild()

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.40
Nodes (5): IState.cs, AnonymousState(), Enter(), Exit(), Update()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, ComputeChanges(), ComputeDeleteChanges(), StringEqualsNullSafe(), Perpetuum.AdminTool.Editing

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, AddRobotTemplateMergeAsync(), if(), foreach(), AddChassisBonusAsync()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, Perpetuum.RequestHandlers.Extensions, ExtensionLearntList, HandleRequest()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, CorporationBulletinDetails(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, catch(), if(), foreach(), SetStatus()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinDelete()

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinList()

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionStabilityLog()

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, GetCommands, HandleRequest(), Perpetuum.RequestHandlers

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEffects()

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Perpetuum.Builders, Build(), ProxyBuilder()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, HandleRequest(), ExtensionGetAvailablePoints(), Perpetuum.RequestHandlers.Extensions

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Perpetuum.Zones.Terrains, Stop(), Factory(), Update()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.40
Nodes (5): MappingException.cs, Open.Nat.Exceptions, ArgumentNullException(), if(), GetObjectData()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, Generate(), IMineralNodeGenerator

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, Perpetuum.Zones.Locking.Locks, TerrainLockParametersPacketBuilder(), Build()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, Perpetuum.RequestHandlers, HandleRequest(), EPBonusEvent()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationInfo, HandleRequest()

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarListOnBase

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, for(), MineralDistance(), MineralExtractor(), if()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketTradeListView(), OnAddItemClick()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, if(), Perpetuum.EntityFramework, Clear(), OnPropertyChanging()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, SendStateToClient(), if(), ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, ToInsertString(), Remove(), return(), Perpetuum

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, EpForActivityLogger, Perpetuum.Accounting, BuildCommand()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, return(), Perpetuum, for()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetCharacter(), SetInvolvedCharacter(), Perpetuum.Accounting.Characters

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, Roll(), PinToString(), Perpetuum.Services.Looting

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, HandleRequest(), ZoneEnvironmentDescriptionList, Perpetuum.RequestHandlers.Zone

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, HandleRequest(), GetStandingForDefaultCorporations(), Perpetuum.RequestHandlers.Standings

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, SafeSpawnPoint, ToDictionary(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, ISapAttackersRepository, CreateSapAttackersSpawn(), Perpetuum.Zones.NpcSystem.SapAttackers

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, foreach(), catch(), if(), OnIsLoadingChanged()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, SignIn(), LoadAccount(), Perpetuum.RequestHandlers

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, CharacterSettingsSet, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, HandleRequest(), switch(), SocialFriendRequest, Perpetuum.RequestHandlers.Socials

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, LoadAccount(), SignInRequestHandler(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), NullArtifactGenerator

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, DefaultLogEventFormatter, Format(), Perpetuum.Log.Formatters, switch()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NpcReinforcements(), GetNextPresence(), NotImplementedException(), for()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetMyItems()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCleanObstacleBlocking

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, Perpetuum.Accounting.Characters, ToDictionary(), CharacterProfile

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, Perpetuum.RequestHandlers.Markets, MarketGlobalAveragePrices(), HandleRequest()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, if(), Reset(), Perpetuum.Timers, Update()

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, MassMailNewCount, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, HandleRequest(), IntrusionSetPauseTime, Perpetuum.RequestHandlers.Intrusion

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, TagHelper, if(), Perpetuum.Units

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, SendInfoToCorporation(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesGet()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, ProductionSpawnComponents(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, GetAllByAccount(), ICharacterProfileRepository, Perpetuum.Accounting.Characters

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, IEntityVisitor, Visit(), Perpetuum.EntityFramework

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldStealthEffectGeneratorDeployer()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, CreateDeployableItem(), FieldEccmEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, CollectEnvironmentFromPosition(), for(), ZoneEnvironmentHandler(), if()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, OnRepair(), switch(), if(), OnAction()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, GetDistances, HandleRequest()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, Perpetuum.RequestHandlers.Channels, ChannelMyList(), HandleRequest()

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, HandleRequest(), ExtensionGetAll(), Perpetuum.RequestHandlers.Extensions

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, FleeAI(), foreach(), StartRetreatPath(), if()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, PBSMiningTower, Perpetuum.Zones.PBS.EffectNodes, FeedWithItems()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, DeleteMineralNode(), Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.40
Nodes (5): Creature.cs, if(), SelectOptimalLockIndustrialTargetFor(), OnUnitTileChanged(), UpdateVisibility()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentContainerInfo

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinEntry()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Load(), MtProductsModule, Perpetuum.Bootstrapper.Modules

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ChannelTypesModule

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), EffectsModule

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, CharacterListNpcDeath, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Load(), PbsModule, Perpetuum.Bootstrapper.Modules

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Load(), MissionsModule, Perpetuum.Bootstrapper.Modules

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, HandleRequest(), CharacterRemoveFromCache, Perpetuum.RequestHandlers.Characters

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, using(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, Perpetuum.AdminTool.NewRobot, StripPartRefKeys(), Build(), RawSqlChange()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, Perpetuum.AdminTool.Packages, LoadPackageItemsAsync(), LoadSeasonUsageAsync(), LoadAllPackagesAsync()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, OnTargetScanned(), OnAction(), if(), GetProbability()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Update(), Perpetuum.Host, Stop(), if()

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, ZoneRequest(), Request, Perpetuum.Host.Requests

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Log(), NullLogger, Perpetuum.Log.Loggers

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, GetByPresence(), IRandomFlockReader, Perpetuum.Zones.NpcSystem.Presences

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, foreach(), Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot(), ArtifactLootItems()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, IArtifactGenerator, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts()

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, using(), if(), while(), NewItemRepository()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, HandleRequest(), SparkTeleportList(), Perpetuum.RequestHandlers.Sparks

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, GetNonPersistentArtifactIds(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), foreach()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, WriteLog(), Exit(), ToInactiveAI(), AttackHostile()

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, catch(), if(), FreeRoamingPathFinder(), Node()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, ConsoleLogger(), Log(), Perpetuum.Log.Loggers

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, Perpetuum.Host.Requests, IZoneRequest, IRequest

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.40
Nodes (5): Trade.cs, TransferCredit(), if(), Trade(), foreach()

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, ExtensionGetPointParameters(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, TransportAssignmentList, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, HandleRequest(), ProductionRefineQuery(), Perpetuum.RequestHandlers.Production

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, ISmartCreatureGroup, Perpetuum.Zones.NpcSystem.Flocks, AddDebugInfoToDictionary()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, OnSelectedPickItemChanged(), if(), Perpetuum.AdminTool.Packages

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, Execute(), SaveMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, NormalRoamingPathFinder(), Node(), return(), if()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, if(), GetSuppliedItem(), foreach(), ItemSupply()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, Perpetuum.RequestHandlers.Extensions, using(), Extension(), HandleRequest()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, CategoryFlagsNode, ContainsOrEquals(), ParentOf(), Perpetuum.AdminTool.Entities

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, Perpetuum.Units, UnitUpdatePacketBuilder(), Build()

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, return(), catch(), Perpetuum.AdminTool.Data

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, ILayerAction, Execute()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, CreateSparkFromRecord(), Perpetuum.Services.Sparks, foreach(), Get()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, Perpetuum.Accounting, ToDictionary(), EpForActivityLogEvent()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, GetDecalibration(), Perpetuum.Services.ProductionEngine, IProductionDataAccess

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, NotifyClient(), foreach(), if(), SetPauseInFacility()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, Perpetuum.Services.MissionEngine, for(), catch(), TestOne()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, OnBuild(), Perpetuum.Items.Templates, OnValidate(), Create()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, Perpetuum.Items.Ammos, CalculateValue(), AmmoProperty()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, AccountEpForActivityHistory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, Perpetuum.Zones.PBS, ConsumeAmmo(), if(), OnAction()

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, using(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, UseItem(), IUsableItem, Perpetuum.Zones

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, GetByLevel(), if(), BuildConstructionAmmoLoot(), return()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, Perpetuum.Services.EventServices.EventMessages, EventMessageSimple(), GetMessage()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, HandleRequest(), ProductionServerInfo(), Perpetuum.RequestHandlers.Production

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, DrawRamp(), foreach(), if(), for()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, Perpetuum.Services.Weather, CreateUpdatePacket(), Update(), getWeatherState()

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, ToArea(), Contains(), Diagonal(), Position()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, CharacterTransactionHistory, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, CorporationAcceptApplication, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentList

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, WriteHarvestLogToSql(), HarvestLogHandler(), foreach(), if()

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarClose(), HandleRequest()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarLogList

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, ExtensionPoints, Perpetuum.Services.ExtensionService, GetNominalExtensionPoints()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, GameTimeObserver(), OnNext(), Perpetuum.Services.Daytime

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceQuery()

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers, using()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, CorporationApply(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, Perpetuum.RequestHandlers.AdminTools, ServerInfoGet(), HandleRequest()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, ServerInfoSet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelListAll()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, ProductionFacilityInfo(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Perpetuum.Services.EventServices, Upsert(), IDiscordPinStateRepository

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, HandleRequest(), ProductionFacilityDescription(), Perpetuum.RequestHandlers.Production

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelList()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, HandleRequest(), ProductionCPRGForgeQuery(), Perpetuum.RequestHandlers.Production

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketSetState()

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, HandleRequest(), ProximityProbeList(), Perpetuum.RequestHandlers

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, EconomyRepository(), if(), return(), using()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningAmmoModifier(), MiningCycleTimeModifierProperty(), MiningAmmo(), if()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, CreateDeployableItem(), ProximityProbeDeployer(), Perpetuum.Zones.ProximityProbes

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.40
Nodes (5): Hostile.cs, return(), Perpetuum.Zones.NpcSystem.ThreatManaging, AddThreat(), CompareTo()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, Perpetuum.Zones.PBS, HandlePBSEvent(), IPBSEventHandler

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, LiquidLayer(), AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, ChannelSetMemberRole(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, Perpetuum.Zones.Effects, NoxEffect, GetTargets()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, if(), foreach(), Perpetuum.Data

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, EnqueueAccount(), ILoginQueueService, Perpetuum.Services.Relay

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, Perpetuum, catch(), GetDictionary(), ICustomDictionary

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules, CreateAndConfigureRcu(), if()

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, GetCallStack(), Perpetuum, if()

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, if(), Perpetuum.Modules, SetupEffect(), CreateAndConfigureRcu()

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Perpetuum.Zones.Artifacts.Scanners, Scan(), IArtifactScanner

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, BlobEmitterUnit, Perpetuum.Zones.Blobs.BlobEmitters, OnUpdate()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, foreach(), Perpetuum.Zones.Artifacts.Repositories, switch(), GetArtifacts()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, Perpetuum.Zones.CombatLogs, GetUnitInfo(), CombatLogHelper()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, CorporationBulletinStart(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, CorporationDocumentConfig(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, RequestHandlersModule, Load()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, ToDictionary(), Perpetuum.Groups.Alliances, AllianceDescription

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, if(), return(), Perpetuum

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), IZoneUnitReader

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, ZoneCreateIsland, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, GetIntrusionLog(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.40
Nodes (5): Mill.cs, return(), foreach(), EndMassProduction(), if()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, OnIsLoadingChanged(), OnPropertyChanged(), TotalOut(), foreach()

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, Perpetuum.IDGenerators, GetNextID(), LongIDGenerator

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Find(), IFinder, Perpetuum

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, IMessage, Perpetuum, ToBytes()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.40
Nodes (5): IntRange.cs, Perpetuum, if(), GetHashCode(), return()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, PerpetuumException(), GetAll(), VolunteerCEORepository(), if()

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, AccountCreditHandler(), ProcessCreditQueue(), ProcessCreditPayments(), if()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, Perpetuum, CombineHashCodes(), return()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Post(), Perpetuum.Network, using()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, AccountTransactionLogger, BuildCommand(), Perpetuum.Accounting

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, OnProcessOutputPacketData(), for(), Perpetuum.Network, OnProcessReceivedRawData()

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, IntIDGenerator(), Perpetuum.IDGenerators, GetNextID()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, IArgument, Perpetuum, Check()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, Perpetuum.Collections, GetRandom(), WeightedCollection, Add()

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, Perpetuum.AdminTool.Editing, ToSql(), RawSqlChange()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, ICombatLogSaver, Perpetuum.Zones.CombatLogs, Save()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader()

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketListFacilities()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, CreatePortMappingRequestMessage(), ToXml()

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsHostile(), IsCommandBotPrimaryLock(), CombatDrone(), if()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, IZoneEffectRepository, GetZoneEffects(), Perpetuum.Zones.Effects.ZoneEffects

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, IsPresenceInSpawningState(), Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition(), Update()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, AcceptVisitor(), OnAction(), AddProperty(), Perpetuum.Modules

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, GetExpiredVolunteers(), VolunteerCEOService(), if(), SendVolunteerStatusToMembers()

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, OnAction(), SiegeHackModule(), Perpetuum.Modules

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, ExplosionRadiusProperty(), AddProperty(), MissileWeaponModule(), if()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, ILoggerCache, Perpetuum, LoggerCache()

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, ProductionInsuranceList, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketItemList()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, MtProductPriceList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, UnitOptionalProperty(), PropertyOnPropertyChanged(), Perpetuum.Units

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, Perpetuum.RequestHandlers.TechTree, TechTreeInfo(), HandleRequest()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationInfoFlushCache

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, Perpetuum.AdminTool.Editing, ChangeApplier(), ExecuteAsync()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, Perpetuum.Zones.NpcSystem, GetEpForNpc(), if()

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, ToString(), IndustrialValue()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Create(), Perpetuum.Zones.Scanning.Results, foreach(), Build()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, ToMaterialType(), GetName(), Perpetuum.Zones.Terrains.Materials

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), CheckTradersAndThrowIfFailed()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, Perpetuum.RequestHandlers.Zone, AlarmStart, HandleRequest()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentListContent, HandleRequest()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, DeleteById(), GetAll(), Get(), CreateRobotFittingPresetFromRecord()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator, Perpetuum.Robots.EquipmentSets, Compute()

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, if(), return(), Perpetuum

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, BeamPacketBuilder(), Build(), Perpetuum.Zones.Beams

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, InitSelector(), Perpetuum.Zones.NpcSystem.AI, SetPrimaryDwellTime(), Update()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Terrain, GetMaterialLayer(), GetLayerByType(), Perpetuum.Zones.Terrains

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, EffectModule(), OnApplyingEffect(), SetupEffect(), if()

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, SetupEffect(), if(), Perpetuum.Modules.EffectModules, AcceptVisitor()

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, Perpetuum.RequestHandlers, HandleRequest(), RelayClose()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, if(), OnUpdating(), for(), Perpetuum.Zones.Terrains

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, Perpetuum.RequestHandlers, RelayOpen(), HandleRequest()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Build(), GetOrThrow(), Perpetuum.Robots, Robot

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, Perpetuum.Services.MarketEngine, IMarketRobotPriceWriter, WriteRobotPrices()

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), using(), foreach()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, Perpetuum.RequestHandlers.Production, ProductionResearchQuery(), HandleRequest()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, Open.Nat.Upnp.Messages.Requests, GetGenericPortMappingEntry(), ToXml()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage(), Open.Nat.Upnp.Messages.Requests, ToXml()

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, Perpetuum.AdminTool.ViewModels, EconomyMoneySupplyViewModel(), RefreshAsync(), CanRefresh()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentMonitor

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Paint(), Perpetuum.Items, Activate()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, ISelector, GetNext(), Perpetuum.Selectors

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, Perpetuum.Services.ProductionEngine, ToDictionary(), ProductionItemInfo()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ToString(), ProductionRefreshInfo, Perpetuum.Services.ProductionEngine

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, SendUpdateToOwner(), if(), CheckParentRobot(), CheckParentRobotAndThrowIfFailed()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Log(), ILogger, Perpetuum.Log

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity, Perpetuum.AdminTool.Templates, EntityAttributeFlags()

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, if(), Perpetuum, while()

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, ILogEventFormatter, Format(), Perpetuum.Log

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, SendHighScoreToPlayer(), CreateHighScoreFromRecord(), HighScore(), if()

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Perpetuum.Log.Loggers, Log(), Dispose(), BufferedLogger()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, InsurancePrice, Perpetuum.Services.Insurance, ToDictionary()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, ToDictionary(), Perpetuum.Groups.Corporations, CorporationMember

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, ProductionPrototypeQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, Perpetuum.RequestHandlers.Production, ProductionReprocessQuery(), HandleRequest()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, ServerShutDown(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, HandleRequest(), SetMaxUserCount(), Perpetuum.RequestHandlers

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, using(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), SendRobotTemplateListWhenTransactionCompleted()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, AllianceRoleHistory, HandleRequest(), Perpetuum.RequestHandlers

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, Perpetuum.Units.UnitProperties, ArmorMaxProperty(), OnAfterPropertyChanging()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, using(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, DetectionStrengthProperty(), CalculateValue(), Perpetuum.Units.UnitProperties

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, CharacterCorporationHistory, Perpetuum.RequestHandlers, HandleRequest()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, HandleRequest(), MissionGetSupply, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, ChannelTalk(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, IDynamicProperty, Perpetuum.EntityFramework, Clear()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, while(), BuildRoots(), Perpetuum.AdminTool.Entities, if()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, ServerShutDownState(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, Perpetuum.RequestHandlers.TechTree, HandleRequest(), using(), foreach()

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, HandleRequest(), GetStabilityBonusThresholds, Perpetuum.RequestHandlers.Intrusion

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Perpetuum.RequestHandlers, Quit, HandleRequest()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, HandleRequest(), Perpetuum.RequestHandlers, MineralScanResultList

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, HandleRequest(), NewsCategory(), Perpetuum.RequestHandlers

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketTaxLogList

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelSetPassword()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, ChannelRemoveBan(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, foreach(), GetDecalibration(), if(), ProductionDataAccess()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, if(), GetWithItems(), GetFromStructure(), ContainerHelper()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, SendMail(), SendWelcomeMail(), MailEventReport(), if()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, DoSelectNpcsFromPool(), CreateAndAddFlock(), if(), DoStrictDefinitionFlocks()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, if(), Perpetuum.AdminTool.NewRobot, LoadChassisBonusesAsync(), RobotTemplateRelationData()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, PBSEgg(), SetStartCore(), if(), DoSummon()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, IfNotExistsInsert(), Perpetuum.AdminTool.Export, DeclareIdVar()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, ToDictionary(), Perpetuum.Services.TechTree, TechTreeGroupInfo

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, IsDefinitionMatching(), MissionEventInfo(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, Perpetuum.Zones.Environments, EntityEnvironmentDescription(), ConvertTilesToList(), LoadEnvironmentSql()

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService, Update(), Perpetuum.Services.ExtensionService

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, Perpetuum.Zones.Environments, EntityEnvironmentDescription, ToDictionary()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, BaseGetOwnershipInfo

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, DecorCategoryList, HandleRequest(), Perpetuum.RequestHandlers

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, Perpetuum.Threading, AnonymousDisposable(), _dispose()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Add(), LazyDictionary(), Remove(), GetEnumerator()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), catch(), TimeoutException(), ArgumentOutOfRangeException()

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, IPendingChange, ToSql(), Perpetuum.AdminTool.Editing

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, public(), CloneExtendedData, Perpetuum.AdminTool.NewItem

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, Perpetuum.RequestHandlers.Corporations, CorporationGetReputation(), HandleRequest()

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationGetMyInfo, HandleRequest()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, HandleRequest(), IntrusionGetPauseTime, Perpetuum.RequestHandlers.Intrusion

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, Perpetuum.Zones, GetAlliedTurretsByPlayers(), GetGangMembersByGangId(), foreach()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, HasFreeSlot(), DeselectCharacter(), Perpetuum.Services.Sessions

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, ToDictionary(), Perpetuum.Groups.Corporations, CorporationAlias()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, AccountTransactionLogEvent(), ToDictionary(), Perpetuum.Accounting

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetContainer(), SetItem(), SetCorporation(), SetInvolvedCorporation()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, _onRollback(), _onCompleted(), AnonymousEnlistmentNotification(), Create()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, ToDictionary(), CorporationApplication(), GetAllByCorporation(), ConvertTo()

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, ExpiringLosHolder(), Perpetuum.Units

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged()

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Encode(), Open.Nat.Upnp.Messages

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSGetNetwork, HandleRequest()

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, Perpetuum.Units, CoreRecharger, NullCoreRecharger

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, ShiftedConsumerTimer(), IsPassed(), action()

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, for(), while(), if()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, DynamicCalibrationTemplate()

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, ModuleTemplate(), if(), Create()

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, if(), MissionFilter(), foreach()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, if(), OnRemoveStatClick(), OnPickAttributeClick()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockInfo

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketOrdersView()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, Perpetuum.Zones, PvpZone()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, if(), ZoneMissionInProgress(), switch()

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledDroneBehavior()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, if(), foreach(), ActiveAI()

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, if(), PBSReactor(), AddReactorInfo()

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, ApplyEffectToTargets(), SetupEffect(), if()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, SetGroundTypeWithCircle(), for(), if()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, foreach(), catch(), OnIsLoadingChanged()

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, AddError(), Dispose(), Perpetuum.Items

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, ConfirmRetreat(), AddProperty(), if()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, catch(), ReloadAsync(), if()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.50
Nodes (4): IntRange.cs, Equals(), ToString(), IntRange()

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, CorePumpHandler(), foreach(), if()

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow, Perpetuum.AdminTool.AutoMarket

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, if(), Equals(), DateTimeRange()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, Open.Nat.EventArgs, DeviceEventArgs()

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, foreach(), ExtensionRemoveLevel(), if()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, DiscordPinnableMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, if(), return(), HybridRobotBuilder()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, GetAffectedTargetsRecursively(), if(), ScorcherModule()

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ApplyEffectModifiers(), ModuleProperty(), if()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, QuadTree(), Add(), if()

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, if(), HomingAI(), WriteLog()

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, RebuildAmmoPicks(), if(), foreach()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, OnSelectedEquipmentSetChanged(), OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, ICharacterTransactionLogger, Perpetuum.Accounting.Characters

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, WriteToStream(), Perpetuum.Units, TryGetOptionalPropertiesForLooting()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, LoadFromDb(), if(), CharacterSocial()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, if(), CustomDictionary(), foreach()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, if(), Equals(), CellCoord()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, SeasonRepository(), if(), SendMessageToAll()

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, StationaryCombatAI(), FindHostiles(), if()

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, DirectMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, Perpetuum.Services.Seasons, ActivityEvent()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Update(), SupportModuleActivator(), Perpetuum.Zones.NpcSystem.AI

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Generate(), Perpetuum.Services.MissionEngine.MissionStructures, MissionStructureNameGenerator

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, for(), if(), RandomWalkableAroundPositionFinder()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, Perpetuum.AdminTool.Seasons, TodaysDailyObjectiveRow()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Markets

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, MobileWorldTeleport(), CheckDeploymentAndThrow(), if()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, PerpetuumException(), ExtensionResetCharacter(), if()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, Visit(), ProductionComponentCollector(), CollectProductionComponents()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, YellowPagesSearch, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, Perpetuum.AdminTool.AutoMarket, OnParamValueChanged()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem, Perpetuum.AdminTool.AutoMarket

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, ItemPropertyModifier(), if(), InterlockedAddWithOverflowCheck()

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, EntityAggregateServices, Perpetuum.Bootstrapper

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, RobotInventoryTemplate(), Create(), OnValidate()

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, foreach(), RobotTemplate(), if()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, UpdateUnitVisibility(), OnUnitVisibilityUpdated(), if()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, ZoneCheckRoaming, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, DiscoveryResponseMessage(), Open.Nat.Upnp

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, foreach(), if(), return()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, IEntityServices, IEntityFactory, Perpetuum.EntityFramework

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.50
Nodes (4): Wallet.cs, SetBalance(), OnBalanceUpdating(), if()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, GetStandingServerEntityToPlayerHierarchy(), SendStandingToDefaultCorps(), if()

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, TrainingZone(), Perpetuum.Zones

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, IsOnline(), GetByCharacter(), GetByAccount()

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, IWallet, Perpetuum.Wallets

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): SessionID.cs, Equals(), SessionID(), New()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, IAccountWallet, Perpetuum.Accounting

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, IRobotTemplateReader, Perpetuum.Items.Templates

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, OnSpawned(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IsInRange()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, SparkTeleportDevice, Perpetuum.Items

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, Perpetuum.AdminTool.Common, PresencePickItem

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.50
Nodes (4): Logger.cs, Info(), Warning(), Log()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, if(), foreach(), RobotComponentTemplate()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, if(), OnStateChange(), EnvironmentalEffectHandler()

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, OnPropertyChanged(), ToString(), DynamicProperty()

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, foreach(), while(), if()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, Flush(), if(), OnFlushing()

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, PBSSetOnline, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, Perpetuum.Zones.Blobs, IBlobableUnit

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, SteamListAccounts(), if(), CreateNewSteamAccount()

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, NPCCheckCondition

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyCorporationWealthRow

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, RefreshCurrentDayTime(), SendDayTimeNotification(), GameTimeService()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, Perpetuum.AdminTool.Economy, LabelMeta()

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, EconomySnapshotRow, Perpetuum.AdminTool.Economy

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), ApplyEffectModifiers()

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, if(), AddEffectModifier(), HarvestingAmountModifierProperty()

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, Perpetuum.Zones.NpcSystem.Presences, INotifyPresenceExpired

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitLayer(), VisitOreLayer(), VisitMineralLayer()

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, BuildInsert(), RawSqlChange(), if()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, ItemShopEntry(), if(), PerpetuumException()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, NullGenerator

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, LabelMeta(), Perpetuum.AdminTool.AutoMarket

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, CorporationDescription, Perpetuum.Groups.Corporations, ToDictionary()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, Perpetuum.Robots, foreach(), Build()

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, Perpetuum, if()

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, Perpetuum.Services.Channels, CreateAndJoinChannel(), GetChannelMemberRoleByCorporationRole()

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, EconomySinkRow, Perpetuum.AdminTool.Economy

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, foreach(), if(), PassableMapBuilder()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, NeutralBehavior()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, ChassisBonusRow(), NewRobotRepository(), while()

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, Perpetuum.Zones.Finders, IAreaFinder

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, OnPropertyChanged(), if(), QueueSave()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, Perpetuum.Zones.Finders, FindOrThrow()

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow, Perpetuum.AdminTool.AutoMarket

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMarketHealthView()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, ExtensionPickItem(), Perpetuum.AdminTool.NewItem

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, EntityPickItem, Perpetuum.AdminTool.Common

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, GetMostHatedHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMoneySupplyView()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, if(), foreach(), RefreshDerivedAsync()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Perpetuum.Groups.Gangs, Build(), foreach()

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, HandleRequest(), PBSCheckDeployment, Perpetuum.RequestHandlers.Zone.PBS

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, if(), foreach(), PackageItemPickItem()

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, GetByName(), Perpetuum.Items.Templates

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, AggregateFieldPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, Perpetuum.Zones.RemoteControl, AcceptVisitor(), if()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, Perpetuum.Robots, RobotChassis()

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, while(), if(), Clear()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, Equals(), if(), TechTreeNode()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Perpetuum.Players, while(), Update()

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Equals(), GetHashCode(), Perpetuum.Comparers

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, Perpetuum.Common, AppendProperty()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, ToDictionary(), DynamicCalibrationProgram(), if()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, Perpetuum.Units, UnitUpdatedEventArgs

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, SendPacketToGang(), if(), GetGangMembers()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, SpawnRift(), SpawnAll(), StrongholdRiftManager()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Perpetuum.Services.TechTree, Kernel

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, PerpetuumException(), CharacterCreate(), if()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage(), Open.Nat.Upnp.Messages.Responses

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, Perpetuum.AdminTool.Economy, EconomyVelocityRow

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.Economy

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, WallBuilderModule(), if(), ForceGrowWall()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, Perpetuum.AdminTool.Common, ZoneSpawnPickItem

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, if()

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyWealthRow

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, Perpetuum.AdminTool.Economy, EconomyMoneySupplyData

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, using()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, RobotTemplateServices, Perpetuum.Bootstrapper

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, ToString(), if(), WeatherInfo()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, Perpetuum.AdminTool.ViewModels, AddLanguageViewModel()

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, AddItemTradeInfo(), Visit(), TradeItem()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, if(), SparkRepository(), GetAll()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, IndustrialTarget(), OnIndustrialValueUpdated(), if()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, PunchBagDeployer(), Perpetuum.Zones.PunchBags

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, ItemHelper(), CreateItem(), return()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, if(), TrySetPrimaryLock(), TargetMostHated()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, MobileStrongholdTeleport(), CheckDeploymentAndThrow(), if()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView(), Perpetuum.AdminTool.Views

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, Find(), while()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, IRobotTemplateServices, Perpetuum.Items.Templates

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, IRobotTemplateRelations, Perpetuum.Items.Templates

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, ArgumentOutOfRangeException(), CorporationHandler(), if()

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, IRobotTemplateRelation, Perpetuum.Items.Templates

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.50
Nodes (4): GZip.cs, Perpetuum, fixed(), Decompress()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, Perpetuum.Services.MissionEngine.TransportAssignments, ToDictionary()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Start(), Update(), Perpetuum.Zones.Movements

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, if(), RetreatIndustrialDroneAI(), WriteLog()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceConfiguration

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, LootGeneratorItemInfo(), Perpetuum.Services.Looting

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, foreach(), for(), if()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, if(), NpcStateAnnouncer(), WriteNPCStateAnnouncerLog()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, GetGangMembersCached(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfiguration

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, AbortMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, RobotTemplateUpdate(), PerpetuumException(), if()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, ResetDynamicDespawnTimer(), InitStateMachine(), RandomSpawningExpiringPresence()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, ConvertFromString(), WriteEnvironmentToSql(), if()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, Perpetuum.AdminTool.Templates, while(), LoadAllAsync()

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, CreateMessageToClient(), using(), PerpetuumException()

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, NpcStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, GuardCombatDroneAI(), ToAttackCombatDroneAI(), if()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, RandomMission(), CheckForBrokenLinks(), if()

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, ContainerFinder(), if(), Visit()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, Perpetuum.Collections, WeightedEntry()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, Perpetuum.Units, INotifyOptionalPropertyChanged

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, OnPropertyChanged(), catch(), if()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, IOptionalProperty, Perpetuum.Units

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, GlobalConfiguration, Perpetuum

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, Perpetuum.Zones, ZoneEnterInfo()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, Equals(), TimeRange(), if()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Perpetuum.Threading, Dispose()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, ToAggressorAI(), if(), StationaryIdleAI()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, Perpetuum.RequestHandlers, HandleRequest(), GetItemSummary

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, Perpetuum.Accounting, IMtProductRepository

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, TimedProcess(), Update(), ProcessDecorator()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, Perpetuum.Accounting, GetByAccountTransactionType(), GetProductInfos()

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, EquipmentSetBonusResult(), Perpetuum.Robots.EquipmentSets

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, EscortIndustrialDroneAI(), WriteLog(), if()

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, Perpetuum.Units, ReadOnlyOptionalProperty()

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, if(), foreach(), catch()

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, AggregateFieldInfo, Perpetuum.AdminTool.Entities

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, foreach(), Perpetuum.AdminTool.Editing, Build()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, if(), PerpetuumException(), GetRobotInfo()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, IBlobEmitter, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, RandomMissionItem, Perpetuum.Services.MissionEngine

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, MarketInfoService(), Perpetuum.Services.MarketEngine

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, ReprocessSessionMember(), foreach(), if()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, Perpetuum.Services.EventServices.EventMessages, GameTimeMessage()

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, ItemDeployer(), Deploy(), LogTransaction()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetMemberRow

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, EnlistVolatile(), action(), OnCompleted()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, if(), AppendPartStats(), foreach()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), PerpetuumException()

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, PersistentArtifactGenerator(), if(), ArtifactSpawnRate()

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, ArtifactScanResult, Perpetuum.Zones.Artifacts.Scanners

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, for(), MineralScanResultBuilder(), if()

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, UnitScanner(), AddScannedItem(), Visit()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, CreateArtifactScanner(), Perpetuum.Zones.Artifacts.Scanners, if()

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, if(), Perpetuum.Services.ExtensionService, foreach()

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, Perpetuum.Host, GetLastOnline()

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, Perpetuum, CorporationConfiguration

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, Perpetuum.Services.Sparks, ISparkRepository

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, CorporationSetInfo, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, ICharacterWallet, Perpetuum.Accounting.Characters

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, MtProduct, Perpetuum.Accounting

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateUniversalCoin(), CreateICSCoin(), Coin()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, AutoMarketGatherRow, Perpetuum.AdminTool.AutoMarket

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceFactory()

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, RoamingState(), foreach(), if()

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, NatDeviceNotFoundException(), Open.Nat.Exceptions

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, Open.Nat.Upnp, ToXml()

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, GetPresenceOrThrow(), Perpetuum.Zones.NpcSystem.Presences

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, if(), CreateAccountFromRecord(), Get()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, Perpetuum.Zones, AddDynamicPresenceToPosition()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, Perpetuum.Services.Channels, SendWelcomeMessageExitTutorial(), SendNewPlayerTutorialMessage()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, if(), GetTargetsByPosition(), OnEffectRemoved()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, GetPropertyModifier(), TryGetPropertyModifier(), Perpetuum.Items

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, TranslationStore(), if(), foreach()

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Perpetuum.Zones.RemoteControl, Equals(), RemoteChannelEventHandler()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, if(), Perpetuum

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IRandomStaticPresence

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveLog(), SaveToDb(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetSpawnPosition(), GetHomePosition(), Perpetuum.Zones.NpcSystem.Flocks

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, using(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, TechTreeGroupPickItem(), Perpetuum.AdminTool.NewItem

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, LoadPresencePicksAsync(), FlockRepository(), while()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, ILogEvent, Perpetuum.Log

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketRawMaterialRow

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, Perpetuum.Zones, StrongHoldZone()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, HandleRequest(), ZoneCreateTeleportColumn, Perpetuum.RequestHandlers.Zone

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, AutoMarketOrderRow, Perpetuum.AdminTool.AutoMarket

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, PBSControlTower, Perpetuum.Zones.PBS.ControlTower

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, DoConstruct(), ConstructionModule(), CreateBeam()

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, Equals(), if(), ItemInfo()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerEventArgs(), SensorJammerModule(), if()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, Perpetuum.RequestHandlers.Zone, ZoneFixPBS, HandleRequest()

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, ExcavatorModule(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, Perpetuum.AdminTool.Entities, StatRow()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, PerpetuumException(), CharacterSelect(), if()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, InsurancePriceRow, Perpetuum.AdminTool.Economy

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, BaseReown(), if(), ReownDefaultStructure()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, Perpetuum.AdminTool.EquipmentSets, SetMemberPickItem

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, WriteLog(), RetreatCombatDroneAI(), if()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, CalibrationDefault(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, Select(), CorporationData(), if()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.50
Nodes (4): Transactional.cs, if(), Enlist(), InDoubt()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SendAmmoUpdatePacketToPlayer(), SetAmmo(), if()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, Perpetuum.Robots, RobotHead()

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, EconomySinkData, Perpetuum.AdminTool.Economy

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, BarrierInfo(), TerraformableAltitude(), CalculateBarrier()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, while(), PackageRepository(), PackageUsageRow()

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, GetSpawnPosition(), IsPresenceInSpawningState()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, RelayStateService(), SendStateToAll(), CreateStateMessageBuilder()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, CorporationLogEvent, Perpetuum.Groups.Corporations.Loggers

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, if(), ToHumanTimeString(), Multiply()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.50
Nodes (4): Chat.cs, _chatLoggerFactory(), Chat(), GetChatLogger()

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, IMaterialLayer, Perpetuum.Zones.Terrains.Materials

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.50
Nodes (4): Hostile.cs, OnThreatUpdated(), Hostile(), if()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, NewItemLookups, Perpetuum.AdminTool.NewItem

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, Perpetuum.AdminTool.Economy, EconomyNicFlowRow

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, if(), WriteLog(), EscortCombatDroneAI()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, if(), OnUpdated(), GetOrAdd()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, EconomyPriceIndexRow, Perpetuum.AdminTool.Economy

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, Perpetuum.RequestHandlers, if(), catch()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, RandomIDGenerator, Perpetuum.EntityFramework, Fix()

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RiftsModule

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.LandMines, CanDeploy()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, AppSettings, Perpetuum.AdminTool.Settings

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, Perpetuum.AdminTool.Entities, EntitiesSnapshot

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, if(), RebuildAvailableFields(), foreach()

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, TemplatePickItem, Perpetuum.AdminTool.Common

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, WeatherEventMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, RefreshAvailableMaterials(), OnPropertyChanged(), if()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, foreach(), ProductionDescription(), if()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, IVolunteerCEORepository, Perpetuum.Groups.Corporations

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, MiningIndustrialTurretAI()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, if(), IntervalLayerSaver(), SaveLayer()

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, PassiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, if(), GuardIndustrialDroneAI(), ToGatheringIndustrialDroneAI()

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, Perpetuum.Zones.Teleporting, CreateDeployableItem(), if()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, AggressiveBehavior()

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, Perpetuum.AdminTool.Economy, EconomyListingAgeBuckets

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, OnApplyingEffect(), SensorBoosterModule(), AddProperty()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, Perpetuum.AdminTool.NewRobot, OnNameChanged()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, OnDebugLOS(), IsInLineOfSight(), if()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, if(), PerpetuumException(), TechTreeUnlock()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, Perpetuum.Zones.Effects.ZoneEffects, if(), GetHashCode()

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, WebberModule(), OnError(), if()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, VisitTerrainLock(), LockPacketBuilder(), AppendTo()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), ApplyEffectModifiers()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, Equals(), if(), GenxyString()

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, MaterialPickItem(), Perpetuum.AdminTool.Seasons

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, if(), AddProperty(), SensorDampenerModule()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, UpdateStatus(), if(), catch()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): Lock.cs, if(), Equals(), OnChanged()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, Perpetuum.Zones.Locking, VisitTerrainLock(), VisitUnitLock()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, if(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2597 - "Entity (Community 2597)"
Cohesion: 1.00
Nodes (3): ProtocolType.cs, Open.Nat.Enums, ProtocolType.cs

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, Perpetuum.GenXY, GenxyToken.cs

### Community 2583 - "Entity (Community 2583)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, if(), EnergyTransfererModule()

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): Perpetuum, Stubs.cs, Stubs.cs

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, Perpetuum.Services.Seasons, SeasonScoringMode.cs

### Community 2586 - "Entity (Community 2586)"
Cohesion: 1.00
Nodes (3): PathFinderNodeType.cs, PathFinderNodeType.cs, Perpetuum.PathFinders

### Community 2596 - "Entity (Community 2596)"
Cohesion: 0.67
Nodes (3): Mapping.cs, Mapping(), if()

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): EntityDbState.cs, EntityDbState.cs, Perpetuum.EntityFramework

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (3): Open.Nat.Utils, WellKnownConstants.cs, WellKnownConstants.cs

### Community 2590 - "Entity (Community 2590)"
Cohesion: 1.00
Nodes (3): NpcState.cs, NpcState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2584 - "Entity (Community 2584)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, foreach(), ModulePropertyModifiersReader()

### Community 2580 - "Entity (Community 2580)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, foreach(), if()

### Community 2593 - "Entity (Community 2593)"
Cohesion: 1.00
Nodes (3): EventType.cs, EventType.cs, Perpetuum.Services.EventServices

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, Perpetuum.Modules, SlotFlags.cs

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2591 - "Entity (Community 2591)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, PinSlot.cs, PinSlot.cs

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): InsuranceType.cs, InsuranceType.cs, Perpetuum.Services.Insurance

### Community 2588 - "Entity (Community 2588)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, foreach(), Perpetuum

### Community 2599 - "Entity (Community 2599)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, Perpetuum.Services.Seasons, SeasonServiceLocator.cs

### Community 2463 - "Entity (Community 2463)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, Perpetuum.Zones.Intrusion, StabilityBonusType.cs

### Community 2474 - "Entity (Community 2474)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, DefinitionNames.cs, Perpetuum.ExportedTypes

### Community 2461 - "Entity (Community 2461)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2464 - "Entity (Community 2464)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2475 - "Entity (Community 2475)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, if(), PerpetuumException()

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, Position(), if()

### Community 2468 - "Entity (Community 2468)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, if(), GangInviteReply()

### Community 2473 - "Entity (Community 2473)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, Perpetuum.ExportedTypes, AggregateField.cs

### Community 2469 - "Entity (Community 2469)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, if(), ExtensionGive()

### Community 2470 - "Entity (Community 2470)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, if(), CorporationLeave()

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, Perpetuum.AdminTool.Translations, NameOf()

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs, IndustrialValueType.cs

### Community 2472 - "Entity (Community 2472)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageRecipient.cs, ServerMessageRecipient.cs

### Community 2467 - "Entity (Community 2467)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs

### Community 2465 - "Entity (Community 2465)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, IntrusionEvents.cs, IntrusionEvents.cs

### Community 2541 - "Entity (Community 2541)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting

### Community 2530 - "Entity (Community 2530)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules.Weapons, DamageType.cs, DamageType.cs

### Community 2532 - "Entity (Community 2532)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AddProperty(), AssaultRemoteControllerModule()

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2533 - "Entity (Community 2533)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, AddEffectModifier(), MiningAmountModifierProperty()

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2536 - "Entity (Community 2536)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS

### Community 2540 - "Entity (Community 2540)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, if(), MiningProbeRangeProperty()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, PBSLogType.cs, Perpetuum.Zones.PBS

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, Perpetuum.Containers, ContainerAccess.cs

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, if(), PBSProductionFacilityNodeHelper()

### Community 2528 - "Entity (Community 2528)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, CreateWithRandomEID(), Create()

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, EpForActivityType.cs, Perpetuum

### Community 2525 - "Entity (Community 2525)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, GenxyVersion.cs, Perpetuum.Common

### Community 2524 - "Entity (Community 2524)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, if(), foreach()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, AddProperty(), TacticalRemoteControllerModule()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, PBSResearchKitForgeEnablerNode, GetFacilityType()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): TransactionType.cs, TransactionType.cs, Perpetuum.Common.Loggers.Transaction

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, TechTreePointsHandler(), if()

### Community 2653 - "Entity (Community 2653)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, AllianceRole.cs, Perpetuum.Groups.Alliances

### Community 2659 - "Entity (Community 2659)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, PBSEnergyState.cs, Perpetuum.Zones.PBS

### Community 2649 - "Entity (Community 2649)"
Cohesion: 1.00
Nodes (3): TierType.cs, TierType.cs, Perpetuum.ExportedTypes

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, Perpetuum.ExportedTypes, TechTreePointType.cs

### Community 2666 - "Entity (Community 2666)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, GetFacilityPoint(), OutpostReprocessor()

### Community 2651 - "Entity (Community 2651)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, MtProductHelper(), GetAllProducts()

### Community 2661 - "Entity (Community 2661)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, PreMadeMailNames.cs, Perpetuum.Services.Mail

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, MissionEnums.cs, Perpetuum.Services.MissionEngine

### Community 2654 - "Entity (Community 2654)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, RequestHandlerFactory.cs, Perpetuum.Host.Requests

### Community 2657 - "Entity (Community 2657)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, Perpetuum.Zones.NpcSystem, NpcSpecialType.cs

### Community 2647 - "Entity (Community 2647)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreeGroup.cs, TechTreeGroup.cs

### Community 2656 - "Entity (Community 2656)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2668 - "Entity (Community 2668)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, foreach(), if()

### Community 2655 - "Entity (Community 2655)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, if(), FalloffProperty()

### Community 2658 - "Entity (Community 2658)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2650 - "Entity (Community 2650)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, CorporationSetMemberRole(), if()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2665 - "Entity (Community 2665)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2660 - "Entity (Community 2660)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, ArmorProperty(), if()

### Community 2667 - "Entity (Community 2667)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, Perpetuum.Services.ProductionEngine, ProductionEnums.cs

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2646 - "Entity (Community 2646)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, EffectCategory.cs, EffectCategory.cs

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, if(), OnPropertyChanged()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, MovePlayer(), if()

### Community 2480 - "Entity (Community 2480)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, Perpetuum, AccessLevel.cs

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): StackTo.cs, if(), using()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, Perpetuum, AccessRoles.cs

### Community 2490 - "Entity (Community 2490)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, OnPropertyChanged(), if()

### Community 2486 - "Entity (Community 2486)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, if(), PortalSpawner()

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs, Perpetuum.Services.Channels

### Community 2482 - "Entity (Community 2482)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, EnergyVampireModule(), if()

### Community 2484 - "Entity (Community 2484)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): PortMapper.cs, Open.Nat, PortMapper.cs

### Community 2488 - "Entity (Community 2488)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, MarketPriceCollector(), if()

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, ChannelCommand.cs, Perpetuum.Services.Channels

### Community 2487 - "Entity (Community 2487)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2452 - "Entity (Community 2452)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageType.cs, ServerMessageType.cs

### Community 2456 - "Entity (Community 2456)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2459 - "Entity (Community 2459)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, CombatLogType.cs, CombatLogType.cs

### Community 2447 - "Entity (Community 2447)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, Perpetuum, CopyToPointer()

### Community 2454 - "Entity (Community 2454)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, Perpetuum.Services.Seasons, SeasonActivityType.cs

### Community 2451 - "Entity (Community 2451)"
Cohesion: 1.00
Nodes (3): RelayState.cs, Perpetuum.Services.Relay, RelayState.cs

### Community 2455 - "Entity (Community 2455)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, CharacterSocialExtensions.cs, CharacterSocialExtensions.cs

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, RobotInfoPacketBuilder(), AppendRobotProperties()

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, OneLocationTest(), if()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, Perpetuum.Robots, RobotComponentType.cs

### Community 2446 - "Entity (Community 2446)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Keywords.cs, Perpetuum

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): TradeState.cs, TradeState.cs, Perpetuum.Services.Trading

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): Relic.cs, Perpetuum.Services.Relics.Relics, Relic.cs

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2435 - "Entity (Community 2435)"
Cohesion: 1.00
Nodes (3): Perpetuum.Reactive, ObservableExtensions.cs, ObservableExtensions.cs

### Community 2434 - "Entity (Community 2434)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, NewBonusRow.cs, Perpetuum.AdminTool.NewRobot

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, ZoneSaveLayer(), SaveZoneLayers()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 1.00
Nodes (3): GridDistricts.cs, GridDistricts.cs, Perpetuum.Collections.Spatial

### Community 2436 - "Entity (Community 2436)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, AggregateFormula.cs, Perpetuum.ExportedTypes

### Community 2433 - "Entity (Community 2433)"
Cohesion: 1.00
Nodes (3): NewEntityViewModel.cs, Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs

### Community 2442 - "Entity (Community 2442)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, Perpetuum.Accounting, AccountExtensionPenaltyType.cs

### Community 2437 - "Entity (Community 2437)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, Perpetuum.Services.Channels, ChannelType.cs

### Community 2432 - "Entity (Community 2432)"
Cohesion: 1.00
Nodes (3): EquipmentSetRow.cs, EquipmentSetRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, using(), if()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2438 - "Entity (Community 2438)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, ConverterExtensions.cs, Perpetuum.Converters

### Community 2439 - "Entity (Community 2439)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.67
Nodes (3): GZip.cs, using(), Compress()

### Community 2507 - "Entity (Community 2507)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2501 - "Entity (Community 2501)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2505 - "Entity (Community 2505)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, if(), SparkChange()

### Community 2500 - "Entity (Community 2500)"
Cohesion: 1.00
Nodes (3): EnablerExtensionRow.cs, Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2495 - "Entity (Community 2495)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2492 - "Entity (Community 2492)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, Perpetuum.AdminTool.Settings, ApplyMode.cs

### Community 2497 - "Entity (Community 2497)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs

### Community 2496 - "Entity (Community 2496)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, OnRemoveClick(), if()

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddPresenceRowViewModel.cs

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, Perpetuum.ExportedTypes, ExtensionNames.cs

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PresetChannelRoles.cs, PresetChannelRoles.cs

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, ConnectColumns(), TeleportConnectColumns()

### Community 2502 - "Entity (Community 2502)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2419 - "Entity (Community 2419)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, PresetCorporationRoles.cs, Perpetuum.Groups.Corporations

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, if(), CheckRoamingConditions()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, BuildDeleteLeaderboardReward(), RawSqlChange()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, ArtifactType.cs, Perpetuum.ExportedTypes

### Community 2425 - "Entity (Community 2425)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, Perpetuum.ExportedTypes, AttributeFlags.cs

### Community 2417 - "Entity (Community 2417)"
Cohesion: 1.00
Nodes (3): EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs, Perpetuum.AdminTool.Economy

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations.Loggers, CorporationLogType.cs, CorporationLogType.cs

### Community 2421 - "Entity (Community 2421)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, BeamType.cs, BeamType.cs

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, SetStanding(), if()

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, SendMessage(), using()

### Community 2429 - "Entity (Community 2429)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, Perpetuum.Services.Channels, ChannelNotify.cs

### Community 2418 - "Entity (Community 2418)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, CategoryFlags.cs, CategoryFlags.cs

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, foreach(), SortChildren()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, if(), SparkUnlock()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, RebuildColumns(), if()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, Perpetuum.Services.Channels, ChannelMemberRole.cs

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, SetMemberRole(), JoinChannel()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, if(), SparkRemove()

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, if(), PlayerMovement()

### Community 2410 - "Entity (Community 2410)"
Cohesion: 1.00
Nodes (3): Open.Nat.Upnp, UpnpConstants.cs, UpnpConstants.cs

### Community 2412 - "Entity (Community 2412)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs, PropertyModifierRow.cs

### Community 2514 - "Entity (Community 2514)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, UpdateHostStateToDb(), HostOnlineStateWriter()

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): HostState.cs, HostState.cs, Perpetuum.Host

### Community 2512 - "Entity (Community 2512)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Gangs, GangRole.cs, GangRole.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, GangUpdatePacketBuilder(), if()

### Community 2516 - "Entity (Community 2516)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, if(), ItemErrorNotifier()

### Community 2517 - "Entity (Community 2517)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, Visit(), PackItem()

### Community 2511 - "Entity (Community 2511)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, Get(), if()

### Community 2510 - "Entity (Community 2510)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs

### Community 2519 - "Entity (Community 2519)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Log

### Community 2518 - "Entity (Community 2518)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2522 - "Entity (Community 2522)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, if(), MarketCancelItem()

### Community 2509 - "Entity (Community 2509)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountState.cs, AccountState.cs

### Community 2508 - "Entity (Community 2508)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2523 - "Entity (Community 2523)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, TeleportGetChannelList(), if()

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): MessageConstants.cs, MessageConstants.cs, Perpetuum

### Community 2520 - "Entity (Community 2520)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, Perpetuum.AdminTool.NewItem, BasicPanelMode.cs

### Community 2570 - "Entity (Community 2570)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, EffectType.cs, EffectType.cs

### Community 2568 - "Entity (Community 2568)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, Perpetuum.AdminTool.NewItem, NewStatRow.cs

### Community 2569 - "Entity (Community 2569)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, ResearchCostRow.cs, ResearchCostRow.cs

### Community 2574 - "Entity (Community 2574)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, if(), using()

### Community 2571 - "Entity (Community 2571)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, AccountUpdate(), if()

### Community 2561 - "Entity (Community 2561)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, CycleTimeProperty(), if()

### Community 2563 - "Entity (Community 2563)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs

### Community 2576 - "Entity (Community 2576)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, if(), foreach()

### Community 2564 - "Entity (Community 2564)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2577 - "Entity (Community 2577)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2575 - "Entity (Community 2575)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, ExtensionBuyForPoints(), if()

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewComponentRow.cs, NewComponentRow.cs

### Community 2572 - "Entity (Community 2572)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, if(), BaseSetDockingRights()

### Community 2566 - "Entity (Community 2566)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2578 - "Entity (Community 2578)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, if(), MarketRemoveItems()

### Community 2573 - "Entity (Community 2573)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, if(), CorporationRemoveMember()

### Community 2562 - "Entity (Community 2562)"
Cohesion: 1.00
Nodes (3): TrainingExitTeleportColumn.cs, Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): Open.Nat.Pmp, PmpConstants.cs, PmpConstants.cs

### Community 2560 - "Entity (Community 2560)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs

### Community 2544 - "Entity (Community 2544)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, Perpetuum.Zones.Terrains.Materials, MaterialType.cs

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, TerrainControlFlags.cs, Perpetuum.Zones.Terrains

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, Perpetuum.Accounting, AccountTransactionType.cs

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationRole.cs, CorporationRole.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, Perpetuum.Groups.Corporations, CorporationDocumentType.cs

### Community 2549 - "Entity (Community 2549)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2553 - "Entity (Community 2553)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2543 - "Entity (Community 2543)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, GetAltitudeAsDouble(), AltitudeLayer()

### Community 2546 - "Entity (Community 2546)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainCondition.cs, TerrainCondition.cs

### Community 2554 - "Entity (Community 2554)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, LogReimbursement(), ReimburseItemRequestHandler()

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): ITerraformHandler.cs, Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs

### Community 2552 - "Entity (Community 2552)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, if(), MarketCreateSellOrder()

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, if(), return()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, Perpetuum.Zones, ZoneEnterType.cs

### Community 2542 - "Entity (Community 2542)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs, ReadWriteRole.cs

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): ZoneExitType.cs, Perpetuum.Zones, ZoneExitType.cs

### Community 2556 - "Entity (Community 2556)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, CharacterConstants.cs, Perpetuum.Accounting.Characters

### Community 2607 - "Entity (Community 2607)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, ArtifactScannerFactory(), foreach()

### Community 2618 - "Entity (Community 2618)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2605 - "Entity (Community 2605)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories, ArtifactReadMode.cs

### Community 2602 - "Entity (Community 2602)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, MaterialProbeType.cs, Perpetuum.Zones.Scanning

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2617 - "Entity (Community 2617)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, RemoteChannel(), if()

### Community 2615 - "Entity (Community 2615)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs

### Community 2612 - "Entity (Community 2612)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, ZonePositionFinder(), Perpetuum.Zones.Finders

### Community 2621 - "Entity (Community 2621)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, MobileTeleportDeployer(), return()

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, Perpetuum.Zones.PBS, CoreAcceptHandler.cs

### Community 2611 - "Entity (Community 2611)"
Cohesion: 1.00
Nodes (3): Finalizer.cs, Open.Nat, Finalizer.cs

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): BeamState.cs, Perpetuum.Zones.Beams, BeamState.cs

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UpdatePacketControl.cs, UpdatePacketControl.cs

### Community 2610 - "Entity (Community 2610)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, if(), ClosestWalkablePositionFinder()

### Community 2622 - "Entity (Community 2622)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, Create(), MineralNodeGeneratorFactory()

### Community 2603 - "Entity (Community 2603)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, Perpetuum.Units, UnitStateFlags.cs

### Community 2609 - "Entity (Community 2609)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, CombatEventHandler.cs, Perpetuum.Zones.CombatLogs

### Community 2614 - "Entity (Community 2614)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs, ThreatType.cs

### Community 2601 - "Entity (Community 2601)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, RechargeCore(), if()

### Community 2628 - "Entity (Community 2628)"
Cohesion: 1.00
Nodes (3): SapState.cs, SapState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): MailFolder.cs, MailFolder.cs, Perpetuum.Services.Mail

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs

### Community 2639 - "Entity (Community 2639)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, Perpetuum.Zones, ZoneCommand.cs

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, Perpetuum.Zones.PBS, PBSEventType.cs

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs, PlantType.cs

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, foreach(), if()

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): LayerType.cs, LayerType.cs, Perpetuum.Zones.Terrains

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): TechTreePlacementRow.cs, TechTreePlacementRow.cs, Perpetuum.AdminTool.NewItem

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, ZoneType.cs, Perpetuum.Zones

### Community 2627 - "Entity (Community 2627)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, Perpetuum.Services.Looting, LootContainerType.cs

### Community 2630 - "Entity (Community 2630)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcTemplateType.cs, NpcTemplateType.cs

### Community 2643 - "Entity (Community 2643)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, foreach(), if()

### Community 2626 - "Entity (Community 2626)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs, ReinforcementType.cs

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (3): GroundType.cs, GroundType.cs, Perpetuum.Zones.Terrains

### Community 2623 - "Entity (Community 2623)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs, PlantScannerMode.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 1.00
Nodes (3): MailType.cs, MailType.cs, Perpetuum.Services.Mail

### Community 2645 - "Entity (Community 2645)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, foreach(), if()

### Community 2644 - "Entity (Community 2644)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, foreach(), if()

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, Perpetuum.Zones.Terrains, BlockingFlags.cs

### Community 2637 - "Entity (Community 2637)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, foreach(), if()

### Community 2641 - "Entity (Community 2641)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs

### Community 2633 - "Entity (Community 2633)"
Cohesion: 1.00
Nodes (3): TurretType.cs, Perpetuum.Zones.RemoteControl, TurretType.cs

### Community 2679 - "Entity (Community 2679)"
Cohesion: 1.00
Nodes (3): Faction.cs, Perpetuum.Zones.NpcSystem, Faction.cs

### Community 2683 - "Entity (Community 2683)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, if(), AggressorAI()

### Community 2676 - "Entity (Community 2676)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, if(), PathMovement()

### Community 2680 - "Entity (Community 2680)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2675 - "Entity (Community 2675)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, ErrorCodes.cs, Perpetuum

### Community 2677 - "Entity (Community 2677)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, TerraformDirection.cs, Perpetuum.Zones.Locking.Locks

### Community 2682 - "Entity (Community 2682)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs

### Community 2678 - "Entity (Community 2678)"
Cohesion: 1.00
Nodes (3): LockState.cs, LockState.cs, Perpetuum.Zones.Locking

### Community 2673 - "Entity (Community 2673)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2674 - "Entity (Community 2674)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, if(), NonPersistentArtifactGenerator()

### Community 2672 - "Entity (Community 2672)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitUpdateTypes.cs, UnitUpdateTypes.cs

### Community 2671 - "Entity (Community 2671)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2670 - "Entity (Community 2670)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitDataType.cs, UnitDataType.cs

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (2): Perpetuum.Services.TechTree, LogType.cs

### Community 2695 - "Entity (Community 2695)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2687 - "Entity (Community 2687)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2693 - "Entity (Community 2693)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2696 - "Entity (Community 2696)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2686 - "Entity (Community 2686)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

