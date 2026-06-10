# Graph Report - src  (2026-06-10)

## Summary
- 20467 nodes · 34560 edges · 2700 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `LootItemRepository` - 3 edges
2. `IWeatherService` - 3 edges
3. `ListContainer` - 3 edges
4. `RelocateItems` - 3 edges
5. `PackItems` - 3 edges
6. `EquipmentSetRepository` - 3 edges
7. `TrashItems` - 3 edges
8. `UnstackAmount` - 3 edges
9. `RemoveModule` - 3 edges
10. `ILootItemRepository` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, ZoneAddBlockingToLockedTiles(), UnSecure(), JumpTo(), IsDevModeEnabled(), RemoveFromChannel(), RelayOpen(), UnlockAllEP() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, OnEquipChange(), OnEnterZone(), OnTileChanged(), OnRemovedFromZone(), Perpetuum.Units, OnUpdated() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, AddToSelectedArtifacts(), AddParticipant(), AddToSelectedPlantMinerals(), AddToSelectedMinerals(), AdvanceTargetOrder(), AddToSelectedTargets(), CollectCompletedTargets() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, AddToWallet(), AddExtensionPointsBoostAndLog(), CheckNickAndThrowIfFailed(), CheckNextAvailableUndockTimeAndThrowIfFailed(), CorporationWallet(), CompareTo(), Exists() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, OnUnitBroadcastPacket(), OnRemovedFromZone(), OnTileChanged(), OnCellChanged(), OnBroadcastPacket(), OnLockStateChanged(), OnLockError() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, TryScaleByTypeOrCopyPrimaryQuantity(), TryGetResearchableItemFromResearchTarget(), CheckMineralAsPrimaryDefinition(), AcceptVisitor(), CopyZoneInfo(), CopyQuantityFromPrimaryLinkOrScaleAsNpc() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, CorporationLoggerFactory(), CheckMaxMemberCountAndThrowIfFailed(), GetCharacterMembers(), GetByName(), GetBoardMembersCount(), GetEidByName() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, using(), Update(), SetType(), TakeLoots(), SendLootListToPlayer() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, CanHandleMissionEvent(), AlarmSwitchZoneTarget(), DrillMineralEventInfo(), CreateSubmitItemEventInfo(), FindArtifactEventInfo(), DropLootFromSecondaryDefinition() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, Decode(), DateTime(), Area(), GenxyReader(), for(), ParseEscapedString() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, AccountManager(), AddExtensionPointsBoostAndLog(), AccountTransactionLogEvent(), AddExtensionPoints(), CalculateBoostedExtensionPoint(), AddExtensionPointWithBoosting() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, TerrainUpdateNotifier(), Stop(), Start(), SendBeamIfVisible(), ResetLogoutTimer(), EnqueueLayerUpdates(), CreateTerrainNotifier() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, FetchItemMissionTarget(), DrillMineralRandomTarget(), DrillMineralMissionTarget(), FindArtifactRandomTarget(), FindArtifactMissionTarget(), HarvestPlantRandomTarget() (+37 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, ContainsInvite(), CleanUpCharacterLeave(), catch(), AddLeaveEntry(), AddInvite(), CorporationManager() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, CalculateCPRGForgeTimeSeconds(), StartCPRGForge(), PBSRefineryFacility(), PBSMillFacility(), PBSPrototyperFacility(), PBSProductionFacilityHelper() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, GetFacilitiesByEid(), GetFacilitiesByBaseEid(), GetComponentsList(), ScaleComponentsAmount(), ResearchItem(), return(), QueryCPRGForge() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, GetSourceTargetForSecondaryDefinition(), GetSourceTargetForPrimaryDefinition(), GetSourceTargetForSecondaryAndSolve(), GetSourceTargetForPrimaryAndSolve(), GetRandomNpcMaximum(), GetRandomNpcMinimum(), GetRandomNpcAmountByLevel() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, ValidatePBSDockingBasePlacement(), TryMovePlayerOutOfRadius(), ValidateExpiringPBSDockingBasePlacement(), UpdateWeightToSql(), SendPBSDockingBaseCreatedToProduction(), Perpetuum.Zones.PBS, SendBaseDestroyed() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): Outpost.cs, GetDockingRightsStabilityLimit(), ClearSiteMessage(), GetDockingRightsLog(), GetFacilityPointsSpent(), GetFacilityLevelFromStack(), GetIntrusionEffectLog(), GetIntrusionCorporationLog() (+36 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, SetReinforceOffset(), ReinforceStateBase(), SetNextReinforceCounterIncreaseFromNow(), SetReinforceCounter(), LogWrite(), ModifyReinforceEnd() (+35 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, AdvanceTarget_ScanContainer(), AdvanceTarget_ReachPosition(), AdvanceTarget_Research(), AdvanceTarget_Prototype(), WriteSuccessInfo(), ToString(), WriteMissionTargetToSql() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, GetDataForClient(), GetBonusMultiplierDictionary(), GetCompleteMissionLine(), GetCorporationPostFixByMissionCategory(), GetLocation(), GetGeoscanDocumentByMineral(), GetExtensionSelectorByCategory() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_drill_mineral() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, IsVisible(), IsOnGammaZone(), IsOnTrainingZone(), InsertStatsForPeriod(), GetVendorEid(), GetWeekStart(), CreateSellOrder() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, OnDead(), IsVisible(), ModifyConstructionLevel(), GenerateTerritoryDictionary(), DoExplosion(), foreach() (+30 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.05
Nodes (37): Position.cs, Rotate90CCW(), PointF(), Perpetuum.Zones, OffsetInDirection(), RotateCCWWithTurns(), RotateAroundOrigo(), Rotate90CW() (+29 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, SwitchTo(), switch(), ShutdownState(), SendModuleStateToPlayer(), OnAction(), ModuleState() (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, SnapPopNpcTargetsToPreviousStructures(), SetSuccessToMissionLog(), SendZoneAdvanceGroupOrder(), select(), TrySnapToPeviousMissionStructureTarget(), SumRewardsFromTargets(), SpawnTargets() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): Robot.cs, GetDebugInfo(), FullCoreRecharge(), GetContainer(), FullArmorRepair(), AddChild(), AcceptVisitor(), Initialize() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, Disconnect(), DeselectCharacter(), CreateRequest(), catch(), RsaKeyReceived(), OnRsaKeyReceived() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, PBSConnectionHandler(), OnConnectionCreated(), OnConnectionDeleted(), GetOutConnectionsMax(), GetConnections(), GetInConnectionsMax() (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreatePlayersMap(), CreatePlantsMap(), CreateNPCMap(), CreateMissionTargetsMap(), CreateMineralBitmaps(), CreateMineralsToNormalizedBitmap(), CreateControlFlagMap() (+24 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, while(), UpdatePositionById(), UpdatePositionByStructureEid(), ToString(), SetPositionComponents(), ToDictionary(), MakeName() (+24 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): Mill.cs, EndProduction(), DeleteLine(), DecalibrateLine(), CreateWithRandomEID(), OnRemoveFromGame(), LineStart(), OnDeleteFromDb() (+23 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, CheckOwner(), Perpetuum.Services.ProductionEngine, LoadByIdAndCharacterAndFacility(), LoadById(), VALUES(), DecreaseRounds(), CountLinesForCharacter() (+23 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, TryJoinChannel(), GetPublicContainer(), GetProductionFacilities(), GetOwnerRefundMultiplier(), CreateStarterRobotForCharacter(), AddCentralBank() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, switch(), OnEffectChanged(), LookingForMiningTargets(), OnDamageTaken(), LookingForHarvestingTargets(), GetSupportCandidates(), CanAddThreatTo() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, Kill(), IsHostileFor(), IsUsageExceeded(), IsExcluded(), SetDespawnTime(), RiftNpcGroupInfo (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.13
Nodes (31): SeasonService.cs, SeasonService.cs, AnnounceLeaderboard(), DailyPool(), AnnounceDailyPool(), for(), DeliverObjectiveReward(), DeliverTierReward() (+23 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, Skip(), AppendPoint(), AppendPosition(), AppendObject(), PutInt(), Perpetuum, Position() (+22 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.07
Nodes (30): Outpost.cs, ProductionStabilityLoss(), ProductionStabilityGain(), ProcessStabilityChange(), CleanUpIntrusionProductionStack(), CheckIntrusionStartTimeAsync(), catch(), InsertProductionLog() (+22 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.07
Nodes (30): SeasonRepository.cs, TryMarkIntroMailSent(), season_tier_claims(), SetSeasonActive(), AddActivityRate(), MarkObjectiveBonusAwarded(), Perpetuum.Services.Seasons, MarkLeaderboardDelivered() (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, DisableFacility(), CreateActiveEnergyState(), CreateWarmUpEnergyState(), WarmupEnergyState(), TryCollectCoreConsumption(), ToDictionary() (+21 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, ToString(), OnLoadFromDb(), ProductionFacility(), Perpetuum.Services.ProductionEngine.Facilities, SetConnected(), SendFacilityInfo(), RemoveStorage() (+21 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, FindArtifactMissionTarget(), DockInMissionTarget(), DrillMineralMissionTarget(), FetchItemMissionTarget(), MissionTargetRunsOnZone(), MassproduceMissionTarget() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, CancelWaitingTransportAssignment(), GetMaxOwnedAssignments(), GetAverageTimeInPast20Days(), GetCountInfo(), GetByContainer(), CleanUpExpiredAssignmentsAsync(), ContainerDestroyed() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, values(), cast(), if(), GetOrdersOnCorporationLeave(), GetOrdersToCleanup(), GetByDefinition() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, OnLockStateChanged(), OnLockError(), LockHandler(), IsLocked(), GetSecondaryLocks(), IsInLockingRange() (+20 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, ForceDailyOffset(), FeedWithItems(), CheckAccessAndThrowIfFailed(), TakeOver(), TryCollectCoreConsumption(), SendNodeDead() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, ProcessTargetAdvancementLocked(), StartAsync(), SendRunningMissionListAsync(), catch(), AdvanceBonusInGang(), dictionaryBuilder() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, OnUpdate(), OnDeviceCreated(), OnEnterZone(), OnInsertToDb(), HasAccess(), GetProximityBoard(), GetProximityCheckInterval() (+19 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, HandleClientUpdate(), HandleAuth(), catch(), Disconnect(), SendPacket(), SendStartLogoutPacket(), SendCancelLogoutPacket() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, Get(), DeleteVote(), foreach(), Transfer(), SetVoteTopic(), StartVote(), Create() (+19 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): Zone.cs, ToString(), SetGang(), Start(), Stop(), Zone(), Update(), OnUnitUpdated() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, CalculatePrototypePrice(), CancelProduction(), CalculatePrototypeTimeSeconds(), CreateWithRandomEID(), EndProduction(), EndPrototype() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertDateTime(), ConvertDecimalArray(), ConvertDecimal(), ConvertArea(), ConvertByteArray(), CreateDoubleConverter(), ConvertULong() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.08
Nodes (26): Character.cs, LogTransaction(), PerpetuumException(), if(), GetCurrentDockingBase(), GetCorporation(), GetCacheKey(), Get() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, GenerateResultFromDocuments(), DeleteViewerByDocumentId(), foreach(), CorporationDocumentViewer, CheckOwnerAccess(), CheckRegisteredAccess() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, UnBan(), while(), CreateChannel(), Announcement(), GetAllChannels(), DeleteChannel(), DiscordPayload (+18 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.08
Nodes (26): Container.cs, RemoveItemByDefinition(), RemoveItemFromTree(), SelectDamagedItems(), GetItemByDefinition(), for(), GetAndRemoveItemByDefinition(), TrashItems() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, DeleteEntry(), CreateBulletinDescriptionFromRecord(), DeleteBulletin(), UpdateEntry(), foreach(), GetBulletin() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, HandleBossOutpostDeath(), HandleBossOutpostAggro(), GetNextSpawnTime(), CommunicateDeath(), AnnounceServerWide(), CommunicateAggression() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): SAP.cs, AddToZone(), AcceptVisitor(), GetPlayerInfo(), BuildSAPInfoPacket(), GetCorporationTopScores(), GetCorporationScores(), SendSapInfoPacketToPlayers() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): Entity.cs, TryAcceptVisitor(), switch(), ToString(), ToDictionary(), EnlistTransaction(), GetOrLoadParentEntity(), IsCategory() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, ScaleQuantityWithMissionLevel(), ScaleNpcAmount(), ScalePrimaryQuantityByType(), ScalePlantFruitAmount(), PerpetuumException(), Log(), if() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, LoadReservedItems(), PerpetuumException(), Perpetuum.Services.ProductionEngine, return(), GetCorporationPaidProductionsByFacililtyAndCharacter(), GetByCharacter(), GetCorporationPaidProductionsByCharacter() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, TryParseHHmm(), Next(), Back(), Finish(), BuildSeasonScript(), OnIsRecurringChanged(), OnCurrentStepChanged() (+17 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, QueueActivityRateSave(), OnSelectedTabIndexChanged(), OnObjectivePropertyChanged(), Perpetuum.AdminTool.ViewModels, OnObjectiveFilterChanged(), ExportAsync(), OnIsExportingChanged() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, Perpetuum.Zones.PBS, OnUpdate(), OnRemovedFromZone(), OnUpdateToDb(), SetReinforceHandler(), SendNodeUpdate() (+16 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, using(), switch(), Stop(), Update(), if(), FullMapScan() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, UpdateIndustrialTarget(), SetPrimaryUpdateDelay(), Update(), ToRetreatIndustrialDroneAI(), FindNewAttackPositionAsync(), EjectCargo() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, MissionInProgressCollector(), GetRunningMissionsInfo(), MissionBonus(), Initialize(), RunningMissionList(), PerpetuumException(), ResetMissionInProgressCollector() (+16 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, AddChild(), AcceptVisitor(), EquipModuleOrThrow(), CanEquipModule(), CheckUniqueModule(), ChangeModuleOrThrow(), Perpetuum.Robots (+15 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, VoteHandler, IVoteHandler, InsertVote(), if(), Perpetuum.Groups.Corporations, GetVoteEntries() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, Announcement(), PinnedAnnouncement(), LeaveAllChannels(), LeaveChannel(), Perpetuum.Services.Channels, Talk() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, while(), IsKeepDistance(), if(), IsAnySpotWithin(), InitPoints(), DrawEllipseOnPoint() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, MissionNew(), Perpetuum.Services.MissionEngine, MissionUpdateOnTileChange(), ResetMissionHandler(), IsMissionTargetLoadedForPositionAndDefinition(), HasAnyCachedTarget(), GetTargetsForMissionStructure() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, OnEnter(), IsValidSpawnPosition(), IsInRange(), NullRoamingState(), Exit(), CheckElapsed() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, Perpetuum.Modules.Weapons, if(), OnAction(), ModuleAction(), VisitUnitLock(), WeaponModule() (+15 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, FindNewAttackPosition(), BuildCombatModuleActivators(), Enter(), FillModuleActivators(), TryMakeFreeLockSlotFor(), ReturnToHomePosition(), SelectPrimaryTarget() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.09
Nodes (22): Player.cs, foreach(), DockToBase(), ApplySyndicateAreaEffect(), DieAndDropLoot(), ApplySelfTeleportEnablerEffect(), UpdateVisibility(), using() (+14 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, Init(), HandleInsertAveragePrice(), if(), in(), Perpetuum.Services.MarketEngine, select() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, catch(), ApplyEffect(), PBSEffectNode(), Perpetuum.Zones.PBS.EffectNodes, OnWarmUpCycle(), PostCoreSubtract(), return() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, SendEmptyCorporationInsuranceList(), CleanUpOnCorporationLeave(), CheckInsuranceOnDeath(), AddInsurance(), CleanUpInsurances(), GetInsuranceState(), InsuranceList() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, GetSlotExtensionBonus(), GetFacilityInfo(), GetCharacterNominalResearchTimeSecondsWithLevelDifference(), GetMaterialExtensionBonus(), ResearchLab, ReturnReservedItems(), StartResearch() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, InitValus(), HasValue(), GetValue(), if(), GetMaxAmount(), GetOffset() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, CheckAccessAndThrowIfFailed(), AddLogEntry(), AddItem(), catch(), AcceptVisitor(), ReloadItems(), Perpetuum.Groups.Corporations (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, AddToRunningProductions(), AddFacilityToCache(), EndProductions(), CheckProductions(), EndProduction(), EmptyNextRoundProduction(), GetFacility() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, GenerateHeat(), GetBeamType(), InitAmmo(), GetLock(), AcceptVisitor(), UpdateRelatedProperties(), Unequip() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, AreaUpdateInfo(), AddUpdateInfo(), Dispose(), CreateUpdatePacket(), Notify(), if() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, CollectSetMemberDefsAsync(), AddTiersAsync(), AddSeasonMergeAsync(), CollectPackageItemDefsAsync(), while(), var() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, UpdateNatureCube(), PutPlant(), Perpetuum.Zones.Terrains, UpdateAreaFromPacket(), GetRandomIslandPosition(), GetMaterialTypeAtPosition(), GetMineralLayerOrThrow() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, IEnergyState, GetCycleTimeMs(), Exit(), ICoreUseHandler, CreateWarmUpEnergyState(), ActiveRawCoreState(), CoreStateBase() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, UnlockEpAndReset(), PackageGenerateAll(), LogTransaction(), Perpetuum.Accounting, GetEpForActivityHistory(), FreeLockedEp() (+13 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.10
Nodes (21): Item.cs, OnPropertyChanged(), Initialize(), GetPropertyModifier(), Item, AddProperty(), AcceptVisitor(), ToDictionary() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, TakeOver(), using(), OnSave(), IsNodeOrphaned(), lock(), ModifyConstructionLevel(), Perpetuum.Zones.PBS (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget(), Visit_MissionTarget_RND_drill_mineral(), Visit_MissionTarget_RND_find_artifact(), Init(), Perpetuum.Services.MissionEngine.MissionTargets, GetRewardMultiplierByLevel() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.19
Nodes (21): NewRobotDialog.xaml.cs, NewRobotDialog.xaml.cs, PickCategoryInventory_Click(), PickCalibrationCategory_Click(), PickCategoryHead_Click(), PickCategoryChassis_Click(), PickAttributeMain_Click(), PickAttributeHead_Click() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, AddStubChange(), ApplyPendingTranslationKeys(), foreach(), EquipmentSetRepository(), EconomySinkRepository(), EconomyRepository(), EconomyMoneySupplyRepository() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, TryGetConstructionRadius(), SendPacketToWitnessPlayers(), KillAll(), Perpetuum.Units, IsPlayer(), IsCoreFull(), GetMiniDebugInfo() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, using(), UpdateExpiredMissions(), UpdateExpiredBonus(), SpawnStartItemsForConfigMissions(), RemoveCollector(), MissionAdministrator(), MissionExpireCycle() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, InitMissionConstants(), if(), InitArtifactInfos(), InitGeoscanDocuments(), CollectConfigMissionByLocation(), CheckSuccessAndFailMissions(), ChechBranchingMissionTargets() (+13 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): Channel.cs, CheckRoleAndThrowIfFailed(), CheckPasswordAndThrowIfMismatch(), ToDictionary(), SetTopic(), SetMember(), SetId(), SetPassword() (+12 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, UpdateToDb(), ToString(), CashInOnSubmit(), return(), Perpetuum.Services.MissionEngine.TransportAssignments, RetrieveToBasePublicContainer(), PerpetuumException() (+12 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, WriteLog(), FillModuleActivators(), Enter(), SelectPrimaryTarget(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, return(), ReturnToHomePosition() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, ArgumentOutOfRangeException(), ReadMissionInProgressByGuid(), MissionHelper, Perpetuum.Services.MissionEngine, PlaceRandomPoint(), MissionAdvanceDockInTarget(), Init() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, TakeOver(), Perpetuum.Zones.PBS.Turrets, SetOnlineStatus(), SendNodeUpdate(), TryCollectCoreConsumption(), OnRemovedFromZone(), OnDead() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, InitLockHander(), GetLocks(), GetSecondaryLocks(), GetPrimaryLock(), AddLock(), GetLockByPosition() (+12 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, GetPlayer(), EquipChange(), DoChange(), GetContainer(), CheckActiveModules(), BuildMessage() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, SteamEncryptedAppTicket_BIsTicketForApp(), if(), ISteamManager, SteamEncryptedAppTicket_BDecryptTicket(), Perpetuum.Services.Steam, SteamManager() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, foreach(), catch(), CheckEnablerExtensionsAndThrowIfFailed(), PackMany(), Pack(), Repair() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, Commit(), action(), CheckKillDistance(), Clone(), GetBlockInfo(), DamageWallOnTile(), CubeAction() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, OnEnterZone(), IsGoodHighwayTarget(), OnConnectionDeleted(), OnConnectionCreated(), OnDead(), ToDictionary(), TryCollectCoreConsumption() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, Init(), GetMarketOrdersCount(), GetMaxReactorPlasmaPrice(), if(), GetMarketOrdersInfo(), LoadDefaultMarketsToDictionary() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, foreach(), DoTerraformProtectionForEgg(), for(), DropLootToZoneFromBaseItems(), WritePBSLog(), WaitForLootGenerator(), PushPlayersFromPosition() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.11
Nodes (19): Mission.cs, GetMissionAverageSeconds(), GenerateMyDictionary(), foreach(), GetHitMitigationBonus(), RandomMission(), Perpetuum.Services.MissionEngine.Missions, MatchStandingToLevel() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, UpnpNatDevice(), UnregisterMapping(), while(), Touch(), ToString(), switch() (+11 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, ToDictionary(), Perpetuum.Groups.Gangs, RemoveMember(), SetMember(), if(), GetMembers() (+11 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, BandwidthHandler(), AddDebugInfoToDictionary(), GetRemoteChannelByEid(), foreach(), CloseAllChannels(), GetRemoteChannel() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, Perpetuum, lock(), MessageSender(), MessageInfo, Enqueue(), CorporationMessageSender() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, catch(), ConsumeAmmo(), CalculateEp(), CreateBeam(), AcceptVisitor(), if() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, SendLootListToLooters(), SendPacketToLooters(), FieldContainer(), foreach(), if() (+11 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, MineralNode(), HasMineral(), IsNPCSpawningOre(), LoadMineralNodes(), MineralLayer(), GetNode(), for() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, ToHomeAI(), WriteLog(), Update(), ToGatheringIndustrialDroneAI(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, ToAccount(), ToCharacter(), ToAll(), SetExtraInfo(), WrapToResult(), Perpetuum, BuildData() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, AddBeamAssignmentAsync(), AddAggregateValuesAsync(), AddItemResearchLevelsAsync(), AddDefinitionConfigAsync(), AddEntityDefaultsMergeAsync(), AddEnablerExtensionsAsync() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, Init(), GetRandom(), IInterzoneGroup, if(), foreach(), AddConfigs() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, ApplyDespawn(), IStrongholdPlayerStateManager, if(), IsSameZone(), DoDespawnAction(), SendEntryMessage() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithWinnerCorp(), if(), GetWinnerCorporation(), IsSystemGenerated(), Perpetuum.Services.EventServices.EventMessages, Build() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, OnCloneLegChanged(), OnCloneHeadChanged(), OnCloneChassisChanged(), OnCloneInventoryChanged(), NewRobotDialogViewModel(), LoadCloneAsync(), nameof() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, GetStateMessage(), for(), foreach(), GetOutpostName(), BuildChatAnnouncement(), Abbreviate() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, AddToDictionary(), AddDirectPresenceToPosition(), Log(), IsZoneOrPositionValid(), IZoneMissionTarget, IsInSameGang(), Perpetuum.Services.MissionEngine.MissionTargets (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, ToString(), SaveToDb(), return(), Timeout(), SendUpdateToClient(), MissionBonus() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Update(), IsEmpty(), ILootItemRepository, GetByDefinition(), Add() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, WriteAllLines(), ReadAllText(), ToString(), WriteAllBytes(), GetFiles(), CreatePath() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, Min(), LinearInterpolate(), LimitWithFalloff(), Max(), SplitIntoChunks(), RotateLeft(), RotateRight() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.11
Nodes (18): Npc.cs, AcceptVisitor(), Perpetuum.Zones.NpcSystem, OnDead(), IsHostileFor(), OnEnterZone(), UpdateVisibility(), ShouldFlee() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, UnitDespawnStrategy(), Update(), UnitDespawnerCanApplyEffect(), RemoveDespawnEffect(), ToString(), TryReApplyDespawnEffect() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, Check(), HealPlant(), ClearGroundType(), Equals(), GetHealthRatio(), UnHealPlant() (+10 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, OnPathFinderDebug(), ToString(), Perpetuum.PathFinders, while(), for(), CompareTo() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, ToWarmUpState(), WarmUpCycleWork(), WriteLog(), ActiveCycleWork(), AcceptVisitor(), ToActiveState(), OnActiveCycle() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, while(), VisitSingleTileTerraformingOperation(), tileAction(), TryDoOperationAndCheckAffectedBySlope(), VisitBlurTerraformingOperation(), VisitLevelTerraformingOperation(), for() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, LootItemRepository, Update(), IsEmpty(), if(), GetByDefinition() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.12
Nodes (17): Market.cs, BuyOrderFulfilledToCharacter(), AddCentralBank(), if(), ForceInsertAveragePrice(), GetTaxChangeLogger(), GetDockingBase(), return() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, Update(), Insert(), GetFirstLevelChildrenByCategoryflags(), GetFirstLevelChildrenByOwner(), IEntityRepository, GetName() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, VisitMission(), VisitRandomMission(), CalculateFinalReward(), CalculateEstimation(), CalculateAllRewards(), Perpetuum.Services.MissionEngine.Missions (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, LogRandomItemCreated(), if(), LogOpen(), LogActivation(), using(), UseLotteryItem() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (17): Container.cs, foreach(), AddLogEntry(), catch(), CreateAndAddItem(), AddItem(), Save(), RemoveItemOrThrow() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, CanExport(), ApplySelectedCategoryToCurrentRow(), TranslatedName(), RemoveRow(), TryAddNew(), OpenNewRobotDialogAsync(), OnSelectedRowChanged() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, UsedImplicitlyAttribute(), Perpetuum, PublicAPIAttribute(), NotifyPropertyChangedInvocatorAttribute(), PathReferenceAttribute(), AspMvcActionAttribute() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, Enter(), SelectSupportTarget(), RunModules(), ScoreCandidate(), Perpetuum.Zones.NpcSystem.AI, IsValidSupportPosition(), ToHomeAI() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, GetFacilityInfo(), GetDockingBase(), GetAdditiveComponent(), foreach(), catch(), RepairItems() (+9 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, GetSpawnPosition(), ConsumeAmmo(), CreateAndConfigureRcu(), CloseAllChannels(), UseRemoteChannel(), SyncRemoteChannels() (+9 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, LoadFacilityEidsFromActiveZones(), InsertProductionComponentsForRobotComponent(), InsertComponentToSql(), LoadAllLiveFacilityEids(), FindResearchKitDefinitionByLevel(), CheckReprocessCondition(), DeleteComponentFromSql() (+9 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, NpcPresenceExpired(), if(), MissionProcessor(), MissionStartFromFieldTerminal(), FindMissionInProgress(), SendRunningMissionListAsync() (+8 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, DoUpdate(), CleanValidSessions(), Perpetuum.Zones, GetHashCode(), foreach(), if() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, ComputeFieldPercentConsumed(), CleanupAllAttackers(), CheckState(), CheckReinforcements(), OreNpcSpawner(), if() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, OnEnterZone(), if(), OnConnectionDeleted(), GetTargetUnits(), WriteLog(), Update() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, LootItem(), Build(), if(), Create(), SetRepackaged() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, GenerateFakeInfoUseMissionLocation(), Visit_MissionTarget_RND_fetch_item(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionStructureTarget(), Visit_MissionTarget_RND_drill_mineral(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_research() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, CreatePlantMap(), CreateAltitudeBitmap(), CreateMissionMapByLevels(), CreateAndSave(), DrawPixels(), DrawNpcFlocksOnGraphic(), DrawNpcPresencesOnGraphic() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, foreach(), catch(), EjectCargo(), using(), OnBeforeRemovedFromZone(), IndustrialDrone() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, RenewMaterial(), if(), KillOnDistance(), NatureCube(), ForEachInCube(), CleanPlantOnTile(), DamageWall() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, GetMissionSpotsFromUnitsOnZone(), FromRecord(), CountSelectableSpots(), GetAmountByType(), CreateFromSpot(), switch(), Save() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, Perpetuum.Zones.NpcSystem.Presences, RemoveFlock(), ResetDynamicDespawnTimer(), OnUpdate(), OnFlockAllMembersDead(), OnPresenceExpired() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, OnAggression(), IsHostilePlayer(), IsHostileFor(), Kill(), IsHostile(), UpdateVisibility() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.12
Nodes (16): Flock.cs, GetSpawnPosition(), GetBehavior(), GetHomePosition(), foreach(), SpawnAllMembers(), Perpetuum.Zones.NpcSystem.Flocks, OnMemberDead() (+8 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, CreateDirectory(), AppendAllLines(), AppendAllText(), MoveFile(), GetFiles(), Exists() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, catch(), using(), while(), Perpetuum.Modules, if(), LargeDrillerModule() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, LogWarn(), HasFlag(), LogInfo(), LogError(), WhenAll(), return(), ToPrintableXml() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo(), LootService, CreateNpcLootInfoFromRecord(), LoadNpcLootInfosFromDb(), IntrusionLootInfo() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, if(), for(), FastRandom(), NextInt(), NextFloat(), NextDouble() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, Rent(), OnCreateTerraformProject(), ReadBody(), Perpetuum.Groups.Corporations, WriteBody(), SetRegistration(), UpdateValidUntil() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, switch(), using(), UpdateProperty(), CreateBeam(), CalculateEp(), ConsumeAmmo(), catch() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, OnDeleteFromDb(), GetAssignmentInfo(), IsDeleteAllowed(), GetItems(), ToDictionary(), VolumeWrapperContainer, SetItemName() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, ToDictionary(), ReturnMarketItem(), ToString(), PayBackBuyOrder(), IsModifyTimeValid(), IsAffectsAverage() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, Update(), RollNextSpawnTime(), Start(), Stop(), Perpetuum.Services.Relics.RelicManagers, GetNextRelicType() (+8 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, ConvertCharacterWizardSparkIdToSpark(), ActivateSpark(), ResetSparks(), Perpetuum.Services.Sparks, IsSparkUnlocked(), PerpetuumException(), DeactivateSpark() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, ToDictionary(), AcceptVisitor(), GetTeleportDescriptions(), ApplyTeleportCooldownEffect(), CheckDeploymentAndThrow(), ApplyEffect() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, SparkTeleportHelper(), GetAllSparkTeleports(), foreach(), DeleteAndInform(), DeleteAllSparkTeleports(), Get() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, UpdateProperty(), Perpetuum.Modules, OnAction(), if(), OnError(), AddProperty() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, Strip(), IsUpdatable(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, for(), foreach(), BuildTopicFromState() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, RemoveUserUnit(), RemoveDefaultUnit(), Perpetuum.Zones.ZoneEntityRepositories, RemoveUnit(), IZoneUnitService, if() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadTodaysDailyObjectivesAsync(), LoadParticipantCountAsync(), LoadObjectivesAsync(), LoadTiersAsync(), LoadTierDistributionAsync(), LoadActivityRatesAsync(), LoadActiveLast7DaysAsync() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, Perpetuum.Zones.Effects, ProcessExpiredEffects(), RemoveEffectByToken(), ProcessNewEffects(), Apply(), AddEffect(), GetEffectsByCategory() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, if(), for(), GetLayerTypes(), HasFlag(), Any(), while() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, Dispose(), WriteULong(), WriteString(), WriteInteger(), WritePosition(), WriteLong(), WriteFloatBytes() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, TryGet(), GetAll(), Get(), foreach(), Exists(), LoadDefinitionConfigs() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, OnFlockAdded(), foreach(), if(), LoadFlocks(), for(), RandomPresence() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, PutInt(), Packet(), if(), Perpetuum.Zones, CreatePacketHeader(), AppendInt() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, EntityRepository(), if(), foreach(), GetFirstLevelChildren_(), Delete(), BuildTreeFromList() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, Stop(), RefreshPBSFacility(), RemovePBSBase(), return(), Start(), AddPBSBase() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, ToDebugDictionary(), OnUpdate(), Perpetuum.Services.Relics, RemoveFromZone(), OnRemovedFromZone(), BuildAndAddToZone(), AbstractRelic (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, if(), Clamp(), GetLines(), AllowExtras(), return(), RemoveComment() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, SetDespawnTime(), ApplyEffect(), AddProperty(), Perpetuum.Zones.FieldEffectGenerators, if(), GetTargetUnits() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, Save(), RobotTemplatesViewModel(), ReloadAsync(), RemoveRow(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), ExportTemplateAsync() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, Perpetuum.Zones.Effects, Factory(), EnableModifiers(), WithCorporationEid(), SetOwnerToSource(), SetSource(), WithCorePerTick() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, ResolvePresenceName(), RemoveSelected(), ResolveEntityName(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), OnSelectedRowChanged() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, OnSubscribe(), GetNextWeather(), if(), GetRandomWeather(), WeatherService(), WeatherInfo() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildUpsertActivityRate(), Perpetuum.AdminTool.Seasons, BuildUpdateTier(), BuildUpdate(), BuildUpdateObjective(), BuildUpdateLeaderboardReward(), BuildDeactivate() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, OnValidateClick(), OnSaveClick(), OnNewClick(), OnReloadClick(), OnStructuredEditClick(), OnDiscardClick() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, IsSpawnTooClose(), GetRelicCount(), GetNextRelicType(), GetRelicListDictionary(), Update(), MakeRelic(), Perpetuum.Services.Relics (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), ThrowIfFalse(), ThrowIfError(), return(), ThrowIfNotNull(), ThrowIfZero() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, UpdateSinkWarning(), if(), LoadAsync(), OnIsLoadingChanged(), foreach(), Perpetuum.AdminTool.ViewModels (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.13
Nodes (15): Gate.cs, UseItem(), GetDebugInfo(), AcceptVisitor(), OnDamageTaken(), IsHostileFor(), GetUnitsWithinRange2D(), IsVisible() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, if(), FlushInsertList(), foreach(), FlushLogInfos(), Perpetuum.Services.MissionEngine, LoadTerminalPositions() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, CheckReinforcements(), CheckState(), ExpireWave(), CleanupAllAttackers(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, SapAttackerSpawner() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, using(), ZoneTerraformTest, while(), TryDoOperationAndCheckAffectedBySlope(), CheckOneTileBySlope(), CalculateSlopeByAltitude(), AreaTestProgramCodeSourceMethod() (+7 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, InsertStandingLog(), GetStandingForCharacter(), GetAll(), GetStandingLogs(), InsertOrUpdate(), DeleteNeutralStandings() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, FieldTerminal(), if(), GetPublicContainer(), GenerateName(), GetFieldTerminalInfo(), SendInfoToCharacter() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, NpcLootViewModel(), catch(), MatchesFilter(), SuggestNextDefinition(), TryAddNew(), SaveAll(), ResolveName() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, ZoneEffectHandler(), OnZoneEffectRemoved(), InitCollection(), if(), OnZoneEffectAdded(), OnEnterZone() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, ToDictionary(), SetPosition(), GetByNameFromDB(), CreateRelicInfoFromRecord(), GetByIDFromDB(), RelicInfo() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, CreateDelayState(), CreatePortalState(), if(), for(), foreach(), GetSummonerPlayer() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonStatus(), SeasonInfo(), SeasonDeactivate(), SeasonRedeliverLeaderboard(), SeasonForceEnd(), SeasonAddTier(), SeasonAddLeaderboard() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, RemoveThreshold(), RemoveMember(), RenameSet(), CreateSet(), AddMember(), AddThreshold(), Perpetuum.AdminTool.ViewModels (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, TryGetStanding(), Remove(), ReloadStandingForCharacter(), ToDictionary(), StandingInfo(), Init(), GetReputationFor() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, CalculateVolume(), GetByName(), Get(), Exists(), EntityDefault(), GetByEid() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, switch(), return(), DefaultCorporation(), AddNewCharacter(), AddMember(), IsFreelancerCorporation() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, catch(), SaveAll(), ResolveTemplateName(), RemoveSelected(), RobotTemplateRelationsViewModel(), ResolveEntityName(), ReloadAsync() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, WeaponAmmo, ModifyOptimalRange(), UpdateCleanDamages(), UpdateAllProperties(), Perpetuum.Modules.Weapons, if() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, using(), SeasonRepository(), if(), VALUES(), WITH(), while(), TierDistributionRow() (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, Get(), DeleteAll(), CreateFromRecord(), DeleteById(), Factory(), values() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, Position(), RelicSpawnInfo(), RelicSpawnInfoRepository(), Perpetuum.Services.Relics, RelicSpawnInfoReader(), HasPosition() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, Update(), ToHomeAI(), ToAggressorAI(), SelectScreenFriendly(), IsValidCoverPosition(), Point(), Perpetuum.Zones.NpcSystem.AI (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, LoadFlocks(), OnWaveSpawn(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, OnPresenceExpired(), InitStateMachine(), foreach() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetSourceRange(), SetDescription(), SetLandingSpot(), SetActive(), SetListable(), SetId(), UseTimeout() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, GangManager(), CreateGang(), Finish(), DisbandGang(), ChangeLeader(), RemoveMember() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, if(), Init(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, EscalatingPresenceFlockSelector(), EscalatingFlocksReader, GetMaxLevelForPresence() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, NormalizeNoise(), KeepOutDist(), MineralNodeGeneratorBase(), IsValid(), IsKeepOutMaterial(), GenerateNoise(), FindStartPosition() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, LevelTerraformingOperation(), OnAction(), Perpetuum.Modules.Terraforming, PerpetuumException(), SimpleTileTerraformingOperation(), GetTerraformingOperation() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, GetItemShop(), foreach(), GetDefaultDockingBases(), GetDockingBase(), GetTrainingDockingBase(), GetPublicContainer(), GetStationService() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, IsMember(), PrivateAlliance, Perpetuum.Groups.Alliances, LoadCorporationsFromDb(), IsCorporationMember(), GetOrThrow() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, AcceptVisitor(), if(), Insert(), Perpetuum.Zones.Terrains.Materials.Minerals, Update(), GravelRepository() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, Update(), Get(), ChannelMemberRepository, ChannelMember(), Delete(), Perpetuum.Services.Channels (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, EnergyStateFactory(), ActiveWork(), ActiveEnergyState(), ApplyCurrentEffect(), OnEffectRemoved(), Init(), OnApplyEffect() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, return(), PathFinderNodePassableHandler(), Perpetuum.PathFinders, RegisterDebugHandler(), PathFinderNode(), PathFinderDebugHandler() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.14
Nodes (14): Egg.cs, Validate(), UseItem(), StartProgressBar(), ClearSummoners(), AcceptVisitor(), CheckSummoners(), RemoveSummoner() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.14
Nodes (14): Area.cs, ToString(), Point(), IntersectsWith(), GetRandomPosition(), Perpetuum, GetPositions(), GetOffset() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, GetNonRedeemedCampaignIds(), GetGoodiePacks(), GetAll(), GetMyRedeemableItems(), CreateItems(), SetRedeemed(), RedeemableItem() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, OnChassisDefinitionChanged(), CategoryFlagsMask(), for(), ModuleData, while(), ToInt(), Perpetuum.AdminTool.ViewModels (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, SampleDecorEnvironment(), DrawDecorEnvironment(), InsertDecorSql(), Perpetuum.Zones.Decors, IDecorHandler, SpreadDecorChanges() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, OnVmPropertyChanged(), OnRemoveSelectedClick(), OnSaveClick(), Perpetuum.AdminTool.Views, TranslationsView(), OnReloadClick(), OnAddLanguageClick() (+6 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, AnyMissionFromTheListRunning(), AddMissionInProgress(), NofRunningMissions(), GetMissionsInProgress(), AnyMissionOfCategotryRunning(), MissionInProgressCollector (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, SaveNewPackage(), LoadAsync(), BuildEnglishNameMap(), DeletePackage(), AddItem(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, RemovePseudoThreat(), if(), LookingForHostiles(), RecalculateOptimalCombatRange(), RecalculateMaxCombatRange(), foreach(), AddThreat() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, Shutdown(), SendStateToAll(), StartShutdown(), StateToDictionary(), SendToAll(), Perpetuum.Host (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, OnStateChanged(), SetupEffect(), RemoteCommandTranslatorModule(), Perpetuum.Modules.RemoteControl, ItemPropertyModifier(), AcceptVisitor() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, RemoveFromZone(), ToDebugDictionary(), SetAlive(), SetLoots(), PopRelic(), Perpetuum.Services.Relics (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, RefreshNowAsync(), LoadPricingTraceAsync(), LoadOrdersAsync(), Perpetuum.AdminTool.AutoMarket, LoadTradeListAsync(), LoadGatherBreakdownAsync(), LoadConfigAsync() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, catch(), AddBasketItem(), CanRefresh(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, foreach() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, TerrainUpdateNotifier(), ForceUpdateGrids(), GetVisibleArea(), foreach(), Perpetuum.Zones.Terrains, if() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, NatDeviceNotFoundException(), foreach(), DiscoverDevicesAsync(), if(), DiscoverDeviceAsync(), ReleaseSessionMappings() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, using(), Perpetuum.Zones.Terrains.Materials.Minerals, MineralNodeRepository(), Insert(), NullMineralNodeRepository, Update() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.15
Nodes (13): Position.cs, Point(), TotalDistance2D(), IsWithinRangeOf2D(), IsInRangeOf2D(), Position(), GetRandomPositionInRange2D(), GetUlongHashCode() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.15
Nodes (13): Area.cs, FromRadius(), Contains(), Distance(), Equals(), for(), Slice(), SqrDistance() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, CategoryFlagsExtensions(), while(), return(), Perpetuum, IsCategory(), IsCategoryExists() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, Update(), Perpetuum.EntityFramework, GetChildrenCount(), GetFirstLevelChildrenByCategoryflags(), GetChildByDefinition(), CreateEntityFromRecord(), GetName() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, while(), SubmitItem(), UpdateOrDeleteItem(), UpdateProgess(), PlayerItemProgress, IsInRangeOf3D(), GenerateSpecimenProcessingItemList() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, ResolveSpawnName(), TryAddNew(), ReloadAsync(), RemoveSelected(), SaveAll(), Perpetuum.AdminTool.ViewModels, MatchesFilter() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, SendBeamsToPlayer(), Perpetuum.Zones, if(), foreach(), for(), CreateBeam() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, ProcessComponentRequirement(), GetRequiredComponentsInfo(), GetPrototypeDefinition(), Perpetuum.Services.ProductionEngine, Factory(), SpawnRequiredComponentsAdmin(), ToString() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, Open.Nat.Discovery, foreach(), if(), CloseUdpClients(), catch(), Discover() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, ToString(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb(), SetTargetFromConfig(), ToDictionary(), IsBetterThanOther() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, switch(), return(), Perpetuum.Groups.Alliances, GetAllRoles(), IsAnyRole(), if() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, GetByAlliance(), GetAllianceName(), GetAllianceEidByCorporationEid(), LoadAllianceRaces(), GetPureCorporationFromAllianceByPostFix(), GetPureCorpsByAlliance(), LoadAll() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, Perpetuum.AdminTool.ViewModels, nameof(), OnCloneSourceChanged(), NewItemDialogViewModel(), LoadCloneAsync(), SeedTranslations(), CanSave() (+5 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, FindPassablePointInRadius(), DoAoeDamage(), CheckLinearPath(), DoAoeDamageAsync(), ToWorldPosition(), ILayerFileIO, IsValidPosition() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, OnAction(), UpdateProperty(), switch(), Perpetuum.Zones.Scanning.Modules, GeoScannerModule(), AddEffectModifier() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, OnPresenceExpired(), GetHomePos(), GetNextWave(), NpcSpawnEventHandler(), HandleMessage(), FindSpawnPosition(), CheckMessage() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, Update(), foreach(), switch(), Start(), Perpetuum.Services.MissionEngine, if() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, TrainingExitStrategy(), switch(), if(), Perpetuum.Zones.Teleporting.Strategies, HardcodedLookUp(), DoTeleport() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, return(), ListFolder(), Perpetuum.Services.Mail, NewMassMailCount(), OpenMail(), foreach() (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, ItemPropertyModifier(), if(), Decrease(), Increase(), AddOverheatEffect(), switch() (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, IsWalkableForNpc(), Perpetuum.Zones, Position(), SaveLayers(), CreateArea(), IsWalkable() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, ReceiveCallback(), OnDisconnected(), OnProcessOutputPacketData(), Perpetuum.Network, OnProcessOutputRawData(), fixed(), Dispose() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, SwitchZoneDegrade(), using(), ZoneSetTilesControl(), LockOrUnlockZoneLayers(), CheckZoneId(), if(), HandleLocalRequest() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, OnNext(), OnError(), if(), Observable, OnCompleted(), Create() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): NewItemDialog.xaml.cs, NewItemDialog.xaml.cs, PickCalibrationCategory_Click(), PickAttributeMain_Click(), Perpetuum.AdminTool.Views, PickCalibrationAttribute_Click(), NewItemDialog(), InitializeComponent() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, Perpetuum.RequestHandlers.Zone.Containers, GetFieldTerminal(), InRange(), if(), HandleRequest(), CheckPvpState() (+5 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.15
Nodes (13): PerpetuumBootstrapper.cs, PerpetuumBootstrapper, Perpetuum.Bootstrapper, Init(), GetContainer(), WriteCommandsToFile(), using(), switch() (+5 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, LoadAgeBucketsAsync(), if(), EconomyMarketHealthRepository(), return(), LoadMarketDataAsync(), Perpetuum.AdminTool.Economy (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, SpreadDecorChanges(), UpdateDecorSql(), SpreadDecorDelete(), DecorObjectsToDictionary(), InsertDecorSql(), foreach(), DrawDecorEnvironment() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.15
Nodes (13): SessionManager.cs, using(), IsOnline(), Contains(), Get(), foreach(), Start(), Perpetuum.Services.Sessions (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, while(), Stop(), RunAction(), ProcessLayerActions(), Update(), Start() (+5 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, Perpetuum.Zones, EnqueueLayerUpdates(), NullZoneSession, CancelLogout(), SendTerrainData(), SendBeamIfVisible() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, using(), if(), CheckPvpState(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers, UnequipAmmo (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, GetSpecificMappingAsync(), for(), GetAllMappingsAsync(), GetExternalIPAsync(), RegisterMapping(), ReleaseSessionMappings(), Open.Nat (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToClient(), SendToAll(), SendToAccount(), SendToCharacters(), SendToCharacter(), Perpetuum (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, ToString(), Perpetuum.Services.RiftSystem, IsExcluded(), TrySpawnRift(), IN(), GetPosition(), GetDestinations() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, Initialize(), GetWallHealerRadius(), HealWallsInRadius(), GetWallHealerCycleTime(), CreateDeployableItem(), WallHealer, OnEnterZone() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, Stop(), ReleaseAllUpnp(), Map(), return(), InitRelayManager(), InitContainer(), catch() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, Update(), SetupEffect(), OnApplyingEffect(), RemoveEffect(), SetRenewRequired(), Perpetuum.Modules.EffectModules (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, GetCell(), foreach(), for(), FloodFill(), GetCells(), Perpetuum.Collections.Spatial (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, DataRecordStepper(), default(), Contains(), GetValue(), GetStepper(), valueFactory(), RecordToDictionary() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, UpdateVisibilityOf(), IsVisible(), UpdateVisibility(), UpdatePlayerVisibility(), Perpetuum.Units, GetVisibility(), foreach() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, NextWaveReady(), SpawnNextWave(), SetSpawnDelay(), RunTask(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, CheckTimer(), FindSpawnPosition() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, ServerInfo, PostCurrentServerInfoToWebService(), SaveServerInfoToDb(), Serialize(), Perpetuum.Services.Relay, IServerInfoManager (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, ItemProperty(), AppendToPacket(), foreach(), IsRelated(), AddToDictionary(), ToString(), ToDictionary() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, OnStateChanged(), if(), Clear(), DirectClear(), Update(), Perpetuum.StateMachines (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, GetDefinitionsByCategoryFlag(), GetByEid(), Perpetuum.EntityFramework, GetByName(), IEntityDefaultReader, GetAll() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, UpdateWeightToSql(), Perpetuum.Zones.PBS.Connections, ToString(), return(), ToDictionary(), DebugDictionary(), DeleteFromDb() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, foreach(), catch(), EnqueuePlayer(), Factory(), ProcessQueue(), ProcessQueueAsync(), RemovePlayer() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, FindNextRoamingPosition(), Distance(), CompareTo(), CalculateCost(), while(), GetHashCode(), ToString() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, switch(), Factory(), FeedbackTypeSelector, Perpetuum.Zones.Terrains.Terraforming, Point(), VisitSingleTileTerraformingOperation(), using() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, GetAllByFacility(), foreach(), Delete(), GetAll(), switch(), ProductionInProgress(), ProductionInProgressRepository() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.17
Nodes (12): Presence.cs, Update(), RemoveFlock(), ToString(), Perpetuum.Zones.NpcSystem.Presences, ToDictionary(), LoadFlocks(), AddDebugInfoToDictionary() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.17
Nodes (12): Damage.cs, DamageInfo(), CalculateDamages(), DamageBuilder, Damage(), CalculatePlantDamages(), WithDamages(), IDamageBuilder (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, AddToDictionary(), DockingBaseMapVisibility(), if(), SetDockingBaseVisibleOnMap(), OnSave(), Perpetuum.Zones.PBS (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, Init(), EconomySnapshotService, catch(), if(), Stop(), Start() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, OnSummonSuccess(), PerpetuumException(), Perpetuum.Zones.PBS, OnEnterZone(), OnRemovedFromZone(), Initialize(), GetConstructionRadius() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, ToDictionary(), Init(), MissionAgent(), if(), Perpetuum.Services.MissionEngine.Missions, FromRecord() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, Refinery, Perpetuum.Services.ProductionEngine.Facilities, RealMaxSlotsPerCharacter(), Refine(), RefineQuery(), GetMaterialMultiplier() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, Use(), OnUpdate(), IsInAlarmSwitchRange(), Perpetuum.Services.MissionEngine.MissionStructures, Update(), CreateSuccessBeam(), AcceptVisitor() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, Build(), AddEntityInfo(), AddItemInfo(), Perpetuum.RequestHandlers, GetEntityDefaults(), if() (+4 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, GetNextPresence(), GetAllActivePresences(), GetActivePresence(), for(), ToString(), if() (+4 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, UpdateVisibility(), OnUnitLockStateChanged(), OnUpdate(), Perpetuum.Zones.RemoteControl, UpdateUnitVisibility(), OnAggression(), IsDetected() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, if(), IMineralConfiguration, foreach(), MineralConfigurationReader, Perpetuum.Zones.Terrains.Materials.Minerals, ReadAll() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, CorporationHangarRentInfo, AddItem(), AcceptVisitor(), if(), PublicCorporationHangarStorage(), PerpetuumException() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, BuildInsertSet(), BuildDeleteMember(), BuildInsertMember(), BuildDeleteThreshold(), BuildDeleteSet(), SetIdExpr() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, GetParentModule(), Ammo, GetOrLoadParentEntity(), AcceptVisitor(), ModifyCycleTime(), Perpetuum.Items.Ammos (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, Perpetuum.Services.ExtensionService, GetPrerequiredExtensionsOf(), GetExtensionPrerequireTree(), GetRequiredExtensions(), GetExtensionsByAggregateField(), GetExtensionIDsByName(), GetExtensionByName() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, OnAddClick(), InitializeComponent(), if(), PresencesView(), OnShowFlocksClick(), OnSaveClick() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, using(), UnstackAmount, if(), HandleRequest(), CheckContainerType() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, RelocateItems, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, RemoveMember(), JoinMember(), IGangManager, Perpetuum.Groups.Gangs, GetGangByMember(), GetGang() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, Contains(), AddOrUpdateIndustrialTargetWithValue(), Clear(), ToDebugString(), if(), Remove() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, GetLandMineEids(), Corporation, Get(), Create(), GetProximityProbeEids(), Perpetuum.Groups.Corporations (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, GetRandomByMissionLevelAndRaceID(), FilterByRaceID(), FilterByMissionLevel(), if(), GetRelatedTemplate(), GetRelatedTemplateOrDefault() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, FromRecord(), ArgumentOutOfRangeException(), DrawEllipseOnPoint(), DrawMissionTargetLog(), DrawOneCategory(), while(), SendBitmapFinished() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, LoadIdleNicAsync(), EconomyMoneySupplyRepository(), LoadAllBalancesAsync(), LoadAsync(), LoadTop10CorpAsync(), LoadTotalNicAsync() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo(), if(), using(), HandleRequest(), CheckPvpState() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, Stop(), SendBeam(), SendTerrainData(), SendPacket(), SendBeamIfVisible(), Perpetuum.Zones (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, UpdateUnitRelations(), Perpetuum.Zones, GetUnitsWithinRange2D(), IsAnyConstructibleWithinRadius2D(), IsUnitWithCategoryInRange(), IsOverlappingWithCategory(), GetUnits() (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, SetDespawnTime(), OnDeviceDead(), ReloadRegistration(), OnUnitsFound(), SendDeviceDead(), SendDeviceCreated(), if() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, if(), AcceptVisitor(), CorporateHangarFolder, CreateCorporateHangarFolder(), AddItem(), SetLogging() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, if(), ClientConnection(), Connect(), EnqueueCompletionSource(), SendHandshakeAsync(), Perpetuum.Network (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, GetDebugInfo(), AcceptVisitor(), CreateWarmUpEnergyState(), CreateActiveEnergyState(), TryCollectCoreConsumption(), OnEnterZone(), Perpetuum.Zones.PBS.ProductionNodes (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, Perpetuum, IsInRange(), return(), ToVector2(), OffsetInDirection(), Distance(), FloodFill() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, OnArmorChanged(), AppendToPacket(), if(), HasFlag(), Unit, return() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithType(), WithState(), WithTarget(), WithSource(), WithVisibility(), WithSlot(), Beam() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, ValidateSelectedPoints(), TargetSelectionValidator(), LoadAllValidators(), ITargetSelectionValidator, Perpetuum.Services.MissionEngine.MissionDataCacheObjects, TwoPointIslandValidator() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, using(), SendWelcomeMailExitTutorial(), SendWelcomeMailBeginTutorial(), NewMailCount(), Perpetuum.Services.Mail, OpenMail(), MoveToFolder() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, ToString(), MissionStandingRequirement(), ToDictionary(), MissionStandingChange(), Perpetuum.Services.MissionEngine.Missions, MissionIssuer() (+4 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, SendModuleErrorToPlayer(), HandleOffensivePVPCheck(), if(), IsInRange(), ModifyValueByOptimalRange(), GetLineOfSight(), CreateBeam() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, if(), IChannelLogger, ChannelLogger(), ChannelLoggerFactory(), MemberJoin(), MemberLeft() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, RawSqlChange(), BuildDeletePackageItem(), BuildUpdatePackage(), foreach(), BuildInsertPackageItem(), BuildInsertPackage() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, foreach(), BuildStatChanges(), AddIfChanged(), BuildInsertEntityWithStats(), ComputeChanges(), ComputeDeleteChanges() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, CreateSocketsAndAddGateways(), catch(), Discover(), IsSearchAddress(), PmpSearcher(), Open.Nat.Pmp (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, ToDictionary(), AcceptVisitor(), Perpetuum.Zones.Teleporting, OnEnterZone(), if(), GetTeleportDescriptions() (+3 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.18
Nodes (11): SAP.cs, if(), AppendTopScoresToPacket(), BroadcastSAPInfoPacket(), foreach(), ExtendTimerOnce(), using(), SendSAPPlayerInfoPacketToPlayer() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, AddProcess(), IProcessManager, foreach(), if(), RemoveProcess(), Start() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, return(), Insert(), PerpetuumException(), GetBySteamId(), Perpetuum.Accounting, GetAll(), AccountRepository (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, BuildUpnpNatDeviceInfo(), for(), IsValidControllerService(), IsValidClient(), CreateUdpClients(), Open.Nat.Upnp, ReadXmlResponse() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, Perpetuum, return(), ToDictionary(), ToString(), GetHashCode(), FromDbDataRecord() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, FindParentEntitiesVm(), EntityDetailView(), while(), Perpetuum.AdminTool.Views, OnPickCategoryClick(), OnSaveClick(), OnDeleteEntityClick() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, ToDictionary(), TierInfo(), ToString(), return(), GetHashCode(), if() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, SetBandwidthUsage(), Scoop(), SetCommandRobot(), RemoteChannelDeactivated(), OnBeforeRemovedFromZone(), OnUpdate(), Perpetuum.Zones.RemoteControl (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, BoundingArea(), Start(), HighwaySegmentInfo, IsPointWithinRange(), Perpetuum.Zones.PBS, GetLiveHighwaySegments(), using() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, GetStandingForCharacter(), Delete(), DeleteNeutralStandings(), GetAll(), IStandingRepository, InsertOrUpdate() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, ToString(), OnHandleMissionEvent(), if(), ToDictionary(), ProgressCounter(), foreach(), AttachToUnit() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, return(), InitConnected(), GetPricePerSecond(), GetStorage(), if(), GetDockingBase(), CreateSystemStorage() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, Perpetuum.Zones.PlantTools, Deploy(), foreach(), GetTargetPlantType(), CountNonDiagonalPlants(), using(), while() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, PerpetuumException(), LogTransaction(), return(), PrivateCorporation(), GetMemberRole(), CancelAllCorporationOrders(), CanPayOut() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, LoadRawmatLast30Async(), LoadInsuranceCoverageAsync(), Perpetuum.AdminTool.Economy, LoadNicOutLast30Async(), while(), LoadActivePlayerCountAsync() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, CreateActiveEnergyState(), Perpetuum.Zones.PBS.ArmorRepairers, GetDebugInfo(), GetChargeAmount(), OnUpdate(), OnEnterZone(), TryCollectCoreConsumption() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, ThreatManager, Remove(), ToDebugString(), if(), Contains(), foreach() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, SerializeObject(), switch(), if(), ConvertIntArray(), ConvertLong(), converter(), ConvertFloat() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, ReturnToHomePosition(), ToAggressorAI(), ToRetreatIndustrialDroneAI(), Update(), UpdateIndustrialTarget(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, Perpetuum.Zones.Scanning.Modules, ScanItems(), Visit(), OnTargetScanned(), if(), ContainerScannerModule (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.18
Nodes (11): Egg.cs, AddSummoner(), OnSummonSuccess(), Exit(), Enter(), foreach(), if(), WaitForSummonersState() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, GetHarvestedAmountPerCycle(), Factory(), switch(), PerpetuumException(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, PlantHarvester() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, OnSaveClick(), InitializeComponent(), OnTestClick(), if() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, GetZoneRelicConfiguration(), GetMax(), GetZoneConfig(), GetTimeSpan(), CreateRelicZoneConfigFromRecord(), RelicZoneConfigRepository() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Perpetuum.Services.Channels, Update(), IsMember(), HasMembers(), Get(), Delete() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, _updater(), Start(), Update(), Perpetuum.Threading.Process, CompositeProcess(), AnonymousProcess() (+3 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Add(), BeamService(), Clear(), foreach(), OnSubscribe(), Subscribe() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.18
Nodes (11): Module.cs, Perpetuum.Modules, GetPropertyModifiers(), GetPropertyModifier(), ParentIsPlayer(), BuildModuleInfoPacket(), UpdateProperty(), Unequip() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, catch(), Perpetuum.Zones.CombatLogs, if(), Factory(), Log(), Expired() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach(), GetColorBySpotType(), if(), DrawWorstSpotsMap(), WriteReportByType() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, GetGangIDByMember(), DeleteMember(), GetAll(), Get(), Delete(), UpdateMemberRole(), Perpetuum.Groups.Gangs (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, OnAddClick(), FlocksView(), InitializeComponent(), if(), while(), OnSaveClick() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, CleanUpHangarAccess(), CleanUpCharacterPBSRoles(), HasRole(), GetHighestContainerAccess(), ClearRole(), HasAllRoles(), GetRelatedRemoveAccess() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.18
Nodes (11): Presence.cs, OnUpdate(), Presence(), OnFlockRemoved(), if(), CreateAndAddFlocks(), foreach(), CreateAndAddFlock() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, OptionalPropertyCollection, GetUpdatedProperties(), OptionalPropertyChangeEventHandler(), if(), OnPropertyChanged(), Get() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), CharacterTechTreeLogger(), Perpetuum.Log, GetLogEventRecords(), LogEventBase() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, WriteLog(), ComputeRetreatDestination(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, FillModuleActivators(), Enter(), ShouldStopFleeing() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.35
Nodes (11): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, InsurancePriceRefreshService, if(), catch(), Update(), RefreshAsync(), Stop() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, if(), ConsumePlasma(), AddProperty(), AcceptVisitor(), Perpetuum.Modules, OnAction() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, using(), AddOwnerIncome(), DoSiegeCorporationSharePayOutAsync(), GetMySitesLog(), foreach(), DoSiegeCorporationSharePayOut() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, while(), CalculateHashCode(), InsertAndGetIdentity(), if(), Perpetuum.Data, foreach() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, while(), ToAsync(), ToCompositeProcess(), Perpetuum.Threading.Process, AsyncProcess(), AsTimed() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, UpdateBlob(), UpdateBlobLevel(), Perpetuum.Zones.Blobs, BlobEffectProperty(), CalculateValue(), if() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, ToPosition(), Position(), ToDictionary(), Tile, SampleEnvironment(), FromDictionary(), CollectBlockingHeight() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, Multiply(), Add(), ArgumentOutOfRangeException(), AppendToPacket(), AddToDictionary(), ToString(), Perpetuum.Items (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, SelectById(), TryGet(), Perpetuum.Services.ExtensionService, GetLevel(), CharacterExtensionCollection(), foreach() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, Perpetuum.Items.Templates, ModulesFromDictionary(), ItemsFromDictionary(), OnBuild(), OnValidate(), ItemScoreSum(), BuildComponents() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, ToString(), switch(), GetIssuerCorporationByCategory(), Init(), Perpetuum.Services.MissionEngine.MissionStructures, Insert(), ContainerLocator (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, Perpetuum.Collections.Spatial, ToString(), while(), ToArea(), IsNeighbouring(), GetHashCode(), Area() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetPropagatedPrimary(), TargetRandom(), TargetWithinOptimal(), TryInvokeStrategy(), TargetClosest(), GetStrategy(), CombatTargetSelectionStrategy() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, OutpostRelicManager(), Perpetuum.Services.Relics, RollNextSpawnTime(), RefreshBeam(), if(), FindRelicPosition() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, while(), TryGetMaxHomeRange(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, GetHashCode(), ToString(), foreach(), FindNextRoamingPosition() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, LoadFromClone(), if(), HasDuplicateIngredients(), Initialize(), foreach(), UpdateCategory() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, RemoveEffects(), OnEffectChanged(), if(), Remove(), foreach(), while(), ContainsEffect() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, GetForZone(), CreateZoneRiftConfigFromRecord(), ZoneRiftConfigReader(), GetZoneConfig(), GetMaxRifts(), ZoneRiftConfig() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, Generate(), for(), foreach(), SplittableLootGenerator(), if(), LootGenerator() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, ServerStart(), if(), Perpetuum.ServerService2, PerpetuumServerService2(), ExecuteAsync(), StopServer() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, IStandingHandler, GetReputationFor(), GetStandingsList(), GetStandingLogs(), SetStanding(), WriteStandingLog() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, foreach(), Create(), EnqueueMove(), IsUpdateValid(), Perpetuum.Players, StopAndDispose(), Stop() (+2 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, Perpetuum.Robots, UpdateRelatedProperties(), InitProperties(), CheckPowerGridForModule(), BuildPropertiesDictionary(), CheckCpuForModule(), CamouflageBonus() (+2 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, AddToWallet(), TransferCredit(), if(), CharacterWalletHelper(), GetWallet(), SubtractFromWallet() (+2 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, if(), SendAllPresetsToCharacter(), Sender(), Perpetuum.RequestHandlers.FittingPreset, CorporationFittingPresetRepository(), CharacterFittingPresetRepository() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, SetOnlineStatus(), OnLoadFromDb(), OnUpdateToDb(), Perpetuum.Zones.PBS.EnergyWell, OnInsertToDb(), PBSActiveObjectAction(), ExtractWithinRange() (+2 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, Perpetuum.RequestHandlers.Trades, CheckTradersAndThrowIfFailed(), if(), lock(), HandleRequest(), catch() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, GetFormula(), IsPublic(), if(), AggregateFieldExtensions(), GetDefaultValue(), switch() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SetOnlineStatus(), OnConstructionLevelChanged(), SendAttackAlert(), OnOnlineStatusChanged(), OnOrphanedStateChanged(), SendNodeUpdate(), SetToDeconstruct() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, SpawnRelic(), RefreshBeam(), while(), using(), UpdateRelics(), if(), DoGetRelicListDictionary() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetResultingDefinitionFromCalibrationDefinition(), IsPrototypeDefinition(), Perpetuum.Services.ProductionEngine, IsItemResearchable(), GetPrototypePair(), GetItemReserchLevelByCalibrationProgram(), GetOriginalDefinitionFromPrototype() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, foreach(), AddBonus(), ActiveBonuses(), MissionBonusCollector, GetBonusWithConditions(), RemoveBonus() (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, foreach(), PickClosestTerminalForProduction(), PickClosestMissionLocation(), GenerateFakeInfoForArtifact(), GenerateFakeInfoWithSearchOriginAndRandom(), if(), MissionTargetSuccessInfoGenerator() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, Save(), using(), Perpetuum.Zones.RemoteControl, SetTurretType(), OnBeforeRemovedFromZone(), catch(), IsHostileFor() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.20
Nodes (10): Item.cs, UpdateAllProperties(), GetBasePropertyModifier(), foreach(), if(), StackTo(), Unstack(), CheckOwnerOnlyCharacterAndThrowIfFailed() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, using(), HandleRequest(), SetItemName(), CheckContainerType(), CheckFieldTerminalRange() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, VisitAmmo(), Perpetuum.Modules, ClearChildren(), InitAmmo(), GetAmmo(), ConsumeAmmo(), CheckLoadableAmmo() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetNextWave(), CheckState(), ExpireWave(), FindSpawnPosition(), CheckReinforcements(), GetActiveReinforcments() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, HandleRequest(), using(), UnpackItems(), Perpetuum.RequestHandlers.Zone.Containers, Perpetuum.RequestHandlers (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, foreach(), AddConfigRow(), LoadFromClone(), Initialize(), Perpetuum.AdminTool.NewItem, RemoveConfigRow() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonPackageItem, SeasonTier, SeasonObjective, Perpetuum.Services.Seasons, Season, SeasonCharacterPoints (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, if(), Point(), SqrDistance(), Position(), ToPosition(), Vector2(), for() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, if(), ReadBytes(), for(), BinaryStream(), AppendByte(), AppendInt(), AppendByteArray() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, GetUnit(), Perpetuum.Zones, RemoveUnit(), GetPlayer(), IZone, SetGang() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, DrawEnvironmentByUnit(), DrawEnvironmentForDecor(), ZoneExtensions, Perpetuum.Zones, DrawEnvironmentByDefinitionAndPosition(), DrawBlockingByDefinition(), CleanBlockingByDefinition() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, if(), CheckNonConcreteAndThrow(), for(), PlaceConcreteOrThrow(), PutPlantOrThrow(), IsWallConditionsMatch(), PlantSeedDeployer() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, Update(), using(), Perpetuum.Services.MarketEngine, CleanUp(), if(), MarketCleanUpService() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, LoadZoneTargets(), ToString(), SetCurrentTargetOrder(), Perpetuum.Services.MissionEngine.Missions, Init(), CreateFromRecord(), CreateFromProgressUpdate() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, GetSuccessfullyFinishedMissions(), AddToFinishedMissions(), GetFinishedPeriodicMissions(), FinishedMissionsClearCache(), GetFinishedAndLastMissions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Crypt(), Decrypt(), Perpetuum, Encrypt(), lock(), Rc4() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, OnOpenSettingsClick(), Perpetuum.AdminTool.Views, OnLogoutClick(), InitializeComponent(), Close(), catch() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, RegisterMapping(), PmpNatDevice(), GetAllMappingsAsync(), GetSpecificMappingAsync(), GetExternalIPAsync(), Open.Nat.Pmp, UnregisterMapping() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, ProductionLine(), GetDecalibratedEfficiencies(), CreateFromRecord(), IsActive(), LoadByProductionId(), if(), CalculateDecalibrationPenalty() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Perpetuum.Items.Templates, DeleteByID(), Get(), Delete(), GetAll() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, Perpetuum.AdminTool.NewRobot, RemoveRow(), LoadFromClone(), Initialize(), HasDuplicates(), AddRow() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, DeleteArtifactsByMissionGuid(), GetArtifactLoots(), ArtifactRepository(), GetArtifacts(), DeleteArtifact() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, UpdateActive(), if(), in(), Perpetuum.Zones.Teleporting, TeleportDescriptionRepository(), Insert() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, WeatherService(), ZonesModule, WeatherEventListener(), Perpetuum.Bootstrapper.Modules, foreach(), Load() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, ScoringModeOption(), IsCategoryMatch(), ObjectiveFilterOption(), OnPropertyChanged(), ActivityTypeOption(), if(), foreach() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, OnEnterZone(), AuthorizedCorpOfficers(), Kill(), foreach(), IsDeconstructAllowed(), JoinChannel(), OnUpdate() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, CreateAndEncryptFor(), using(), if(), GetCharacterFromEncryptedTicket(), Encrypt(), Perpetuum.Zones (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, ResetDynamicDespawnTimer(), ToString(), RemoveFlock(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, OnSpawned(), OnFlockAdded(), OnFlockAllMembersDead() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, GetStorage(), IZoneConfigurationReader, Perpetuum.Zones, foreach(), ToDictionary(), GetAll() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, Factory(), ConfigOnlyAllowAdmins(), Build(), RelayInfo, RelayInfoBuilder(), ToDictionary() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, if(), Start(), Perpetuum.Zones.Beams, NewBuilder(), Dispose(), Beam() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RobotTemplateRow(), RobotTemplateSnapshot, Perpetuum.AdminTool.Templates, CreateNew(), OnPropertyChanged(), OnIsQueuedChanged() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, if(), Read(), Perpetuum.Threading, Dispose(), Write(), WriteLock() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, while(), Traverse(), ToDictionary(), GetEnablerExtension(), CreateFromDataRecord(), Perpetuum.Services.TechTree, GetHashCode() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, GetRandomModifier(), BuildIntrusionPacket(), CalculateTime(), foreach(), BuildReinforcePacket(), Perpetuum.Zones.Scanning.Scanners (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Set(), if(), Describe(), Perpetuum.AdminTool.Entities, foreach(), IsSet() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, if(), GetSpreadingBasedWinnerPlantType(), GetWinnerPlantTypeBasedOnFertility(), Perpetuum.Zones.Terrains.Materials.Plants, GetPlantInfoForClient(), for() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Update(), IRepository, GetAll(), Delete(), IReadOnlyRepository, Insert() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, OnCategoryTreeSelectedItemChanged(), EntitiesView(), OnApplyCategoryClick(), InitializeComponent(), Perpetuum.AdminTool.Views, while(), OnShowAllCategoriesClick() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, ZoneSector, ZoneSectorList(), Perpetuum.RequestHandlers, foreach(), HandleRequest(), if() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, if(), EquipmentSetsView(), OnFirstLoaded(), Perpetuum.AdminTool.Views, OnReloadClick(), OnAddThresholdClick() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.20
Nodes (10): Flock.cs, RemoveMember(), OnAllMembersDead(), OnNpcCreated(), Log(), AddMember(), Flock(), if() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), if(), foreach(), catch(), MarketModifyOrder() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, Update(), Insert(), UserZoneUnitRepository(), if(), GetAll() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, TakeOverCeoRole(), Perpetuum.Groups.Corporations, GetExpiredVolunteers(), AddVolunteer(), GetVolunteer(), IVolunteerCEOService (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, PerpetuumException(), SocialConfirmPendingFriendRequest, switch(), Perpetuum.RequestHandlers.Socials, using(), HandleRequest() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, SetupEffect(), Perpetuum.Zones.Effects, GetTargets(), if(), OnTick(), OnRemoved() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetFeeExtensionBonus(), GetFacilityInfo(), catch(), GetTimeExtensionBonus(), GetSlotExtensionBonus(), RealMaxSlotsPerCharacter(), InsuranceQuery() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, WriteLog(), TransportAssignment(), ReturnToLocalPublicContainer(), if(), PaybackReward(), PaybackHalfCollateral(), PaybackCollateral() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, using(), PackItems, HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, TryAdd(), Remove(), QuadTreeNode(), if(), GetItems(), GetNodes() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, UpdateProperty(), if(), SetupEffect(), switch(), ShieldGeneratorModule(), Perpetuum.Modules.EffectModules (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, Perpetuum.Log.Loggers, if(), foreach(), while(), FileLogger(), Factory() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnSaveToDb(), OnPropertyChanged(), Entity(), foreach(), OnCompletedTransaction(), if(), OnEnlistTransaction() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit, HandleRequest(), if(), SetRadiusOnTeleports(), foreach(), Perpetuum.RequestHandlers.Zone (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, OnSummonSuccess(), Perpetuum.Zones.Eggs, IsHostileFor(), AreaBomb, Initialize(), if() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, Load(), InvalidOperationException(), while(), TryAddKey(), Save(), TryAddLanguage(), RemoveRow() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, Timeout(), using(), return(), CommandText(), ExecuteSingleRow(), ExecuteNonQuery(), Perpetuum.Data (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, action(), using(), Perpetuum.Data, TransactionScope(), Query(), DbQueryFactory() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, OnUpdate(), WarmUpCoreState(), PBSTurret(), IsHostileCorporation(), Enter(), EnergyStateFactory(), ActiveCoreState() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, CanApplyEffect(), AddProperty(), OnApplyingEffect(), SetupEffect(), RemoteSensorBoosterModule(), OnError() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, RemoveAggModRow(), RemoveModPropertyRow(), Perpetuum.AdminTool.NewItem, Initialize(), AddAggModRow(), foreach() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Delete(), Get(), GetAllByDockingBase(), Update(), Perpetuum.Services.Sparks.Teleports, GetCommon(), Insert() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, if(), Activate(), Ice(), ExtensionPointActivator(), CreditActivator(), PerpetuumException() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, if(), while(), ToInt(), RobotTemplateEditorRepository(), Perpetuum.AdminTool.Templates, ToLong() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, LoadRobotOrThrow(), if(), GetOrLoadRobotForCharacter(), IsSelected(), GetRobot(), LoadRobot() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, PerpetuumException(), Perpetuum.Accounting, SetBalance(), OnBalanceUpdating(), if(), GetBalance() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, catch(), Disconnect(), OnHandleSocketException(), if(), OnReceived(), Receive(), TcpConnection() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.20
Nodes (10): Layer.cs, SetArea(), GetValue(), GetArea(), fixed(), Perpetuum.Zones.Terrains, if(), CopyAreaToByteArray() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, BuildPath(), CombatAI(), while(), ProcessHostiles(), UpdatePrimaryTarget(), SetPrimaryUpdateDelay(), UpdateHostiles() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, EntityDefaultRow(), EntityDefaultSnapshot, ApplySnapshot(), CreateNew(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Entities (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, while(), ProcessAffectedPositions(), EnqueueTerraformingOperation(), DequeueTerraformingOperations(), if(), AffectedTile(), foreach() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, UnitVisibility(), OnError(), GetDamageBuilder(), OnAction(), foreach(), AddProperty(), ModifyValueByReactorRadiation() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Start(), AttachListener(), foreach(), Log(), Perpetuum.Services.EventServices, OnMessageReceived(), while() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, return(), ExecutionTimeOf(), Perpetuum, Profiler, for(), if() (+2 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, if(), CreatePassableBitmap(), Bitmap(), CreateBitmap(), SaveBitmapHelper(), Perpetuum.Zones (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, VisitTerraformingOperation(), Prepare(), AcceptVisitor(), FillBufferWithCurrentAltitude(), if(), DoTerraform(), return() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, SeasonsViewModel(), Perpetuum.AdminTool.ViewModels, ShowSeasons(), if(), BackToList(), foreach(), OnShowPackagesChanged() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, InitializeComponent(), if(), CategoryFlagsPickerWindow(), Perpetuum.AdminTool.Views, OnOkClick(), OnCancelClick() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, RefreshAsync(), catch(), CanRefresh(), OnIsLoadingChanged(), EconomySinkEffectivenessViewModel(), Perpetuum.AdminTool.ViewModels (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, ToScanResult(), MineralScanResultItem(), if(), Perpetuum.Zones.Scanning.Results, return(), Create() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, CalculateBufferOffset(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSmooth, return(), if() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), GetTeleportDescription(), GetTeleport(), CreateTeleportStrategy(), VisitMobileStrongholdTeleport(), VisitMobileWorldTeleport() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, ToString(), SetData(), foreach(), if(), PerpetuumException(), Perpetuum (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Update(), GetAll(), Channel(), Delete(), ChannelRepository(), Perpetuum.Services.Channels (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, GetBalance(), OnBalanceUpdating(), CharacterWallet(), SetBalance(), Perpetuum.Accounting.Characters, OnCommited() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, Perpetuum.Modules, AcceptVisitor(), if(), OnRepair(), OnError(), OnAction() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, Perpetuum.Services.Trading, lock(), if(), TradeService, AddTrade(), GetTrade() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, SendStandingDataChangedToHosts(), if(), OnStandingUpdated(), GetOrAddStandingHolder(), foreach(), StandingHandler(), SetStanding() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, RedeemableItemInfo(), GoodiePackHandler(), foreach(), Redeem(), for(), if(), CreateFromRecord() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, Perpetuum.AdminTool.ViewModels, OnRowChanged(), RemoveSelectedStat(), Save(), EnqueueDelete(), AddStat(), Discard() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, if(), Check(), CheckExtensions(), CheckItemEnablerExtensions(), ItemEnablerExtensionChecker(), Perpetuum.Items (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, Perpetuum.Services.MissionEngine, IsMissionRunningWithThisCategoryAndLevel(), IsCollectorAvailable(), IsMissionRunningWithThisCategory(), IsConfigMissionAvailable(), CheckTutorialMissions(), GetConfigMissionsByCategoryAndLevel() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, SelectOpposingAlliance(), IsCorporationDefault(), GetAllianceEidByRace(), GetIndustrialCorpByAlliance(), GetAllDefaultCorporationEid(), GetAllianceEidByPostFix(), if() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, if(), GetHistory(), Write(), PlayerDeathLogger(), Perpetuum.Players, WriteLogEventToDb() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, Update(), Start(), Perpetuum.Services.EventServices, GetTimeRemained(), SetEvent(), EndEvent(), GetBonus() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, Perpetuum.Modules.Weapons, ApplyEffectModifiers(), AcceptVisitor(), CheckAccuracy(), GetDamageBuilder(), CalculateValue(), UpdateProperty() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, while(), RefreshAllAsync(), LookupCache, RefreshTemplatesAsync(), RefreshEntitiesAsync(), Perpetuum.AdminTool.Common (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, Set(), EntityDynamicProperties, Perpetuum.EntityFramework, return(), Contains(), Remove(), ToGenxyString() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, HasValidLoots(), foreach(), GenerateLoot(), GetRelicLoots(), CreateRelicLootFromRecord(), Perpetuum.Services.Relics, RelicLootReader (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, IGangRepository, DeleteMember(), GetGangIDByMember(), UpdateMemberRole(), Perpetuum.Groups.Gangs, UpdateLeader() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, SpawnNpcs(), foreach(), Perpetuum.Zones.Artifacts.Scanners, CreateLoots(), if(), Scan() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, RawSqlChange(), ComputeBulkChanges(), Perpetuum.AdminTool.Editing, foreach(), BuildInsert(), if() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, ComputeBulkChanges(), BuildDelete(), BuildInsert(), RawSqlChange(), Perpetuum.AdminTool.Editing, foreach() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetAllCorporationExtensions(), foreach(), GetAllSparkExtensions(), Perpetuum.Services.ExtensionService, GetExtensions(), GetRobotComponentExtensionBonus(), GetAllMajorExtensions() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, UnBan(), IChannelBanRepository, GetBannedCharacters(), Perpetuum.Services.Channels, Ban(), IsBanned() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, PowerGridProperty(), DecayChanceProperty(), if(), foreach(), CalculateValue(), CpuProperty(), AddProperty() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, SendCommandWithTransportAssignmentsAndContainer(), TransportAssignment(), using(), PrepareDeliverOneAssignment(), if(), foreach(), AdministerDelivery() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, if(), GetCalibrationDefaults(), GetResearchLevel(), GetResearchLevelByDefinition(), ResearchKit(), IsMatchingWithItem() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, PBSActiveObjectAction(), ToDictionary(), Perpetuum.Zones.PBS.CoreTransmitters, PBSCoreTransmitter(), if(), GetDebugInfo() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, RefreshNow(), catch(), Perpetuum.AdminTool.ViewModels, OnIsRefreshingChanged(), CanRefreshNow(), LoadAsync() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.22
Nodes (9): Gate.cs, Gate(), for(), DeleteAndCleanUp(), OpenOrClose(), using(), UseGateWithCharacter(), if() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, ToString(), Perpetuum.Zones.PBS, IHaveStandingLimit, if(), AddStandingInfoToDictonary(), PBSStandingController() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, EffectTargetSelector(), AuraEffect, OnRemoved(), ToString(), Perpetuum.Zones.Effects, OnTick(), GetTargets() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, SetData(), MessageBuilder(), SetCommand(), if(), ToCorporation(), WithError(), ToCharacters() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, foreach(), Perpetuum.Zones.FieldEffectGenerators, SetDespawnTime(), OnEnterZone(), GetTargetUnits(), OnUpdate(), CheckDeploymentAndThrow() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, AcceptVisitor(), if(), Perpetuum.Services.MissionEngine.MissionStructures, CreateSuccessBeam(), MissionStructure(), IsBeamPublic() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, return(), CreateWithRandomEID(), PublicContainer, Perpetuum.Containers, GetOrThrow(), if() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetInvolvedCharacter(), Build(), SetCreditChange(), SetCharacter(), Perpetuum.Common.Loggers.Transaction, SetCreditBalance(), SetTransactionType() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, Perpetuum.Bootstrapper.Modules, return(), LoggersModule, LoggerCache(), if(), ChannelLogger() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, AcceptVisitor(), Perpetuum.Items.Ammos, ModifyDroneArmorMax(), ModifyDroneHarvestingAmount(), ModifyDroneDamage(), ModifyDroneRemoteRepairAmount(), ModifyDroneMiningAmount() (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, ToString(), NonPersistentArtifactInfo(), ArtifactInfo(), DynamicArtifactInfo(), if(), GenerateArtifactInfo() (+1 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, foreach(), CoveringAI(), BuildPath(), PruneInactiveHostiles(), while(), WriteLog(), UpdateMovement() (+1 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, SeasonsView(), RequestBack(), OnLoaded(), if(), InitializeComponent(), Perpetuum.AdminTool.Views (+1 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.22
Nodes (9): Creature.cs, OnUnitLockStateChanged(), OnUnitEffectChanged(), UpdateUnitVisibility(), UpdatePlayerVisibility(), Perpetuum.Zones.NpcSystem, OnUnitVisibilityUpdated(), switch() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, GetFlockOrThrow(), Perpetuum.Zones.NpcSystem.Flocks, GetMembers(), MembersCount(), SpawnAllMembers(), GetFlock() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, CheckDeploymentAndThrow(), ApplyEffect(), SetDespawnTime(), GetTargetUnits(), OnUpdate(), OnEnterZone(), Perpetuum.Zones.FieldEffectGenerators (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, DistanceFromLineSegment(), Vector2(), ReverseTensionedEaseInEaseOut(), Perpetuum, TensionedEaseInEaseOut(), DirectionToVector(), DirectionTo() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, WriteLog(), if(), GetNodesByArea(), GenerateNewNode(), foreach(), RunAction(), TryGetNode() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, ToAggressorAI(), IdleAI(), Enter(), if(), Perpetuum.Zones.NpcSystem.AI, Update() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, ProductionComponent(), ToDictionary(), switch(), ProductionLiveComponent, EffectiveAmount(), IsSkipped() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, AcceptVisitor(), foreach(), LoadIssuer(), ToString(), Perpetuum.Services.MissionEngine.Missions, IsExistingIndex(), CheckConsistency() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, SendReplyCommand(), RemovePlayer(), EnqueuePlayer(), GetQueueInfoDictionary(), LoadPlayerAndSendReply(), Perpetuum.Zones (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.22
Nodes (9): LandMine.cs, LandMine, GetNoticedUnits(), IsInRangeOf3D(), AcceptVisitor(), Perpetuum.Zones.LandMines, OnUpdate(), UpdateUnitVisibility() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, SetOwner(), IntrusionSiteInfo(), if(), Get(), SaveToDb(), Perpetuum.Zones.Intrusion (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.22
Nodes (9): Lock.cs, switch(), Update(), Perpetuum.Zones.Locking.Locks, Lock(), AcceptVisitor(), Cancel(), LockEventHandler() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, ActiveEnergyState(), EnergyStateFactory(), Enter(), PBSHighwayNode(), RefreshAll(), WarmUpEnergyState(), if() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, Buy(), GetEntry(), IsInOperationRange(), ItemShopEntry(), Perpetuum.Services.ItemShop, foreach(), EntriesToDictionary() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, if(), foreach(), BuildPacket(), RandomizeDirection(), Visit(), OnMineralScanned() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, SeasonSnapshot, SeasonRow(), if(), RefreshOriginalFromCurrent(), ApplySnapshot(), Perpetuum.AdminTool.Seasons (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, BuildPath(), UpdateMovement(), if(), EnsureLock(), SupportAI(), RunSupportModules(), foreach() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, IPAddressesProvider, ipExtractor(), IPAddresses(), Open.Nat.Utils, UnicastAddresses(), DnsAddresses() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, HandleMessage(), DirectMessenger(), ChatEcho(), using(), Perpetuum.Services.EventServices, NpcChatEcho() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), OnCompleted(), NotImplementedException(), IEventProcessor, OnError() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, ToSha1(), Perpetuum.AdminTool.Data, if(), AuthOutcome, Authenticator(), AuthenticateAsync() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, ToDictionary(), SetFriendSocialState(), GetFriendSocialState(), ICharacterSocial, GetFriends(), RemoveFriend() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Editing, if(), ComputeBulkChanges(), BuildDelete(), BuildInsert() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, CreateLogEventFromRecord(), GetLogEventRecords(), WriteLog(), values(), Perpetuum.Services.TechTree, if() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, Initialize(), AddRow(), HasDuplicateFields(), foreach(), RemoveRow(), LoadFromClone() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, using(), MarketAddCategory(), if(), Perpetuum.RequestHandlers.Markets, HandleRequest(), switch() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, Update(), OnPropertyChanging(), OnPropertyChanged(), SetValue(), OnAfterPropertyChanging(), if(), CalculateValue() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, Perpetuum.RequestHandlers.Zone, catch(), foreach(), if(), HandleRequest(), ZonePBSFixOrphaned (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, foreach(), CreateReportData(), CombatLogSaver(), Save(), Perpetuum.Zones.CombatLogs, SaveParticipantsToDb() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, TerrainsModule, switch(), Load(), foreach(), ArgumentOutOfRangeException(), if() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectDefaultModifiersDictionary(), Perpetuum.Zones.Effects, GetEffectInfosDictionary(), GetEffectDefaultModifiers(), GetEffectInfo(), foreach() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, Perpetuum.Zones.Scanning.Scanners, BuildScanOneTileResultPacket(), OnMineralScanned(), if(), foreach(), Visit() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, if(), GetHashCode(), Equals(), EffectToken(), Perpetuum.Zones.Effects, NewToken() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, action(), SetConcreteCircle(), ClearPlantsCircle(), CreateGarden(), foreach(), Perpetuum.Zones.Terrains, ClearConcreteCircle() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, Stop(), while(), Update(), if(), catch(), AsyncProcess() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, SetActivePresence(), ToString(), Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcementWave(), IsActivePresence(), DeactivatePresence() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, SetActivePresence(), DeactivatePresence(), SapAttackerPresence(), ReferenceEquals(), Perpetuum.Zones.NpcSystem.SapAttackers, IsActivePresence() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Editing, BuildInsert(), BuildDelete(), ComputeBulkChanges(), foreach() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, CombatSummary(), HandleCombatEvent(), Perpetuum.Zones.CombatLogs, switch(), ToDictionary(), if() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, foreach(), DeleteRegisteredMembers(), ClearMembersFromSql(), Perpetuum.Zones.ProximityProbes, WriteRegistersToDb(), PBSRegGetEidsByRegisteredCharacter() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, Perpetuum.AdminTool.ViewModels, catch(), if(), foreach(), AutoMarketConfigViewModel(), LoadAsync() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, Perpetuum.Services.MarketEngine, RecalculatePricesAndRenewOrdersAsync(), Start(), Update(), Stop(), MarketAutoOrdersManager, ConsolidateStatisticsAsync() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, foreach(), CreateFromDbDataRecord(), Perpetuum.Zones.Terrains.Materials, RareMaterialHandler(), if(), RareMaterialInfo() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, Perpetuum.AdminTool.NewItem, RawSqlChange(), AppendEntityInsert(), FormatConfigValue(), Build(), foreach() (+1 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, Perpetuum.Modules.EffectModules, CreateEffect(), EccmModule(), GetProperties(), OnAction(), if() (+1 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, Perpetuum.AdminTool.Seasons, OnActivityTypeChanged(), OnPointsPerUnitChanged(), OnUnitScaleChanged(), OnPropertyChanged(), if() (+1 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, Init(), GetAll(), RobotTemplateRelations(), Perpetuum.Items.Templates, foreach(), CreateRobotTemplateRelationFromRecord() (+1 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, IsPassed(), action(), if(), IntervalTimer(), Update(), Reset() (+1 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSResearchLabEnablerNode, PBSRefineryEnablerNode, PBSPrototyperEnablerNode, PBSReprocessEnablerNode, PBSMillEnablerNode, PBSRepairEnablerNode, Perpetuum.Zones.PBS.ProductionNodes (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, using(), ContainerMover, foreach(), if(), Perpetuum.RequestHandlers, HandleRequest() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, FromObject(), FromDictionary(), Perpetuum.GenXY, string(), ToString(), ToDictionary(), IsEmpty() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.22
Nodes (9): Mission.cs, LoadIssuer(), switch(), Mission(), if(), ArgumentOutOfRangeException(), GetSlimInfo(), GenerateMissionFromRecord() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, SetFlags(), Perpetuum.Zones.Terrains, HasFlags(), return(), ClearAllConcrete(), Equals() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, CreateSuccessBeam(), Use(), CanUseAndCheckError(), if(), Perpetuum.Services.MissionEngine.MissionStructures, SimpleSwitch (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, while(), NotSupportedException(), MappingException(), InternalCreatePortMapAsync(), CreatePortMapAsync(), CreatePortMapListen(), DeletePortMapAsync() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Sparks, PerpetuumException(), SparkTeleportUse() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, ToDictionary(), GetCorporationApplications(), Perpetuum.Groups.Corporations.Applications, GetApplications(), foreach(), DeleteAll() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, using(), if(), HandleRequest(), CreateItemRequestHandler(), GetTargetContainer(), CreateItem() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, if(), catch(), HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Zone.PBS (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, FittingPreset(), CreateFrom(), ToDictionary(), ToGenxyString(), Perpetuum.Robots.Fitting, if() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, Perpetuum.Services.Channels, UnBan(), IsBanned(), UnBanAll(), GetBannedCharacters(), ChannelBanRepository (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, Factory(), AddMember(), GetQueryDictionary(), WriteSessionToSql(), ReprocessSession(), Perpetuum.Services.ProductionEngine (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, IRelicManager, GetRelicListDictionary(), ForceSpawnRelicAt(), Start(), Update(), Stop() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, RefreshQueue(), Stop(), Start(), EnqueueAccount(), foreach(), Perpetuum.Services.Relay, Update() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, GetAllByAccount(), Perpetuum.Accounting.Characters, Remove(), GetAll(), NotImplementedException(), CachedCharacterProfileRepository() (+1 more)

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, IncrementPlayerScore(), ActiveHackingSAP(), AppendPlayerTopScoresToPacket(), AppendTopScoresToPacket(), Perpetuum.Zones.Intrusion, OnModuleUse()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Update(), TimeTracker(), ToString(), Extend(), Perpetuum.Timers, Reset()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, PerpetuumException(), if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZonePutPlant, using()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, WriteSessionCountToDb(), Stop(), Perpetuum.Services.Sessions, SessionCountWriter(), Start(), Update()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, TryActiveModule(), Perpetuum.Zones.NpcSystem.AI, if(), ModuleActivator(), Visit(), Update()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, using(), MineralScanResultDelete, foreach(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 783 - "Entity (Community 783)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, ToActiveAI(), Exit(), SelectPrimaryTarget(), Enter(), Perpetuum.Zones.NpcSystem.AI, AttackHostile(), Update()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, Perpetuum.Services.Daytime, GetDayState(), FromCurrentTime(), GameTimeInfo(), FromTime(), if()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, if(), Enqueue(), Perpetuum.Collections, PriorityQueue(), while(), TryDequeue()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, ConvertBack(), AttributeFlagsDescriptionConverter, Convert(), CategoryFlagsDescriptionConverter, Perpetuum.AdminTool.Common, if()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, while(), UpdatePrimaryTarget(), BuildPath(), SetLock(), CombatDroneAI(), if(), SetPrimaryUpdateDelay()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, CreateArtifactFromRecord(), GetArtifacts(), GetArtifactInfo(), GetArtifactLoots(), Perpetuum.Zones.Artifacts.Repositories, if()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Update(), Perpetuum.Threading.Process, Stop(), Create(), Start(), AnonymousProcess()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, Perpetuum.Modules.EffectModules, if(), AcceptVisitor(), AddProperty(), TargetBlinderModule(), SetupEffect()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, return(), InitModules(), ChangeModule(), if(), foreach(), EquipModule(), IsRobotAllowed()

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, if(), EquipmentSetBonusCalculator(), EquipmentSetBonusResult(), Compute(), foreach(), Perpetuum.Robots.EquipmentSets

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, HandleRequest(), ListContainer, using(), Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType(), CheckFieldTerminalRange()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, Perpetuum.Services.TechTree, AddInfoToDictionary(), NodeUnlocked(), GetInfo(), GetUnlockedNodes(), TechTreeService()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, Update(), TimerAction(), Perpetuum.Timers, CreateWithRandom(), _action(), if()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, Receive(), Perpetuum.Network, Disconnect(), ITcpConnection, TcpConnectionEventHandler(), Send()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, WriteRobotPrices(), MarketRobotPriceWriter(), Perpetuum.Services.MarketEngine, foreach(), if(), Update()

### Community 617 - "Entity (Community 617)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, TechTreeDonate(), Perpetuum.RequestHandlers.TechTree, if(), HandleRequest(), foreach(), using()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, OnCancelClick(), AddLanguageWindow(), if(), OnAddClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 785 - "Entity (Community 785)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, ProcessStuff(), PBSHighwayHandler(), for(), foreach(), Init(), if(), ProcessEnquedAreas()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, TotalIn(), RefreshAsync(), CanRefresh(), catch(), EconomyNicFlowViewModel(), Perpetuum.AdminTool.ViewModels, var()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, RobotTemplateReader, if(), CreateRobotTemplateFromRecord(), GetAll(), Get(), Perpetuum.Items.Templates

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnAddClick(), AddFlockRowWindow(), OnCancelClick(), foreach()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, SystemContainer(), return(), AcceptVisitor(), Perpetuum.Containers.SystemContainers, if(), GetByName()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, Perpetuum.RequestHandlers.Extensions, ExtensionRevert, foreach(), HandleRequest(), if(), using()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, Visit(), GetSolvableRandomMissionsAtLocation(), MissionLocation(), PerpetuumException(), GetRaceSpecificCoinDefinition(), UpdatePositionById(), if()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, SessionManager(), Add(), OnSessionAdded(), GetByCharacter(), GetByAccount(), if(), Stop()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, ProductionCostReader(), Perpetuum.Services.ProductionEngine, IProductionCostReader, GetProductionCostModByED(), GetProductionCostByED(), ProductionCost

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, using(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteCast

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Perpetuum.Zones.Movements, SelectRandomDirection(), RandomMovement(), if(), Update(), Start()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, ToString(), PayOut(), if(), InsuranceDescription, InsurancePayOut(), Perpetuum.Services.Insurance

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, PerpetuumException(), GateSetName, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, using()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, ToDictionary(), Perpetuum.Zones.Teleporting, if(), IsValid(), GetRandomTargetPosition(), TeleportDescription

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, Perpetuum.Zones.Teleporting.Strategies, Factory(), if(), catch(), DoTeleportAsync(), TeleportWithinZone()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, Perpetuum.Groups.Corporations, AddVolunteer(), GetVolunteer(), catch(), ClearVolunteer(), TakeOverCeoRole(), using()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, SendInsuranceListToCharacter(), return(), DeleteInsurance(), if(), IsInsured(), InsuranceHelper(), DeleteAndInform()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, LootItem(), AppendToPacket(), ToString(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 726 - "Entity (Community 726)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, return(), Mix(), Clamp(), IsInRange(), if(), IsApproximatelyEqual(), IsZero()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, Perpetuum.Bootstrapper.Modules, EntitiesModule, Load(), NamedParameter(), foreach(), InitItems()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, while(), Perpetuum.Modules.AdaptiveAlloy, Unequip(), SetupEffect(), switch(), SetRenewRequired(), RegisterDamage()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, SparkTeleportSet(), PerpetuumException(), Perpetuum.RequestHandlers.Sparks, if(), HandleRequest(), using()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, Perpetuum.Accounting.Characters, CharacterCleaner(), MissionForceAbort(), if(), CleanUp(), ProductionAbort()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, GetCurrentWeather(), IWeatherService, SetCurrentWeather(), Perpetuum.Zones, Perpetuum.Services.Weather

### Community 787 - "Entity (Community 787)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, return(), default(), for(), Perpetuum, IsNullOrEmpty(), action(), while()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, GenerateNoise(), foreach(), if(), while(), RandomWalkMineralNodeGenerator()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Update(), Perpetuum.Zones.Terrains.Materials.Minerals, Insert(), IMineralNodeRepository, GetAll(), Delete()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, ToDictionary(), GetRespawnTime(), Perpetuum.Zones.NpcSystem.Flocks, GetNextSpawnTime(), OnMemberDead(), ToString(), Update()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.25
Nodes (8): Mapping.cs, ToString(), Equals(), ShoundRenew(), IsExpired(), Open.Nat, GetHashCode(), switch()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnAddClick(), OnReloadClick(), OnSaveClick(), while(), RobotTemplateRelationsView()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule(), OnAction(), if(), AcceptVisitor(), DoExtractMinerals(), Perpetuum.Modules

### Community 618 - "Entity (Community 618)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, while(), if(), SignInInfo(), lock(), DequeueAccountInfo(), LoginQueueService(), SendQueueInfoToWaitingClients()

### Community 610 - "Entity (Community 610)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, RecalculateAsync(), EconomyInsuranceRepository(), LoadConfigAsync(), Perpetuum.AdminTool.Economy, LoadPricesAsync(), while()

### Community 613 - "Entity (Community 613)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, catch(), if(), HandleRequest(), CheckTradersAndThrowIfFailed(), TradeBegin(), Perpetuum.RequestHandlers.Trades

### Community 612 - "Entity (Community 612)"
Cohesion: 0.25
Nodes (8): Turret.cs, Perpetuum.Zones.NpcSystem, OnUnitTileChanged(), AcceptVisitor(), OnUnitEffectChanged(), OnEnterZone(), AddLock(), OnUpdate()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, Perpetuum.Zones.Training, AcceptVisitor(), GetTrainingCorporation(), if(), TrainingDockingBase(), return()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, Perpetuum.RequestHandlers.Gangs, GangSetRole(), if(), HandleRequest(), using(), PerpetuumException()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, MissionSpotStat(), MissionSpot(), if(), GenerateMissionSpotsFromPositions(), foreach(), GetRandomPointSpotsFromTargets(), GetTerminalPositionsFromZone()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, ToDictionary(), GetAnyInfoDictionary(), Perpetuum.Groups.Corporations, LoadCorporateInfo(), RemoveFromCache(), Get(), FlushCache()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, using(), Perpetuum.Services.MissionEngine.MissionStructures, AcceptVisitor(), OnPeriodOver(), CreateInteractionBeam(), CreateSuccessBeam(), catch()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, foreach(), HandleRequest(), if(), FittingPresetApply(), Perpetuum.RequestHandlers.FittingPreset, using()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, using(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), GangSetLeader(), PerpetuumException()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.25
Nodes (8): Robot.cs, ResetTimer(), foreach(), CheckEnergySystemAndThrowIfFailed(), if(), GetRobotComponent(), InitComponents(), StopAllModules()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, using(), Perpetuum.RequestHandlers, foreach(), if(), HandleRequest(), RedeemableItemRedeem()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, Perpetuum.Services.ExtensionService, Equals(), if(), ExtensionBonus(), GetHashCode(), ToDictionary()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Upsert(), public(), if(), Perpetuum.Services.EventServices, return(), DiscordPinStateRepository

### Community 650 - "Entity (Community 650)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, PresenceRow(), ApplySnapshot(), Perpetuum.AdminTool.Npc, CreateNew(), RefreshOriginalFromCurrent(), PresenceSnapshot

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation(), if(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, return(), AcceptVisitor()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, OnUpdate(), Log(), IRoamingPresence, OnSpawned(), Perpetuum.Zones.NpcSystem.Presences, RoamingPresence()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, SetFriendSocialState(), Perpetuum.Services.Social, foreach(), GetFriendSocialState(), GetFriends(), RemoveFriend(), ToDictionary()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, NpcReinforcementsRepository, NpcReinforcements(), CreateNpcBossAddSpawn(), CreateFromRecord(), CreateOreNPCSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, using(), if(), PerpetuumException(), HandleRequest(), CreateCorporationHangarStorage(), Perpetuum.RequestHandlers.Corporations

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, OnOkClick(), OnCancelClick(), InitializeComponent(), if(), RobotTemplateEditorWindow(), Perpetuum.AdminTool.Views

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, PerpetuumException(), CorporationVolunteerForCeo(), if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Prepare(), Perpetuum.Data, GetValue(), Commit(), Rollback(), SetValue(), Transactional

### Community 827 - "Entity (Community 827)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, if(), TeleportUse(), ValidatePlayer(), VisitMobileTeleport(), VisitTeleport(), switch(), TeleportPlayerValidator()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Perpetuum, Get(), NotImplementedException(), GetAll(), CachedReadOnlyRepository(), Remove()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules, if(), CreateAndConfigureRcu(), IndustrialRemoteControllerModule(), AddProperty()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, PlantPhase, GetNextState(), IsBlocking(), if(), Perpetuum.Zones.Terrains.Materials.Plants, while(), ToDictionary()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Npc, FlockRow(), CreateNew(), FlockSnapshot, ApplySnapshot()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Update(), NotImplementedException(), Delete(), Insert(), CreateVolunteerCEOFromRecord(), Get(), Perpetuum.Groups.Corporations

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, SubAmount(), AddAmount(), Perpetuum.Common, ICentralBank, CentralBank, Update()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, SetMemberRole(), CorporationLogger(), Perpetuum.Groups.Corporations.Loggers, Factory(), GetHistory(), WriteLogEventToDb()

### Community 614 - "Entity (Community 614)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, AddOrRefreshExisting(), AwardPseudoThreats(), IPseudoThreatManager, Update(), Remove()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, LimitedCapacityContainer, AddItem(), AcceptVisitor(), CheckCapacityAndThrowIfFailed(), GetMaximalQuantity(), PerpetuumException(), Perpetuum.Containers

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, Perpetuum, if(), IsInRange(), GetAngle(), for(), LineTo()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, ResetLineOfSight(), GetLineOfSight(), if(), Perpetuum.Units, ExpiringLosHolder(), UnitVisibility()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, ToCharacters(), Perpetuum.Players.ExtensionMethods, SendStartProgressBar(), SendEndProgressBar(), foreach(), SendPacket()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, AcceptVisitor(), Perpetuum.Modules, OnAction(), DoHarvesting(), if(), RemoteControlledHarvesterModule()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, GetPresences(), LoadAll(), Factory(), Perpetuum.Zones.NpcSystem.Presences, OnPresenceExpired(), Update(), _presenceFactory()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, TeleportToAnotherZone(), DoTeleport(), DoTeleportAsync(), Factory(), if(), Perpetuum.Zones.Teleporting.Strategies

### Community 767 - "Entity (Community 767)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, PBSEffectEmitter, CollectCoreConsumption(), OnApplyEffect(), OnPropertyChanged(), GetTargetUnits(), foreach(), Perpetuum.Zones.PBS.EffectNodes

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, foreach(), MineralScanResultMove, HandleRequest(), if(), using(), Perpetuum.RequestHandlers

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitUnitLock(), VisitLock(), LockVisitor, Perpetuum.Zones.Locking, ILockVisitor, VisitTerrainLock()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, OnFilterTextChanged(), foreach(), AddAutoMarketItemViewModel(), MatchesFilter(), if(), Perpetuum.AdminTool.ViewModels

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitMineralLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, GenerateMineralNode(), if(), Execute(), VisitGravelLayer()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, using(), MarketBuyItem(), HandleRequest(), if(), ActivityEvent(), Perpetuum.RequestHandlers.Markets

### Community 714 - "Entity (Community 714)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, QueueSave(), AutoMarketTradeListViewModel(), catch(), LoadAsync(), Perpetuum.AdminTool.ViewModels, AddItem(), Remove()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, BitItem(), if(), ComposeValue(), AttributeFlagsPickerViewModel(), foreach()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, OnCancelClick(), if(), AddSetThresholdWindow(), OnAddClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, DeleteRelatedExtensions(), foreach(), SetRelatedExtensions(), Perpetuum.Services.Sparks, ToDictionary(), Spark

### Community 752 - "Entity (Community 752)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, RemovePlayerInfo(), Perpetuum.Zones.Intrusion, IncrementPlayerScore(), AppendPlayerTopScoresToPacket(), GetPlayersInSAPRange(), AppendTopScoresToPacket(), OnUpdate()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, SparkSetDefault(), if(), Perpetuum.RequestHandlers.Sparks, HandleRequest(), foreach(), using()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, return(), GetFacilityInfo(), foreach(), GetAdditiveComponent(), GetMaterialExtensionBonus(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialMultiplier()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, Perpetuum.Units.ItemProperties, if(), IsRelated(), CalculateValue(), switch(), SpeedMaxProperty()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, using(), HandleRequest(), foreach(), catch(), DockAll(), Perpetuum.RequestHandlers

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, ListenerHelper(), if(), AcceptSocketCallback(), catch(), Start(), Perpetuum.Network

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Templates, RefreshOriginalFromCurrent(), RobotTemplateRelationSnapshot, RobotTemplateRelationRow()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, using(), Perpetuum.RequestHandlers, if(), ItemShopBuy, HandleRequest(), PerpetuumException()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, HandleRequest(), PerpetuumException(), if(), Perpetuum.RequestHandlers.Zone, KioskSubmitItem, using()

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, NpcSafeSpawnPointsRepository(), GetAll(), Add(), Delete(), Update()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), if(), foreach(), catch(), DisplayException(), Perpetuum.Server

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, if(), catch(), GetAll(), CreateUnit(), ZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories

### Community 616 - "Entity (Community 616)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, lock(), CheckTradersAndThrowIfFailed(), catch(), HandleRequest(), TradeSetOffer(), Perpetuum.RequestHandlers.Trades

### Community 615 - "Entity (Community 615)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TryInvokeStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, GetStrategy(), TargetRandomTile(), IndustrialTargetSelectionStrategy(), TargetPoorestTile(), TargetRichestTile()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, Perpetuum.Modules.EffectModules, AcceptVisitor(), if(), AddProperty(), TargetPainterModule(), SetupEffect()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, Perpetuum.AdminTool.Packages, BuildFilteredList(), CategoryFlagsMask(), MatchesAnyRoot(), GetTierLabel(), while(), return()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Perpetuum.Services.ExtensionService, Clear(), CharacterExtensions(), if(), Get(), Remove()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, Perpetuum.RequestHandlers.Zone, for(), HandleRequest(), if(), ZonePlaceWall, using()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, Perpetuum.Zones.DamageProcessors, CombatEventArgs, DemobilizerEventArgs, KillingBlowEventArgs, DamageTakenEventArgs, SensorDampenerEventArgs

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, Perpetuum.Bootstrapper.Modules, foreach(), CommandsModule, Load(), GetCommands(), typeof()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, Perpetuum.RequestHandlers.Corporations, PerpetuumException(), HandleRequest(), CorporationRentHangar(), if(), using()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, SetTargetDefinition(), CollectComponentsFromIndustrialMissions(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, SetComponentsFromRunningTargets(), OnInsertToDb(), ToString(), ToDictionary()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, Trashcan, Perpetuum.Containers.SystemContainers, Get(), IsItemTrashed(), MoveToTrash(), return()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithFalloff(), if(), WithAttacker(), WithExplosionRadius(), WithDamage(), WithSourcePosition(), WithOptimalRange()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, StartMission(), StartAsync(), MissionStartForRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, AdminMissionStartByRequest(), while(), using()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, return(), IsAnyPrivilegeSet(), IsAdminOrGm(), IsAny(), Perpetuum, switch()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, Perpetuum.AdminTool.Views, NpcLootView(), OnSaveClick(), OnReloadClick(), OnAddClick(), InitializeComponent(), while()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, Perpetuum.Modules, CreateAndConfigureRcu(), if(), AddProperty(), SetupEffect(), SupportRemoteControllerModule()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, PresenceRepository(), PresenceLoad, LoadZoneSpawnPicksAsync(), LoadAllAsync(), Perpetuum.AdminTool.Npc, while()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), if(), MatchesFilter(), foreach(), AddSetThresholdViewModel()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, if(), Perpetuum.RequestHandlers.Gangs, HandleRequest(), GangKick(), using(), PerpetuumException()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, GetArea(), Perpetuum.Zones.Terrains, GetValue(), ILayer, SetArea(), SetValue()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, SetFlags(), return(), Equals(), HasFlags(), BlockingInfo(), Perpetuum.Zones.Terrains

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick(), AddPresenceRowWindow(), foreach(), InitializeComponent()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, ReleaseMapping(), catch(), CreatePortMapAsync(), foreach(), DeletePortMapAsync(), RenewMappings(), RenewMapping()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, if(), OnCancelClick(), AddAutoMarketItemWindow(), OnAddClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Perpetuum.Services.MissionEngine.MissionTargets, EnqueueProgressInfo(), if(), DeliveryHelper(), Factory(), AddKeys()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, Update(), Perpetuum.Zones.NpcSystem.Flocks, Get(), foreach(), Insert(), LoadAllConfig(), PerpetuumException()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, FindPositionWithinIsland(), Find(), if(), while(), RandomPassablePositionFinder()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, Perpetuum.Bootstrapper.Modules, if(), NpcsModule, Load(), switch(), return()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, ZoneDrawRamp, Perpetuum.RequestHandlers.Zone, PerpetuumException(), RampSample, MixValues(), HandleRequest(), using()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, LoadOrThrow(), DeleteTree(), foreach(), ForceUpdate(), DeleteTreeButNotRoot(), Perpetuum.EntityFramework

### Community 772 - "Entity (Community 772)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, ModifyValueByReactorRadiation(), AddProperty(), if(), EnergyDispersionModule(), EnergyDispersionEventArgs(), Perpetuum.Modules

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, LogMessage(), ChatLogEvent(), Format(), ChatLoggerFactory(), ChatLogFormatter, Perpetuum.Common.Loggers

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetRobotComponentExtensionBonus(), GetExtensions(), GetEnablerExtensions(), GetCharacterDefaultExtensions(), IExtensionReader, Perpetuum.Services.ExtensionService

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, PlantRuleLoader(), LoadRuleByName(), if(), LoadPlantRulesWithOverrides(), foreach(), Perpetuum.Zones.Terrains.Materials.Plants

### Community 629 - "Entity (Community 629)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, SetBalance(), OnCommited(), CorporationWallet(), GetBalance(), OnBalanceUpdating(), Perpetuum.Groups.Corporations

### Community 628 - "Entity (Community 628)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, Use(), Perpetuum.Services.MissionEngine.MissionStructures, CreateInteractionBeam(), GetUseResult(), CanUseAndCheckError(), CheckErrorAndOmitSwitchActive(), MissionSwitch()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, NpcLootRow(), CreateNew(), NpcLootSnapshot, ApplySnapshot(), Perpetuum.AdminTool.Loot, RefreshOriginalFromCurrent()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, Stop(), AddProcess(), Start(), RemoveProcess(), Perpetuum.Threading.Process, while(), UpdateLoop()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, switch(), OpenSettings(), LoginAsync(), LoginViewModel(), Cancel(), Perpetuum.AdminTool.ViewModels

### Community 640 - "Entity (Community 640)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, Perpetuum.AdminTool.ViewModels, CanRefresh(), AutoMarketRawMaterialsViewModel(), foreach(), catch(), OnIsLoadingChanged(), RefreshAsync()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, MineDetectorModule(), if(), AddProperty(), AcceptVisitor(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, OnQueueChanged(), if(), LoadPlayerAndSendReply(), lock(), ZoneEnterQueueService(), while(), SendReplyCommand()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, Perpetuum.Zones.Scanning.Modules, foreach(), OnTargetScanned(), if(), BuildScanResultPacket(), UnitScannerModule, ScanItems()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, WithRole(), HasRole(), ToString(), ToDictionary(), Perpetuum.Services.Channels, ChannelMember()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, OnSpawned(), for(), GrowthState(), GrowSpawnState(), if(), NPCBaseGrowthState(), NPCBaseSpawnState()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Start(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceManager(), foreach(), Update(), Stop()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, HandleRequest(), if(), foreach(), MarketInsertAverageForCF(), using(), Perpetuum.RequestHandlers.Markets

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, OnFinishOrNextClick(), Close(), if(), InitializeComponent(), SeasonWizardWindow(), Perpetuum.AdminTool.Views

### Community 675 - "Entity (Community 675)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, SendUpdateToOwnerAsync(), RelocateItem(), Perpetuum.Robots, AddItem(), AcceptVisitor(), ReloadItems(), RobotInventory

### Community 656 - "Entity (Community 656)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestDescriptionToken(), BasicPanelViewModel(), Perpetuum.AdminTool.NewItem, OnCategoryFlagsChanged(), LoadFromClone(), OnDefinitionNameChanged(), SuggestName()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, HasActivePresence(), GetActivePresence(), GetAllActivePresences(), GetNextPresence(), Perpetuum.Zones.NpcSystem, INpcPresences

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Update(), Reset(), SetStart(), Perpetuum.Timers, Start(), TimeKeeper()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Start(), Stop(), catch(), Perpetuum.Accounting, Update(), foreach(), using()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, IsRelated(), CalculateValue(), foreach(), if(), Perpetuum.Units, UnitProperty()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayReward(), PayQuantityAndReward(), PayAsMineral(), MissionTargetRewardCalculator(), PayAsArtifact(), Log(), if()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, SetOutpost(), PopRelic(), if(), BuildAndAddToZone(), Perpetuum.Services.Relics, SAPRelic

### Community 805 - "Entity (Community 805)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, ResetMyDictionary(), CheckTargetConsistency(), Log(), PerpetuumException(), if(), switch(), SetTargetPosition_ConfigTarget()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, BuildSnapshot(), TestAsync(), ConnectionSettingsViewModel(), Perpetuum.AdminTool.ViewModels, Save(), var()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, SignalParticipationAsync(), MissionHandler(), EnqueueMissionEventInfo(), CollectTargetsFromAllGangMembers(), foreach(), EnqueueMissionEventInfoLocally(), if()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, Perpetuum.Zones.Scanning.Scanners, CreateArtifactScanner(), BuildScanArtifactResultPacket(), foreach(), Visit(), using()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TranslationsViewModel(), Load(), Save(), RemoveSelected(), Perpetuum.AdminTool.ViewModels, TryAddLanguage(), TryAddKey()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, Perpetuum.AdminTool.Entities, Describe(), if(), foreach(), Entry(), CategoryFlagsCatalog()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, PerpetuumException(), CheckUndockConditionsAndThrowIfFailed(), Perpetuum.RequestHandlers, if(), HandleRequest(), Undock

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, ResetDecayTimer(), OutpostDecay(), DoDecay(), if(), OnUpdate(), Perpetuum.Zones.Intrusion

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, IMobileTeleportToZoneMap, GetAll(), foreach(), GetDestinationZones(), Perpetuum.Zones.Teleporting, MobileTeleportZoneMapCache()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, ZoneDecorDelete, PerpetuumException(), if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.25
Nodes (8): Effect.cs, Perpetuum.Zones.Effects, AppendToStream(), ApplyTo(), EffectEventHandler(), OnTick(), EffectFactory(), Update()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, GetHomogeneousPosition(), FindQuaternionRotationAndMirror(), DecorDescription, FindQuaternionRotation(), ToDictionary(), Perpetuum.Zones.Decors, GetServerPosition()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, MarketTaxChangeLogger(), LogEventFormatter(), GetHistory(), Format(), Log(), Perpetuum.Services.MarketEngine

### Community 698 - "Entity (Community 698)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, var(), return(), PartRef(), ParsePartIds(), Perpetuum.AdminTool.Export, ExportAsync(), while()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, CreatePresenceConfigurationFromRecord(), if(), GetAll(), Perpetuum.Zones.NpcSystem.Presences, PresenceConfigurationReader, Get()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, foreach(), ReturnCorporationOwnderItems(), Perpetuum.RequestHandlers, HandleRequest(), if(), using()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, SendSafeSpawnPoints(), AddSafeSpawnPoint(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, Sender()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, foreach(), Perpetuum.Robots.EquipmentSets, if(), ApplySetEffect(), Update(), SetBonusEffectApplicator

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, foreach(), AcceptVisitor(), if(), Perpetuum.Zones.Terrains.Terraforming.Operations, BlurTerraformingOperation(), ProduceDirection()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, CalculateValue(), AddEffectModifier(), ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties, if(), OptimalRangeProperty()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, RecordToMissionHistory(), MissionLogList, GetMissionLog(), if(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Insert(), IChannelRepository, GetAll(), Delete(), Update(), Perpetuum.Services.Channels

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, Perpetuum.Items, AcceptVisitor(), if(), LotteryItem(), PickRandomItem(), WeightInfo()

### Community 611 - "Entity (Community 611)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, Perpetuum.Accounting.Characters, CharacterProfileRepository, GetAllByAccount(), CreateCharacterProfileFromRecord(), GetAll(), Get()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.25
Nodes (8): Npc.cs, SearchForMissionOwnerAndSubmitKill(), Npc(), IsWalkable(), if(), EnqueueKill(), IsHostile(), SetEP()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, return(), InfiniteBoxContainer, if(), AcceptVisitor(), Create(), Perpetuum.Containers

### Community 814 - "Entity (Community 814)"
Cohesion: 0.25
Nodes (8): Coin.cs, RemoveFromContainer(), CreateTMCoin(), AddInfoToDictionary(), if(), CreateASICoin(), PerpetuumException(), Perpetuum.Services.ItemShop

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToPacket(), ToDictionary(), ToItem(), MineralScanResult(), Perpetuum.Zones.Scanning.Results, ToString()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, CalculateAbsorbedDamage(), Perpetuum.Zones.DamageProcessors, ProcessFirstDamage(), CalculateKersValue(), foreach(), TakeDamage(), while()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithPropertyModifier(), WithOwner(), Build(), WithDuration(), if(), foreach(), EffectBuilder()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, OnCancelClick(), AddSetMemberWindow(), InitializeComponent(), if(), OnAddClick(), Perpetuum.AdminTool.Views

### Community 801 - "Entity (Community 801)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, Perpetuum.Containers, ClearLog(), ContainerLogEntry, and(), LogsToDictionary(), in(), SaveToDb()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, Perpetuum.Zones.Effects, OnRemoved(), GangEffect, GetTargets(), if(), OnTick()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, Perpetuum.Zones.Locking.Locks, AcceptVisitor(), if(), Equals(), ToString(), UnitLock()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, GetXmlDocument(), BuildHttpWebRequest(), BuildMessageBody(), catch(), foreach(), Open.Nat.Upnp, MappingException()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, PerpetuumException(), GangDelete(), HandleRequest(), if(), Perpetuum.RequestHandlers.Gangs, using()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, LoadFromClone(), AddEnablerExtension(), AddTechTreeRow(), AddResearchCost(), Initialize(), var(), Perpetuum.AdminTool.NewItem

### Community 770 - "Entity (Community 770)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, RefreshAsync(), catch(), AutoMarketOrdersViewModel(), OnIsLoadingChanged(), Perpetuum.AdminTool.ViewModels, OnCategoryFilterChanged(), Translate()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, Perpetuum.Accounting, MtProductRepository, CreateMtProductFromRecord(), GetAll(), Get(), if()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange(), CheckContainerType(), HandleRequest(), using(), StackItems

### Community 822 - "Entity (Community 822)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader, CreateIZGroupFromRecord(), GetAll(), foreach(), CreatePresenceConfigurationFromRecord(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences

### Community 823 - "Entity (Community 823)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, foreach(), GenerateArtifacts(), GetNextArtifactType(), HasArtifacts(), FindArtifactPosition(), while()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, LoadItemAndResearchKit(), EndResearch(), if(), CalculateMaterialAndTimeEfficiency(), CalculateFinalResearchTimeSeconds(), return(), PerpetuumException()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, ISplittableLootGenerator, GetInfos(), ILootGenerator, Generate(), GetGenerators(), Perpetuum.Services.Looting

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ISafeSpawnPointsRepository, GetAll(), Add(), Delete(), Update()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, Perpetuum.Zones.Terrains, if(), CalculateSlope(), OnAltitudeUpdated(), OnAltitudeAreaUpdated(), SetValue(), return()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), GangLeave(), using(), PerpetuumException()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, ToString(), Perpetuum, Command(), foreach(), if(), CheckArguments()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateAdd(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, if(), using()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, if(), for(), ClearPlantBlocking(), DamageToPlantOnArea(), IsPassable(), IsBlocked()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, Perpetuum.RequestHandlers.Zone.PBS, if(), using(), PBSSetStandingLimit, HandleRequest()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, Perpetuum.Accounting, GetBySteamId(), IAccountRepository, Get(), GetAccessLevel()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, if(), for(), HandleRequest(), ZoneRestoreOriginalGamma, Perpetuum.RequestHandlers.Zone

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, if(), using(), ZoneSetLayerWithBitMap(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, while(), VisitLiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, VisitGravelLayer(), CompareTo(), VisitOreLayer()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Update(), Perpetuum.Groups.Gangs, ForceRemove(), if(), GangInviteInfo()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, Perpetuum.AdminTool.Packages, OnSeasonCountChanged(), OnPropertyChanged(), OnItemCountChanged(), OnNameChanged()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, Heuristic(), Calculate(), _calculator(), Perpetuum.PathFinders, HeuristicCalculator()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, ToRetreatCombatDroneAI(), Update(), ToAttackCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), ToGuardCombatDroneAI()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, AccountGet()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, InsertAveragePrice(), GetAveragePriceByMarket(), GetBaseEid(), CreateCollector(), IsVisible(), Perpetuum.Services.MarketEngine

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, Perpetuum.Services.HighScores, GetHighScores(), UpdateHighScore(), IHighScoreService, GetCharacterHighScores()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, Perpetuum.Zones, LineOfSight(), GetAltitude(), for(), LOSResult, CylinderIntersection()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, if(), Perpetuum.Services.MarketEngine, ProfitingOwnerSelector, GetProfitingOwner(), Visit()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, if(), Equals(), AcceptVisitor(), Perpetuum.Zones.Locking.Locks, TerrainLock()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, Perpetuum.RequestHandlers, PBSSetReimburseInfo, using(), HandleRequest(), if()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationDropRoles, if()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, return(), switch(), GetMyKillReports, Perpetuum.RequestHandlers, HandleRequest()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, Perpetuum.RequestHandlers.AdminTools, if(), HandleRequest(), AccountUnban(), PerpetuumException()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, Perpetuum.AdminTool.Translations, TranslationRow, OnPropertyChanged(), HasValue(), if()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, SeasonDetailView(), Perpetuum.AdminTool.Views, OnBackClick(), while(), InitializeComponent()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, CorporationInviteReply(), if(), using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, HandleRequest(), ZoneGetZoneObjectDebugInfo(), Perpetuum.RequestHandlers, PerpetuumException(), if()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, Stop(), RemoveInvite(), GetInvites(), foreach(), Perpetuum.Groups.Gangs, OnGangDisbanded()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, InsuraceFacility(), if(), GetInsurancePrice(), foreach(), return(), InsuranceBuy()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetGroupInfos(), Perpetuum.Services.TechTree, GetPrices(), GetNodes(), TechTreeInfoService

### Community 833 - "Entity (Community 833)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, Perpetuum.Common, SettingsLoader(), LoadSettingsFromFile(), if(), foreach()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, Perpetuum.RequestHandlers.Zone, if(), using(), ProximityProbeRemove, HandleRequest()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, MarketGetInfo, foreach(), catch(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Save(), Perpetuum.AdminTool.Settings, AppSettingsStore, if(), Load()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, GetUnlockedNodes(), ITechTreeService, Perpetuum.Services.TechTree, NodeUnlocked(), AddInfoToDictionary()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, if(), MissionTargetInProgress(), AdvanceTarget_WithQuantity(), Advance_SimpleTarget(), WriteSuccessLog(), PerpetuumException()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, MissionFlush(), Perpetuum.RequestHandlers.Missions, HandleRequest(), using(), foreach()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, for(), ToDictionary(), if(), GoodiePack, Perpetuum.Services.Relay

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, for(), switch(), FindMyStructure(), foreach(), if(), ReadMissionInProgressByRecord()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSetRuntimeZoneEntityName

### Community 861 - "Entity (Community 861)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Perpetuum.Groups.Corporations.Applications, GetAllByCharacter(), DeleteFromDb(), Converter, Convert(), InsertToDb()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, ProductionInsuranceBuy(), Perpetuum.RequestHandlers.Production, using(), if(), HandleRequest()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, LayerFileIO(), while(), if(), for(), CreateTerrainDataFilename(), foreach()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), HandleRequest(), FittingPresetDelete, using()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, Perpetuum.Zones.Teleporting, AcceptVisitor(), if(), GetTeleportDescriptions(), ToDictionary()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, action(), if(), Perpetuum, using(), for()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, if(), foreach(), OnSpawned(), OnUpdate(), OnPresenceExpired(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, foreach(), using(), Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketFlush()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, GathererModule(), CalculateEp(), Perpetuum.Modules, OnGathererMaterial(), if()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, Perpetuum.Zones.NpcSystem.Reinforcements, GetAllActivePresences(), HasActivePresence(), if(), GetActivePresence(), ToString()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, GetCommon(), Perpetuum.Services.Sparks.Teleports, ISparkTeleportRepository, GetAllByDockingBase(), GetAllByCharacter()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition(), HandleRequest(), foreach(), if(), Perpetuum.RequestHandlers.Zone

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateRequestHandler(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateList()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, PerpetuumException(), Perpetuum.RequestHandlers, if(), HandleRequest(), BaseGetMyItems()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, SetAlive(), ArenaRelic, PopRelic(), if(), Perpetuum.Services.Relics.Relics

### Community 988 - "Entity (Community 988)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, OnFirst(), using(), if(), SendMailStatusAsync(), BuildStatusMessage(), ExpiringPBSDockingBase()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, GetAll(), Perpetuum.Zones.Teleporting, UpdateActive(), ITeleportDescriptionRepository, Insert()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, Update(), Perpetuum.Services.Daytime, GetCurrentDayTime(), OnSubscribe(), if(), Subscribe()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, FillBufferWithCurrentAltitude(), CalculateBufferOffset(), DisplaySlopesFromBuffer(), ExecuteTerraforming(), return(), if()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveResearchCost(), RemoveTechTreeRow(), RemoveEnablerExtension(), HasDuplicatePointTypes(), foreach(), if()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, Perpetuum.Modules, CoreBoosterModule(), ConsumeAmmo(), if(), OnAction()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, OnApplyingEffect(), Perpetuum.Modules.EffectModules, SetupEffect(), CanApplyEffect(), AddProperty(), AcceptVisitor()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, GangInvite(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits(), return(), Perpetuum.RequestHandlers, HandleRequest(), GetDefinitionConfigDict()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, PBSRenameNode, Perpetuum.RequestHandlers.Zone.PBS, using(), if(), HandleRequest()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, CheckStanding(), UpdateGlobalPurchaseCount(), ItemShop(), PerpetuumException(), if(), GetAll()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, foreach(), ReloadAsync(), catch(), Perpetuum.AdminTool.ViewModels, PresenceFlocksViewModel()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, ExpireWave(), DoSpawning(), OnSpawning(), if(), CheckReinforcements(), DoBeams()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, GetHighScores(), HighScoreService, UpdateHighScore(), where(), GetCharacterHighScores(), Perpetuum.Services.HighScores

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, CompositeLootGenerator(), foreach(), Generate(), Perpetuum.Services.Looting, GetInfos()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, if(), GetFinishedAndLastMissions(), SelectAndStartConfigMission(), SelectAndStartRandomMission(), TriggeredMissionStart(), PerpetuumException()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, GetKioskInfo(), AcceptVisitor(), if(), Kiosk(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, using(), CorporationHangarPayRent, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, IPresenceManager, Perpetuum.Zones.NpcSystem.Presences, GetPresences(), AddPresence(), CreatePresence()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, GetInvite(), foreach(), if(), RemoveInvitesByGang(), Perpetuum.Groups.Gangs

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Perpetuum.Threading, AnonymousDisposable(), Dispose(), if(), Create()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, Update(), while(), HarvestLogEntry, Factory(), EnqueueHarvestLog(), Perpetuum.Zones

### Community 892 - "Entity (Community 892)"
Cohesion: 0.29
Nodes (7): IState.cs, Perpetuum.StateMachines, _onUpdate(), _onEnter(), _onExit(), Create(), IState

### Community 891 - "Entity (Community 891)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, IncrementPlayerScore(), Perpetuum.Zones.Intrusion, OnTakeOver(), OnDamageTaken(), IncrementNpcScore(), foreach()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, BuildCommand(), Perpetuum.Groups.Corporations, if(), CorporationTransactionLogger, values()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, Perpetuum.Host, OnStateChanged(), if(), HostStateService, catch()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.29
Nodes (7): LandMine.cs, CheckDeploymentAndThrow(), GetThis(), OnDead(), UpdateVisibility(), IsDetected(), if()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, EnqueueMiningLog(), MiningLogEntry, Perpetuum.Zones, Update(), Factory(), while()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, ZoneStorage, Perpetuum.Zones, GetNameByZoneId(), Get(), return()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Clear(), Remove(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IIndustrialValueManager, Contains()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, GetDamageBuilder(), CheckAccuracy(), Perpetuum.Modules.Weapons, AddProperty(), FirearmWeaponModule()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, GetConstructionAmmoLootOnDeconstruct(), Perpetuum.Zones.PBS, ComputeAmountOnDead(), GetByTargetDefinition(), GetConstructionAmmoLootOnDead(), ComputeAmountOnDeconstruct()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, ToString(), Perpetuum, Parse(), Message(), ToBytes()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, ProximityProbe, UpdatePlayerVisibility(), Perpetuum.Zones.ProximityProbes, AcceptVisitor(), OnUnitsFound(), GetNoticedUnits()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, Perpetuum.RequestHandlers.Production, ProductionLineStart(), using(), if(), HandleRequest()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Clear(), AddNewEntityName(), Perpetuum.AdminTool.Editing, Add(), ChangeQueue

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), using(), PollAnswer

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef, catch(), Perpetuum.RequestHandlers.Zone, foreach(), HandleRequest()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, using(), ZoneForceDeconstruct, Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, using(), if(), MissionStart(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 907 - "Entity (Community 907)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, PerpetuumException(), InsertMember(), foreach(), GangRepository(), if(), NotImplementedException()

### Community 925 - "Entity (Community 925)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, CorporationDocument(), CorporationDocumentConfig(), DeleteAllRegistered(), foreach(), ToDictionary(), if()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, OnFilterChanged(), Perpetuum.AdminTool.ViewModels, MatchesFilter(), CategoryFlagsPickerViewModel(), if()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, ILootService, GetFlockLootInfos(), GetIntrusionLootInfos(), GetNpcLootInfos(), Perpetuum.Services.Looting

### Community 994 - "Entity (Community 994)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule(), CreateDeployableItem(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, Init(), Perpetuum.Robots.EquipmentSets, GetThresholds(), IEquipmentSetRepository, GetSetIdsForDefinition()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, CharacterDelete(), if(), Perpetuum.RequestHandlers.Characters, using(), HandleRequest()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, StealthModule(), CalculateCorePerTick(), AddProperty(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 999 - "Entity (Community 999)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, SpreadAggro(), UpdateAggro(), NpcReinforcementSpawner(), if(), CleanupAllAttackers(), foreach()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, if(), GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot, TrainingArtifactLootGenerator(), ArtifactLootItems()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice(), if(), HandleRequest(), Perpetuum.RequestHandlers.Markets, PerpetuumException()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, GetAll(), Delete(), FlockConfigurationRepository(), cast(), if(), GetAllByPresence()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSSetTerritoryVisibility, if(), HandleRequest(), using()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, Perpetuum.AdminTool.Views, OnFirstLoaded(), await(), EconomyNicFlowView(), InitializeComponent()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, if(), foreach(), OnAction(), Perpetuum.Modules, NeuralyzerModule()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetPlayerOrThrow(), SendMessageToPlayers(), GetPlayer(), Perpetuum.Zones, ToPlayerOrGetOwnerPlayer(), GetCharacters()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, NavigateToSeason(), catch(), LoadAsync(), ShowPackagesPanel(), OnPropertyChanged(), NewSeason()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Prepare(), Rollback(), Perpetuum.Data, InDoubt(), Commit(), _onCommit()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, RobotTemplateSlotViewModel(), OnModuleDefinitionChanged(), CategoryFlagsMask(), Perpetuum.AdminTool.ViewModels, PopulateModulePicks(), while()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, return(), ToString(), Perpetuum, FromDelta(), IsBetween(), GetHashCode()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.29
Nodes (7): Logger.cs, Exception(), Error(), Perpetuum.Log, Logger(), DebugInfo(), DebugWarning()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, CorporationDocumentOpen, HandleRequest(), foreach(), if(), Perpetuum.RequestHandlers.Corporations

### Community 935 - "Entity (Community 935)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, PublishMessage(), EventListenerService(), if(), catch(), NotifyListeners(), lock()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, PerpetuumException(), Perpetuum.RequestHandlers.Intrusion, if(), IntrusionSAPGetItemInfo, HandleRequest()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, while(), Perpetuum.Threading, Update(), fixed(), if()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, UpdateHostile(), Update(), Exit(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI(), ToAggressorAI()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, InvulnerableEffect, if(), Perpetuum.Zones.Effects, OnTick(), OnRemoved()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, Perpetuum.RequestHandlers.Missions, MissionDeliver(), if(), using(), HandleRequest()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, AddInvite(), IGangInviteService, GetInvites(), Perpetuum.Groups.Gangs, RemoveInvite()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnLoaded(), EconomyInsuranceView(), if()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, foreach(), if(), SelectRandomFlockByPresence(), RandomFlockSelector(), Perpetuum.Zones.NpcSystem.Presences

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, DnsAddresses(), GatewayAddresses(), IIPAddressesProvider, Open.Nat.Utils, UnicastAddresses()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, Perpetuum.Timers, foreach(), Update(), TimerList, Add()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Start(), Update(), Stop(), Perpetuum.Threading.Process, IProcess

### Community 952 - "Entity (Community 952)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, CopyTo(), Clear(), Contains(), ContainsKey(), TryGetValue(), Perpetuum.Collections

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, if(), HandleRequest(), AccountOpenCreate()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, CachedTechTreeService(), Perpetuum.Services.TechTree, AddInfoToDictionary(), NodeUnlocked(), GetUnlockedNodes()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, AcceptVisitor(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection(), LevelTerraformingOperation(), if()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, CompositeArtifactGenerator(), AddGenerator(), GenerateArtifacts(), foreach(), Perpetuum.Zones.Artifacts.Generators

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, OnCloseClick(), InitializeComponent(), PresenceFlocksWindow(), Perpetuum.AdminTool.Views, OnReloadClick()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, HandleRequest(), if(), using(), SocialDeleteFriend, Perpetuum.RequestHandlers.Socials

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, if(), HandleRequest(), using(), IntrusionSetDefenseThreshold, Perpetuum.RequestHandlers.Intrusion

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, if(), HandleRequest(), AccountDelete()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, CleanEnvironmentWithMirrorAndTurns(), CleanEnvironmentFromLayers(), using(), foreach(), if(), DrawEnvironmentWithMirrorAndTurns()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, if(), foreach(), ValidateStep1(), OnPropertyChanged(), ScoringModeOption(), ActivityTypeOption()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, IArtifactReader, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, GetArtifactInfo(), GetArtifactLoots()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, AddOrRefreshExisting(), Perpetuum.Zones.NpcSystem.ThreatManaging, Remove(), Update(), if(), AwardPseudoThreats()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, Perpetuum.RequestHandlers.Corporations, if(), PerpetuumException(), CorporationSearch, HandleRequest()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), ZoneItemShopList

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, MoveLayerFile(), CreatePath(), CreateLayerPath(), ReadLayerAsByteArray(), Perpetuum.IO

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Repair(), Visit(), Perpetuum.Items, ItemRepairer, foreach()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, OnFirstLoaded(), if(), AutoMarketView(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 938 - "Entity (Community 938)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, TryGetRobotFromZone(), using(), switch(), Perpetuum.RequestHandlers, foreach(), HandleRequest()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, using(), Perpetuum.RequestHandlers, RemoveAmmo(), HandleRequest(), if()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, SocialBlockFriend, using(), if()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, AnonymousObserver(), Perpetuum.Reactive, _onError(), _onNext(), _onCompleted()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, HandleRequest(), catch(), Perpetuum.RequestHandlers.Zone, foreach(), ZoneDrawAllDecors

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, Perpetuum.RequestHandlers.Extensions, using(), if(), HandleRequest(), ExtensionBuyEpBoost()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Contains(), Clear(), Remove(), IThreatManager, Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact(), InsertArtifact(), ZoneArtifactRepository(), values()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, Perpetuum.Zones.Effects, SetCorePerTick(), OnTick(), CoTEffect, if()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, Build(), WithStrategy(), IndustrialPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, using(), SetLoots(), if(), incrementLifeSpan(), SetAlive(), PopRelic()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, ToDictionary(), Init(), Perpetuum.Services.ProductionEngine, for(), Factory(), WriteToSql()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileStrongholdTeleport(), Perpetuum.Zones.Teleporting, VisitTeleport(), VisitMobileWorldTeleport(), VisitMobileTeleport()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, UpdateChannel(), if(), foreach(), LeaveChannel(), ChannelManager(), DiscordIntegrationMessage()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, if(), Perpetuum.AdminTool.Export, ExportScriptViewModel(), SaveAs(), CopyToClipboard()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, OnAddClick(), AddNpcLootRowWindow(), OnCancelClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, OnCancelClick(), AddTemplateRelationRowWindow(), InitializeComponent(), OnAddClick(), Perpetuum.AdminTool.Views

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, OnOkClick(), Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), AttributeFlagsPickerWindow()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, Perpetuum.Zones, foreach(), if(), GetEnumDictionary(), DistanceConstants

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, if(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools, AccountBan()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, AddProperty(), AcceptVisitor(), OnError(), Perpetuum.Modules, OnAction(), ModifyValueByReactorRadiation()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Initialize(), Activate(), ServerWideEpBooster, Perpetuum.Items, AddProperty()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, PerpetuumException(), HandleRequest(), KioskInfo, if(), Perpetuum.RequestHandlers.Zone

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, using(), HandleRequest(), AddSafeSpawnPoint(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcAddSafeSpawnPoint

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, PerpetuumException(), AccountConfirmEmail()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategySelector(), IndustrialPrimaryLockSelectionStrategyBuilder(), Create()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Min(), Divide(), DivideTicks(), Average(), Max(), Perpetuum

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, UpdateAllProperties(), ShieldHardenerModule(), GetProperties(), CreateEffect(), Perpetuum.Modules.EffectModules

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, Perpetuum.Items, if(), ItemPacker, Pack(), foreach(), PerpetuumException()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, ToDictionary(), PBSActiveObjectAction(), Perpetuum.Zones.PBS.Reactors, CoreFromEnergyWell(), FeedWithItems(), GetDebugInfo()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, OnAddClick(), AddKeyWindow(), InitializeComponent(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 922 - "Entity (Community 922)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, ExecuteHelper(), foreach(), SetParameter(), if(), DbQuery(), Execute()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, IsAdmin(), commandMethod(), IsAdminCommand(), CommandDelegate(), TryParseAdminCommand(), Perpetuum.Services.Channels.ChatCommands

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, if(), LoginWindow(), Perpetuum.AdminTool.Views, PwdBox_PasswordChanged(), InitializeComponent()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, EnergyStateFactory(), foreach(), if(), WarmUpEnergyState(), PBSArmorRepairerNode(), ActiveEnergyState()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, if(), Perpetuum.Services.Looting, foreach(), AddMany(), AddWithStack()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, if(), BuildCommand(), Log(), Perpetuum.Common.Loggers, PerpetuumException()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, OnCreateClick(), NewEntityWindow(), InitializeComponent(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, TakeTransportAssignment(), TransportAssignmentTake, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, EnumIntConverter, ConvertBack(), Convert(), Perpetuum.AdminTool.Common, if()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, RandomResearchKit(), IsMatchingWithItem(), Perpetuum.Services.ProductionEngine.ResearchKits, if(), GetCalibrationDefaults()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, Perpetuum.RequestHandlers, PerpetuumException(), ItemShopList(), if(), HandleRequest()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, Perpetuum.AdminTool.Views, OnReloadClick(), PackagesView(), if(), InitializeComponent()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, catch(), if(), Perpetuum.RequestHandlers.Characters, CharacterCheckNick(), HandleRequest()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, Perpetuum.RequestHandlers.Characters, if(), CharacterGetProfiles(), HandleRequest(), foreach()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, Perpetuum.ExportedTypes, HasFlag(), return(), SetFlag(), EntityAttributeFlags()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, InitializeComponent(), ConfirmSqlWindow(), OnCancelClick(), OnConfirmClick(), Perpetuum.AdminTool.Views

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, foreach(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, GenerateRandomPointsOnly(), PlaceOneType(), SendDrawFunctionFinished()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, Perpetuum.IDGenerators, IntIDGenerator(), CreateIntIDGenerator(), CreateLongIDGenerator(), LongIDGenerator()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, FromRecord(), Perpetuum.Services.MissionEngine.Missions, InsertToDb(), MissionResolveInfo, if()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, PerpetuumException(), ZoneDrawBlockingByEid()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), PerpetuumException(), FieldTerminalInfo

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, HandleRequest(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Characters, CharacterRename()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.29
Nodes (7): Module.cs, AddProperty(), foreach(), Module(), ApplyRobotPropertyModifiers(), OnUpdateProperty(), if()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, Activate(), PerpetuumException(), Perpetuum.Items, RespecToken, if()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, _flockConfigurationBuilderFactory(), CreateFlockConfigurationBuilder(), DirectPresence(), Perpetuum.Zones.NpcSystem.Presences, LoadFlocks(), for()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, foreach(), ChannelCreateForTerminals(), Perpetuum.RequestHandlers.Channels, HandleRequest(), if()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Identifier(), Of(), OfNullableLong(), OfNullableInt(), Perpetuum.AdminTool.Editing

### Community 889 - "Entity (Community 889)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostMill, OutpostRefinery, OutpostPrototyper, OutpostRepair, Perpetuum.Services.ProductionEngine, OutpostResearchLab

### Community 890 - "Entity (Community 890)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, UpdatePlayerScores(), CheckInactivePlayers(), foreach(), PassiveHackingSAP(), CheckPlayersInRange(), if()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, ArmorRepairerBaseModule(), ArmorRepairModule(), Perpetuum.Modules, UpdateProperty(), AddProperty(), AcceptVisitor()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, CollectEnvironmentFromPosition(), Perpetuum.Zones.Environments, SampleEnvironment(), ListEnvironmentDescriptions(), IEnvironmentHandler

### Community 896 - "Entity (Community 896)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, CreateUnit(), return(), DockingBaseHelper(), GetAllPublicDockingBases(), if(), UnitHelper()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged(), OnTargetDefinitionIdChanged(), OnActivityTypeChanged(), InitializeMaterialLists()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector(), CombatPrimaryLockSelectionStrategyBuilder(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Create(), TryUseStrategy()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, WithIDGenerator(), SetHomeRange(), Perpetuum.Zones.NpcSystem.Flocks, action(), FromDictionary(), Factory()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, if(), SignInSteam(), PerpetuumException(), Perpetuum.RequestHandlers, LoadAccount()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, Perpetuum, if(), TryCreate(), RegisterCreator(), Factory

### Community 835 - "Entity (Community 835)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, ToGenxyString(), Perpetuum.EntityFramework, return(), Position(), EntityDefaultOptions()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, Perpetuum.RequestHandlers.Production, if(), ProductionInProgressCorporation(), HandleRequest(), foreach()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, CreateCharacterWizardData(), LoadCwData(), HandleRequest(), CharacterWizardData(), Perpetuum.RequestHandlers.Characters

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, RespawnAllDeadNpcs(), NormalFlock(), ModifyRespawnMultiplier(), Log(), CreateMemberInZone(), if()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, Exception(), Discover(), catch(), UpnpSearcher(), if(), foreach()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), HandleRequest(), using()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, ToAggressorAI(), FillModuleActivators(), Enter(), Update(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, HandleRequest(), ForceDockAdmin(), ForceDock, using(), Perpetuum.RequestHandlers

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper(), GetWorldTargets(), if(), Perpetuum.Zones.Teleporting, foreach()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, if(), PerpetuumException(), Argument(), Perpetuum, Check()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, DeactivatePresence(), Perpetuum.Zones.NpcSystem, SetActivePresence(), IsActivePresence(), INpcPresence

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, ToCharacter(), foreach(), if(), Perpetuum.Accounting.Characters, GetCharacterIDs()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), HandleRequest(), using(), FittingPresetSave()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, using(), HandleRequest(), if(), CorporationHangarSetAccess, Perpetuum.RequestHandlers.Corporations

### Community 846 - "Entity (Community 846)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckContainerType(), CheckPvpState(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers, CheckActiveModules(), CheckCombatState()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, HandleRequest(), using(), ProximityProbeRegisterSet(), if(), Perpetuum.RequestHandlers

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, AddTrade(), ITradeService, Perpetuum.Services.Trading, ClearTrade(), GetTrade()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateDelete(), HandleRequest(), using()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, ZoneNpcFlockSet(), if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 851 - "Entity (Community 851)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, Perpetuum.RequestHandlers.Missions, using(), MissionReset(), if(), HandleRequest()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, if(), using(), ProductionLineSetRounds()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, DefaultZoneUnitRepository(), Insert(), Delete(), Update()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, GetAll(), Get(), Perpetuum.Robots.Fitting, Insert(), CharacterFittingPresetRepository()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, GetRegisteredCharacters(), CharactersRegisterHelper(), GetMaxRegisteredCount(), ReloadRegistration(), Perpetuum.Zones.PBS

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, WithStrategy(), CombatPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Build(), CombatPrimaryLockSelectionStrategyBuilder()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackersRepository, SapAttackers(), Perpetuum.Zones.NpcSystem.SapAttackers, CreateFromRecord(), CreateSapAttackersSpawn()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, if(), HandleRequest(), using(), ProductionRemoveFacility(), Perpetuum.RequestHandlers.Production

### Community 856 - "Entity (Community 856)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationSetMembersNeutral(), foreach()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, CreateBeam(), if(), LargeHarvesterModule(), catch(), Perpetuum.Modules, DoHarvesting()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetType(), SetTargetTeleport(), SetSourceTeleport(), SetSourceZone(), SetTargetZone(), TeleportDescriptionBuilder()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, if(), CreateUnlockedSparkFromRecord(), CreateSparksListMessage(), UnlockSpark(), SparkHelper(), SetSparkState()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, IZoneUnitRepository, Insert(), Perpetuum.Zones.ZoneEntityRepositories, Delete(), Update()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, BaseListFacilities(), HandleRequest(), Perpetuum.RequestHandlers, if(), switch()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, PerpetuumException(), ZoneDecorSet, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, ISearcher, Search(), Open.Nat.Discovery, AnalyseReceivedResponse(), Receive()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.29
Nodes (7): Trade.cs, TransferItems(), SetOffer(), Perpetuum.Services.Trading, GetItems(), Factory(), SendFinishCommand()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, DefaultZoneUnitReader(), if(), GetAll(), foreach(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, if(), ToDictionary(), SelectMany(), Perpetuum.Zones.Teleporting, foreach()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, SparkTeleportDelete(), HandleRequest(), Perpetuum.RequestHandlers.Sparks, if(), using()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, if(), Perpetuum.Modules.EffectModules, AcceptVisitor(), ArmorHardenerModule, SetupEffect()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, Perpetuum.Items, LoadPrices(), GetAverageWorldPriceByComponents(), GetAveragePrice(), Factory(), GetDefaultPrice()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, using(), NpcPlaceSafeSpawnPoint, AddSafeSpawnPoint(), HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, RemoveEffect(), AddEffect(), OnEnterZone(), Perpetuum.Zones.Effects.ZoneEffects, IZoneEffectHandler

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, RefreshFilter(), if(), RebuildPickItems(), foreach(), catch(), OnPropertyChanged()

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, if(), Visit(), BodyPullThreatHelper(), ProcessNpcThreats(), Perpetuum.Zones.NpcSystem.AI

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, OnError(), CanApplyEffect(), SetupEffect(), Perpetuum.Modules.EffectModules, OnApplyingEffect(), AcceptVisitor()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, OnError(), ModifyValueByReactorRadiation(), AcceptVisitor(), AddProperty(), OnAction(), Perpetuum.Modules

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, ModifyCycleTime(), if(), IntrusionScannerAmmo(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, if(), ZoneSetReinforceCounter

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, DoTerraform(), Prepare(), AcceptVisitor(), TerrainDegradeOperation(), Perpetuum.Zones.Terrains.Terraforming

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition(), HandleRequest(), if(), foreach(), Perpetuum.RequestHandlers.Zone

### Community 958 - "Entity (Community 958)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithSourcePosition(), BeamBuilder(), if(), WithTargetPosition(), WithDuration(), WithPosition()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, while(), if(), Update(), RiftSpawnPositionFinder(), OnRiftRemovedFromZone(), Perpetuum.Services.RiftSystem

### Community 868 - "Entity (Community 868)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, if(), NpcBossInfoBuilder(), GetBossInfoByFlockID(), CreateBossInfoFromDB(), Perpetuum.Zones.NpcSystem

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcDeleteSafeSpawnPoint, HandleRequest(), using(), SendSafeSpawnPoints()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, foreach(), LoadAsync(), SeasonStatisticsViewModel(), Refresh(), Perpetuum.AdminTool.ViewModels

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, OnCreateClick(), NewTemplateWindow(), InitializeComponent(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, using(), TechTreeResearch, foreach()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, ForceFactionStandings(), Perpetuum.RequestHandlers.Standings, HandleRequest(), foreach(), using()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, AutoMarketRepository(), using(), new(), if(), while()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, SoapClient(), if(), InvokeAsync(), GetWebResponse(), using()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Initialize(), Perpetuum.Zones.NpcSystem, OnSummonSuccess(), NpcEgg

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository(), LoadAllAsync(), Perpetuum.AdminTool.Templates, while()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, CorporationGetDelegates, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, EffectPacketBuilder(), Build(), if(), Perpetuum.Zones.Effects

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, AddPresence(), CreatePresence(), if(), foreach(), PresenceManager()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, CreateZoneEffectFromRecord(), Perpetuum.Zones.Effects.ZoneEffects, GetStaticZoneEffects(), catch()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, MissionSpotUpdate, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, using()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, IsInAssignment(), GetLootItems(), PrintDebug(), if(), foreach()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSettingsGet, if()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, AccountCreate(), if(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, if(), PBSFacilityUpgradeNode(), ActiveEnergyState(), WarmUpenergyState(), EnergyStateFactory()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, SetupEffect(), AddProperty(), DetectionModule(), Perpetuum.Modules.EffectModules

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, HandleRequest(), ZoneClearWalls, if(), Perpetuum.RequestHandlers.Zone

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, UseItemVisitor(), if(), Perpetuum.RequestHandlers.Zone, Visit()

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, Init(), Perpetuum.Zones.PBS.ProductionNodes, OnConnectionCreated(), OnSave(), AddToDictionary()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Create(), if(), Perpetuum.EntityFramework, EntityFactory()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, AddProperty(), Initialize(), Perpetuum.Zones.RemoteControl, RemoteControlledUnit

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, ToEnumerable(), GetNames(), if(), return(), for()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSFeedItemsHander, using(), HandleRequest()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSBreakConnection, using()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.33
Nodes (6): Observer.cs, Dispose(), OnError(), Perpetuum.Reactive, Subscribe(), Observer

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Perpetuum.Converters, DelegateConverter(), Convert(), _converter()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, while(), HandleRequest(), using(), foreach(), Perpetuum.RequestHandlers

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, Perpetuum.RequestHandlers.TechTree, TechTreeGetLogs, HandleRequest(), if()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, Shutdown(), if(), OnStartup(), Perpetuum.AdminTool

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, AddProperty(), FieldReactorStabilizerEffectGenerator(), if(), GetTargetsByPosition(), ApplyFieldEffect()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, return(), if(), foreach(), PBSEnergyWell(), SaveToDb()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, Perpetuum.AdminTool.ViewModels, AddSetMemberViewModel(), foreach(), OnFilterTextChanged(), MatchesFilter()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, CorporationTransfer, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, FiniteStateMachine, Update(), Perpetuum.StateMachines, ChangeState()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, Perpetuum.RequestHandlers.Corporations, CorporationSetColor, HandleRequest(), using()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, OneTileScannerAmmo, AcceptVisitor(), if(), Perpetuum.Zones.Scanning.Ammos

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, CachedRobotTemplateReader(), RobotTemplatesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, Perpetuum, IsNullOrEmpty(), if(), foreach()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, ZoneMakeGotoXY(), HandleRequest(), Perpetuum.RequestHandlers.Zone, foreach()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDecorLock, using()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationVoteStart, HandleRequest()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationVoteDelete

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, HandleRequest(), Perpetuum.RequestHandlers, GetNews, if()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, DecreaseMedicineAmount(), InitMedicine(), if(), WallHealerDeployer(), return()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, AcceptVisitor(), TileScannerAmmo(), Perpetuum.Zones.Scanning.Ammos, if()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionLineDelete()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionHistory

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, PvpRiftSpawnPositionFinder(), SpawnRift(), FindSpawnPosition(), RiftManager(), PveRiftSpawnPositionFinder()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, Perpetuum.Services.Sparks, UnlockedSpark(), if(), ToDictionary()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, IndustrialTurret(), IsHostile(), Kill(), EjectCargo(), if()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, switch(), CheckDockedState(), Create(), IContainerAccessChecker, Perpetuum.Containers

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, Perpetuum.RequestHandlers.Characters, foreach(), CharacterNickHistory, HandleRequest()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, if(), GetTargetsByPosition(), FieldEccmEffectGenerator(), ApplyFieldEffect(), AddProperty()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, InterzonePresence(), InterzoneRoamingPresence(), OnFlockRemoved(), OnPresenceExpired(), if()

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, GetStandingForDefaultAlliances(), GetStandingForDefaultCorporations(), SendStandingToDefaultAlliances(), GetStanding(), Perpetuum.Services.Standing

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, switch(), Perpetuum.Log.Loggers, Log(), ColoredConsoleLogger()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, SetupEffect(), AddProperty(), GangModule(), Perpetuum.Modules

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, ProductionCancel(), HandleRequest(), using(), Perpetuum.RequestHandlers.Production

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionPrototypeStart()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionSiteInfo

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, TransactionLogEventBuilder(), TransactionLogEvent, Builder(), Perpetuum.Common.Loggers.Transaction

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, IRelayStateService, Perpetuum.Services.Relay, SendStateToClient(), ConfigOnlyAllowAdmins()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, HandleRequest(), using(), SetRobotTint, Perpetuum.RequestHandlers

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, OnPBSStopFacility(), using(), catch(), Perpetuum.Services.ProductionEngine.Facilities, OnPBSStartFacility()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, randomQuantity(), Perpetuum.Items, ToString(), ToDictionary(), GetHashCode()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToString(), Perpetuum.Zones.Artifacts, ToDictionary(), Artifact()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, Perpetuum.Zones.Terrains.Materials, GetMaterialInfo(), LoadMaterials(), MaterialHelper()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, GetStrongholdTargets(), Perpetuum.Zones.Teleporting, foreach(), StrongholdTeleportTargetHelper()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, Perpetuum.AdminTool.Common, LongToForegroundConverter, Convert(), ConvertBack()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneInfo(), GetZoneConfigDictionary(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, HandleRequest(), GangInfo(), if(), Perpetuum.RequestHandlers.Gangs

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, ToEscortCombatDroneAI(), ToRetreatCombatDroneAI(), Update(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), SelectActiveRobot()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, ExtensionReset, using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, SendSafeSpawnPoints(), HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcListSafeSpawnPoint

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, IRoamingPathFinder, Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindSpawnPosition(), FindNextRoamingPosition()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), GiftOpen()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, HandleRequest(), ProductionLineCalibrate(), using(), Perpetuum.RequestHandlers.Production

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Get(), Perpetuum.Zones.NpcSystem.Presences, GetAll(), IPresenceConfigurationReader

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, HandleRequest(), if(), PBSFeedableInfo, Perpetuum.RequestHandlers.Zone.PBS

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationMyStandings()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, GenxyWriter(), WriteHexInteger(), WriteChar(), if(), for()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, HandleRequest(), MissionAdminTake(), Perpetuum.RequestHandlers.Missions, using()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, if(), Perpetuum.RequestHandlers.Zone, ZoneHealAllWalls, HandleRequest()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, using(), Perpetuum.RequestHandlers.Missions, MissionAbort(), HandleRequest()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, ProductionInProgressHandler(), Perpetuum.RequestHandlers.Production, HandleRequest(), if()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, ItemScannerModule(), ScanItems(), HandleOffensivePVPCheck(), BuildScanResultPacket(), Perpetuum.Zones.Scanning.Modules

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Remove(), Perpetuum.Services.ExtensionService, Get(), ICharacterExtensions

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, OnValidate(), OnBuild(), CreateFromDictionary(), Perpetuum.Items.Templates, ToDictionary()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, Exit(), ReturnToHomePosition(), Update()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, WasExtensionPointsCheckToday(), Perpetuum.Services.ExtensionService, Update(), GiveExtensionPointsService, DoGiveExtensionPointsToAccounts()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.33
Nodes (6): Behavior.cs, RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors, switch(), Create(), AggressiveBehavior()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, Perpetuum.RequestHandlers.Corporations, CorporationDeleteApplication, if(), HandleRequest()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, PerpetuumException(), LoadItem(), LoadItemOrThrow(), Perpetuum.Items.Helpers, if()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, GetPropertyModifier(), Perpetuum.Items, IPropertyModifierCollection, TryGetPropertyModifier()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, HandleRemovedCacheItem(), Clear(), DateTimeOffset(), foreach(), Perpetuum

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, OnAction(), Perpetuum.Modules.Terraforming, using(), CreateBeam(), ConsumeAmmo()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, MassMail, ToDetailedDictionary(), Perpetuum.Services.Mail, ToSimpleDictionary()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, ZoneDrawDecorEnvironment

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogSet

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, using(), RemoveMissionStructure, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, GetWinnerCorporationEid(), DestructionSAP(), AppendTopScoresToPacket(), OnDead(), if()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnUpdated(), Layer(), OnUpdating(), OnAreaUpdated(), for()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, GetExtensionHistory(), ExtensionHistory()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), Update(), ToRetreatIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, RefreshThreat(), PseudoThreat()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, ArtifactLoot(), IArtifactLoot, GetLootItemBuilder(), Perpetuum.Zones.Artifacts

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.33
Nodes (6): Wallet.cs, GetBalance(), Wallet(), ToString(), Perpetuum.Wallets, OnCommited()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, AddReader(), CompositeArtifactReader(), GetArtifacts()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, ConnectionSettings, BuildConnectionString(), if(), Perpetuum.AdminTool.Settings

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, ProcessCircleHardEdge(), if(), UpdateControlInfoWithinRange(), using(), for()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, GetLayerByType(), ITerrain, Perpetuum.Zones.Terrains, GetMaterialLayer()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSSetReinforceOffset, HandleRequest(), using()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, ICharacterCreditService, Perpetuum.Accounting.Characters, GetCredit(), SetCredit()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, AnonymousBuilder(), Build(), Perpetuum.Builders, builder()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), SendReimburseInfo()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, SendReimburseInfo(), HandleRequest(), Perpetuum.RequestHandlers, PBSGetReimburseInfo

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, ZoneSampleEnvironment, Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete(), HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, HandleRequest(), using(), EquipAmmo(), Perpetuum.RequestHandlers

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, CreateTargetItem(), RemoveFromContainer(), CheckGlobalLimit(), Perpetuum.Services.ItemShop, ToDictionary()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, if(), HandleRequest(), MailUsedFolders, Perpetuum.RequestHandlers.Mails

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, GrowingNPCBasePresence(), InitStateMachine(), WithinRangeOfNPCBase()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, GetBeamDelay(), Perpetuum.Zones.Beams, if(), GetBeamByDefinition()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetEnablerExtensions(), if(), ExtensionReader(), GetCharacterDefaultExtensions(), GetAllRaceExtensions()

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter(), Update(), ToEscortIndustrialDroneAI(), ToRetreatIndustrialDroneAI()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, using(), Perpetuum.RequestHandlers.Mails, HandleRequest(), MailDeleteFolder

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, using(), Perpetuum.RequestHandlers.Gangs, GangCreate(), HandleRequest()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentRetrieve, using()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, HandleCorporationCommand(), GetOrAddCorporation(), Factory(), switch(), Perpetuum.Groups.Corporations

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, Perpetuum.Collections.Spatial, for(), foreach(), Query(), while()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, HandleRequest(), TradeRetractOffer(), Perpetuum.RequestHandlers.Trades, lock()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, if(), Perpetuum.Bootstrapper.Modules, Load(), RelicsModule

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), ZoneUploadScanResult()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, Visit(), SelectSpawnPosition(), Perpetuum.Units.DockingBases, UndockSpawnPositionSelector

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, Init(), GetByPresence(), RandomFlockReader

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, DecorHandler(), SetDecor(), catch(), return(), if()

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, RobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), SendRobotTemplateList()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, IsGroundTypeFilled(), Perpetuum.RequestHandlers.Zone, ZoneFillGroundTypeRandom, PickRandom(), HandleRequest()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, using(), Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailDelete

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, IsDefinitionDynamic(), OnInsertToDb(), GetDynamicTemplateDefinition(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, CheckTargetForForgeAndThrowIfFailed()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition, Perpetuum.RequestHandlers.Zone, foreach(), HandleRequest()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, ChannelLeave(), if(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, CalibrationCapsuleRecord(), CalibrationProgramCapsule(), Perpetuum.Items, Activate()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, Perpetuum.AdminTool.Loot, NpcLootRepository(), LoadAllAsync(), while()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, Find(), CheckResult(), GetRandomPos(), FindClosestWalkable()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, FlockConfigurationBuilder(), With(), SetID(), WithDefinition(), Build()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, CreateOreNPCSpawn(), INpcReinforcementsRepository, CreateNpcBossAddSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, HandleRequest(), EnableSelfTeleport(), if(), Perpetuum.RequestHandlers

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadThresholdsAsync(), LoadAllSetsAsync(), LoadMembersAsync(), Perpetuum.AdminTool.EquipmentSets, LoadAggregateFieldsAsync()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, IUpdateableLayer, Perpetuum.Zones.Terrains, CopyFromStreamToArea(), CopyAreaToByteArray()

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, CharacterCreditService, Perpetuum.Accounting.Characters, GetCredit(), SetCredit()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, GetById(), CustomRiftConfig(), CustomRiftConfigReader(), Destination(), if()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, CharacterTransactionLogger, if(), Perpetuum.Accounting.Characters, BuildCommand()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, MissionArtifactGenerator(), GenerateArtifacts(), if(), Perpetuum.Zones.Artifacts.Generators

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, TryGetPlayer(), GetPlayer(), IZoneManager, Perpetuum.Zones, ZoneManager

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, ISeasonService, OnCharacterLogin(), RecordActivity(), Perpetuum.Services.Seasons

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToString(), ToDictionary(), ExtensionInfo(), Perpetuum.Services.ExtensionService

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter, Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, Perpetuum.Services.TechTree, GetNodes(), GetGroupInfos(), ITechTreeInfoService

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, Perpetuum.RequestHandlers.RobotTemplates, using(), RobotTemplateBuild(), HandleRequest()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, using(), MarketTaxChange

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, IsRelated(), CalculateValue(), foreach(), Perpetuum.Modules.ModuleProperties, AddEffectModifier()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, ApplyEffectModifiers(), GetValueByPlantType(), Perpetuum.Modules.ModuleProperties, CalculateValue(), switch()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, CompareTo(), Perpetuum.Zones.NpcSystem.AI, Node(), GetHashCode()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, CheckAllowedTypesForAddAndThrowIfFailed(), HasAccess(), foreach(), return(), if()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, ProductionRefine(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnCreateBuybackOrdersChanged(), OnCreateSellOrdersChanged(), OnAmountChanged(), Perpetuum.AdminTool.AutoMarket

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, Perpetuum.Robots, foreach(), if(), RobotSetup()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, DoRefresh(), Update(), Perpetuum.Services, ArtifactRefresher

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, LoadAggregateInfos(), HandleRequest(), GetAggregateFields(), Perpetuum.RequestHandlers

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, INotifyLayerUpdated, Perpetuum.Zones.Terrains, LayerAreaUpdated(), LayerUpdated()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, HandleRequest(), foreach(), EpForActivityDailyLog, Perpetuum.RequestHandlers

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationRename(), using()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, Perpetuum.RequestHandlers.Zone, ZoneNpcFlockDelete(), HandleRequest(), using()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentGiveUp

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, RecalculatePricesAndRenewOrders(), Init(), using(), if(), catch()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, GetNodes(), GetGroupInfos(), Perpetuum.Services.TechTree, CachedTechTreeInfoService()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, if(), Perpetuum.RequestHandlers.Zone, GetRifts, HandleRequest()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, Perpetuum.Host.Requests, IRequestHandler, HandleRequest(), RequestHandlerProfiler()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, OnPeriodOver(), if(), foreach(), RegisteredPlayer(), AlarmSwitch()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Stop(), Start(), catch(), Perpetuum.Threading.Process, if()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, YellowPagesSubmit(), HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, if()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand(), HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, PBSSetConnectionWeight, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, Update(), ToEscortIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, using(), Perpetuum.RequestHandlers.Zone, MissionStartFromZone(), HandleRequest()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, Perpetuum.AdminTool.Npc, LoadAllAsync(), LoadByPresenceAsync(), FlockLoad, FlockSummary

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Perpetuum.Zones.Gates, CheckBlockingAndThrow(), Deploy(), GateDeployer()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, Perpetuum.Containers, if(), AcceptVisitor(), LimitedBoxContainer

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, Create(), DefaultSystemContainer, return(), Perpetuum.Containers.SystemContainers

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, RandomWalkableOnCircle(), GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders, CheckResult()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, toDictionary(), Perpetuum.Services.Mail, if(), TrackedMail

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Build(), Create(), Validate(), ToDictionary(), Perpetuum.Items.Templates

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, CheckConsistency(), ToString(), GetBlockingHeight(), return(), PlantRule()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, using(), CorporationDocumentTransfer, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, ToString(), Threat(), Multiply(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, Perpetuum.Services.Channels.ChatCommands, CommandArgs(), AdminCommandData, Create()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, AcceptVisitor(), GetTeleportDescriptions(), Activate(), ToDictionary(), Perpetuum.Zones.Teleporting

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, Perpetuum.Zones.Intrusion, ToString(), ToDictionary(), StabilityBonusThreshold()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, HandleRequest(), ProductionReprocess(), using(), Perpetuum.RequestHandlers.Production

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, Perpetuum.Services.MarketEngine, if(), MarketAveragePriceEntry(), LoadAveragePrice()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, ChangeModule()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, using(), Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionScaleComponentsAmount()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners, Scanner(), Factory()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, CorporationVoteSetTopic, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, foreach(), Perpetuum.RequestHandlers.Characters, CharacterList(), HandleRequest()

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, using(), MarketInsertStats, Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Missions, MissionAdminListAll()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, TryAdd(), foreach(), if(), catch(), OnPropertyChanged()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionMySitesLog

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, MarketCleanUp(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, for(), CheckSlope(), UpdateSlope(), UpdateSlopeByArea(), SlopeLayer()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, using(), Perpetuum.RequestHandlers.Mails, HandleRequest(), MailMoveToFolder

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, if(), foreach(), SetComponents(), RandomCalibrationProgram(), CollectComponentsFromMission()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Size(), CalculateGridSize(), Grid, Perpetuum.Collections.Spatial

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarLogClear, using()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Perpetuum.Services.Relay, ServerInfoService(), Update(), if()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentUpdateBody

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, IsAllNotIdle(), FindNextRoamingPosition(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, RunTask(), Update()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, HandleRequest(), CorporationForceInfo, using(), Perpetuum.RequestHandlers.Corporations

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, BaseGetInfo()

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, Update(), VolunteerCEOProcessor(), Perpetuum.Groups.Corporations, foreach()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, StackSelection, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, ItemCountOnZone(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, AddLogEntry(), foreach(), if(), WriteLog(), ContainerLogger()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, if(), AreaBombDeployer(), CanDeploy(), Perpetuum.Deployers

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, CanDeploy(), PerpetuumException(), CreateDeployableItem(), if(), Perpetuum.Deployers

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, Perpetuum.RequestHandlers.Production, ProductionRepair(), using(), HandleRequest()

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, using(), ProductionResearch()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, RequestStarterRobot, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, if(), Start(), AddInvite(), GangInviteService(), Update()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, Perpetuum.RequestHandlers, HandleRequest(), RedeemableItemActivate(), using()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, HandleRequest(), PBSSetBaseDeconstruct, Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailOpen, using()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, using(), Perpetuum.RequestHandlers.Mails, MailOpen, HandleRequest()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, foreach(), if(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, ValidateMissionObjectLocations()

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, Translate(), RefreshAsync(), AutoMarketStatisticsViewModel(), CanRefresh(), Perpetuum.AdminTool.ViewModels

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, Perpetuum.RequestHandlers.Zone, ZoneDrawBeam, if(), HandleRequest()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.33
Nodes (6): Zone.cs, UpdateSessions(), foreach(), MeasureUpdate(), if(), UpdateUnits()

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, ProximityProbeSetName()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, PBSNodeInfo, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), if()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using(), PBSSetEffect

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, if(), TransferData(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, Contains(), Perpetuum.Collections, GetEnumerator(), LazyLookup()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, Perpetuum.Services.EventServices.EventProcessors, if(), HandleMessage(), DiscordIntegrationHandler()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, HandleMessage(), AffectOutpostStability(), Perpetuum.Services.EventServices.EventProcessors, if()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, foreach(), FindContainer(), FindContainerOrThrow(), ZoneExtensions, Perpetuum.Zones

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, ToInactiveAI(), Perpetuum.Zones.NpcSystem.AI, InactiveAI(), Enter()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, if(), DefinitionConfig(), Perpetuum.EntityFramework, ToDictionary()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, if(), HandleRequest(), MissionResolveTest(), Perpetuum.RequestHandlers.Missions

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, foreach(), ZoneDisplayMissionRandomPoints(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, ProductionSpawnCPRG, using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionMergeResearchKitsMulti(), using()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, FittingPresetList, Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), HandleRequest()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, AcceptVisitor(), if(), DirectionalScannerAmmo, Perpetuum.Zones.Scanning.Ammos

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, ArtifactScannerAmmo(), if(), AcceptVisitor()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Perpetuum.Units, Tag(), GetTagger(), ITaggable

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, if(), PBSConnection(), AddWeight(), WriteLog(), GetHashCode()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationDocumentCreate

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, GenxyException(), if(), CanUse(), PerpetuumException(), switch()

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionTarget(), Visit_RandomMissionTarget(), Visit_MissionTargetProduction(), Visit_MissionStructureTarget(), Visit_MissionTargetRunsOnZone()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, Reprocessor(), CollectReprocessSession(), if(), RealMaxSlotsPerCharacter(), ReprocessQuery()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, SetKeepAlive(), Perpetuum.Network, fixed(), catch()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, HandleRequest(), CorporationHangarSetName, using(), Perpetuum.RequestHandlers.Corporations

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, ZoneSOS(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, ExtensionCategoryList(), LoadExtensionCategories(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, AddNews, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder(), Perpetuum.Units, foreach(), Build()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, using(), TrashItems, HandleRequest(), Perpetuum.RequestHandlers

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, Perpetuum.RequestHandlers, UpdateNews, using(), HandleRequest()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, if(), MaxLockedTargetsProperty(), CalculateValue(), Perpetuum.Zones.Locking.UnitProperties

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Update(), NullMovement, Perpetuum.Zones.Movements, Start()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, OnCloseClick(), ExportScriptWindow()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, Perpetuum.RequestHandlers, ZoneCopyGroundType(), HandleRequest(), for()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, Perpetuum.RequestHandlers.Production, ProductionInsuranceDelete(), HandleRequest(), if()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Perpetuum.Units, GetWreckBeamType(), Build(), WreckBeamBuilder()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, ItemInfo(), MaterialInfo, Perpetuum.Zones.Terrains.Materials, ToItem()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Perpetuum.Log.Formatters, Format(), DelegateLogEventFormatter(), _formater()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, if(), using(), Dispose(), EPBonusEventService(), Init()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), PollGet

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Ping, Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), MineralScanResultCreateItem

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, ProcessDamage(), OnRequipUnit(), lock(), DamageProcessor(), if()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Perpetuum.Zones.Beams, Clear(), IBeamService, Add()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, foreach(), CorporationCreate()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader, Perpetuum.Zones.Artifacts.Repositories, Artifact(), GetArtifacts()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, Perpetuum, LogExceptions(), if(), catch()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), SignOut

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, LoadAutoMarketRowsAsync(), while(), Perpetuum.AdminTool.Economy, var(), LoadCategoryRowsAsync()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, RobotEmpty, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Visit(), Perpetuum.Items, ItemUnpacker, Unpack()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, CheckEnablerEffect(), foreach(), DrillerModule(), DoExtractMinerals(), if()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, using(), HandleRequest(), BaseSelect, Perpetuum.RequestHandlers

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, if(), Perpetuum.RequestHandlers.Characters, CharacterIsOnline(), HandleRequest()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, GetContainersWithItems(), Container, GetOrThrow(), return(), Perpetuum.Containers

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Enter(), TurretAI(), Update(), ToActiveAI(), Perpetuum.Zones.NpcSystem.AI

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarListAll(), HandleRequest(), foreach()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.33
Nodes (6): Channel.cs, SendToOne(), Channel(), SendToAll(), if(), GetMember()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Update(), if(), Perpetuum.Robots.Fitting, Insert(), Delete()

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, Perpetuum.Modules, AddProperty(), CalculateValue(), ApplyMiningAmountModifier(), TryGetMiningAmmoModifier()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, OnError(), AddProperty(), Perpetuum.Modules, OnAction(), AcceptVisitor()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.33
Nodes (6): SessionID.cs, Perpetuum.Services.Sessions, int(), if(), GetHashCode(), ToString()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, using(), Perpetuum.RequestHandlers.Extensions, ExtensionFreeLockedEp(), HandleRequest()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLine()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinModerate(), if()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailSend, using()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentDeliver

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, SentryTurretIdleAI(), if()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), switch(), ZoneClearLayer

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, IsPassable(), while(), Perpetuum.Zones.Terrains, Generate(), Build()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, if(), OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners, Visit()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, Perpetuum.Zones.Blobs, ApplyBlobPenalty(), UpdateBlob(), IBlobHandler

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, ToString(), DirectPresenceConfiguration(), PresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, MineralLayerVisitor, Perpetuum.Zones.Terrains.Materials.Minerals, LayerVisitor, VisitGravelLayer(), VisitLiquidLayer()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, IsPassed(), if(), GlobalTimer(), Perpetuum.Timers

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, using(), HandleRequest(), IntrusionUpgradeFacility, Perpetuum.RequestHandlers.Intrusion

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ToDictionary(), Perpetuum.Accounting, ForceConfirmEmail(), Account

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, FriendInfo(), ToDictionary(), ToString(), Perpetuum.Services.Social

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, if(), GetLootItemBuilder(), RelicLootGenerator(), RelicLoot(), RelicLootItems()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, PerpetuumException(), CreateFromRecord(), NotImplementedException(), if(), SparkTeleportRepository()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, HandleRequest(), CharacterTransferCredit, if(), Perpetuum.RequestHandlers.Characters

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, Perpetuum.RequestHandlers.Zone, JumpAnywhere(), HandleRequest(), using()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, using(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), MissionSpotPlace

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.33
Nodes (6): Guard.cs, IsTrue(), Open.Nat.Utils, IsNotNull(), IsInRange(), ArgumentNullException()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, IsValidPosition(), if(), Perpetuum.Zones.Terrains, for()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, Perpetuum, return(), GetHashCode(), ToString(), FromLength()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, HandleRequest(), CharacterSetAvatar, Perpetuum.RequestHandlers.Characters, if()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, HandleRequest(), MineralScanResultUploadFromItem, using(), Perpetuum.RequestHandlers

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, using(), ProductionUnrepairItem

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, RequestInfiniteBox, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.33
Nodes (6): StackTo.cs, StackTo, HandleRequest(), catch(), Perpetuum.RequestHandlers, foreach()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, GetAll(), Perpetuum.Robots.Fitting, Get(), CorporationFittingPresetRepository()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, TryGetValidPosition(), return(), ValidateMessage()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, ToDictionary(), AcceptVisitor(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), Activate()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, Perpetuum.Log.Loggers, CompositeLogger(), foreach(), Log()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Perpetuum.Services.Looting, Generate(), GetInfos(), NullLootGenerator

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, GoodiePackRedeem(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, StandingList(), if(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), Dock

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, ForceStanding(), using(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, Perpetuum.RequestHandlers.Markets, GetMarketState(), MarketStateRequestHandler(), HandleRequest()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, IntrusionEnabler(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Intrusion

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus(), if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionGetOptions()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion, IntrusionSiteSetEffectBonus

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, ZoneItemShopBuy, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, if(), HandleRequest(), ZoneKillNPlants, Perpetuum.RequestHandlers.Zone

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, ParseAdminCommand(), TryInvokeCommand(), WriteLogToDb(), if(), AdminCommandRouter()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, Dispose(), catch(), if(), PlayerMoveChecker(), PlayerMoveCheckQueue()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, ProductionCPRGForge(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, UseItem(), Perpetuum.Zones.Training, if(), TrainingKillSwitch

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, StopProcess(), if(), ProcessManager(), catch(), foreach()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, using(), TransportAssignmentCancel, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, TrainingRewardBuilder(), Build(), if(), Perpetuum.Zones.Training.Reward

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingRewardRepository(), Perpetuum.Zones.Training.Reward, TrainingReward(), GetAllRewards()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, ToString(), Perpetuum.Groups.Corporations, ToDictionary(), VolunteerCEO

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, Update(), if(), return(), foreach()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, for(), LoadAsync(), LoadCloneExtendedAsync(), IN(), Perpetuum.AdminTool.NewItem

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, if(), HandleRequest(), CharacterSetNote, Perpetuum.RequestHandlers.Characters

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationPayOut

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Perpetuum, GetCenter(), Ground(), GetRandomPosition(), Point()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, Perpetuum.Services.Social, SocialService, if(), GetCharacterSocial()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, foreach(), LoadFromGenxy(), PopulatePicks(), if(), RebuildSlots()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, MailDelete, HandleRequest(), Perpetuum.RequestHandlers.Mails, using()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, _logger(), DelegateLogger(), Perpetuum.Log.Loggers, Log()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, ConvertBack(), Convert(), Perpetuum.AdminTool.Common, InverseBoolConverter

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, PBSActiveObjectAction(), PBSActiveObject(), OnUpdate(), LazyInitCycleTime(), Perpetuum.Zones.PBS

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, PerpetuumException(), DeliverMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateDeliveryHelpers(), DeliverSingleMission()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, GetAllBySparkID(), foreach(), Perpetuum.Services.Sparks, SparkExtensionsReader

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetPlayerKiller(), NpcMessage(), Perpetuum.Services.EventServices.EventMessages, GetMessage()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, switch(), Create(), Modify(), if(), ItemPropertyModifier()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, Update(), if(), Perpetuum.Zones.PBS, PBSObjectSaver()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, GetVisibleUnits(), if(), UpdateVisibility(), CreateInfoDictionaryForProximityProbe(), GetThis()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ItemResearchLevelFilter(), Init(), ProductionComponent(), ProductionDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI(), Enter(), ToEscortCombatDroneAI()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, Perpetuum.Items.Templates, CachedRobotTemplateReader(), Init(), GetAll()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GenerateRandomMissionOptions(), GetOptionsByRequest(), GenerateConfigMissionOptions(), GetFinishedAndLastMissions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, GetByDefinition(), Init(), Perpetuum.Items, DefaultPropertyModifierReader

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Open(), Gift(), LootInfo(), Perpetuum.Items

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, ToEnumerable(), return(), Perpetuum.Data, while()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, GenerateTerritoryDictionary(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, foreach(), PBSGetTerritories

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, Perpetuum.Services.Weather, WeatherMonitor(), WeatherEventListener(), _onNext()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, PriceCalculator(), foreach(), if(), ItemPriceHelper(), Visit()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, OnAction(), OnStateChanged(), Perpetuum.Modules.EffectModules, AcceptVisitor(), CanApplyEffect()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactRepository, DeleteArtifact(), InsertArtifact()

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSearch

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Perpetuum.Players, ErrorPacketBuilder(), Build(), Packet()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, HandleRequest(), RedeemableItemList(), using(), Perpetuum.RequestHandlers

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), ExtensionTest()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, return(), Perpetuum.Zones.Terrains, GetAltitude(), IAltitudeLayer, GetValue()

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationHangarFolderSectionCreate()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, ITeleportStrategyFactories, ITeleportStrategy, DoTeleport(), Perpetuum.Zones.Teleporting.Strategies

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact(), InsertArtifact(), IArtifactRepository

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckPvpState(), CheckContainerType(), CheckFieldTerminalRange(), CheckCombatState(), Perpetuum.RequestHandlers.Zone.Containers

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, HandleRequest(), TransportAssignmentSubmit, Perpetuum.RequestHandlers.TransportAssignments, using()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete(), using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, ZoneSampleDecorEnvironment

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, foreach(), ApplyFilter(), CanRefresh(), if(), OnOrderTypeFilterChanged()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, Perpetuum.Services.EventServices.EventProcessors, TryGetWeatherMessage(), GetEffect(), TryGetGameTimeMessage(), HandleMessage()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelCreate(), using()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, CorporationDocumentDelete, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, SentryTurretCombatAI(), InitSelector(), Perpetuum.Zones.NpcSystem.AI

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, Perpetuum.RequestHandlers.Mails, MailList, HandleRequest()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, Perpetuum.RequestHandlers, LoadAccount(), HandleRequest(), SignInRequestHandler()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, HandleRequest(), Perpetuum.RequestHandlers, SetMaxUserCount()

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, LoadAccount(), SignIn(), Perpetuum.RequestHandlers

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, DeletePortMappingRequestMessage()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, if(), for(), MineralExtractor(), MineralDistance()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Terrain, Perpetuum.Zones.Terrains, GetMaterialLayer(), GetLayerByType()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage, ToXml(), Open.Nat.Upnp.Messages.Requests

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, GetAllByAccount(), Perpetuum.Accounting.Characters, ICharacterProfileRepository

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, GetGenericPortMappingEntry()

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, Perpetuum.RequestHandlers.Markets, MarketSetState(), HandleRequest()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, GetSpecificPortMappingEntryRequestMessage(), ToXml()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, TriggerMissionStructure, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, foreach(), GetSuppliedItem(), if(), ItemSupply()

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, Perpetuum.Services.MissionEngine, TestOne(), for(), catch()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), UseItem

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, Perpetuum.Host.Requests, IRequest, IZoneRequest

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, ChannelBan(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, Perpetuum.AdminTool.Packages, LoadSeasonUsageAsync(), LoadAllPackagesAsync(), LoadPackageItemsAsync()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals, LiquidLayer()

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, StandingLogEntry, Perpetuum.Services.Standing, ToDictionary()

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, HandleRequest(), ZoneServerMessage, Perpetuum.RequestHandlers.Zone

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, ZoneUpdateStructure, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, ZonePBSTest, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, Perpetuum.RequestHandlers.Corporations, CorporationInfoFlushCache, HandleRequest()

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, HandleRequest(), ChannelTalk(), Perpetuum.RequestHandlers.Channels

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, ToDictionary(), AccountTransactionLogEvent(), Perpetuum.Accounting

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationInfo

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, HandleRequest(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Markets

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), ZoneDisplayMissionSpots()

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, GetSetIdsForDefinition(), Perpetuum.Robots.EquipmentSets, Init(), GetThresholds()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnNext(), OnDispose(), OnCompleted(), Create()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, if(), Perpetuum, foreach()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Compute(), IEquipmentSetBonusCalculator, Perpetuum.Robots.EquipmentSets

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionCPRGInfo()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, AddProperty(), AcceptVisitor(), OnAction(), Perpetuum.Modules

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEffects()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, for(), return(), Perpetuum

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionListAgents()

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, MissionListRunning(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, MtProductPriceList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, Init(), GetModifiers(), if(), Perpetuum.Modules

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, Perpetuum.RequestHandlers.Markets, MarketGetMyItems(), HandleRequest()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, HandleRequest(), ProductionFacilityInfo(), Perpetuum.RequestHandlers.Production

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, OnPropertyChanging(), Perpetuum.Units.UnitProperties, CalculateArmorByPercentage(), CalculateValue()

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, HandleRequest(), CorporationDocumentUnmonitor, Perpetuum.RequestHandlers.Corporations

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentMonitor

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, HandleRequest(), CharacterSetMoodMessage, Perpetuum.RequestHandlers.Characters

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, AllianceGetMyInfo, HandleRequest(), Perpetuum.RequestHandlers

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, CorporationDocumentList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionSetPauseTime, HandleRequest()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, ToMaterialType(), Perpetuum.Zones.Terrains.Materials, GetName()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitUnitLock(), Perpetuum.Zones.Locking, VisitLock(), BuildPacket()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, IArtifactLootGenerator, GenerateLoot()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Factory(), Perpetuum.Zones.Terrains, Update(), Stop()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionData()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, ItemCount(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, Perpetuum.EntityFramework, if(), OnPropertyChanging(), Clear()

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, Perpetuum.Zones.Effects, EffectInfo(), ToDictionary()

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, GetTargets(), NoxEffect, Perpetuum.Zones.Effects

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, catch(), if(), FreeRoamingPathFinder(), Node()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, Perpetuum.RequestHandlers.Gangs, PerpetuumException(), using(), HandleRequest()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Contains(), ToArea(), Diagonal(), Position()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, BuildConstructionAmmoLoot(), return(), GetByLevel(), if()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, Update(), Perpetuum.Services.Weather, getWeatherState(), CreateUpdatePacket()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, AllianceGetDefaults(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, MarketGetAveragePrices, Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, Perpetuum.RequestHandlers.Corporations, CorporationGetReputation(), HandleRequest()

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, CorporationGetMyInfo, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, ZoneGetQueueInfo, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), TimeoutException(), ArgumentOutOfRangeException(), catch()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, Perpetuum.RequestHandlers.Channels, ChannelSetMemberRole(), HandleRequest()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelListAll()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Activate(), Perpetuum.Items, EPBoost

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, CharacterCorporationHistory, Perpetuum.RequestHandlers, HandleRequest()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted(), using(), HandleRequest()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, _dispose(), AnonymousDisposable(), Perpetuum.Threading

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, HandleRequest(), ServerMessage, Perpetuum.RequestHandlers

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelSetPassword()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, ChannelMyList(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, ToString(), FlockConfiguration(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, NullArtifactGenerator, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts()

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, HandleRequest(), AccountList(), Perpetuum.RequestHandlers

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountGetTransactionHistory()

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Perpetuum.Builders, IBuilder, Build()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionInsuranceQuery()

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, HandleRequest(), CorporationHangarRentPrice, Perpetuum.RequestHandlers.Corporations

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, Perpetuum.RequestHandlers.Production, ProductionInsuranceList, HandleRequest()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, AccountTransactionLogger, Perpetuum.Accounting, BuildCommand()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, HandleRequest(), CorporationDocumentRent, Perpetuum.RequestHandlers.Corporations

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Perpetuum.Services.ProductionEngine, Collect(), if(), Factory()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, FeedWithItems(), Perpetuum.Zones.PBS.EffectNodes, PBSMiningTower

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, DeleteById(), Perpetuum.Robots.Fitting, IFittingPresetRepository

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, DeleteById(), GetAll(), CreateRobotFittingPresetFromRecord(), Get()

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, GetAll(), IInterzonePresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, Perpetuum.Reactive, AnonymousObservable(), _onSubscribe()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, InsurancePrice, ToDictionary(), Perpetuum.Services.Insurance

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, ToDictionary(), Perpetuum.Groups.Alliances, AllianceDescription

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.40
Nodes (5): Turret.cs, LockHostile(), Turret(), IsHostile(), if()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, Perpetuum.RequestHandlers.Characters, CharacterSetBlockTrades, HandleRequest()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Commands(), Perpetuum, GetCommandByText()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, HandleRequest(), GetDistances

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Perpetuum.Services.RiftSystem, Update(), IRiftManager

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, Exit(), AttackHostile(), ToInactiveAI(), WriteLog()

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, IMessage, ToBytes(), Perpetuum

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Paint(), Perpetuum.Items, Activate()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, Perpetuum.Log.Loggers, ConsoleLogger(), Log()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, Perpetuum.Items.Templates, OnValidate(), OnBuild(), Create()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, EventMessageSimple(), Perpetuum.Services.EventServices.EventMessages, GetMessage()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, SparkTeleport, Perpetuum.Services.Sparks.Teleports, ToDictionary()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Generate(), IMineralNodeGenerator, Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, StripPartRefKeys(), RawSqlChange(), Build(), Perpetuum.AdminTool.NewRobot

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorMiningAmountProperty()

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, Perpetuum.RequestHandlers, HandleRequest(), MineralScanResultList

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationListApplications

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, DecorCategoryList, Perpetuum.RequestHandlers, HandleRequest()

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers, if()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, ZoneNpcFlockNew(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, CorporationAcceptApplication, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, IArtifactGenerator, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneRemoveObject()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.40
Nodes (5): IntRange.cs, GetHashCode(), if(), Perpetuum, return()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, AddProperty(), ExplosionRadiusProperty(), if(), MissileWeaponModule()

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, ToSql(), Perpetuum.AdminTool.Editing, RawSqlChange()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Perpetuum, Find(), IFinder

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, switch(), foreach(), GetArtifacts()

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, CreateMessageToClient()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, Perpetuum.RequestHandlers.Markets, MarketListFacilities(), HandleRequest()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader(), GetArtifacts()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, Perpetuum.Network, OnProcessReceivedRawData(), OnProcessOutputPacketData(), for()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, Perpetuum.Services.ProductionEngine, ToDictionary(), ProductionItemInfo()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, Perpetuum.RequestHandlers.Production, ProductionRepairQuery(), HandleRequest()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, Perpetuum.AdminTool.Export, IfNotExistsInsert(), DeclareIdVar()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, Perpetuum.RequestHandlers.Extensions, ExtensionPrerequireList(), HandleRequest()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, Perpetuum.Items.Templates, if(), OnBuild(), foreach()

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Format(), ILogEventFormatter, Perpetuum.Log

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Build(), Perpetuum.Builders, ProxyBuilder()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, foreach(), Perpetuum.RequestHandlers.Markets, using(), HandleRequest()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, StringEqualsNullSafe(), Perpetuum.AdminTool.Editing, ComputeChanges(), ComputeDeleteChanges()

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, Perpetuum.Services.Sessions, HasFreeSlot(), DeselectCharacter()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, using(), while(), NewItemRepository(), if()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, Perpetuum.Services.Sparks, Get(), foreach(), CreateSparkFromRecord()

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, DrawRamp(), foreach(), if(), for()

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, SparkList()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, ToDictionary(), SparkExtension, Perpetuum.Services.Sparks

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, TransportAssignmentLog, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, GetSpawnPosition(), IsPresenceInSpawningState(), Update(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, using(), Perpetuum.RequestHandlers.TechTree, foreach(), HandleRequest()

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, switch(), Format(), DefaultLogEventFormatter, Perpetuum.Log.Formatters

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Perpetuum.Host.Requests, Request, ZoneRequest()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawAllTargetsOnZone(), DrawEntriesOnBitmap(), if(), foreach()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, Perpetuum.Services.ProductionEngine, GetDecalibration(), IProductionDataAccess

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionQueryLineNextRound()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketItemList()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, HandleRequest(), ProductionFacilityDescription(), Perpetuum.RequestHandlers.Production

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGlobalAveragePrices()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, HandleRequest(), TradeCancel(), Perpetuum.RequestHandlers.Trades

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, HandleRequest(), CorporationDocumentConfig(), Perpetuum.RequestHandlers.Corporations

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, CharactersOnline()

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, HandleRequest(), CharacterForceDisconnect(), Perpetuum.RequestHandlers.Characters

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, CharacterDeselect(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, Perpetuum.RequestHandlers, HandleRequest(), ServerShutDownState()

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, HandleRequest(), ProductionForceEnd(), Perpetuum.RequestHandlers.Production

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.40
Nodes (5): IState.cs, AnonymousState(), Exit(), Update(), Enter()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionGetPauseTime, HandleRequest()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, foreach(), HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, AddAvailablePointsToDictionary(), Perpetuum.Services.TechTree, UpdatePoints(), GetAvailablePoints()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, SendPackets(), Perpetuum.Zones, foreach()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, foreach(), GetZone(), if(), ContainsZone()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, ZoneDecorAdd(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, ISessionManager, Get(), Contains(), Perpetuum.Services.Sessions

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, GetAllRewards(), ITrainingRewardRepository, Perpetuum.Zones.Training.Reward

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, Perpetuum, ICustomDictionary, GetDictionary(), catch()

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Perpetuum.Collections.Spatial, Cell(), ToString()

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentList

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, ToDictionary(), CorporationMember, Perpetuum.Groups.Corporations

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneEntityChangeState

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, if(), Perpetuum.AdminTool.NewRobot, LoadChassisBonusesAsync(), RobotTemplateRelationData()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, SendOnlineStateToFriends(), Perpetuum.Services.Social, FilterWhoBlockedMe()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, NewsCategory(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionComponentsList()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetInvolvedCorporation(), SetItem(), SetCorporation(), SetContainer()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, Perpetuum.Services.MarketEngine, MarketTaxChangeLogEvent(), ToDictionary()

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEnums

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, ISapAttackersRepository, CreateSapAttackersSpawn(), Perpetuum.Zones.NpcSystem.SapAttackers

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, HandleRequest(), BaseGetOwnershipInfo, Perpetuum.RequestHandlers.Intrusion

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, MissionGetSupply, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, EffectsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, IntrusionsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Load(), Perpetuum.Bootstrapper.Modules, ChannelTypesModule

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, InitializeComponent(), AutoMarketRawMaterialsView(), Perpetuum.AdminTool.Views

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer(), CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionRefineQuery()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, Perpetuum.Services.Relay, ILoginQueueService, EnqueueAccount()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, Perpetuum.Services.ProductionEngine, ProductionRefreshInfo, ToString()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, MissionsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, ChannelSetTopic(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterClearHomeBase

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, ChangeApplier(), ExecuteAsync(), Perpetuum.AdminTool.Editing

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterSet, HandleRequest()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, ZoneMoveUnit(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, CorporationTransactionHistory, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, Perpetuum.Units, TagHelper, if()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, ZoneListPresences, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, RelayOpen(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.40
Nodes (5): Trade.cs, if(), Trade(), TransferCredit(), foreach()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, ProductionReprocessQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, HandleRequest(), GetMyHighScores(), Perpetuum.RequestHandlers

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelList()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelGlobalMute

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.40
Nodes (5): Hostile.cs, CompareTo(), Perpetuum.Zones.NpcSystem.ThreatManaging, return(), AddThreat()

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Perpetuum.Bootstrapper.Modules, Load(), SeasonModule

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, if(), CheckParentRobotAndThrowIfFailed(), CheckParentRobot(), SendUpdateToOwner()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, GetOrThrow(), Perpetuum.Robots, Robot, Build()

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, return(), CombineHashCodes(), Perpetuum

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailNewCount

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, if(), Perpetuum.Host, Stop(), Update()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, catch(), TryAdd(), OnPropertyChanged(), if()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, ICombatLogSaver, Save(), Perpetuum.Zones.CombatLogs

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, HandleRequest(), ExtensionGetAvailablePoints(), Perpetuum.RequestHandlers.Extensions

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Build(), BeamPacketBuilder(), Perpetuum.Zones.Beams

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, Perpetuum.Modules, SiegeHackModule(), OnAction()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, Perpetuum.Services.TechTree, TechTreeGroupInfo, ToDictionary()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, Perpetuum.Services.TechTree, Points(), ToDictionary()

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NpcReinforcements(), for(), GetNextPresence(), NotImplementedException()

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesGet(), HandleRequest()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, if(), Perpetuum.Data, catch(), OnCommited()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionLearntList

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, CombatLogHelper(), GetUnitInfo(), Perpetuum.Zones.CombatLogs

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, ExtensionGetPointParameters(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.40
Nodes (5): Behavior.cs, Behavior(), NeutralBehavior(), RemoteControlledDroneBehavior(), PassiveBehavior()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsHostile(), IsCommandBotPrimaryLock(), CombatDrone(), if()

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, OnTargetScanned(), OnAction(), GetProbability(), if()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, foreach(), GetEnumerator(), if(), NotOfTypeHolder()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, IPlantHarvester, HarvestPlant()

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, ToString(), Perpetuum.Services.EventServices.EventMessages, SpawnPortalMessage()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGeneratorFactory, Create()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, GetCapacityInfo(), ToDictionary(), IsEnoughCapacity(), if()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters, HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelKick()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, Convert(), IConverter

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, Perpetuum.RequestHandlers, GetHighScores(), HandleRequest()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, SetWithAbsoluteExpiration(), if(), Set(), return()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, HandleRequest(), MissionReloadCache(), Perpetuum.RequestHandlers.Missions

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, WriteRobotPrices(), Perpetuum.Services.MarketEngine, IMarketRobotPriceWriter

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, if(), OnBuild(), ItemTemplate(), OnValidate()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, Perpetuum, while(), if()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionPrototypeQuery()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationRoleHistory(), HandleRequest()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, foreach(), Start(), Update(), Perpetuum.Zones.Movements

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, IRandomFlockSelector, SelectRandomFlockByPresence(), Perpetuum.Zones.NpcSystem.Presences

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetHomeBase

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, IRandomFlockReader, Perpetuum.Zones.NpcSystem.Presences, GetByPresence()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, for(), ZoneEnvironmentHandler(), if(), CollectEnvironmentFromPosition()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationNameHistory, HandleRequest()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, CharacterTransactionHistory, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, ProductionGetInsurance, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, WriteLog(), ReturnToHomePosition(), if(), AttackCombatDroneAI()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, Perpetuum.RequestHandlers.Zone, ZoneGetBuildings, HandleRequest()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, ProductionFacilityOnOff(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, RelayClose(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.40
Nodes (5): Effect.cs, foreach(), if(), OnRemoved(), Effect()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, ToDictionary(), CharacterProfile, Perpetuum.Accounting.Characters

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, CorporationHangarListOnBase, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, SaveMineralNode()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, foreach(), ProductionDataAccess(), if(), GetDecalibration()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinNewEntries(), HandleRequest()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, CorporationBulletinDelete(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, MarketGetState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, HandleRequest(), ProductionLineList(), Perpetuum.RequestHandlers.Production

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, AutoActivatedTypesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, Execute(), ILayerAction

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, Perpetuum.Zones.PBS, IPBSEventHandler, HandlePBSEvent()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, HandleRequest_old(), Perpetuum.RequestHandlers.Extensions, using(), HandleRequest()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, LoggerCache(), Perpetuum, ILoggerCache

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder(), Perpetuum.Zones.Locking.Locks, Build()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinList(), HandleRequest()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, CorporationBulletinDetails(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, Perpetuum.Zones, GetAlliedTurretsByPlayers(), GetGangMembersByGangId(), foreach()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, if(), Perpetuum, GetCallStack()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailSend

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, AllianceRoleHistory, HandleRequest(), Perpetuum.RequestHandlers

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SpecimenProcessingSAP(), SendProgressToPlayer(), if(), SiegeItem()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Log(), Dispose(), Perpetuum.Log.Loggers, BufferedLogger()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, Perpetuum.Services.Daytime, GetCurrentDayTime(), IGameTimeService

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, foreach(), HarvestLogHandler(), WriteHarvestLogToSql(), if()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, Perpetuum.Services.HighScores, HighScore(), ToDictionary()

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldReactorStabilizerEffectGeneratorDeployer()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetCredit

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, WeightedCollection, GetRandom(), Perpetuum.Collections, Add()

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, GetCalibrationDefault(), GetResearchLevel(), foreach(), if()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, CorporationAlias(), Perpetuum.Groups.Corporations, ToDictionary()

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, if(), MiningAmmoModifier(), MiningCycleTimeModifierProperty(), MiningAmmo()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AccountEpForActivityHistory()

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesDelete()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, switch(), Perpetuum.RequestHandlers.Socials, SocialFriendRequest, HandleRequest()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, SetPrimaryDwellTime(), InitSelector(), Update(), Perpetuum.Zones.NpcSystem.AI

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, CorporationVoteList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, NullLogger, Perpetuum.Log.Loggers, Log()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.40
Nodes (5): Mill.cs, EndMassProduction(), foreach(), return(), if()

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, return(), if(), using(), EconomyRepository()

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, CategoryFlagsNode, Perpetuum.AdminTool.Entities, ParentOf(), ContainsOrEquals()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, Clear(), IDynamicProperty, Perpetuum.EntityFramework

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, if(), OnApplyingEffect(), SetupEffect(), EffectModule()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, Remove(), ToInsertString(), return(), Perpetuum

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneGetPlantsMode

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, Perpetuum.Deployers, GetDeployerItemDefinition(), ItemDeployerHelper()

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, CharacterGetNote, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, Perpetuum.Units, RechargeCore(), ICoreRecharger

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, HandleRequest(), MailNewCount, Perpetuum.RequestHandlers.Mails

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterListNpcDeath

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, HandleRequest(), ServerShutDown(), Perpetuum.RequestHandlers

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Perpetuum.Collections.Spatial, QuadTreeItem(), Remove()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailList

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, CharacterGetMyProfile, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, SafeSpawnPoint, ToDictionary()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, ZoneSelfDestruct(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, Perpetuum.RequestHandlers, PBSGetLog, HandleRequest()

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditQueue(), AccountCreditHandler(), ProcessCreditPayments(), if()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, GenerateArtifacts(), foreach(), GetNonPersistentArtifactIds(), Perpetuum.Zones.Artifacts.Generators

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, Perpetuum.AdminTool.Data, catch(), return()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Visit(), IEntityVisitor, Perpetuum.EntityFramework

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, Perpetuum.Accounting, BuildCommand(), EpForActivityLogger

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, LongIDGenerator

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, SendStateToClient(), if(), ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, OnAction(), if(), OnRepair(), switch()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, using(), GenerateHeat(), foreach(), OnGathererMaterial()

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, AddDebugInfoToDictionary(), ISmartCreatureGroup, Perpetuum.Zones.NpcSystem.Flocks

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, if(), SetupEffect(), Perpetuum.Modules, CreateAndConfigureRcu()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, HandleRequest(), TeleportToZoneObject, Perpetuum.RequestHandlers.Zone

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, Perpetuum.Services.ProductionEngine, DoNextRound(), NextRoundProduction()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, HandleRequest(), TeleportQueryWorldChannels, Perpetuum.RequestHandlers.Zone

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, Perpetuum.Services.ProductionEngine, ToDictionary(), ItemResearchLevel

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, PBSEgg(), if(), SetStartCore(), DoSummon()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, GetTradeInfo(), Perpetuum.Services.Trading, ItemTradeInfoBuilder, ToDictionary()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, PbsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Create(), foreach(), Build(), Perpetuum.Zones.Scanning.Results

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RequestHandlersModule

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, HandleRequest(), CorporationBulletinEntry(), Perpetuum.RequestHandlers.Corporations

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, foreach(), CleanExpiredThreats(), lock(), PseudoThreatManager()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, UseItem(), IUsableItem, Perpetuum.Zones

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, LockingTimeProperty(), Perpetuum.Zones.Locking.UnitProperties, CalculateValue()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, Perpetuum.Zones.Environments, EntityEnvironmentDescription, ToDictionary()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, Perpetuum.RequestHandlers.Channels, ChannelGetBannedMembers(), HandleRequest()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, ContainerHelper(), if(), GetWithItems(), GetFromStructure()

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, MarketTaxLogList, HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, Perpetuum.RequestHandlers.Sparks, SparkTeleportList(), HandleRequest()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, Perpetuum.Services.MissionEngine.MissionTargets, MissionEventInfo(), IsDefinitionMatching()

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, CanRefresh(), EconomyMoneySupplyViewModel(), Perpetuum.AdminTool.ViewModels, RefreshAsync()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, OnNext(), GameTimeObserver(), Perpetuum.Services.Daytime

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, IZoneEffectRepository, Perpetuum.Zones.Effects.ZoneEffects, GetZoneEffects()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, Perpetuum.AdminTool.NewRobot, LoadFromClone(), RobotTemplateRelationData()

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, Perpetuum.Zones.PBS, NodeAttackedEventArgs(), PBSEventArgs()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, AcceptVisitor(), if()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationLogHistory

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, OnIsLoadingChanged(), foreach(), OnPropertyChanged(), TotalOut()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, Perpetuum.Zones.PBS, OnAction(), if(), ConsumeAmmo()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, ICorePumpHandler, TransferToConnections(), Perpetuum.Zones.PBS, AddToDictionary()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, Perpetuum.RequestHandlers.Channels, ChannelRemoveBan(), HandleRequest()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, IDataRecordStepper, Perpetuum.Data, DataRecordStepper()

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, HandleRequest(), ZoneNpcFlockKill, Perpetuum.RequestHandlers.Zone

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DisplaySpots(), DrawResultOnBitmap(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, Extension(), using()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, _characterFactory(), HandleRequest(), CreateNewCharacter(), Perpetuum.RequestHandlers.Characters

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, HandleRequest(), ZoneDebugLOS, Perpetuum.RequestHandlers

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, Perpetuum.Zones.NpcSystem, GetEpForNpc(), if()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogList

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.40
Nodes (5): MappingException.cs, if(), Open.Nat.Exceptions, GetObjectData(), ArgumentNullException()

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCreateIsland

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.40
Nodes (5): Creature.cs, UpdateVisibility(), if(), OnUnitTileChanged(), SelectOptimalLockIndustrialTargetFor()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), IZoneUnitReader

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, PerpetuumException(), VolunteerCEORepository(), if(), GetAll()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, DoStrictDefinitionFlocks(), CreateAndAddFlock(), DoSelectNpcsFromPool(), if()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, IConvertible, ConvertTo()

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, HandleRequest(), ZoneCreateGarder, Perpetuum.RequestHandlers.Zone

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), SystemInfo

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, MailEventReport(), if(), SendMail(), SendWelcomeMail()

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, ILogger, Log(), Perpetuum.Log

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Post(), Perpetuum.Network, using()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, if(), ContainerAccessChecker(), CheckAccess(), Visit()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, catch(), foreach(), if(), OnIsLoadingChanged()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, BindingProxy, Perpetuum.AdminTool.Common, CreateInstanceCore()

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators, FieldEccmEffectGeneratorDeployer()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, BlobEmitterUnit, OnUpdate(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, GetNext(), ISelector, Perpetuum.Selectors

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, Perpetuum.Zones.NpcSystem.Flocks, GetAllByPresence(), IFlockConfigurationRepository

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, CreateAndConfigureRcu(), if(), Perpetuum.Modules, SetupEffect()

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, Perpetuum.Selectors, ModuloBasedSelector(), GetNext()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, OreLayer(), AcceptVisitor()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, if(), Perpetuum.Zones.Terrains, for(), OnUpdating()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, ProximityProbeDeployer(), CreateDeployableItem(), Perpetuum.Zones.ProximityProbes

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, Perpetuum.Zones.PunchBags, ToDictionary(), PunchBag

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionPublicLog, HandleRequest()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, HandleRequest(), ChannelJoin(), Perpetuum.RequestHandlers.Channels

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, DeleteMineralNode()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, ExtensionPoints, Perpetuum.Services.ExtensionService, GetNominalExtensionPoints()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), ServerInfoGet()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, HandleRequest(), TransportAssignmentContainerInfo, Perpetuum.RequestHandlers.TransportAssignments

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, Perpetuum.RequestHandlers.Trades, CheckTradersAndThrowIfFailed(), HandleRequest()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, HandleRequest(), ServerInfoSet(), Perpetuum.RequestHandlers.AdminTools

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, Perpetuum.RequestHandlers.Characters, GetJoinChannelData(), foreach(), HandleRequest()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, MiningLogHandler(), WriteMiningLogToSql(), if(), foreach()

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, CalculateValue(), Perpetuum.Zones.Locking.UnitProperties, MaxTargetingRangeProperty()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, ToDictionary(), Perpetuum.Accounting, EpForActivityLogEvent()

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetInvolvedCharacter(), SetCharacter(), Perpetuum.Accounting.Characters

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, HandleRequest(), StandingHistory(), Perpetuum.RequestHandlers.Standings

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, CloneExtendedData, Perpetuum.AdminTool.NewItem, public()

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, Create(), _onRollback(), _onCompleted(), AnonymousEnlistmentNotification()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, Perpetuum.Data, foreach(), if()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Perpetuum, IArgument, Check()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, IIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, GetNextID(), IntIDGenerator(), Perpetuum.IDGenerators

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, HandleRequest(), TechTreeInfo(), Perpetuum.RequestHandlers.TechTree

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, Perpetuum.RequestHandlers.TechTree, HandleRequest(), SendInfoToCorporation()

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, PinToString(), Roll(), Perpetuum.Services.Looting

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, HighScore(), if(), SendHighScoreToPlayer(), CreateHighScoreFromRecord()

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, Perpetuum.Zones.Intrusion, SAPInfo(), ToString()

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, CreatePortMappingRequestMessage(), ToXml()

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, GetNode(), ResponseMessageBase(), Open.Nat.Upnp

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, Open.Nat.Upnp.Messages.Responses, GetExternalIPAddressResponseMessage(), if()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), Enter(), Update()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, Perpetuum.Services.Sparks, GetAllBySparkID(), ISparkExtensionsReader

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneEnvironmentDescriptionList

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, Perpetuum.Items, GetPropertyModifiers(), DefaultItemPropertyModifiers()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Combine(), PropertyModifierCollection(), Perpetuum.Items.Extensions

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, CalculateValue(), Perpetuum.Items, InfoProperty()

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, ToString(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValue()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, Perpetuum.Units, UnitUpdatePacketBuilder(), Build()

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterForceDeselect()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinStart(), HandleRequest()

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, Perpetuum.Items.Ammos, AmmoProperty(), CalculateValue()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, return(), if(), Perpetuum

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, Perpetuum.Zones.PBS, PBSDeployer(), CreateDeployableItem()

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, if(), foreach(), StartRetreatPath(), FleeAI()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, foreach(), CountPlants(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetAll()

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, CharacterRemoveFromCache, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), ReloadStandingForCharacter()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, DeleteByID(), Perpetuum.Items.Templates, IRobotTemplateRepository

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, if(), Perpetuum.Groups.Gangs, IsMember()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, MtProductsModule

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, GenerateLoot(), foreach(), ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Scan(), IArtifactScanner, Perpetuum.Zones.Artifacts.Scanners

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, while(), Perpetuum.AdminTool.Entities, if(), BuildRoots()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, UnitOptionalProperty(), Perpetuum.Units, PropertyOnPropertyChanged()

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo(), if(), Open.Nat.Upnp

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, ArmorMaxProperty(), OnAfterPropertyChanging(), Perpetuum.Units.UnitProperties

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, SendVolunteerStatusToMembers(), GetExpiredVolunteers(), VolunteerCEOService(), if()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, ToDictionary(), ConvertTo(), GetAllByCorporation(), CorporationApplication()

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, Node(), if(), return(), NormalRoamingPathFinder()

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentListContent

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, AddProperty(), Perpetuum.Zones.Scanning.Ammos, CalculateValue(), GeoScannerAmmo()

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, Perpetuum.RequestHandlers, GoodiePackList(), HandleRequest()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, ISocialService, GetCharacterSocial(), Perpetuum.Services.Social

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, ZoneSetQueueLength, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, HandleRequest(), ZoneSetPlantSpeed, Perpetuum.RequestHandlers.Zone

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, ZoneSetPlantsMode, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest(), foreach()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, Perpetuum.RequestHandlers, PerpetuumException(), using(), HandleRequest()

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, SetPauseInFacility(), foreach(), if(), NotifyClient()

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, AddRobotTemplateMergeAsync(), foreach(), if(), AddChassisBonusAsync()

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, HandleRequest(), FreshNewsCount, Perpetuum.RequestHandlers

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, EntityAttributeFlags(), RobotTemplateEditorEntity, Perpetuum.AdminTool.Templates

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketTradeListView(), OnAddItemClick()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, Perpetuum.RequestHandlers.AdminTools, ChangeSessionPassword(), HandleRequest()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, SetStatus(), catch(), if(), foreach()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), GetAccountsWithCharacters()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCleanObstacleBlocking

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, LazyDictionary(), Add(), GetEnumerator(), Remove()

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, ProductionDecalibration(), Perpetuum.Services.ProductionEngine, DistortionMultiplier()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, TeleportList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, HandleRequest(), if(), using(), Perpetuum.RequestHandlers

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSwitchDegrade

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentRunning, HandleRequest()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService, Update(), Perpetuum.Services.ExtensionService

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, AlarmStart, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, if(), foreach(), GiveExtensionPointsToAccounts(), InformAffectedCharacters()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, LoadEnvironmentSql(), ConvertTilesToList(), Perpetuum.Zones.Environments, EntityEnvironmentDescription()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, Perpetuum.RequestHandlers.Characters, CharacterGetZoneInfo, HandleRequest()

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSetInsurance

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, ProximityProbeList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Perpetuum.RequestHandlers, HandleRequest(), Quit

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSpawnComponents()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, Perpetuum.RequestHandlers.Corporations, CorporationListMyApplications, HandleRequest()

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, return(), if(), Perpetuum

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, Perpetuum.RequestHandlers.Intrusion, GetStabilityBonusThresholds, HandleRequest()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionLog()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, Perpetuum.Units, GetLineOfSight(), IUnitVisibility

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionStabilityLog()

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, HandleRequest(), ServerShutDownCancel(), Perpetuum.RequestHandlers

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSettingsSet

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, return(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, AddIndustrialValue(), CompareTo()

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, HandleRequest(), ProductionServerInfo(), Perpetuum.RequestHandlers.Production

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, ProductionResearchQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, IPendingChange, ToSql(), Perpetuum.AdminTool.Editing

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, Perpetuum.RequestHandlers.Socials, SocialGetMyList, HandleRequest()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, IDiscordPinStateRepository, Perpetuum.Services.EventServices, Upsert()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.40
Nodes (5): Chat.cs, HandleRequest(), if(), catch(), Perpetuum.RequestHandlers

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, foreach(), if(), DeliverMissionByTargetList(), LookUpContainerForMissionDeliverItems()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarClose(), HandleRequest()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, OnSelectedPickItemChanged(), Perpetuum.AdminTool.Packages, if()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Perpetuum.Timers, Update(), Reset(), if()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, HandleRequest(), CorporationApply(), Perpetuum.RequestHandlers.Corporations

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, GetResearchLevels(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCancelLeave()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, Perpetuum.RequestHandlers.Corporations, CorporationCharacterInvite(), HandleRequest()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, CalculateValue(), Perpetuum.Units.UnitProperties, DetectionStrengthProperty()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, TryGetPlayer(), GetPlayerByCharacterId(), if(), GetPrimaryLockedTileOrThrow()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, GetCommands, HandleRequest(), Perpetuum.RequestHandlers

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, HandleRequest(), EPBonusEvent(), Perpetuum.RequestHandlers

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterCorrectNick()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, ZoneCheckRoaming, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, Perpetuum.Robots, RobotChassis()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, AddEffectModifier(), if(), HarvestingAmountModifierProperty()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, if(), foreach(), ProductionDescription()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, Perpetuum.Services.MissionEngine.TransportAssignments, ToDictionary()

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, return(), if(), HybridRobotBuilder()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyWealthRow

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, RandomWalkableAroundPositionFinder(), for(), if()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, OnPropertyChanged(), if(), catch()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, if(), catch(), foreach()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationSetInfo

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, Perpetuum.Zones.NpcSystem.Presences, GetPresenceOrThrow()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, CharacterCreate(), if(), PerpetuumException()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, MiningIndustrialTurretAI()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, AutoMarketGatherRow, Perpetuum.AdminTool.AutoMarket

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, Open.Nat.Upnp, ToXml()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Perpetuum.Services.TechTree, Kernel

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow(), Perpetuum.AdminTool.Seasons

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, Open.Nat.Upnp.Messages.Responses, GetPortMappingEntryResponseMessage()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, TranslationStore(), if(), foreach()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, SensorBoosterModule(), AddProperty(), OnApplyingEffect()

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, Perpetuum.AdminTool.NewRobot, OnNameChanged()

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, AbortMissionByRequest()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, Equals(), if(), TechTreeNode()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, ICharacterTransactionLogger, Perpetuum.Accounting.Characters

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, if(), foreach(), RoamingState()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveToDb(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveLog()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetOnline

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, Perpetuum.Common, AppendProperty()

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, ToRange(), Perpetuum

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, OnIndustrialValueUpdated(), IndustrialTarget(), if()

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, StrongholdRiftManager(), SpawnAll(), SpawnRift()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, if(), LoadFromDb(), CharacterSocial()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, ResetDynamicDespawnTimer(), InitStateMachine(), RandomSpawningExpiringPresence()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, ExtensionPickItem(), Perpetuum.AdminTool.NewItem

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, GetAll(), if(), SparkRepository()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, if(), Equals(), CellCoord()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, Perpetuum.Zones.PunchBags, PunchBagDeployer()

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Open.Nat.Upnp.Messages, Encode()

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, PveZone(), Perpetuum.Zones

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, ArtifactScanResult, Perpetuum.Zones.Artifacts.Scanners

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, PvpZone(), Perpetuum.Zones

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddNpcLootRowViewModel()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, Equals(), if(), TimeRange()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, Update(), ProcessDecorator(), TimedProcess()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, Perpetuum.Units, ExpiringLosHolder()

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, if(), SensorDampenerModule(), AddProperty()

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, LoadAllAsync(), Perpetuum.AdminTool.Templates, while()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IRandomStaticPresence

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, foreach(), PassableMapBuilder(), if()

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerModule(), SensorJammerEventArgs(), if()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, Perpetuum.AdminTool.Economy, LabelMeta()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, RefreshAvailableMaterials(), OnPropertyChanged(), if()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketRawMaterialRow

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, GetLastOnline(), Perpetuum.Host

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, foreach(), OnIsLoadingChanged(), catch()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, BuildInsert(), if(), RawSqlChange()

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, ForceGrowWall(), WallBuilderModule(), if()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, AutoMarketOrderRow, Perpetuum.AdminTool.AutoMarket

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, if(), for(), MineralScanResultBuilder()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest()

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitOreLayer(), VisitLayer(), VisitMineralLayer()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, RobotTemplate(), if(), foreach()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, GetHashCode(), Perpetuum.Zones.Effects.ZoneEffects, if()

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, Multiply(), ToHumanTimeString(), if()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, EconomyPriceIndexRow, Perpetuum.AdminTool.Economy

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, Perpetuum.AdminTool.Economy, EconomyNicFlowRow

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): Wallet.cs, OnBalanceUpdating(), SetBalance(), if()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyCorporationWealthRow

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, CreateArtifactScanner(), if(), Perpetuum.Zones.Artifacts.Scanners

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, NatDeviceNotFoundException(), Open.Nat.Exceptions

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, if(), WriteLog(), RetreatIndustrialDroneAI()

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, Find(), while()

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.50
Nodes (4): Chat.cs, Chat(), GetChatLogger(), _chatLoggerFactory()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, NullCoreRecharger, Perpetuum.Units, CoreRecharger

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, HarvestingIndustrialTurretAI()

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, QueueSave(), if(), OnPropertyChanged()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, Perpetuum.Units, TryGetOptionalPropertiesForLooting(), WriteToStream()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesSearch

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, IOptionalProperty, Perpetuum.Units

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged, Perpetuum.Units

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, IVolunteerCEORepository, Perpetuum.Groups.Corporations

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, ProductionComponentCollector(), Visit(), CollectProductionComponents()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, CheckForBrokenLinks(), RandomMission(), if()

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, if(), WriteEnvironmentToSql(), ConvertFromString()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, Perpetuum, if()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.LandMines, CanDeploy()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, Open.Nat.EventArgs, DeviceEventArgs()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.50
Nodes (4): GZip.cs, Perpetuum, fixed(), Decompress()

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordPinnableMessage()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, GameTimeMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Perpetuum.Bootstrapper.Modules, RiftsModule, Load()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, IMaterialLayer, Perpetuum.Zones.Terrains.Materials

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, if(), foreach(), PackageItemPickItem()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, TemplatePickItem, Perpetuum.AdminTool.Common

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, if(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged()

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), GuardIndustrialDroneAI(), if()

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, if(), Perpetuum.Zones.Teleporting, CreateDeployableItem()

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, while(), FlockRepository(), LoadPresencePicksAsync()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, ToAttackCombatDroneAI(), if(), GuardCombatDroneAI()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Perpetuum.Players, Update(), while()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, Perpetuum.AdminTool.Economy, EconomySinkRow

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, foreach(), Build(), Perpetuum.Robots

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, TargetMostHated(), TrySetPrimaryLock(), if()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, GetPropertyModifier(), TryGetPropertyModifier(), Perpetuum.Items

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, Perpetuum.AdminTool.AutoMarket, LabelMeta()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, ExtensionRemoveLevel(), if(), foreach()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceFactory()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, if(), ItemInfo(), Equals()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddTemplateRelationRowViewModel()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, foreach(), RebuildAmmoPicks(), if()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, Perpetuum.Services.HighScores, UpdateHighScoreAsync()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, if(), PBSReactor(), AddReactorInfo()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, CorporationConfiguration, Perpetuum

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, NewItemLookups, Perpetuum.AdminTool.NewItem

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, CustomDictionary(), foreach(), if()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, ReprocessSessionMember(), foreach(), if()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, AccountWalletFactory(), Perpetuum.Accounting

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, foreach(), Perpetuum.AdminTool.Editing, Build()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, Perpetuum.Collections, WeightedEntry()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, EconomySnapshotRow, Perpetuum.AdminTool.Economy

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, OnUpdated(), GetOrAdd(), if()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, Perpetuum.Groups.Corporations, CorporationDescription, ToDictionary()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCreateTeleportColumn

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, if(), SetGroundTypeWithCircle(), for()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, if(), foreach(), AppendPartStats()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Equals(), GetHashCode(), Perpetuum.Comparers

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, while(), NewRobotRepository(), ChassisBonusRow()

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, Perpetuum.Zones.Locking, VisitUnitLock(), VisitTerrainLock()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, CreateStateMessageBuilder(), RelayStateService(), SendStateToAll()

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, EconomyVelocityRow, Perpetuum.AdminTool.Economy

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, AggregateFieldInfo, Perpetuum.AdminTool.Entities

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, ZoneEnterInfo(), Perpetuum.Zones

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, if(), PerpetuumException(), CharacterSelect()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, foreach(), Perpetuum.Groups.Gangs, Build()

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMoneySupplyView()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, Perpetuum.AdminTool.Views, EconomySinkEffectivenessView()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, Perpetuum.Zones.PBS.ControlTower, PBSControlTower

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, if(), OnStateChange(), EnvironmentalEffectHandler()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, WeatherEventMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, WriteLog(), RetreatCombatDroneAI(), if()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, ConstructionModule(), CreateBeam(), DoConstruct()

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, Perpetuum.Log, ILogEvent

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, Perpetuum.AdminTool.Economy, EconomyListingAgeBuckets

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, CorporationData(), Select(), if()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.50
Nodes (4): IntRange.cs, Equals(), IntRange(), ToString()

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, MissionStructureNameGenerator, Generate(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, ToDictionary(), DynamicCalibrationProgram(), if()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, while(), for(), if()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, Perpetuum.Wallets, IWallet

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, Perpetuum.AdminTool.EquipmentSets, AggregateFieldPickItem

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, Perpetuum.EntityFramework, IEntityServices, IEntityFactory

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, IsPassed(), ShiftedConsumerTimer(), action()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, CorporationLogEvent, Perpetuum.Groups.Corporations.Loggers

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, OnEffectRemoved(), if(), GetTargetsByPosition()

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, Visit(), UnitScanner(), AddScannedItem()

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, Perpetuum.AdminTool.Entities, EntitiesSnapshot

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, if(), SendMessageToAll(), SeasonRepository()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, GetHomePosition(), GetSpawnPosition()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, Perpetuum.AdminTool.AutoMarket, AddAutoMarketItemPickItem

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, if(), ApplyEffectModifiers(), ModuleProperty()

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, WebberModule(), if(), OnError()

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, ArgumentOutOfRangeException(), CorporationHandler(), if()

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, GetByName(), Perpetuum.Items.Templates

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, GetMostHatedHostile()

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, Perpetuum.Services.MarketEngine, MarketInfoService()

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, PBSGetNetwork, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, PresencePickItem, Perpetuum.AdminTool.Common

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendNewPlayerTutorialMessage(), Perpetuum.Services.Channels, SendWelcomeMessageExitTutorial()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, StandingInfo(), Perpetuum.Services.Standing

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, if(), SendStandingToDefaultCorps(), GetStandingServerEntityToPlayerHierarchy()

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, ExtensionResetCharacter(), if(), PerpetuumException()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByCharacter(), GetByAccount(), IsOnline()

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSCheckDeployment

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateUniversalCoin(), Coin(), CreateICSCoin()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, if(), RefreshDerivedAsync(), foreach()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, SaveLayer(), if(), IntervalLayerSaver()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, IBlobableUnit, Perpetuum.Zones.Blobs

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitter()

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, PerpetuumException(), GetRobotInfo(), if()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, StrongHoldZone(), Perpetuum.Zones

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, MobileStrongholdTeleport(), if(), CheckDeploymentAndThrow()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, NullGenerator, RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, RobotTemplateUpdate(), PerpetuumException(), if()

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, if(), return(), foreach()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, ItemPropertyModifier(), InterlockedAddWithOverflowCheck(), if()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, OnUnitVisibilityUpdated(), if(), UpdateUnitVisibility()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageUsageRow(), PackageRepository(), while()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, Perpetuum.AdminTool.Seasons, MaterialPickItem()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, OnFlushing(), if(), Flush()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, AppendTo(), LockPacketBuilder(), VisitTerrainLock()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): Lock.cs, OnChanged(), if(), Equals()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView(), Perpetuum.AdminTool.Views

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, IsInLineOfSight(), OnDebugLOS(), if()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketStatisticsView()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, ItemShopEntry(), if(), PerpetuumException()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, RandomFlockInfo, Perpetuum.Zones.NpcSystem.Presences

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, GetItemSummary, Perpetuum.RequestHandlers, HandleRequest()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, Perpetuum.AdminTool.Settings, AppSettings

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, Perpetuum.Zones.NpcSystem.Presences, INotifyPresenceExpired

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, PersistentArtifactGenerator(), ArtifactSpawnRate(), if()

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceConfiguration

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, if(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, if(), Get(), CreateAccountFromRecord()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, Perpetuum.Units, ReadOnlyOptionalProperty()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, EntityPickItem, Perpetuum.AdminTool.Common

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, ReloadAsync(), if(), catch()

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, if(), HomingAI(), WriteLog()

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Markets

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, WeatherInfo(), ToString(), if()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), using()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, Perpetuum.AdminTool.NewItem, TechTreeGroupPickItem()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IsInRange(), OnSpawned()

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, Visit(), TradeItem(), AddItemTradeInfo()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, IsPresenceInSpawningState(), GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, Perpetuum.Zones, AddDynamicPresenceToPosition()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, GetGangMembers(), if(), SendPacketToGang()

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, CalculateValue(), ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, Perpetuum.AdminTool, AppSession

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, Perpetuum.Robots, RobotHead()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, Add(), QuadTree(), if()

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, InsurancePriceRow, Perpetuum.AdminTool.Economy

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, GlobalConfiguration, Perpetuum

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.50
Nodes (4): Transactional.cs, InDoubt(), Enlist(), if()

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow, Perpetuum.AdminTool.AutoMarket

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, PerpetuumException(), if(), TechTreeUnlock()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, NPCCheckCondition

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, if(), foreach(), for()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, CreateMessageToClient(), using(), PerpetuumException()

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, Equals(), DateTimeRange(), if()

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, ZoneMissionInProgress(), if(), switch()

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Dispose(), Perpetuum.Items, AddError()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, IRobotTemplateRelation, Perpetuum.Items.Templates

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Perpetuum.Zones.RemoteControl, RemoteChannelEventHandler(), Equals()

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, OnCompleted(), action(), EnlistVolatile()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, MtProduct, Perpetuum.Accounting

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, OnValidate(), RobotInventoryTemplate(), Create()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, IAccountWallet, Perpetuum.Accounting

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, IMtProductRepository, Perpetuum.Accounting

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, Perpetuum.AdminTool.Economy, EconomyMoneySupplyData

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, PassiveBehavior()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, if(), foreach(), CorePumpHandler()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, EntityAggregateServices, Perpetuum.Bootstrapper

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, if(), AcceptVisitor(), Perpetuum.Zones.RemoteControl

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), NpcStateAnnouncer(), if()

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, EscortCombatDroneAI(), if(), WriteLog()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledDroneBehavior()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, ExcavatorModule()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Fix(), RandomIDGenerator, Perpetuum.EntityFramework

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, catch(), UpdateStatus(), if()

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, Perpetuum.AdminTool.ViewModels, EconomyViewModel()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, Perpetuum.Units, UnitUpdatedEventArgs

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, if(), MobileWorldTeleport(), CheckDeploymentAndThrow()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): Logger.cs, Log(), Warning(), Info()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, MissionContainer(), Perpetuum.Services.Looting

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, GenxyString(), Equals(), if()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneFixPBS

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, Perpetuum.RequestHandlers, catch(), if()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, Perpetuum.AdminTool.EquipmentSets, SetMemberPickItem

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, BaseReown(), if(), ReownDefaultStructure()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, Visit(), if(), ContainerFinder()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, TerraformableAltitude(), BarrierInfo(), CalculateBarrier()

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, ConfirmRetreat(), if(), AddProperty()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Update(), SupportModuleActivator(), Perpetuum.Zones.NpcSystem.AI

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, IBlobEmitter, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, Open.Nat.Upnp, DiscoveryResponseMessage()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, ApplyEffectToTargets(), if(), SetupEffect()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, GetGangMembersCached(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, foreach(), while(), if()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, IRobotTemplateServices, Perpetuum.Items.Templates

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, LogTransaction(), Deploy(), ItemDeployer()

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, if(), foreach(), RebuildAvailableFields()

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, MissionFilter(), foreach(), if()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, OnPropertyChanged(), ToString(), DynamicProperty()

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, RobotComponentTemplate(), foreach(), if()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, CalibrationDefault(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SetAmmo(), SendAmmoUpdatePacketToPlayer(), if()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetMemberRow

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, GetChannelMemberRoleByCorporationRole(), Perpetuum.Services.Channels, CreateAndJoinChannel()

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, SparkTeleportDevice, Perpetuum.Items

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, if(), ModuleTemplate(), Create()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, RobotTemplateServices, Perpetuum.Bootstrapper

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, SendDayTimeNotification(), RefreshCurrentDayTime(), GameTimeService()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, if(), foreach(), ActiveAI()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Start(), Update(), Perpetuum.Zones.Movements

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnRemoveStatClick(), OnPickAttributeClick(), if()

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView(), Perpetuum.AdminTool.Views

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, RobotLeg(), Perpetuum.Robots

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.50
Nodes (4): Hostile.cs, if(), Hostile(), OnThreatUpdated()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfiguration

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, WriteLog(), EscortIndustrialDroneAI(), if()

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, Perpetuum.AdminTool.Entities, StatRow()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, if(), ScorcherModule(), GetAffectedTargetsRecursively()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, ItemHelper(), CreateItem(), return()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.AutoMarket

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, SteamListAccounts(), CreateNewSteamAccount(), if()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, StationaryCombatAI(), FindHostiles(), if()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, CreateExtensionPointsIncreasedMessage(), Perpetuum.Services.ExtensionService

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, Perpetuum.Services.Sparks, ISparkRepository

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, if(), StationaryIdleAI(), ToAggressorAI()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): SessionID.cs, New(), SessionID(), Equals()

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, Clear(), while(), if()

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, Perpetuum.AdminTool.Economy, EconomySinkData

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetProductInfos(), GetByAccountTransactionType(), Perpetuum.Accounting

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, if(), foreach(), Perpetuum.Services.ExtensionService

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, Perpetuum.AdminTool.Economy, OnParamValueChanged()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, SetStanding(), if()

### Community 2653 - "Entity (Community 2653)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem

### Community 2659 - "Entity (Community 2659)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, EntityComparer(), if()

### Community 2649 - "Entity (Community 2649)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, if(), RemoteControlledCreature()

### Community 2648 - "Entity (Community 2648)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, if(), RemoteChannel()

### Community 2666 - "Entity (Community 2666)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, if(), using()

### Community 2651 - "Entity (Community 2651)"
Cohesion: 1.00
Nodes (3): Open.Nat.Pmp, PmpConstants.cs, PmpConstants.cs

### Community 2661 - "Entity (Community 2661)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, Perpetuum.ExportedTypes, AggregateField.cs

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, Perpetuum.ExportedTypes, ExtensionNames.cs

### Community 2654 - "Entity (Community 2654)"
Cohesion: 1.00
Nodes (3): EnablerExtensionRow.cs, Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs

### Community 2657 - "Entity (Community 2657)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationProgramBase.cs, CalibrationProgramBase.cs

### Community 2647 - "Entity (Community 2647)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs, ThreatType.cs

### Community 2656 - "Entity (Community 2656)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, Perpetuum.Zones.NpcSystem, NpcTemplateType.cs

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2668 - "Entity (Community 2668)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, if(), PerpetuumException()

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs, TechTreePlacementRow.cs

### Community 2658 - "Entity (Community 2658)"
Cohesion: 1.00
Nodes (3): CharacterSocialExtensions.cs, Perpetuum.Services.Social, CharacterSocialExtensions.cs

### Community 2650 - "Entity (Community 2650)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, if(), MiningProbeRangeProperty()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, BaseSetDockingRights(), if()

### Community 2665 - "Entity (Community 2665)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, if(), CorporationRemoveMember()

### Community 2660 - "Entity (Community 2660)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, if(), OnRemoveClick()

### Community 2667 - "Entity (Community 2667)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, Perpetuum.Services.MissionEngine, MissionEnums.cs

### Community 2664 - "Entity (Community 2664)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2646 - "Entity (Community 2646)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, if(), TrySetPrimaryLock()

### Community 2679 - "Entity (Community 2679)"
Cohesion: 1.00
Nodes (3): PathFinderNodeType.cs, PathFinderNodeType.cs, Perpetuum.PathFinders

### Community 2683 - "Entity (Community 2683)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2676 - "Entity (Community 2676)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationDocumentType.cs, CorporationDocumentType.cs

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, CharacterDefaultExtensionHelper(), IsStartingExtension()

### Community 2680 - "Entity (Community 2680)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, Perpetuum.AdminTool.Translations, NameOf()

### Community 2675 - "Entity (Community 2675)"
Cohesion: 1.00
Nodes (3): Perpetuum.GenXY, GenxyToken.cs, GenxyToken.cs

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, if(), MarketPriceCollector()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 1.00
Nodes (3): EventType.cs, Perpetuum.Services.EventServices, EventType.cs

### Community 2678 - "Entity (Community 2678)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, FalloffProperty(), if()

### Community 2673 - "Entity (Community 2673)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, ConverterExtensions.cs, Perpetuum.Converters

### Community 2674 - "Entity (Community 2674)"
Cohesion: 1.00
Nodes (3): Perpetuum.EntityFramework, EntityDbState.cs, EntityDbState.cs

### Community 2672 - "Entity (Community 2672)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2671 - "Entity (Community 2671)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2670 - "Entity (Community 2670)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, TeleportGetChannelList(), if()

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, foreach(), if()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2480 - "Entity (Community 2480)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, Perpetuum.Accounting, AccountExtensionPenaltyType.cs

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, if(), foreach()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, GenxyVersion.cs, Perpetuum.Common

### Community 2490 - "Entity (Community 2490)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, MiningAmountModifierProperty(), AddEffectModifier()

### Community 2486 - "Entity (Community 2486)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, if(), return()

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, Perpetuum.Groups.Alliances, AllianceRole.cs

### Community 2482 - "Entity (Community 2482)"
Cohesion: 1.00
Nodes (3): Perpetuum.Containers, ContainerAccess.cs, ContainerAccess.cs

### Community 2484 - "Entity (Community 2484)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, CreateWithRandomEID(), Create()

### Community 2489 - "Entity (Community 2489)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, if(), EnergyNeutralizerModule()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2483 - "Entity (Community 2483)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Perpetuum, Keywords.cs

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, if(), CheckRoamingConditions()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 1.00
Nodes (3): TransactionType.cs, Perpetuum.Common.Loggers.Transaction, TransactionType.cs

### Community 2407 - "Entity (Community 2407)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, Perpetuum.ExportedTypes, CategoryFlags.cs

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, foreach(), if()

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, GangUpdatePacketBuilder(), if()

### Community 2409 - "Entity (Community 2409)"
Cohesion: 1.00
Nodes (3): GridDistricts.cs, Perpetuum.Collections.Spatial, GridDistricts.cs

### Community 2406 - "Entity (Community 2406)"
Cohesion: 1.00
Nodes (3): PortMapper.cs, Open.Nat, PortMapper.cs

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, AccountUpdate(), if()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 1.00
Nodes (3): NewEntityViewModel.cs, Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs

### Community 2415 - "Entity (Community 2415)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules, SlotFlags.cs, SlotFlags.cs

### Community 2412 - "Entity (Community 2412)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationRole.cs, CorporationRole.cs

### Community 2541 - "Entity (Community 2541)"
Cohesion: 1.00
Nodes (3): NpcState.cs, NpcState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2530 - "Entity (Community 2530)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2533 - "Entity (Community 2533)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, SaveZoneLayers(), ZoneSaveLayer()

### Community 2532 - "Entity (Community 2532)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): GZip.cs, using(), Compress()

### Community 2536 - "Entity (Community 2536)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2540 - "Entity (Community 2540)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, EnergyTransfererModule(), if()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 1.00
Nodes (3): HostState.cs, Perpetuum.Host, HostState.cs

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, PackItem(), Visit()

### Community 2528 - "Entity (Community 2528)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers

### Community 2529 - "Entity (Community 2529)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2525 - "Entity (Community 2525)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, CreateExceptionString(), if()

### Community 2524 - "Entity (Community 2524)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2531 - "Entity (Community 2531)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, if(), using()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs

### Community 2560 - "Entity (Community 2560)"
Cohesion: 1.00
Nodes (3): Open.Nat.Enums, ProtocolType.cs, ProtocolType.cs

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, Perpetuum.Zones.Terrains.Materials, MaterialType.cs

### Community 2544 - "Entity (Community 2544)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs

### Community 2548 - "Entity (Community 2548)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, foreach(), if()

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, Perpetuum, ErrorCodes.cs

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, Perpetuum.Groups.Corporations, PresetCorporationRoles.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, Get(), if()

### Community 2549 - "Entity (Community 2549)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs

### Community 2553 - "Entity (Community 2553)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2543 - "Entity (Community 2543)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, SapState.cs, SapState.cs

### Community 2546 - "Entity (Community 2546)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, GroundType.cs, GroundType.cs

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, Perpetuum, EpForActivityType.cs

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs

### Community 2552 - "Entity (Community 2552)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, Perpetuum.Zones, ZoneType.cs

### Community 2559 - "Entity (Community 2559)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs, AddKeyViewModel.cs

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): Visibility.cs, Perpetuum.Zones, Visibility.cs

### Community 2542 - "Entity (Community 2542)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, PinSlot.cs, PinSlot.cs

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, Perpetuum.Zones, ZoneCommand.cs

### Community 2556 - "Entity (Community 2556)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, CharacterConstants.cs, Perpetuum.Accounting.Characters

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, ChannelNotify.cs, Perpetuum.Services.Channels

### Community 2501 - "Entity (Community 2501)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, Perpetuum, foreach()

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, Perpetuum.Services.Channels, ChannelMemberRole.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 1.00
Nodes (3): DamageType.cs, Perpetuum.Modules.Weapons, DamageType.cs

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, SetMemberRole(), JoinChannel()

### Community 2495 - "Entity (Community 2495)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, ExtensionGive(), if()

### Community 2497 - "Entity (Community 2497)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, CycleTimeProperty(), if()

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): Perpetuum, MessageConstants.cs, MessageConstants.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2498 - "Entity (Community 2498)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AssaultRemoteControllerModule(), AddProperty()

### Community 2499 - "Entity (Community 2499)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, TacticalRemoteControllerModule(), AddProperty()

### Community 2493 - "Entity (Community 2493)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, MarketAvailableItems(), if()

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, AppendRobotProperties(), RobotInfoPacketBuilder()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, SendMessage(), using()

### Community 2502 - "Entity (Community 2502)"
Cohesion: 1.00
Nodes (3): Perpetuum.Reactive, ObservableExtensions.cs, ObservableExtensions.cs

### Community 2607 - "Entity (Community 2607)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, if(), SparkUnlock()

### Community 2618 - "Entity (Community 2618)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2605 - "Entity (Community 2605)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs

### Community 2602 - "Entity (Community 2602)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, ArtifactType.cs, Perpetuum.ExportedTypes

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): Perpetuum, AccessRoles.cs, AccessRoles.cs

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelCommand.cs, ChannelCommand.cs

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): Perpetuum.Robots, RobotComponentType.cs, RobotComponentType.cs

### Community 2617 - "Entity (Community 2617)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, if(), EnergyVampireModule()

### Community 2615 - "Entity (Community 2615)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs, CorporationBulletinEvent.cs

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, AccessLevel.cs, Perpetuum

### Community 2621 - "Entity (Community 2621)"
Cohesion: 1.00
Nodes (3): PreMadeChatMessageNames.cs, Perpetuum.Services.Channels, PreMadeChatMessageNames.cs

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host.Requests, RequestHandlerFactory.cs, RequestHandlerFactory.cs

### Community 2611 - "Entity (Community 2611)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2608 - "Entity (Community 2608)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, TeleportConnectColumns(), ConnectColumns()

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, Perpetuum.ExportedTypes, DefinitionNames.cs

### Community 2610 - "Entity (Community 2610)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, MovePlayer(), if()

### Community 2622 - "Entity (Community 2622)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, PresetChannelRoles.cs, Perpetuum.Services.Channels

### Community 2603 - "Entity (Community 2603)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, BeamType.cs, BeamType.cs

### Community 2609 - "Entity (Community 2609)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2614 - "Entity (Community 2614)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, MtProductHelper(), GetAllProducts()

### Community 2601 - "Entity (Community 2601)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, Perpetuum.ExportedTypes, AggregateFormula.cs

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, if(), foreach()

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, MarketCreateSellOrder(), if()

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailType.cs, MailType.cs

### Community 2464 - "Entity (Community 2464)"
Cohesion: 1.00
Nodes (3): Faction.cs, Faction.cs, Perpetuum.Zones.NpcSystem

### Community 2475 - "Entity (Community 2475)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, if(), MarketRemoveItems()

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, MissionPayOutLogEntry(), foreach()

### Community 2468 - "Entity (Community 2468)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2473 - "Entity (Community 2473)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, MarketCancelItem(), if()

### Community 2469 - "Entity (Community 2469)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, if(), ExtensionBuyForPoints()

### Community 2470 - "Entity (Community 2470)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, if(), GangInviteReply()

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, if(), foreach()

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreePointType.cs, TechTreePointType.cs

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TierType.cs, TierType.cs

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreeGroup.cs, TechTreeGroup.cs

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Insurance, InsuranceType.cs, InsuranceType.cs

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository, while()

### Community 2456 - "Entity (Community 2456)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, Perpetuum.ExportedTypes, EffectCategory.cs

### Community 2459 - "Entity (Community 2459)"
Cohesion: 1.00
Nodes (3): ITerraformHandler.cs, ITerraformHandler.cs, Perpetuum.Zones.Terrains.Terraforming

### Community 2447 - "Entity (Community 2447)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, TerrainControlFlags.cs, Perpetuum.Zones.Terrains

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, if(), CorporationLeave()

### Community 2454 - "Entity (Community 2454)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2451 - "Entity (Community 2451)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, SortChildren(), foreach()

### Community 2455 - "Entity (Community 2455)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, NewStatRow.cs, Perpetuum.AdminTool.NewItem

### Community 2449 - "Entity (Community 2449)"
Cohesion: 1.00
Nodes (3): Open.Nat.Upnp, UpnpConstants.cs, UpnpConstants.cs

### Community 2450 - "Entity (Community 2450)"
Cohesion: 1.00
Nodes (3): WellKnownConstants.cs, Open.Nat.Utils, WellKnownConstants.cs

### Community 2448 - "Entity (Community 2448)"
Cohesion: 0.67
Nodes (3): Mapping.cs, Mapping(), if()

### Community 2446 - "Entity (Community 2446)"
Cohesion: 1.00
Nodes (3): TerrainCondition.cs, TerrainCondition.cs, Perpetuum.Zones.Terrains

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, EffectType.cs, EffectType.cs

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, BasicPanelMode.cs, BasicPanelMode.cs

### Community 2445 - "Entity (Community 2445)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs, PlantType.cs

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, GetFacilityType(), PBSResearchKitForgeEnablerNode

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.RemoteControl, TurretType.cs, TurretType.cs

### Community 2440 - "Entity (Community 2440)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2432 - "Entity (Community 2432)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs, IndustrialValueType.cs

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, PBSProductionFacilityNodeHelper(), if()

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2442 - "Entity (Community 2442)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, Perpetuum.Zones.Terrains, BlockingFlags.cs

### Community 2443 - "Entity (Community 2443)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, GetAltitudeAsDouble(), AltitudeLayer()

### Community 2439 - "Entity (Community 2439)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Scanning, MaterialProbeType.cs, MaterialProbeType.cs

### Community 2579 - "Entity (Community 2579)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2570 - "Entity (Community 2570)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, Perpetuum.Services.Seasons, SeasonScoringMode.cs

### Community 2568 - "Entity (Community 2568)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2569 - "Entity (Community 2569)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonActivityType.cs, SeasonActivityType.cs

### Community 2574 - "Entity (Community 2574)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, Perpetuum.Units, UnitDataType.cs

### Community 2571 - "Entity (Community 2571)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, if(), TechTreePointsHandler()

### Community 2561 - "Entity (Community 2561)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, NewBonusRow.cs, Perpetuum.AdminTool.NewRobot

### Community 2563 - "Entity (Community 2563)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, foreach(), if()

### Community 2576 - "Entity (Community 2576)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UpdatePacketControl.cs, UpdatePacketControl.cs

### Community 2564 - "Entity (Community 2564)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, RelayState.cs, RelayState.cs

### Community 2577 - "Entity (Community 2577)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Artifacts.Repositories, ArtifactReadMode.cs, ArtifactReadMode.cs

### Community 2575 - "Entity (Community 2575)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, UnitUpdateTypes.cs, Perpetuum.Units

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relics.Relics, Relic.cs, Relic.cs

### Community 2572 - "Entity (Community 2572)"
Cohesion: 1.00
Nodes (3): TradeState.cs, Perpetuum.Services.Trading, TradeState.cs

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageType.cs, ServerMessageType.cs

### Community 2578 - "Entity (Community 2578)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, Perpetuum.Zones.CombatLogs, CombatEventHandler.cs

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Perpetuum, Stubs.cs

### Community 2562 - "Entity (Community 2562)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, Perpetuum.Services.ProductionEngine, ProductionEnums.cs

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageRecipient.cs, ServerMessageRecipient.cs

### Community 2587 - "Entity (Community 2587)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2597 - "Entity (Community 2597)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, Perpetuum.Zones.Locking.Locks, TerraformDirection.cs

### Community 2583 - "Entity (Community 2583)"
Cohesion: 1.00
Nodes (3): LockState.cs, Perpetuum.Zones.Locking, LockState.cs

### Community 2600 - "Entity (Community 2600)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, OnPropertyChanged(), if()

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, if(), PathMovement()

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): Open.Nat, Finalizer.cs, Finalizer.cs

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Looting, LootContainerType.cs, LootContainerType.cs

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, CoreAcceptHandler.cs, Perpetuum.Zones.PBS

### Community 2590 - "Entity (Community 2590)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): LockType.cs, LockType.cs, Perpetuum.Zones.Locking

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, Perpetuum.Zones.Intrusion, StabilityBonusType.cs

### Community 2593 - "Entity (Community 2593)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, Perpetuum.Services.Mail, PreMadeMailNames.cs

### Community 2585 - "Entity (Community 2585)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2591 - "Entity (Community 2591)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine.TransportAssignments, TransportAssignmentEvent.cs, TransportAssignmentEvent.cs

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, BuildDeleteLeaderboardReward(), RawSqlChange()

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, PBSLogType.cs, Perpetuum.Zones.PBS

### Community 2588 - "Entity (Community 2588)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, AggressorAI(), if()

### Community 2599 - "Entity (Community 2599)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, Perpetuum.AdminTool.NewItem, ResearchCostRow.cs

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, RebuildColumns(), if()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, ModulePropertyModifiersReader(), foreach()

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2423 - "Entity (Community 2423)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs

### Community 2422 - "Entity (Community 2422)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountState.cs, AccountState.cs

### Community 2426 - "Entity (Community 2426)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, AttributeFlags.cs, Perpetuum.ExportedTypes

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, if(), NormalizeDirection()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs, EquipmentSetRow.cs

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, foreach(), if()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountTransactionType.cs, AccountTransactionType.cs

### Community 2424 - "Entity (Community 2424)"
Cohesion: 1.00
Nodes (3): GangRole.cs, GangRole.cs, Perpetuum.Groups.Gangs

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, if(), foreach()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 1.00
Nodes (3): Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs

### Community 2418 - "Entity (Community 2418)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, NewComponentRow.cs, Perpetuum.AdminTool.NewItem

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2514 - "Entity (Community 2514)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, Position(), if()

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, IntrusionEvents.cs, Perpetuum.Zones.Intrusion

### Community 2512 - "Entity (Community 2512)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, Perpetuum.Units, CombatLogType.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, foreach(), if()

### Community 2516 - "Entity (Community 2516)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, if(), return()

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, Perpetuum.Zones.PBS, PBSEventType.cs

### Community 2511 - "Entity (Community 2511)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Services.TechTree

### Community 2510 - "Entity (Community 2510)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2519 - "Entity (Community 2519)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs

### Community 2518 - "Entity (Community 2518)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): PlantScannerMode.cs, PlantScannerMode.cs, Perpetuum.Zones.Terrains.Materials.Plants

### Community 2509 - "Entity (Community 2509)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, ChannelType.cs, Perpetuum.Services.Channels

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneEnterType.cs, ZoneEnterType.cs

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, LayerType.cs, LayerType.cs

### Community 2628 - "Entity (Community 2628)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, SeasonServiceLocator.cs, Perpetuum.Services.Seasons

### Community 2631 - "Entity (Community 2631)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, if(), RechargeCore()

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (3): BeamState.cs, BeamState.cs, Perpetuum.Zones.Beams

### Community 2639 - "Entity (Community 2639)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, ClosestWalkablePositionFinder(), if()

### Community 2632 - "Entity (Community 2632)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, ArmorProperty(), if()

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailFolder.cs, MailFolder.cs

### Community 2625 - "Entity (Community 2625)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, PBSEnergyState.cs, Perpetuum.Zones.PBS

### Community 2636 - "Entity (Community 2636)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, if(), ZoneArtifactReader()

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, NpcSpecialType.cs, Perpetuum.Zones.NpcSystem

### Community 2640 - "Entity (Community 2640)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, Perpetuum.Zones.Finders, ZonePositionFinder()

### Community 2627 - "Entity (Community 2627)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, ApplyMode.cs, Perpetuum.AdminTool.Settings

### Community 2630 - "Entity (Community 2630)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, Perpetuum, CopyToPointer()

### Community 2643 - "Entity (Community 2643)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs

### Community 2626 - "Entity (Community 2626)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs

### Community 2635 - "Entity (Community 2635)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, if(), NonPersistentArtifactGenerator()

### Community 2623 - "Entity (Community 2623)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, PortalSpawner(), if()

### Community 2629 - "Entity (Community 2629)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, if(), OnPropertyChanged()

### Community 2645 - "Entity (Community 2645)"
Cohesion: 1.00
Nodes (3): IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 2644 - "Entity (Community 2644)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs

### Community 2634 - "Entity (Community 2634)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2637 - "Entity (Community 2637)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, ArtifactScannerFactory(), foreach()

### Community 2641 - "Entity (Community 2641)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, GetFacilityPoint(), OutpostReprocessor()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, Perpetuum.Units, UnitStateFlags.cs

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (2): Perpetuum.Log, LogType.cs

### Community 2695 - "Entity (Community 2695)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2687 - "Entity (Community 2687)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2693 - "Entity (Community 2693)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2696 - "Entity (Community 2696)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2686 - "Entity (Community 2686)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

